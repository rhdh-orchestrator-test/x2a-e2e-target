---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx with three SSL-enabled virtual sites: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies nginx and host-security configuration; generates self-signed certificates; deploys static site content and virtual-host configurations; stores an encrypted site token at `/etc/nginx/secrets/site_token`; and redirects HTTP traffic to HTTPS for all three sites.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: TCP `80` redirects to TCP `443`; no Unix socket
  - Key Config:
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - Virtual host: `/etc/nginx/sites-available/ci.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
    - Static content: `/var/www/ci.cluster.local/index.html`
    - HTTP/2, HSTS, security headers, gzip, and `try_files $uri $uri/ =404`

- **status.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: TCP `80` redirects to TCP `443`; no Unix socket
  - Key Config:
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - Virtual host: `/etc/nginx/sites-available/status.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
    - Static content: `/var/www/status.cluster.local/index.html`
    - HTTP/2, HSTS, security headers, gzip, and `try_files $uri $uri/ =404`

- **test.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: TCP `80` redirects to TCP `443`; no Unix socket
  - Key Config:
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - Virtual host: `/etc/nginx/sites-available/test.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
    - Static content: `/var/www/test.cluster.local/index.html`
    - HTTP/2, HSTS, security headers, gzip, and `try_files $uri $uri/ =404`

Security defaults are:

- `node['security']['fail2ban']['enabled']`: `true`
- `node['security']['ufw']['enabled']`: `true`
- `node['security']['ssh']['disable_root']`: `true`
- `node['security']['ssh']['password_auth']`: `false`

The fail2ban and UFW resources execute unconditionally in the analyzed execution tree. Their attributes are configuration variables/defaults and are not shown to gate resource execution. The SSH settings have explicit conditional execution.

## File Structure

```text
cookbooks/nginx-multisite/
├── attributes/
│   └── default.rb
├── recipes/
│   ├── default.rb
│   ├── security.rb
│   ├── nginx.rb
│   ├── ssl.rb
│   └── sites.rb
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

No provider file or static file under `files/default/*` or `files/*` is present in the supplied cookbook structure. The analyzed `resources/lineinfile.rb` custom resource is not invoked by the reachable execution tree and is excluded from the migration. The `cookbook_file` resources require site-specific `index.html` source content that must be provided separately.

## Module Explanation

The cookbook performs operations in this order:

1. `default` (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The Ansible role should preserve this order with `tasks/security.yml`, `tasks/nginx.yml`, `tasks/ssl.yml`, and `tasks/sites.yml`.
   - Security tasks run before nginx installation; site configuration runs after certificate generation.

2. `security` (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures fail2ban with `bantime=3600`, `findtime=600`, `maxretry=3`, SSH protection, nginx HTTP authentication protection, nginx request-rate protection, nginx bot-search protection, and nginx logs under `/var/log/nginx/`.
   - Runs `ufw --force default deny`.
   - Runs `ufw allow ssh`.
   - Runs `ufw allow http`.
   - Runs `ufw allow https`.
   - Runs `ufw --force enable`.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Configures reverse-path filtering, ICMP redirect and source-routing restrictions, martian packet logging, ignored ICMP ping requests, disabled IPv6, TCP SYN-cookie protection, and TCP backlog/retry settings.
   - Declares `sysctl -p /etc/sysctl.d/99-security.conf` with action `nothing`; no trigger is shown.
   - When `node['security']['ssh']['disable_root'] == true`, sets `PermitRootLogin no` in `/etc/ssh/sshd_config`.
   - When `node['security']['ssh']['password_auth'] == false`, sets `PasswordAuthentication no` in `/etc/ssh/sshd_config`.
   - Declares the `sshd` service with action `nothing`; no restart or reload is shown.
   - Resource declarations: 1 package, 2 services, 2 templates, and 7 execute resources.

3. `nginx` (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Configures worker user `nginx`, automatic worker processes, `768` worker connections, `/run/nginx.pid`, standard nginx access and error logs, gzip, `/etc/nginx/conf.d/*.conf`, and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures `server_tokens off`, request-rate zones `login=10r/m` and `api=30r/m`, request-size restrictions, ten-second client and send timeouts, TLS `1.2` and `1.3`, a shared `10m` TLS session cache, and a ten-minute TLS session timeout.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with mode `0700`.
   - Reads the encrypted `nginx_secrets/site` data-bag item and accesses its `token` field.
   - Writes the retrieved token to `/etc/nginx/secrets/site_token` as `root:root` with mode `0600`.
   - Creates `/var/www/ci.cluster.local` with mode `0755` and group `nginx`; deploys `/var/www/ci.cluster.local/index.html` with mode `0644`.
   - Creates `/var/www/status.cluster.local` with mode `0755` and group `nginx`; deploys `/var/www/status.cluster.local/index.html` with mode `0644`.
   - Creates `/var/www/test.cluster.local` with mode `0755` and group `nginx`; deploys `/var/www/test.cluster.local/index.html` with mode `0644`.
   - The three site-data iterations are:
     - `ci.cluster.local`: document root `/var/www/ci.cluster.local`, SSL enabled.
     - `status.cluster.local`: document root `/var/www/status.cluster.local`, SSL enabled.
     - `test.cluster.local`: document root `/var/www/test.cluster.local`, SSL enabled.
   - The site-specific cookbook-file source expression is `#{site_folder}/index.html`; source files are absent from the supplied listing and must be supplied separately.
   - No nginx reload notification is shown. The migration should validate nginx configuration and use a controlled reload handler when appropriate.

4. `ssl` (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with mode `0755` and group `root`.
   - Creates `/etc/ssl/private` with mode `0710` and group `ssl-cert`.
   - Generates a 2048-bit RSA self-signed certificate for `ci.cluster.local`, valid for `365` days, at `/etc/ssl/certs/ci.cluster.local.crt`, with key `/etc/ssl/private/ci.cluster.local.key`.
   - Generates a 2048-bit RSA self-signed certificate for `status.cluster.local`, valid for `365` days, at `/etc/ssl/certs/status.cluster.local.crt`, with key `/etc/ssl/private/status.cluster.local.key`.
   - Generates a 2048-bit RSA self-signed certificate for `test.cluster.local`, valid for `365` days, at `/etc/ssl/certs/test.cluster.local.crt`, with key `/etc/ssl/private/test.cluster.local.key`.
   - All certificates use organization `Example Org`, organizational unit `IT`, and email address `admin@example.com`; each common name matches its site name.
   - Each generated private key has mode `640`, owner `root`, and group `ssl-cert`.
   - No renewal mechanism is shown. Generated key material is created locally and does not require operator-supplied credentials.

5. `sites` (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` with mode `0644`, using:
     - `server_name`: `ci.cluster.local`
     - `document_root`: `/var/www/ci.cluster.local`
     - `ssl_enabled`: `true`
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
   - Creates `/etc/nginx/sites-enabled/ci.cluster.local` pointing to `/etc/nginx/sites-available/ci.cluster.local`.
   - Renders the template to `/etc/nginx/sites-available/status.cluster.local` with mode `0644`, using the corresponding `status.cluster.local` paths.
   - Creates `/etc/nginx/sites-enabled/status.cluster.local` pointing to `/etc/nginx/sites-available/status.cluster.local`.
   - Renders the template to `/etc/nginx/sites-available/test.cluster.local` with mode `0644`, using the corresponding `test.cluster.local` paths.
   - Creates `/etc/nginx/sites-enabled/test.cluster.local` pointing to `/etc/nginx/sites-available/test.cluster.local`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - The rendered configuration for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` contains an HTTP port `80` listener redirecting to HTTPS, an HTTP/2 HTTPS port `443` listener, site-specific certificates and keys, HSTS, security headers, gzip, static document roots, `try_files $uri $uri/ =404`, and denial rules for `.htaccess`, `.git`, and `.svn`.
   - Site-specific logs are:
     - `ci.cluster.local`: `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`
     - `status.cluster.local`: `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`
     - `test.cluster.local`: `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: declared with action `nothing`; no restart or reload is shown

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Network dependencies**:

- TCP `80`: HTTP redirect
- TCP `443`: HTTPS with HTTP/2
- SSH UFW service rule: `ssh`; no numeric SSH port is specified

## Credentials

**Detection Summary**: One credential detected in one encrypted data-bag item and consumed by one recipe.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: Not detected
- **Path**: `nginx_secrets/site`
- **Referenced item**: `site`
- **Encryption classification**: Encrypted
- **Referenced key**: `token`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Encrypted data-bag lookup: `nginx_secrets/site`
  - Secret field access: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - File mode: `0600`
  - Owner: `root`
  - Group: `root`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`: retrieves and writes the token
  - `data_bags/nginx_secrets/site.json`: encrypted data-bag item containing the `id` and `token` fields
- **Current storage**: Encrypted data bag
- **Usage context**: Writes the retrieved nginx site token to a local root-readable file
- **Migration handling**:
  - Store the token in Ansible Vault or an AAP credential/secret integration.
  - Retrieve it without exposing it in task output.
  - Apply `no_log: true` to secret retrieval and file-writing tasks.
  - Preserve mode `0600`, owner `root`, and group `root`.

No hardcoded passwords, API keys, database connection strings, Chef Vault calls, CyberArk calls, Conjur lookups, or secret-related environment variables were detected.

The TLS private keys are generated locally by the `ssl` recipe rather than retrieved from a secret store. They must retain these paths and permissions:

- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`

Each generated key must use mode `640`, owner `root`, and group `ssl-cert`.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`

**Service endpoints to check**:

- `ci.cluster.local`: TCP `80` and TCP `443`
- `status.cluster.local`: TCP `80` and TCP `443`
- `test.cluster.local`: TCP `80` and TCP `443`
- SSH: UFW rule named `ssh`
- Unix socket: none specified

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`:
  - `/etc/nginx/sites-available/ci.cluster.local`: 1 render
  - `/etc/nginx/sites-available/status.cluster.local`: 1 render
  - `/etc/nginx/sites-available/test.cluster.local`: 1 render
  - Total: 3 renders

## Pre-flight checks

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service status
systemctl status nginx
systemctl status fail2ban

# Nginx syntax and effective configuration
nginx -t
nginx -T

# Listening ports
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'

# Main nginx configuration
grep -E 'user nginx|worker_processes|worker_connections|access_log|error_log|gzip on|sites-enabled' \
  /etc/nginx/nginx.conf

# Nginx security configuration
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Fail2ban
fail2ban-client ping
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# UFW
ufw status verbose
ufw status numbered

# Sysctl
sysctl -p /etc/sysctl.d/99-security.conf
grep -E 'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|disable_ipv6|tcp_syncookies' \
  /etc/sysctl.d/99-security.conf

# SSH hardening
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config
sshd -t
```

### Instance checks: `ci.cluster.local`

```bash
ls -ld /var/www/ci.cluster.local
ls -l /var/www/ci.cluster.local/index.html
ls -l /etc/nginx/sites-available/ci.cluster.local
ls -l /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local

openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
ls -l /etc/ssl/private/ci.cluster.local.key
openssl x509 -noout -modulus -in /etc/ssl/certs/ci.cluster.local.crt | openssl sha256
openssl rsa -noout -modulus -in /etc/ssl/private/ci.cluster.local.key | openssl sha256

curl -I --resolve ci.cluster.local:80:127.0.0.1 \
  http://ci.cluster.local/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/

tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log
```

Expected results:

- Port `80` returns an HTTP `301` redirect to `https://ci.cluster.local/...`.
- Port `443` returns the configured static content.
- The certificate subject contains `CN=ci.cluster.local`.
- The enabled link resolves to `/etc/nginx/sites-available/ci.cluster.local`.

### Instance checks: `status.cluster.local`

```bash
ls -ld /var/www/status.cluster.local
ls -l /var/www/status.cluster.local/index.html
ls -l /etc/nginx/sites-available/status.cluster.local
ls -l /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local

openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
ls -l /etc/ssl/private/status.cluster.local.key
openssl x509 -noout -modulus -in /etc/ssl/certs/status.cluster.local.crt | openssl sha256
openssl rsa -noout -modulus -in /etc/ssl/private/status.cluster.local.key | openssl sha256

curl -I --resolve status.cluster.local:80:127.0.0.1 \
  http://status.cluster.local/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/

tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log
```

Expected results:

- Port `80` returns an HTTP `301` redirect to `https://status.cluster.local/...`.
- Port `443` returns the configured static content.
- The certificate subject contains `CN=status.cluster.local`.
- The enabled link resolves to `/etc/nginx/sites-available/status.cluster.local`.

### Instance checks: `test.cluster.local`

```bash
ls -ld /var/www/test.cluster.local
ls -l /var/www/test.cluster.local/index.html
ls -l /etc/nginx/sites-available/test.cluster.local
ls -l /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local

openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
ls -l /etc/ssl/private/test.cluster.local.key
openssl x509 -noout -modulus -in /etc/ssl/certs/test.cluster.local.crt | openssl sha256
openssl rsa -noout -modulus -in /etc/ssl/private/test.cluster.local.key | openssl sha256

curl -I --resolve test.cluster.local:80:127.0.0.1 \
  http://test.cluster.local/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/

tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log
```

Expected results:

- Port `80` returns an HTTP `301` redirect to `https://test.cluster.local/...`.
- Port `443` returns the configured static content.
- The certificate subject contains `CN=test.cluster.local`.
- The enabled link resolves to `/etc/nginx/sites-available/test.cluster.local`.