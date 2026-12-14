---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures Nginx with three SSL-enabled virtual sites—`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs Nginx, Fail2ban, UFW, OpenSSL, and CA certificates; applies Nginx, kernel, firewall, and SSH hardening; generates development-style self-signed certificates; deploys static site content; configures HTTP-to-HTTPS redirects; and stores an encrypted Nginx site token in a root-owned file.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; content `/var/www/ci.cluster.local/index.html`; logs `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; content `/var/www/status.cluster.local/index.html`; logs `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80` redirects to HTTPS; HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; content `/var/www/test.cluster.local/index.html`; logs `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`

The `nginx_sites` data bag contains exactly these items:

- `ci.cluster.local`: `document_root=/var/www/ci.cluster.local`, `ssl_enabled=true`
- `status.cluster.local`: `document_root=/var/www/status.cluster.local`, `ssl_enabled=true`
- `test.cluster.local`: `document_root=/var/www/test.cluster.local`, `ssl_enabled=true`

The `security` attribute namespace contains:

- `fail2ban`: enabled
- `ufw`: enabled
- `ssh`: root login disabled and password authentication disabled

These are attribute groups, not recipe iteration items.

## File Structure

```text
cookbooks/nginx-multisite/
├── attributes/
│   └── default.rb
├── recipes/
│   ├── default.rb
│   ├── nginx.rb
│   ├── security.rb
│   ├── sites.rb
│   └── ssl.rb
├── resources/
│   └── lineinfile.rb
└── templates/
    └── default/
        ├── fail2ban.jail.local.erb
        ├── nginx.conf.erb
        ├── security.conf.erb
        ├── site.conf.erb
        └── sysctl-security.conf.erb

data_bags/
├── nginx_secrets/
│   └── site.json
└── nginx_sites/
    ├── ci.cluster.local.json
    ├── status.cluster.local.json
    └── test.cluster.local.json
```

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

No provider file is used by the executed recipes. The structurally detected `resources/lineinfile.rb` custom resource is not referenced by the execution tree.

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

The recipes reference these dynamic `cookbook_file` sources:

```text
ci/index.html
status/index.html
test/index.html
```

These source files should be supplied in the Ansible role files area when available.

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
   - Includes `security`, `nginx`, `ssl`, and `sites` in that order.
   - The Ansible orchestration must preserve this execution order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails.
   - Uses Fail2ban settings `bantime=3600`, `findtime=600`, `maxretry=3`, and `backend=auto`.
   - Configures UFW with default incoming policy `deny`, allows SSH, HTTP, and HTTPS, and enables the firewall.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Applies the sysctl file with `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Sets `PermitRootLogin no` and `PasswordAuthentication no` in `/etc/ssh/sshd_config` when those settings are not already present.
   - Restarts `sshd` only when SSH configuration changes.
   - Uses 8 execute resources: `ufw_default_deny`, `ufw_allow_ssh`, `ufw_allow_http`, `ufw_allow_https`, `ufw_enable`, `reload_sysctl`, `disable root login`, and `disable password auth`.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs `nginx`.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Retrieves the encrypted `nginx_secrets/site` data bag item and writes its `token` field to `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - Creates `/var/www/ci.cluster.local` and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
   - Creates `/var/www/status.cluster.local` and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
   - Creates `/var/www/test.cluster.local` and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
   - Site directories use owner `nginx`, group `nginx`, and mode `0755`.
   - Site files use owner `nginx`, group `nginx`, and mode `0644`.
   - Configures worker user `nginx`, automatic worker processes, 768 worker connections, gzip, global access and error logs, and inclusion of `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Configures Nginx security settings including version hiding, request-rate zones, small request buffers, `client_max_body_size=1k`, 10-second request and send timeouts, TLS 1.2 and TLS 1.3, explicit ECDHE/DHE ciphers, SSL session caching, and preferred server ciphers.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Generates a guarded self-signed RSA certificate and key for `ci.cluster.local`:
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
   - Generates a guarded self-signed RSA certificate and key for `status.cluster.local`:
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
   - Generates a guarded self-signed RSA certificate and key for `test.cluster.local`:
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
   - Certificate generation uses RSA 2048-bit keys, 365-day validity, no passphrase, subject organization `Example Org`, organizational unit `IT`, and the corresponding hostname as the common name.
   - Sets private keys to mode `0640` and owner `root:ssl-cert`.
   - Each certificate generation task runs only when the corresponding certificate and key do not both exist and triggers a delayed Nginx reload.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` with owner `root`, group `root`, and mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and creates the matching symlink at `/etc/nginx/sites-enabled/ci.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and creates the matching symlink at `/etc/nginx/sites-enabled/status.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and creates the matching symlink at `/etc/nginx/sites-enabled/test.cluster.local`.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Configures HTTP port `80` to redirect to HTTPS port `443`.
   - Enables HTTP/2, TLS 1.2 and TLS 1.3, HSTS, security headers, gzip, `try_files $uri $uri/ =404`, and denial of `.htaccess`, `.git`, and `.svn` paths.
   - Uses site-specific document roots, certificates, keys, access logs, and error logs.
   - Template and symlink changes trigger delayed Nginx reloads.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`.

**Service dependencies**: `fail2ban`, `nginx`, `sshd`.

`sshd` is not enabled or started by this cookbook; it is restarted only when SSH configuration changes.

**Supported platforms**: Ubuntu `>= 18.04`; CentOS `>= 7.0`.

## Credentials

**Detection Summary**: 1 credential detected in 1 reachable recipe, backed by 1 encrypted data bag item.

**Source**:
  - **Provider**: Chef encrypted data bag
  - **URL**: Not detected
  - **Path**: `nginx_secrets/site`
  - **Referenced field**: `token`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Field access: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
- **Source file(s)**:
  - Consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Data bag metadata: `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag
