---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx with three SSL-enabled virtual sites: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies nginx, kernel, firewall, and SSH hardening; generates local self-signed certificates; deploys site roots and index files; configures HTTP-to-HTTPS redirects; and enables the three virtual hosts. Recipes execute in the order `security` → `nginx` → `ssl` → `sites`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

All site definitions are read from the `nginx_sites` data bag. All have `ssl_enabled: true`.

- **ci.cluster.local**: Static CI site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Static file: `/var/www/ci.cluster.local/index.html`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Logs: `/var/log/nginx/ci.cluster.local_access.log`, `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Static status site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Static file: `/var/www/status.cluster.local/index.html`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Logs: `/var/log/nginx/status.cluster.local_access.log`, `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: Static test site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Static file: `/var/www/test.cluster.local/index.html`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Logs: `/var/log/nginx/test.cluster.local_access.log`, `/var/log/nginx/test.cluster.local_error.log`

**Security collection detected**: `security` contains `fail2ban`, `ufw`, and `ssh`.

- **fail2ban**
  - Installs, enables, and starts `fail2ban`.
  - Renders `/etc/fail2ban/jail.local`.

- **ufw**
  - Installs `ufw`.
  - Sets the default inbound policy to deny.
  - Allows SSH `22/tcp`, HTTP `80/tcp`, and HTTPS `443/tcp`.
  - Enables the firewall.

- **ssh**
  - Disables root login because `node['security']['ssh']['disable_root']` is `true`.
  - Disables password authentication because `node['security']['ssh']['password_auth']` is `false`.
  - Restarts `sshd` only when either setting changes.

## File Structure

The following files are reachable and used by the cookbook execution flow.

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

No provider files are used. `resources/lineinfile.rb` is present in structural analysis but is not used by the reachable execution flow.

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

No static files under `files/` were present in the supplied directory listing. The recipes reference `ci/index.html`, `status/index.html`, and `test/index.html` through `cookbook_file`, but those source files were not listed.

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
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `service[fail2ban]`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`, with delayed fail2ban restart.
   - Configures fail2ban with bantime `3600`, findtime `600`, maxretry `3`, backend `auto`, SSH protection using `/var/log/auth.log`, and nginx HTTP-auth, rate-limit, and bot-search jails.
   - Sets UFW default deny and allows SSH, HTTP, and HTTPS using guarded execute resources.
   - Enables UFW using `ufw --force enable`.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Reloads the sysctl configuration with `sysctl -p /etc/sysctl.d/99-security.conf` when the template changes.
   - Disables root SSH login through `execute[disable root login]`.
   - Disables SSH password authentication through `execute[disable password auth]`.
   - Declares `service[sshd]` with action `nothing`; SSH changes notify it to restart.
   - Configures reverse-path filtering, redirect handling, source-route protection, martian logging, ICMP behavior, IPv6 disabling, and TCP SYN-cookie protection.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Configures nginx user `nginx`, automatic worker processes, `768` worker connections, standard PID and log paths, gzip, and includes for `conf.d` and `sites-enabled`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Configures `server_tokens off`, request-rate zones `login` at `10r/m` and `api` at `30r/m`, small buffers, `client_max_body_size 1k`, ten-second client and send timeouts, TLS 1.2/1.3, explicit ECDHE/DHE ciphers, a `10m` shared SSL cache, and a `10m` SSL session timeout.
   - Enables and starts `service[nginx]`; configuration changes trigger delayed reloads.
   - Creates `/etc/nginx/secrets` with owner/group `root/root` and mode `0700`.
   - Retrieves `site_secret['token']` from the encrypted data bag `nginx_secrets/site`.
   - Writes the retrieved value to `/etc/nginx/secrets/site_token` with owner/group `root/root`, mode `0600`, and a sensitive resource declaration.
   - Creates `/var/www/ci.cluster.local` with owner/group `nginx/nginx`, mode `0755`, and deploys `ci/index.html` as `/var/www/ci.cluster.local/index.html` with mode `0644`.
   - Creates `/var/www/status.cluster.local` with owner/group `nginx/nginx`, mode `0755`, and deploys `status/index.html` as `/var/www/status.cluster.local/index.html` with mode `0644`.
   - Creates `/var/www/test.cluster.local` with owner/group `nginx/nginx`, mode `0755`, and deploys `test/index.html` as `/var/www/test.cluster.local/index.html` with mode `0644`.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` as `root/root`, mode `0755`.
   - Creates `/etc/ssl/private` as `root/ssl-cert`, mode `0710`.
   - Generates a self-signed RSA 2048-bit certificate and key for `ci.cluster.local`:
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
     - Resource: `execute[generate-ssl-cert-ci.cluster.local]`
   - Generates a self-signed RSA 2048-bit certificate and key for `status.cluster.local`:
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
     - Resource: `execute[generate-ssl-cert-status.cluster.local]`
   - Generates a self-signed RSA 2048-bit certificate and key for `test.cluster.local`:
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
     - Resource: `execute[generate-ssl-cert-test.cluster.local]`
   - Uses `openssl req`, validity of `365` days, subject organization metadata, and each site hostname as the common name.
   - Does not regenerate an existing certificate/key pair.
   - Sets key ownership to `root:ssl-cert` and mode `0640`.
   - Notifies nginx to reload after certificate generation.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` as `root/root`, mode `0755`.
   - Renders `site.conf.erb` for `ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local` and links it to `/etc/nginx/sites-enabled/ci.cluster.local`.
   - Renders `site.conf.erb` for `status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local` and links it to `/etc/nginx/sites-enabled/status.cluster.local`.
   - Renders `site.conf.erb` for `test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local` and links it to `/etc/nginx/sites-enabled/test.cluster.local`.
   - Supplies each template with its hostname, document root, SSL flag, certificate path, and private-key path.
   - Configures HTTP port `80` to redirect to HTTPS port `443`.
   - Enables HTTP/2, HSTS, security headers, gzip, `try_files`, index files, and denial of `.htaccess`, `.git`, and `.svn` paths.
   - Creates per-site access and error logs.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Delayed nginx reloads occur when site templates, links, or default-site removal change.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:
- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: restarted only when SSH hardening changes
- `ssl-cert` group for private-key ownership

## Credentials

**Detection Summary**: 1 externally retrieved credential across 2 source locations, backed by 1 encrypted data bag. TLS private keys are generated locally and are not operator-supplied credentials.

**Source**:
  - **Provider**: Chef Encrypted Data Bag
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`

