---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook installs and hardens Nginx for three SSL-enabled sites—`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It configures UFW, Fail2ban, SSH hardening, kernel security settings, global Nginx configuration, per-site document roots and virtual hosts, locally generated self-signed certificates, and enabled-site links. It also retrieves an encrypted data-bag token and writes it to `/etc/nginx/secrets/site_token`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static SSL-enabled site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; configuration `/etc/nginx/sites-available/ci.cluster.local`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`; content source `ci/index.html`; access log `/var/log/nginx/ci.cluster.local_access.log`; error log `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Static SSL-enabled site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; configuration `/etc/nginx/sites-available/status.cluster.local`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`; content source `status/index.html`; access log `/var/log/nginx/status.cluster.local_access.log`; error log `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: Static SSL-enabled site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; configuration `/etc/nginx/sites-available/test.cluster.local`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`; content source `test/index.html`; access log `/var/log/nginx/test.cluster.local_access.log`; error log `/var/log/nginx/test.cluster.local_error.log`

**Security configuration**:

- Fail2ban: enabled
- UFW: enabled
- SSH root login: disabled
- SSH password authentication: disabled
- Firewall allowances: SSH `22`, HTTP `80`, HTTPS `443`

## File Structure

The following files are used by the reachable execution flow.

**Recipes:**
```text
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb
```

**Providers:**
```text
```

No custom-resource provider is used by the reachable execution flow.

**Templates:**
```text
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb
```

**Attributes:**
```text
cookbooks/nginx-multisite/attributes/default.rb
```

**Files:**
```text
```

The `cookbook_file` resources reference these source files, which must be supplied to the migration source tree:

```text
ci/index.html
status/index.html
test/index.html
```

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

The structural analysis also contains `resources/lineinfile.rb`, but it is not used by the reachable execution tree and is excluded from the migration file list.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Applies five guarded UFW commands for the default policy, SSH, HTTP, HTTPS, and firewall activation.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Reloads the sysctl configuration when the template changes.
   - Disables root SSH login using the configured `PermitRootLogin no` setting.
   - Disables SSH password authentication using the configured `PasswordAuthentication no` setting.
   - Restarts `sshd` only when either SSH hardening command changes the configuration.
   - Resources: one package resource containing two packages, two service resources, two templates, and **eight execute resources**: five UFW commands, one sysctl reload, and two SSH hardening commands.
   - The detailed contents of the Fail2ban and sysctl templates are not verified by the supplied analysis.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs `nginx`.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads the encrypted data-bag item `nginx_secrets/site`.
   - Writes the encrypted item’s `token` field to `/etc/nginx/secrets/site_token` with owner `root:root` and mode `0600`; the file resource is sensitive.
   - Reads and processes exactly three site data-bag items:
     - `nginx_sites/ci.cluster.local`: creates `/var/www/ci.cluster.local` and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
     - `nginx_sites/status.cluster.local`: creates `/var/www/status.cluster.local` and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
     - `nginx_sites/test.cluster.local`: creates `/var/www/test.cluster.local` and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
   - Each document root is created recursively with owner `nginx:nginx` and mode `0755`.
   - Each index file is deployed with owner `nginx:nginx` and mode `0644`.
   - Resources: one package, two templates, one service, four directories, one sensitive file, three `cookbook_file` resources, and four data-bag lookups.
   - The detailed contents of the global Nginx templates are not verified by the supplied analysis.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert` with mode `0710`.
   - Processes exactly three SSL-enabled sites:
     - **ci.cluster.local**: generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - Each certificate is a locally generated self-signed RSA certificate using 2048-bit keys and 365-day validity.
   - Each private key is assigned owner `root`, group `ssl-cert`, and mode `0640`.
   - Certificate generation triggers a delayed Nginx reload.
   - The supplied analysis confirms the SSL-enabled conditional and generation commands but does **not** verify a certificate/key existence guard; idempotent skip behavior must therefore be treated as unverified.
   - Resources: one package, one group, two directories, and three execute resources.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both owned by `root:root` with mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` exactly three times:
     - **ci.cluster.local**: writes `/etc/nginx/sites-available/ci.cluster.local`, using document root `/var/www/ci.cluster.local`, certificate `/etc/ssl/certs/ci.cluster.local.crt`, and key `/etc/ssl/private/ci.cluster.local.key`; creates `/etc/nginx/sites-enabled/ci.cluster.local`.
     - **status.cluster.local**: writes `/etc/nginx/sites-available/status.cluster.local`, using document root `/var/www/status.cluster.local`, certificate `/etc/ssl/certs/status.cluster.local.crt`, and key `/etc/ssl/private/status.cluster.local.key`; creates `/etc/nginx/sites-enabled/status.cluster.local`.
     - **test.cluster.local**: writes `/etc/nginx/sites-available/test.cluster.local`, using document root `/var/www/test.cluster.local`, certificate `/etc/ssl/certs/test.cluster.local.crt`, and key `/etc/ssl/private/test.cluster.local.key`; creates `/etc/nginx/sites-enabled/test.cluster.local`.
   - Each site configuration has mode `0644`; each enabled-site link targets the corresponding file in `sites-available`.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Site template and link changes, and default-site removal, trigger delayed Nginx reloads.
   - Resources: two directories, three templates, three links, and one file resource.
   - The detailed rendered behavior of `site.conf.erb`, including listeners, redirects, headers, TLS directives, logging, and path handling, is not verified by the supplied analysis.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started; restarted after jail configuration changes.
