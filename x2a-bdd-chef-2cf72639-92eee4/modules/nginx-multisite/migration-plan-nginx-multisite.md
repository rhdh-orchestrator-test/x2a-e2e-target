---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` configures nginx with three SSL-enabled virtual hosts: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies firewall, SSH, sysctl, and nginx security settings; generates local self-signed certificates; deploys site content; retrieves and writes an encrypted nginx token; and enables three virtual hosts with HTTP-to-HTTPS redirection. Execution order is `security` → `nginx` → `ssl` → `sites`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: CI site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves the document root; `ssl_enabled: true`

- **status.cluster.local**: Status site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves the document root; `ssl_enabled: true`

- **test.cluster.local**: Test site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves the document root; `ssl_enabled: true`

Security configuration namespaces are `fail2ban`, `ufw`, and `ssh`. Their configured defaults are:

- `security.fail2ban.enabled: true`
- `security.ufw.enabled: true`
- `security.ssh.disable_root: true`
- `security.ssh.password_auth: false`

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

No provider files are used by the reachable recipe flow. `resources/lineinfile.rb` is not invoked by any recipe and is excluded.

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

No static file is listed in the supplied cookbook directory listing. `recipes/nginx.rb` references these dynamic `cookbook_file` sources, which must be supplied to the Ansible migration if they exist in the original Chef repository:

- `ci/index.html`
- `status/index.html`
- `test/index.html`

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Preserve this logical order in the Ansible role.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` once to `/etc/fail2ban/jail.local`, mode `0644`.
   - Configures fail2ban with a default ban time of `3600`, find time of `600`, maximum retries of `3`, backend `auto`, SSH protection, nginx HTTP authentication protection, nginx request-rate protection, and nginx bot-search protection.
   - Restarts fail2ban when its jail configuration changes.
   - Configures UFW with default incoming policy `deny`.
   - Allows SSH, HTTP port `80`, and HTTPS port `443`.
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` once to `/etc/sysctl.d/99-security.conf`, mode `0644`.
   - Reloads the sysctl configuration with `sysctl -p /etc/sysctl.d/99-security.conf` when the file changes.
   - Configures reverse-path filtering, redirect handling, source-route protection, martian logging, ICMP behavior, IPv6 disabling, and TCP SYN-flood protection.
   - Sets `PermitRootLogin no` in `/etc/ssh/sshd_config` when `security.ssh.disable_root` is enabled.
   - Sets `PasswordAuthentication no` in `/etc/ssh/sshd_config` when `security.ssh.password_auth` is false.
   - Restarts `sshd` only when either SSH setting changes.
   - Use `community.general.ufw`, `ansible.posix.sysctl`, `ansible.builtin.lineinfile`, and an SSH restart handler where available.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` once to `/etc/nginx/nginx.conf`, mode `0644`.
   - Configures worker user `nginx`, worker processes `auto`, PID `/run/nginx.pid`, worker connections `768`, access log `/var/log/nginx/access.log`, error log `/var/log/nginx/error.log`, gzip, `/etc/nginx/conf.d/*.conf`, and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` once to `/etc/nginx/conf.d/security.conf`, mode `0644`.
   - Configures `server_tokens off`, request-rate zones `login: 10r/m` and `api: 30r/m`, request and header buffer limits, `client_max_body_size 1k`, client and send timeouts of `10`, TLS 1.2 and 1.3, the configured ECDHE/DHE cipher list, a `10m` SSL session cache, and a `10m` SSL session timeout.
   - Enables and starts nginx; configuration changes trigger delayed nginx reloads.
   - Creates `/etc/nginx/secrets` owned by `root:root` with mode `0700`.
   - Retrieves the encrypted `token` field from the `nginx_secrets/site` data bag and writes it to `/etc/nginx/secrets/site_token`, owned by `root:root` with mode `0600` and sensitive handling enabled.
   - Iterates over exactly three site items:
     - **`ci.cluster.local`**: creates `/var/www/ci.cluster.local` as `nginx:nginx`, mode `0755`, and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`, mode `0644`.
     - **`status.cluster.local`**: creates `/var/www/status.cluster.local` as `nginx:nginx`, mode `0755`, and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`, mode `0644`.
     - **`test.cluster.local`**: creates `/var/www/test.cluster.local` as `nginx:nginx`, mode `0755`, and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`, mode `0644`.
   - The three site iterations use three `directory` resources and three `cookbook_file` resources.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` owned by `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert`, mode `0710`.
   - Generates certificates only when the corresponding certificate and key do not already exist.
   - Iterates over exactly three SSL-enabled sites:
     - **`ci.cluster.local`**: generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **`status.cluster.local`**: generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **`test.cluster.local`**: generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - Uses self-signed X.509 certificates with RSA 2048-bit keys, validity of `365` days, no passphrase, and the site name as the common name. The remaining subject fields are country `US`, state `Example`, locality `Example`, organization `Example Org`, organizational unit `IT`, and email `admin@example.com`.
   - Sets every private key to `root:ssl-cert`, mode `0640`.
   - Triggers delayed nginx reloads when certificates or keys change.
   - Use `community.crypto.openssl_privatekey` and `community.crypto.x509_certificate` where available, preserving existing-file behavior.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both owned by `root:root`, mode `0755`.
   - Iterates over exactly three sites:
     - **`ci.cluster.local`**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and links `/etc/nginx/sites-enabled/ci.cluster.local` to it.
     - **`status.cluster.local`**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and links `/etc/nginx/sites-enabled/status.cluster.local` to it.
     - **`test.cluster.local`**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and links `/etc/nginx/sites-enabled/test.cluster.local` to it.
   - Each rendered site configuration uses its site name, document root, SSL-enabled setting, certificate path, and private-key path. Template files use mode `0644`; links target the corresponding `sites-available` file.
   - Template and link changes trigger delayed nginx reloads.
   - Removes `/etc/nginx/sites-enabled/default`; deletion triggers a delayed nginx reload.
   - Each virtual host provides HTTP port `80`, HTTP-to-HTTPS redirection, HTTPS port `443` with HTTP/2, the site-specific document root and certificates, TLS 1.2 and 1.3, HSTS, security headers, gzip, `try_files $uri $uri/ =404`, denial of `.htaccess`, `.git`, and `.svn` paths, and site-specific access and error logs.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started.
- `nginx`: enabled and started.
- `sshd`: restarted only when SSH hardening changes `sshd_config`.

**Operating system support declared by metadata**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

UFW is primarily Ubuntu-oriented, so the migration must account for the declared CentOS support separately.

## Credentials

**Detection Summary**: 1 credential detected across 1 consuming recipe and 1 encrypted data bag.

**Source**:
  - **Provider**: Internal Chef encrypted data bag
  - **URL**: Not applicable
  - **Path**: Data bag `nginx_secrets`, item `site`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Retrieved field: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - Destination owner: `root`
  - Destination group: `root`
  - Destination mode: `0600`
- **Source file(s)**:
  - Defined/stored in: `data_bags/nginx_secrets/site.json`
  - Consumed in: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Encrypted Chef data bag item.
- **Usage context**: The retrieved token is written to a root-owned, mode-`0600` file under nginx’s protected secrets directory.
- **Sensitive handling**: The Chef file resource is marked `sensitive: true`.
- **Migration handling**: Retrieve the equivalent value from Ansible Vault or an external secret provider. Do not place the token value in plaintext variables, logs, examples, or source control.

The SSL private keys are generated locally during execution by OpenSSL. They are sensitive generated artifacts, not operator-supplied credentials and are not retrieved from a secret store:

- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`