### Encrypted nginx Site Token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Secret field access: `site_secret['token']`
  - Destination path: `/etc/nginx/secrets/site_token`
  - Destination owner/group: `root/root`
  - Destination mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`: retrieves the encrypted item and writes the token file
  - `data_bags/nginx_secrets/site.json`: encrypted data bag item containing the `id` and `token` fields
- **Current storage**: Chef encrypted data bag; materialized locally as a mode `0600` file
- **Usage context**: Provides an nginx-consumed token at `/etc/nginx/secrets/site_token`. The file resource is marked sensitive. The secret value must not be printed or copied into migration documentation.

### TLS Private Keys and Certificates

- **Variable(s)**: Generated locally by the SSL recipe
- **Inputs**: Site hostnames and SSL path attributes; no operator-supplied secret value
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
  - `cookbooks/nginx-multisite/attributes/default.rb`
- **Current storage**:
  - Certificates under `/etc/ssl/certs`
  - Private keys under `/etc/ssl/private`
- **Usage context**: Self-signed TLS assets for the three nginx virtual hosts.
- **Generation origin**: Local `openssl req` execution during Chef convergence; no external credential is required.
- **Certificate paths**:
  - `/etc/ssl/certs/ci.cluster.local.crt`
  - `/etc/ssl/certs/status.cluster.local.crt`
  - `/etc/ssl/certs/test.cluster.local.crt`
- **Private-key paths**:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Key properties**: RSA 2048, validity `365` days, owner/group `root:ssl-cert`, mode `0640`

No other secret providers, secret-related environment variables, embedded database credentials, or hardcoded password/token values were detected.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/var/www/ci.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` should be absent
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`

**Service endpoints to check**:
- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- Unix sockets: None
- Bind address: nginx default listener behavior; no explicit address configured

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render

**Total template renders**: 8

## Pre-flight checks:
```bash
# Package and service status
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
  rpm -q nginx fail2ban ufw openssl ca-certificates

systemctl is-active nginx
systemctl is-active fail2ban
systemctl is-active sshd

# nginx configuration
nginx -t
nginx -T | grep -E \
  'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local|listen 80|listen 443'

grep -E 'worker_processes|worker_connections|access_log|error_log|gzip' \
  /etc/nginx/nginx.conf

grep -E 'server_tokens|ssl_protocols|ssl_ciphers|client_max_body_size' \
  /etc/nginx/conf.d/security.conf

# ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local

curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/ | head
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt \
  -noout -subject -issuer -dates
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log

# status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local

curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/
curl -k -s --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/ | head
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt \
  -noout -subject -issuer -dates
tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log

# test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local

curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/
curl -k -s --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/ | head
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt \
  -noout -subject -issuer -dates
tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log

# TLS key and secret-file permissions
stat -c '%U:%G %a %n' \
  /etc/ssl/private/ci.cluster.local.key \
  /etc/ssl/private/status.cluster.local.key \
  /etc/ssl/private/test.cluster.local.key

stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token

# Firewall
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t
systemctl is-active sshd

# Kernel hardening
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

grep -E \
  'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|disable_ipv6|tcp_syncookies' \
  /etc/sysctl.d/99-security.conf

# Listening ports and processes
ss -tlnp | grep -E ':80|:443'
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN
pgrep -a nginx

# Secret-file existence and metadata only
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
# Do not print the contents of /etc/nginx/secrets/site_token.
```