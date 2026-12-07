---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures an Nginx web server hosting three SSL-enabled sites: **ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs and starts Nginx, configures security headers and TLS, generates self-signed certificates, deploys per-site document roots and index files, enables UFW and Fail2ban, applies kernel hardening, and disables root SSH login and SSH password authentication. The Ansible implementation must preserve the Chef execution order: security, Nginx, SSL, then site configuration.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled Nginx virtual host
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Site content source: `ci/index.html`
  - HTTP behavior: Redirects to HTTPS with status `301`
  - HTTPS behavior: Serves `/var/www/ci.cluster.local`

- **status.cluster.local**: SSL-enabled Nginx virtual host
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Site content source: `status/index.html`
  - HTTP behavior: Redirects to HTTPS with status `301`
  - HTTPS behavior: Serves `/var/www/status.cluster.local`

- **test.cluster.local**: SSL-enabled Nginx virtual host
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Site content source: `test/index.html`
  - HTTP behavior: Redirects to HTTPS with status `301`
  - HTTPS behavior: Serves `/var/www/test.cluster.local`

**Security configuration namespaces**:

- **fail2ban**
  - Enabled: `node['security']['fail2ban']['enabled'] = true`
  - Package: `fail2ban`
  - Service: `fail2ban`

- **ufw**
  - Enabled: `node['security']['ufw']['enabled'] = true`
  - Package: `ufw`
  - Rules: Allow SSH, HTTP, and HTTPS; default policy deny

- **ssh**
  - Disable root login: `node['security']['ssh']['disable_root'] = true`
  - Password authentication: `node['security']['ssh']['password_auth'] = false`
  - Configuration: `/etc/ssh/sshd_config`
  - Service: `sshd`, restarted only when SSH configuration changes

## File Structure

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

No provider files or custom resources are used by the reachable execution flow.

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

No static files are present in the supplied directory listing. The migration must separately supply these referenced cookbook files:

- `ci/index.html`
- `status/index.html`
- `test/index.html`