- **Usage context**: Writes an Nginx-related token to a protected local file.
- **File permissions**: Owner `root`, group `root`, mode `0600`.
- **Migration guidance**: Store the token in Ansible Vault or an AAP credential/secret. Deploy it with `ansible.builtin.copy` using `owner: root`, `group: root`, and `mode: '0600'`, with `no_log: true`.

The TLS private keys are generated locally by OpenSSL during execution. They are not retrieved from a secret store and do not require operator-supplied credentials. They remain sensitive generated artifacts and require restrictive permissions.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` is absent
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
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
- SSH: TCP `22`

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render
- `site.conf.erb` total: 3 renders

## Pre-flight checks

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
sshd -t

# Global Nginx configuration
grep -E 'user nginx|worker_processes auto|worker_connections 768|access_log|error_log|gzip on|sites-enabled' /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' /etc/nginx/conf.d/security.conf

# ci.cluster.local
curl -I --resolve ci.cluster.local:80:127.0.0.1 http://ci.cluster.local/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
grep -E 'server_name|root|ssl_certificate|ssl_certificate_key|listen' /etc/nginx/sites-available/ci.cluster.local

# status.cluster.local
curl -I --resolve status.cluster.local:80:127.0.0.1 http://status.cluster.local/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
grep -E 'server_name|root|ssl_certificate|ssl_certificate_key|listen' /etc/nginx/sites-available/status.cluster.local

# test.cluster.local
curl -I --resolve test.cluster.local:80:127.0.0.1 http://test.cluster.local/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
grep -E 'server_name|root|ssl_certificate|ssl_certificate_key|listen' /etc/nginx/sites-available/test.cluster.local

# Listening ports and SNI
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
openssl s_client -connect 127.0.0.1:443 -servername ci.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer
openssl s_client -connect 127.0.0.1:443 -servername status.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer
openssl s_client -connect 127.0.0.1:443 -servername test.cluster.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer

# UFW
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# Kernel settings
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv4.conf.all.send_redirects
sysctl net.ipv4.conf.all.accept_source_route
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies

# Secret file permissions; do not print its contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token

# Site and global logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
```

Expected results:

- Nginx listens on ports `80` and `443`.
- HTTP requests for all three hostnames redirect to HTTPS.
- HTTPS requests succeed for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
- Each certificate subject contains the corresponding hostname.
- UFW is active with default incoming policy `deny` and allows TCP ports `22`, `80`, and `443`.
- Fail2ban enables the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails.
- SSH root login and password authentication are disabled.
- Kernel settings match `/etc/sysctl.d/99-security.conf`.
- `/etc/nginx/secrets/site_token` is owned by `root:root` with mode `0600`.
