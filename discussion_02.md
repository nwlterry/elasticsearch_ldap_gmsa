**For Elasticsearch 8.14.3 (RPM on RHEL 8/9) with a 16-node cluster, you can make gMSA work for the LDAP bind account, but it requires custom automation because Elasticsearch does not natively support gMSA or any dynamic/non-simple bind method for the server-side LDAP search bind.**

The LDAP realm (and `active_directory` realm) always uses a simple bind with `bind_dn` + `secure_bind_password` from the keystore. There is no built-in GSSAPI/Kerberos/SASL support for the *bind account itself* (Kerberos realm exists only for *user* authentication via SPNEGO).

Good news for your 16-node cluster:
- In 8.x the setting `xpack.security.authc.realms.ldap.<name>.secure_bind_password` is **reloadable**.
- You can update the keystore and call `POST _nodes/reload_secure_settings` (or per-node) → **no Elasticsearch restarts needed**. This makes gMSA automation practical at scale.

gMSA satisfies your company policy (auto-rotation every ~30 days by default, configurable in AD) without manual yearly intervention.

### High-Level Architecture (Recommended for 16 Nodes)
1. Create one gMSA in AD (e.g. `es-ldap-bind$@DOMAIN`).
2. Grant your RHEL computer accounts (or a security group containing all 16 ES hosts) the right to retrieve the managed password (`PrincipalsAllowedToRetrieveManagedPassword`).
3. All ES nodes must be domain-joined (realmd + sssd or winbind) and able to reach DCs over LDAPS (port 636).
4. On each node, run a script (via cron/systemd timer or gmsad post-renew hook) that:
   - Fetches the current clear-text gMSA password.
   - Updates the local keystore.
   - Calls the reload API.
5. Orchestrate with Ansible (or Puppet/Chef) so the same script runs identically on all 16 nodes.

### Step-by-Step Implementation

#### 1. Create the gMSA in AD (PowerShell on a DC)
```powershell
New-ADServiceAccount -Name "es-ldap-bind" `
  -DNSHostName "dummy.contoso.com" `
  -PrincipalsAllowedToRetrieveManagedPassword "ES-Servers-Group" `
  -ManagedPasswordIntervalInDays 30
```

#### 2. Domain-Join All RHEL 8 Nodes
```bash
# Install required packages
sudo dnf install realmd oddjob oddjob-mkhomedir sssd samba-common-tools krb5-workstation -y

# Join (use a domain admin account)
sudo realm join --user=admin@CONTOSO.COM CONTOSO.COM
```

Ensure LDAPS certificates are trusted (`/etc/pki/ca-trust/source/anchors/` + `update-ca-trust`).

#### 3. Choose a gMSA Password Retrieval Tool on Linux
Best options (both work on RHEL 8):
- **gmsad** (recommended daemon + hook): https://github.com/cea-sec/gmsad  
  Runs as a service, automatically renews the credential cache/keytab, and supports a **post-renewal hook** (perfect place to call your ES update script).
- **gMSADumper.py** (simple Python script): https://github.com/micahvandeusen/gMSADumper  
  Uses `ldap3` + GSSAPI to query `msDS-ManagedPassword` and decode the blob.

Example with gMSADumper (install once per node):
```bash
sudo dnf install python3-pip krb5-devel
pip3 install ldap3 gssapi
# Then run as the elasticsearch user or with kinit as computer account
```

#### 4. Create the Update Script (`/usr/local/bin/update-es-gmsa-bind.sh`)
Make it executable and owned by root (or elasticsearch). Run it as the `elasticsearch` user (or with sudo).

```bash
#!/bin/bash
ES_HOME="/usr/share/elasticsearch"
KEYSTORE_PATH="/etc/elasticsearch/elasticsearch.keystore"   # RPM default
REALM_NAME="my_ldap"                                       # change to yours
BIND_SETTING="xpack.security.authc.realms.ldap.${REALM_NAME}.secure_bind_password"
ES_USER="elasticsearch"

# 1. Fetch current gMSA password (example with gMSADumper)
# Adjust for your gMSA name and domain
GMSA_PASSWORD=$(/path/to/gMSADumper.py -u es-ldap-bind$ -d CONTOSO.COM --password-only 2>/dev/null | tr -d '\n')

if [ -z "$GMSA_PASSWORD" ]; then
  echo "Failed to fetch gMSA password" >&2
  exit 1
fi

# 2. Update keystore (run as elasticsearch user)
sudo -u $ES_USER $ES_HOME/bin/elasticsearch-keystore remove "$BIND_SETTING" 2>/dev/null || true
echo "$GMSA_PASSWORD" | sudo -u $ES_USER $ES_HOME/bin/elasticsearch-keystore add --stdin "$BIND_SETTING"

# 3. Reload secure settings (no restart!)
curl -s -X POST "https://localhost:9200/_nodes/reload_secure_settings?pretty" \
  -u elastic:$(cat /path/to/elastic-superuser-pass) \
  -H "Content-Type: application/json" -d '{}' || true

echo "$(date) - gMSA password updated and reloaded for realm ${REALM_NAME}" >> /var/log/es-gmsa-update.log
```

**Security note**: Protect the script and log. Do not store the password anywhere except transiently. Use certificate-based auth or API keys for the reload call instead of basic auth if possible.

#### 5. Schedule the Update
- **With gmsad**: Use its post-renewal hook to call the script.
- **Without daemon**: `crontab -u root` → run every 25 days (or daily; it's idempotent)  
  `0 2 * * * /usr/local/bin/update-es-gmsa-bind.sh`
- **Best for 16 nodes**: Deploy via Ansible playbook that:
  - Installs the script.
  - Sets up cron/gmsad.
  - Runs it once initially.
  - Can target all nodes in one go.

#### 6. Elasticsearch Configuration (`/etc/elasticsearch/elasticsearch.yml`)
Same on every node (no `bind_password`, only `secure_bind_password`):
```yaml
xpack.security.authc.realms.ldap.my_ldap:
  order: 0
  url: "ldaps://dc1.contoso.com:636,ldaps://dc2.contoso.com:636"
  bind_dn: "CN=es-ldap-bind,CN=Managed Service Accounts,DC=contoso,DC=com"
  # secure_bind_password is in keystore only
  user_search:
    base_dn: "DC=contoso,DC=com"
    # ... your filter, scope, etc.
  group_search:
    base_dn: "DC=contoso,DC=com"
  # ... role_mapping, etc.
```

#### 7. Initial Setup & Testing
- On one node first: set up gMSA fetch → update keystore → reload → test with  
  `curl -u elastic:... "https://localhost:9200/_security/realm/my_ldap/_authenticate?pretty"`
- Verify in logs (`/var/log/elasticsearch/elasticsearch.log`) that LDAP binds succeed with the new password.
- Roll out to all 16 nodes via Ansible.

### Caveats & Maintenance
- The script must run with sufficient privileges and Kerberos ticket (computer account context).
- gMSA rotation is ~30 days; schedule conservatively.
- Monitor the update log across nodes.
- If the company policy strictly means “manual reset every year”, a regular service account + yearly scripted rotation is simpler (same reload technique). gMSA is only worth it if you truly want zero-touch auto-renewal.

This is the cleanest way to meet your requirement on RPM-installed ES 8.14.3. If you share your current LDAP realm config snippet or preferred orchestration tool (Ansible?), I can give you the exact playbook/script tailored to it.
