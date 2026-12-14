---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a multisite HTTPS web server on Ubuntu or CentOS for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, OpenSSL, CA certificates, fail2ban, and UFW; applies SSH, firewall, kernel, and nginx security settings; generates local self-signed certificates; deploys site roots and static index files; enables virtual hosts; and retrieves an encrypted nginx site token from the `nginx_secrets/site` data bag. Some detailed template behavior is reported by the original plan but is unverified without template-content analysis.

## Service Type and Instances

**Service Type**: Web Server

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Configured Instances**:

All three `nginx_sites` data bag items have `ssl_enabled: true`.

- **ci.cluster.local**: CI site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect, HTTPS virtual host, HTTP/2, certificate `/etc/ssl/certs/ci.cluster.local.crt`, private key `/etc/ssl/private/ci.cluster.local.key`, virtual host `/etc/nginx/sites-available/ci.cluster.local`, enabled link `/etc/nginx/sites-enabled/ci.cluster.local`, static file `/var/www/ci.cluster.local/index.html`

- **status.cluster.local**: Status site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect, HTTPS virtual host, HTTP/2, certificate `/etc/ssl/certs/status.cluster.local.crt`, private key `/etc/ssl/private/status.cluster.local.key`, virtual host `/etc/nginx/sites-available/status.cluster.local`, enabled link `/etc/nginx/sites-enabled/status.cluster.local`, static file `/var/www/status.cluster.local/index.html`

- **test.cluster.local**: Test site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect, HTTPS virtual host, HTTP/2, certificate `/etc/ssl/certs/test.cluster.local.crt`, private key `/etc/ssl/private/test.cluster.local.key`, virtual host `/etc/nginx/sites-available/test.cluster.local`, enabled link `/etc/nginx/sites-enabled/test.cluster.local`, static file `/var/www/test.cluster.local/index.html`

Security attributes:

- `fail2ban.enabled: true`
- `ufw.enabled: true`
- `ssh.disable_root: true`
- `ssh.password_auth: false`

These are attribute namespaces, not recipe `.each` iteration items.

## File Structure

All paths below are relative to the source root.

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

No provider is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes.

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