They are copied to their corresponding document roots with mode `0644`, owner `nginx`, and group `nginx`.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`)
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Preserves the dependency order: security, Nginx, SSL, and site configuration.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`)
   - Installs `fail2ban` using one package resource.
   - Installs `ufw` using one package resource.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures Fail2ban jails:
     - `sshd`: port `ssh`, log `/var/log/auth.log`, `maxretry` `3`, `bantime` `3600`.
     - `nginx-http-auth`: ports `http,https`, log pattern `/var/log/nginx/*error.log`, `maxretry` `3`.
     - `nginx-limit-req`: ports `http,https`, log pattern `/var/log/nginx/*error.log`, `maxretry` `10`.
     - `nginx-botsearch`: ports `http,https`, log pattern `/var/log/nginx/*access.log`, `maxretry` `2`.
   - Delayed-restarts `fail2ban` when `/etc/fail2ban/jail.local` changes.
   - Applies UFW settings:
     - Default policy: deny.
     - Allows SSH.
     - Allows HTTP on `80/tcp`.
     - Allows HTTPS on `443/tcp`.
     - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Reloads the sysctl configuration with:
     ```bash
     sysctl -p /etc/sysctl.d/99-security.conf
     ```
   - Configures reverse-path filtering, ICMP redirect and source-routing protection, martian packet logging, IPv6 disabling, and TCP SYN flood protection.
   - Disables root SSH login by setting `PermitRootLogin no` in `/etc/ssh/sshd_config`.
   - Disables SSH password authentication by setting `PasswordAuthentication no` in `/etc/ssh/sshd_config`.
   - Restarts `sshd` only when either SSH setting changes.
   - Resource counts: package `2`, service `2` including the notification target, template `2`, execute `8` including five UFW commands, one sysctl reload command, and two conditional SSH commands.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`)
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts the `nginx` service.
   - Configures:
     - Worker user `nginx`.
     - Automatic worker processes.
     - PID file `/run/nginx.pid`.
     - `768` worker connections.
     - Access log `/var/log/nginx/access.log`.
     - Error log `/var/log/nginx/error.log`.
     - `sendfile`, `tcp_nopush`, `tcp_nodelay`, and gzip.
     - Keepalive timeout `65`.
     - Includes `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Configures security settings:
     - Nginx version hiding.
     - Rate limits of `10` requests/minute for `login` and `30` requests/minute for `api`.
     - Request and header buffer limits.
     - Maximum request body size `1k`.
     - Client, header, and send timeouts of `10`.
     - TLS 1.2 and TLS 1.3.
     - SSL session cache `shared:SSL:10m`.
     - SSL session timeout `10m`.
     - The configured ECDHE/DHE cipher suite and server cipher preference.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads the encrypted data bag item using `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the retrieved token field to `/etc/nginx/secrets/site_token` with owner `root:root`, mode `0600`, and sensitive handling.
   - Processes the `nginx_sites` data bag in three explicit iterations:
     - **ci.cluster.local**
       - Reads `data_bags/nginx_sites/ci.cluster.local.json`.
       - Creates `/var/www/ci.cluster.local` recursively with owner/group `nginx:nginx` and mode `0755`.
       - Copies `ci/index.html` to `/var/www/ci.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
     - **status.cluster.local**
       - Reads `data_bags/nginx_sites/status.cluster.local.json`.
       - Creates `/var/www/status.cluster.local` recursively with owner/group `nginx:nginx` and mode `0755`.
       - Copies `status/index.html` to `/var/www/status.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
     - **test.cluster.local**
       - Reads `data_bags/nginx_sites/test.cluster.local.json`.
       - Creates `/var/www/test.cluster.local` recursively with owner/group `nginx:nginx` and mode `0755`.
       - Copies `test/index.html` to `/var/www/test.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
   - Delayed-reloads Nginx after changes to the base configuration, security configuration, or generated site content.
   - Resource counts: package `1`, directory `4`, cookbook file `3`, template `2`, service `1`, and encrypted data bag lookup `1`.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`)
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with owner/group `root:root` and mode `0755`.
   - Creates `/etc/ssl/private` with owner/group `root:ssl-cert` and mode `0710`.
   - Processes the `nginx_sites` data bag in three explicit iterations. All three sites have `ssl_enabled: true`:
     - **ci.cluster.local**
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Private key: `/etc/ssl/private/ci.cluster.local.key`
       - Subject common name: `ci.cluster.local`
     - **status.cluster.local**
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Private key: `/etc/ssl/private/status.cluster.local.key`
       - Subject common name: `status.cluster.local`
     - **test.cluster.local**
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Private key: `/etc/ssl/private/test.cluster.local.key`
       - Subject common name: `test.cluster.local`
   - Generates a self-signed RSA 2048-bit certificate valid for `365` days when both the certificate and key do not already exist.
   - Sets generated private keys to owner/group `root:ssl-cert` and mode `0640`.
   - Delayed-reloads Nginx when a certificate or key is generated.
   - Resource counts: package `1` containing two packages, group `1`, directory `2`, and execute `3`.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`)
   - Creates `/etc/nginx/sites-available` with owner/group `root:root` and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner/group `root:root` and mode `0755`.
   - Processes the `nginx_sites` data bag in three explicit iterations:
     - **ci.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local`.
       - Creates `/etc/nginx/sites-enabled/ci.cluster.local` linked to `/etc/nginx/sites-available/ci.cluster.local`.
     - **status.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local`.
       - Creates `/etc/nginx/sites-enabled/status.cluster.local` linked to `/etc/nginx/sites-available/status.cluster.local`.
     - **test.cluster.local**
       - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local`.
       - Creates `/etc/nginx/sites-enabled/test.cluster.local` linked to `/etc/nginx/sites-available/test.cluster.local`.
   - Passes `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file` to each site template.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Delayed-reloads Nginx after template, link, or default-site removal changes.
   - Configures HTTP-to-HTTPS redirects with status `301`.
   - Configures HTTPS listeners with SSL and HTTP/2.
   - Enables HSTS with `max-age=31536000` and `includeSubDomains`.
   - Configures security headers, gzip, `try_files $uri $uri/ =404`, and denial of `.htaccess`, `.git`, and `.svn` paths.
   - Uses indexes `index.html`, `index.htm`, and `index.php`.
   - Writes site-specific access and error logs:
     - `/var/log/nginx/ci.cluster.local_access.log`
     - `/var/log/nginx/ci.cluster.local_error.log`
     - `/var/log/nginx/status.cluster.local_access.log`
     - `/var/log/nginx/status.cluster.local_error.log`
     - `/var/log/nginx/test.cluster.local_access.log`
     - `/var/log/nginx/test.cluster.local_error.log`
   - Resource counts: directory `2`, template `3`, link `3`, and file `1`.

## Attributes

**Source**: `cookbooks/nginx-multisite/attributes/default.rb`

```ruby
default['nginx']['ssl']['certificate_path'] = '/etc/ssl/certs'
default['nginx']['ssl']['private_key_path'] = '/etc/ssl/private'

