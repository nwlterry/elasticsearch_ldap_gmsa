## Layout

```
docs/discussion_01.md
docs/discussion_02.md
GROUP.md
README.md          # primary runbook (service account vs gMSA)
```

**Elasticsearch 8.x on RHEL 8/9 does not natively support Microsoft gMSA (Group Managed Service Account) for the LDAP/Active Directory realm bind account with automatic password renewal.** The LDAP realm (and the `active_directory` realm) always uses **simple bind** with a static `bind_dn` + password (or `secure_bind_password`). There is no built-in support for SASL/GSSAPI/Kerberos/DIGEST-MD5 bind methods for the server-side search bind, nor for dynamic credential retrieval.

gMSA is a Windows-centric feature: the password rotates automatically (default every 30 days) and is retrievable only by authorized principals via the `msDS-ManagedPassword` attribute (over LDAPS). On Linux there is no official Microsoft client to fetch and inject the clear-text password into an application like Elasticsearch's Java LDAP client.

### Recommended Approach (Standard Service Account)
Use a dedicated **regular AD service account** (not gMSA) for the bind user. This is the Elastic-supported pattern and avoids all the complexity:

1. In AD, create a service account (e.g., `es-ldap-bind@DOMAIN`) with:
   - Strong, complex password.
   - "Password never expires" + "Account is sensitive and cannot be delegated" (best practice).
   - Read permissions only on the user/group OUs you will search.

2. In `elasticsearch.yml` (on every node):
   ```yaml
   xpack.security.authc.realms.ldap.my_ldap:
     order: 0
     url: "ldaps://dc1.example.com:636,ldaps://dc2.example.com:636"  # Use LDAPS + multiple DCs
     bind_dn: "CN=es-ldap-bind,OU=ServiceAccounts,DC=example,DC=com"
     # bind_password is NOT set here (use keystore)
     user_search:
       base_dn: "DC=example,DC=com"
       # ... other settings (scope, filter, etc.)
     group_search:
       base_dn: "DC=example,DC=com"
     # ... role_mapping, etc.
   ```

3. Store the password securely (never in plaintext `elasticsearch.yml`):
   ```bash
   # Run as the elasticsearch user
   bin/elasticsearch-keystore add xpack.security.authc.realms.ldap.my_ldap.secure_bind_password
   ```
   (Enter the password when prompted.)

4. Restart Elasticsearch (rolling restart in a cluster) and test with:
   ```bash
   curl -u elastic:password "http://localhost:9200/_security/realm/my_ldap/_authenticate?pretty"
   ```

This is simple, supported, and secure. Rotate the password on your own schedule (update keystore + rolling restart).

### If You Must Use gMSA (Custom Automation – Not Recommended for Production)
You can make it work with heavy scripting, but it involves periodic restarts (or rolling restarts) and is **not officially supported** by Elastic.

#### High-Level Requirements
- RHEL host must be domain-joined (`realmd` + `sssd` or `winbind`) so it can obtain a Kerberos ticket as the computer account.
- The gMSA object in AD must have your RHEL computer account (or a security group containing it) in the `PrincipalsAllowedToRetrieveManagedPassword` attribute.
- All LDAP traffic must be LDAPS (port 636) with a trusted CA.
- You need a way to **fetch the current gMSA clear-text password** (decode the `msDS-ManagedPassword` blob).

#### Tools for gMSA Password Retrieval on RHEL
- **gmsad** (https://github.com/cea-sec/gmsad) – Linux daemon that automatically fetches the gMSA secret and renews a keytab. It supports a **post-renewal hook** (arbitrary command). It does *not* directly expose the clear password (focuses on Kerberos keytab), so you would still need extra scripting to extract the password from the managed-password blob.
- **gMSADumper** (Python, works on Linux) or custom `ldap3` + blob decoder scripts – Query the attribute over LDAPS with GSSAPI auth and decode the current password.

#### Automation Flow (Example with cron or systemd timer + gmsad hook)
1. Create the gMSA in PowerShell (on a Windows DC):
   ```powershell
   New-ADServiceAccount -Name "es-ldap-bind" -DNSHostName "dummy" -PrincipalsAllowedToRetrieveManagedPassword "RHEL-HOST$"
   ```

2. On RHEL, set up domain join + LDAPS trust.

3. Script (run as root or elasticsearch user) that:
   - Fetches/decodes the current gMSA password.
   - Updates the keystore:
     ```bash
     bin/elasticsearch-keystore remove xpack.security.authc.realms.ldap.my_ldap.secure_bind_password
     echo "NEW_GMSA_PASSWORD" | bin/elasticsearch-keystore add xpack.security.authc.realms.ldap.my_ldap.secure_bind_password
     ```
   - Calls the reload API if it works for this setting (test first – older versions required full restart):
     ```bash
     curl -X POST "https://localhost:9200/_nodes/reload_secure_settings?pretty" -u elastic:...
     ```
   - If reload is insufficient (common for realm settings), perform a **rolling restart** of the cluster.

4. Schedule the script to run shortly before/after the 30-day rotation (or use gmsad's post-renew hook).

**Caveats**:
- Rolling restart causes brief unavailability on each node.
- The script runs with high privileges and must be extremely secure.
- No official Elastic or Microsoft guidance for this exact combination on Linux.
- Maintenance burden is high.

### Summary Recommendation
- **Use a regular service account** – simplest, fully supported, and the way 99 % of Elasticsearch + AD/LDAP deployments work.
- Only pursue gMSA if you have a strict compliance requirement for automatic rotation *and* are prepared to own the custom automation + testing.

If you provide more details (e.g., whether you are using ECK/Kubernetes, the exact LDAP realm config you have now, or why gMSA is mandatory), I can refine the steps further.