No additional hardcoded passwords, API keys, environment-variable secrets, database connection strings, Chef Vault lookups, CyberArk integrations, Conjur references, or external Vault URLs were detected.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/secrets/site_token`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`
- `/var/log/auth.log`

`/etc/nginx/sites-enabled/default` must be absent. `/etc/nginx/jail.local` is not created; the fail2ban configuration path is `/etc/fail2ban/jail.local`.

**Service endpoints to check**:

- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`

**Unix sockets**: None configured.

**Network interfaces**: No explicit bind address is configured; nginx uses default listener addresses.

**Templates rendered**:

- `fail2ban.jail.local.erb`: 1 render to `/etc/fail2ban/jail.local`
- `nginx.conf.erb`: 1 render to `/etc/nginx/nginx.conf`
- `security.conf.erb`: 1 render to `/etc/nginx/conf.d/security.conf`
- `sysctl-security.conf.erb`: 1 render to `/etc/sysctl.d/99-security.conf`
- `site.conf.erb`: 3 renders:
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks:

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
grep -E 'user nginx|worker_processes|worker_connections|access_log|error_log|gzip on|sites-enabled' /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers|ssl_session_cache' /etc/nginx/conf.d/security.conf

# ci.cluster.local
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
grep -E 'listen 80|listen 443 ssl http2|server_name|root|ssl_certificate|ssl_certificate_key' /etc/nginx/sites-available/ci.cluster.local
stat -c '%U:%G %a %n' /var/www/ci.cluster.local /var/www/ci.cluster.local/index.html
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl rsa -in /etc/ssl/private/ci.cluster.local.key -check -noout
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

# status.cluster.local
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
grep -E 'listen 80|listen 443 ssl http2|server_name|root|ssl_certificate|ssl_certificate_key' /etc/nginx/sites-available/status.cluster.local
stat -c '%U:%G %a %n' /var/www/status.cluster.local /var/www/status.cluster.local/index.html
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl rsa -in /etc/ssl/private/status.cluster.local.key -check -noout
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

# test.cluster.local
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
grep -E 'listen 80|listen 443 ssl http2|server_name|root|ssl_certificate|ssl_certificate_key' /etc/nginx/sites-available/test.cluster.local
stat -c '%U:%G %a %n' /var/www/test.cluster.local /var/www/test.cluster.local/index.html
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
openssl rsa -in /etc/ssl/private/test.cluster.local.key -check -noout
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Default site removal
test ! -e /etc/nginx/sites-enabled/default

# Ports
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN

# Secret file permissions; do not print the token value
stat -c '%U:%G %a %n' /etc/nginx/secrets /etc/nginx/secrets/site_token

# Firewall
ufw status verbose
ufw status numbered

# fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
grep -E 'bantime|findtime|maxretry|backend|enabled|port|logpath' /etc/fail2ban/jail.local

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
systemctl status sshd

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
grep -E 'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|disable_ipv6|tcp_syncookies|tcp_max_syn_backlog' /etc/sysctl.d/99-security.conf

# Logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
tail -n 50 /var/log/auth.log
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
```

Expected results:

- nginx and fail2ban are enabled and active.
- `nginx -t` reports successful syntax validation.
- Each HTTP endpoint returns a `301` redirect to HTTPS.
- Each HTTPS endpoint returns a successful response, normally `200`, with the configured security headers.
- Site directories are `nginx:nginx`, mode `755`; site files are `nginx:nginx`, mode `644`.
- Private keys are RSA 2048-bit keys owned by `root:ssl-cert`, mode `640`, with approximately 365-day certificates whose common names match their site names.
- `/etc/nginx/secrets` is `root:root`, mode `700`; `site_token` is `root:root`, mode `600`.
- UFW is active with default incoming policy `deny`, and SSH, HTTP, and HTTPS are allowed.
- Root SSH login and password authentication are disabled.
- No nginx syntax, certificate, permission, fail2ban, or service startup errors appear in the logs.