default['security']['fail2ban']['enabled'] = true
default['security']['ufw']['enabled'] = true
default['security']['ssh']['disable_root'] = true
default['security']['ssh']['password_auth'] = false
```

Equivalent Ansible defaults:

```yaml
nginx:
  ssl:
    certificate_path: /etc/ssl/certs
    private_key_path: /etc/ssl/private

security:
  fail2ban:
    enabled: true
  ufw:
    enabled: true
  ssh:
    disable_root: true
    password_auth: false
```

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started; restarted after jail configuration changes
- `nginx`: enabled and started; reloaded after Nginx, SSL, or site configuration changes
- `sshd`: restarted only when SSH hardening changes `/etc/ssh/sshd_config`

**Chef/platform compatibility**:

- Chef version: `>= 16.0`
- Ubuntu: `>= 18.04`
- CentOS: `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected across 1 encrypted data bag and 1 consuming recipe.

**Source**:

- **Provider**: Internal Chef encrypted data bag
- **URL**: None detected
- **Path**: `nginx_secrets/site`
- **Encryption classification**: Encrypted data bag containing an encrypted `token` field
- **Access expression**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Data bag: `nginx_secrets`
  - Item: `site`
  - Retrieved object: `site_secret`
  - Secret field: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - File owner/group: `root:root`
  - File mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Encrypted Chef data bag
- **Usage context**: The decrypted token is written to a root-readable local Nginx secret file.
- **Migration guidance**:
  - Store the token in Ansible Vault or an AAP credential or secret-management integration.
  - Do not expose it in task output.
  - Create `/etc/nginx/secrets` with mode `0700`.
  - Create `/etc/nginx/secrets/site_token` with mode `0600`, owned by `root:root`.
  - Use `no_log: true` on the secret-consuming task.

### TLS private keys

The cookbook generates these private keys locally during execution rather than retrieving them from a credential store:

- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`

The generated keys do not require operator-supplied credentials. Preserve owner/group `root:ssl-cert`, mode `0640`, and parent directory mode `0710`.

### TLS certificates

The cookbook generates these self-signed certificates locally during execution:

- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/certs/test.cluster.local.crt`

No external certificate authority, certificate URL, or certificate secret store was detected.

No Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secrets, database credentials, or embedded connection strings were detected.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` should be absent
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/var/log/auth.log`

**Service endpoints to check**:

- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- SSH: port `22`
- Services: `nginx`, `fail2ban`, `sshd`

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: **1 render**
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: **1 render**
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: **1 render**
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: **1 render**

Total template render operations: **7**.

## Pre-flight checks:

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Nginx configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# Verify base Nginx configuration
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf

# Verify Nginx security configuration
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Verify ci.cluster.local configuration and content
test -f /etc/nginx/sites-available/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

# Verify status.cluster.local configuration and content
test -f /etc/nginx/sites-available/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

# Verify test.cluster.local configuration and content
test -f /etc/nginx/sites-available/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# The default site must be absent
test ! -e /etc/nginx/sites-enabled/default

# Verify TLS certificates
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

# Verify private key ownership and permissions
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

# Verify secret permissions without printing its contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test "$(stat -c '%a' /etc/nginx/secrets/site_token)" = "600"

# Verify network listeners
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
ss -tlnp | grep ':22'

# Verify firewall state
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# Verify Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Verify SSH hardening
grep '^PermitRootLogin no' /etc/ssh/sshd_config
grep '^PasswordAuthentication no' /etc/ssh/sshd_config

# Verify kernel settings
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies

# Verify logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
tail -n 50 /var/log/auth.log
```

The Ansible role must preserve these notification behaviors:

- Reload Nginx after changes to `/etc/nginx/nginx.conf`.
- Reload Nginx after changes to `/etc/nginx/conf.d/security.conf`.
- Reload Nginx after changes to any site configuration.
- Reload Nginx after changes to any enabled-site link.
- Reload Nginx after generating any certificate or private key.
- Reload Nginx after removing `/etc/nginx/sites-enabled/default`.
- Restart Fail2ban after changes to `/etc/fail2ban/jail.local`.
- Reload sysctl after changes to `/etc/sysctl.d/99-security.conf`.
- Restart `sshd` only after SSH hardening changes.