No static `files/default/*` files are present in the supplied directory listing. The `cookbooks/nginx-multisite/recipes/nginx.rb` recipe references `ci/index.html`, `status/index.html`, and `test/index.html`; these sources are not included in the supplied listing and must be supplied separately if required for the Ansible migration.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `cookbooks/nginx-multisite/recipes/security.rb`.
   - Includes `cookbooks/nginx-multisite/recipes/nginx.rb`.
   - Includes `cookbooks/nginx-multisite/recipes/ssl.rb`.
   - Includes `cookbooks/nginx-multisite/recipes/sites.rb`.
   - Ansible should preserve this order: security prerequisites, nginx installation, SSL generation, then site configuration.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Applies UFW default-deny policy and allows SSH, TCP `80`, and TCP `443`; enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Reloads `/etc/sysctl.d/99-security.conf` through `sysctl -p` after changes.
   - Sets `PermitRootLogin no` and `PasswordAuthentication no` in `/etc/ssh/sshd_config`.
   - Restarts `sshd` when SSH configuration changes.
   - Resources: `package (1)`, `service (2)`, `template (2)`, `execute (8)`—five UFW commands, one sysctl reload, and two SSH-hardening commands.
   - The exact fail2ban jail directives and sysctl directives are unverified without template-content analysis.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` owned by `root:root` with mode `0700`.
   - Retrieves the encrypted item `nginx_secrets/site` and writes its `token` field to `/etc/nginx/secrets/site_token`, owned by `root:root` with mode `0600` and sensitive output handling.
   - Processes the following site items:
     - **ci.cluster.local**: creates `/var/www/ci.cluster.local` as `nginx:nginx` with mode `0755`; deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html` as `nginx:nginx` with mode `0644`.
     - **status.cluster.local**: creates `/var/www/status.cluster.local` as `nginx:nginx` with mode `0755`; deploys `status/index.html` to `/var/www/status.cluster.local/index.html` as `nginx:nginx` with mode `0644`.
     - **test.cluster.local**: creates `/var/www/test.cluster.local` as `nginx:nginx` with mode `0755`; deploys `test/index.html` to `/var/www/test.cluster.local/index.html` as `nginx:nginx` with mode `0644`.
   - Resources: `package (1)`, `template (2)`, `service (1)`, `directory (4)`, `file (1)`, and `cookbook_file (3)`.
   - The exact nginx directives, TLS settings, headers, redirects, and `try_files` behavior are unverified without template-content analysis.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` owned by `root:root` with mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert` with mode `0710`.
   - Generates local self-signed RSA certificates for:
     - **ci.cluster.local**: `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - Uses RSA `2048`, validity of `365` days, and the site name as the certificate common name.
   - Skips generation when both certificate and key already exist.
   - Sets private keys to `root:ssl-cert` with mode `0640`.
   - Resources: `package (1)`, `group (1)`, `directory (2)`, and `execute (3)`.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both owned by `root:root` with mode `0755`.
   - Renders and enables the following virtual hosts:
     - **ci.cluster.local**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and links it at `/etc/nginx/sites-enabled/ci.cluster.local`.
     - **status.cluster.local**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and links it at `/etc/nginx/sites-enabled/status.cluster.local`.
     - **test.cluster.local**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and links it at `/etc/nginx/sites-enabled/test.cluster.local`.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Each site uses its matching document root, certificate, and private key.
   - Resources: `directory (2)`, `template (3)`, `link (3)`, and `file (1)`.
   - The exact virtual-host directives, site-specific log paths, redirects, headers, and TLS behavior are unverified without template-content analysis.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**Chef version requirement**: `>= 16.0`.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `nginx`
- `fail2ban`
- `sshd`

**Required operating-system users and groups**:

- `root`
- `nginx`
- `ssl-cert`

## Credentials

**Detection Summary**: 1 credential detected across 2 source files.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: Not detected
- **Path**: `nginx_secrets/site`
- **Data bag metadata**: encrypted item with keys `id` and `token`

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret retrieval expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Secret field access: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - Owner/group: `root:root`
  - Mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb:28` — retrieves the encrypted item
  - `cookbooks/nginx-multisite/recipes/nginx.rb:30-36` — writes the token field to the secret file
  - `data_bags/nginx_secrets/site.json` — encrypted data bag item metadata
- **Current storage**: Encrypted data bag
- **Usage context**: Stores an nginx-related site token in a protected local file.
- **Secret origin**: Retrieved externally from the Chef encrypted data bag; it is not generated locally.
- **Ansible migration**:
  - Store the token in Ansible Vault or an approved external secret manager.
  - Write it with `ansible.builtin.copy` or `ansible.builtin.template`.
  - Use owner `root`, group `root`, and mode `0600`.
  - Mark the task `no_log: true`.
  - Do not place the token in plaintext variables or logs.

TLS private keys are generated locally by the SSL recipe and are not operator-supplied credentials or retrieved secrets.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/secrets/site_token`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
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

**Templates rendered**:

- `fail2ban.jail.local.erb`: once, `/etc/fail2ban/jail.local`
- `nginx.conf.erb`: once, `/etc/nginx/nginx.conf`
- `security.conf.erb`: once, `/etc/nginx/conf.d/security.conf`
- `sysctl-security.conf.erb`: once, `/etc/sysctl.d/99-security.conf`
- `site.conf.erb`: three times:
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-active fail2ban
systemctl is-active sshd

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# ci.cluster.local
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates

# status.cluster.local
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates

# test.cluster.local
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

# TLS validation
openssl s_client -connect 127.0.0.1:443 -servername ci.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -dates
openssl s_client -connect 127.0.0.1:443 -servername status.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -dates
openssl s_client -connect 127.0.0.1:443 -servername test.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -dates

# Secret-file metadata; never print the file contents
stat -c '%U %G %a %n' /etc/nginx/secrets/site_token

# Firewall
ufw status verbose
ufw status numbered

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# Network listeners
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN

# Logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
journalctl -u nginx --since "-10 minutes"
journalctl -u fail2ban --since "-10 minutes"
```