- `nginx`: enabled and started; reloaded after applicable configuration, certificate, link, or site-removal changes.
- `sshd`: restarted only when SSH hardening changes `/etc/ssh/sshd_config`.

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 encrypted data-bag item and consumed in 1 recipe.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: Not detected
- **Path**: `nginx_secrets/site`
- **Field**: `token`
- **Encryption classification**: Encrypted data-bag value
- **Secret-store authentication**: No separate secret-store authentication inputs detected

### Nginx site token

- **Variable(s)**: Recipe-local variable names were not confirmed by the supplied analysis; use the confirmed data-bag path and field instead.
- **Inputs**:
  - `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - The `token` field from `nginx_secrets/site`
- **Source file(s)**:
  - Defined in `data_bags/nginx_secrets/site.json`
  - Consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Chef encrypted data bag
- **Usage context**:
  - The decrypted token is written to `/etc/nginx/secrets/site_token`.
  - The destination is owned by `root:root` with mode `0600`.
  - The file resource is marked sensitive.
- **Migration guidance**:
  - Store the token in Ansible Automation Platform credentials, Ansible Vault, or an equivalent encrypted variable.
  - Do not expose the token through task output.
  - Create `/etc/nginx/secrets` with mode `0700`.
  - Create `/etc/nginx/secrets/site_token` with mode `0600`.
  - Do not include the token value in migration documentation, examples, logs, or validation output.

### Locally generated TLS private keys

- **Variable(s)**: None; keys are generated locally during execution.
- **Inputs**:
  - Site names from the three `nginx_sites` data-bag items
  - Certificate and key destination paths
- **Source file(s)**:
  - Generated by `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Site definitions from:
    - `data_bags/nginx_sites/ci.cluster.local.json`
    - `data_bags/nginx_sites/status.cluster.local.json`
    - `data_bags/nginx_sites/test.cluster.local.json`
- **Current storage**:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Usage context**:
  - Keys are generated locally as part of certificate creation.
  - They are assigned owner `root`, group `ssl-cert`, and mode `0640`.
  - They do not require operator-supplied credentials or retrieval from a secret store.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/var/www/status.cluster.local/index.html`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/var/www/test.cluster.local/index.html`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`

**Service endpoints to check**:

- HTTP port `80`
- HTTPS port `443`
- SSH port `22`
- Nginx PID file `/run/nginx.pid`
- Unix socket: none configured

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render

`site.conf.erb` renders 3 times total.

## Pre-flight checks:

```bash
# Service status
systemctl is-active nginx
systemctl is-enabled nginx
systemctl is-active fail2ban
systemctl is-enabled fail2ban
systemctl is-active sshd

# Nginx configuration
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
nginx -T | grep -E 'listen 80|listen 443'

# HTTP redirect checks
curl -I --resolve ci.cluster.local:80:127.0.0.1 http://ci.cluster.local/
curl -I --resolve status.cluster.local:80:127.0.0.1 http://status.cluster.local/
curl -I --resolve test.cluster.local:80:127.0.0.1 http://test.cluster.local/

# HTTPS checks; certificates are self-signed
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Site content checks
curl -k --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Certificate checks
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates

# Private-key permissions
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

# Document-root and index-file ownership
stat -c '%U:%G %a %n' /var/www/ci.cluster.local
stat -c '%U:%G %a %n' /var/www/ci.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/status.cluster.local
stat -c '%U:%G %a %n' /var/www/status.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/test.cluster.local
stat -c '%U:%G %a %n' /var/www/test.cluster.local/index.html

# Enabled-site links and default-site removal
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test ! -e /etc/nginx/sites-enabled/default

# Secret-file metadata; do not print token contents
stat -c '%U:%G %a %n' /etc/nginx/secrets
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token

# Firewall
ufw status verbose
ufw status numbered

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
systemctl is-active sshd

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv6.conf.all.disable_ipv6

# Network listeners
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
ss -tlnp | grep ':22 '
```

Expected results:

- `nginx` and `fail2ban` are enabled and active.
- `sshd` is active with root login and password authentication disabled.
- `nginx -t` succeeds.
- `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` respond on HTTP port `80` and HTTPS port `443`.
- HTTP checks return redirects to the corresponding HTTPS URLs.
- HTTPS checks return successful responses for all three sites.
- Each certificate has the matching site name and is self-signed.
- Private keys are owned by `root:ssl-cert` with mode `0640`.
- Document roots are owned by `nginx:nginx` with mode `0755`.
- Index files are owned by `nginx:nginx` with mode `0644`.
- Each enabled-site link points to its matching `sites-available` file.
- `/etc/nginx/sites-enabled/default` does not exist.
- The secret directory is owned by `root:root` with mode `0700`; the token file is owned by `root:root` with mode `0600` and is non-empty.
- UFW is active with default incoming policy `deny` and allows ports `22`, `80`, and `443`.
- The configured Fail2ban service and jails are active.
- Reverse-path filtering, redirect rejection, SYN cookies, and the configured IPv6 setting are applied.
- Nginx listens on ports `80` and `443`.
- SSH listens on port `22`.