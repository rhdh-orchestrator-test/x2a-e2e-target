---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for three HTTPS-enabled sites—`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, ufw, OpenSSL, and `ca-cert`; applies firewall, kernel, SSH, fail2ban, nginx, TLS, and HTTP security settings; generates self-signed certificates; deploys three site document roots and virtual hosts; enables HTTP-to-HTTPS redirects; and writes an encrypted Chef data-bag token to a root-only file. The execution order is security, nginx installation, SSL generation, and site configuration.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: HTTPS nginx virtual host and document site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
    - Access log: `/var/log/nginx/ci.cluster.local_access.log`
    - Error log: `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: HTTPS nginx virtual host and document site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
    - Access log: `/var/log/nginx/status.cluster.local_access.log`
    - Error log: `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: HTTPS nginx virtual host and document site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
    - Access log: `/var/log/nginx/test.cluster.local_access.log`
    - Error log: `/var/log/nginx/test.cluster.local_error.log`

**Security attributes**:

- `fail2ban`: enabled
- `ufw`: enabled
- `ssh.disable_root`: `true`
- `ssh.password_auth`: `false`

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

No static file path is listed in the supplied source directory listing. The recipe uses `cookbook_file` resources for site `index.html` files, so the target Ansible role must provide equivalent content or otherwise ensure those files exist.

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
   - Execution order is security, nginx installation, certificate generation, and virtual-host configuration.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures fail2ban with bantime `3600`, findtime `600`, maxretry `3`, SSH protection, and nginx HTTP authentication, request-limit, and bot-search jails.
   - Executes ufw commands to set default deny, allow SSH, allow HTTP, allow HTTPS, and enable the firewall.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Configures reverse-path filtering, redirect and source-routing protection, martian logging, ICMP restrictions, IPv6 disabling, SYN-cookie protection, and TCP retry/backlog settings.
   - Defines `execute[reload_sysctl]` with command `sysctl -p /etc/sysctl.d/99-security.conf` and action `nothing`; no notification invoking it is shown.
   - When `node['security']['ssh']['disable_root']` is true, disables root SSH login.
   - When `node['security']['ssh']['password_auth'] == false`, disables SSH password authentication.
   - Defines `service[sshd]` with action `nothing`.
   - Resource counts: 1 package declaration, 2 services, 2 templates, and 8 execute resources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the unpinned `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Configures worker user `nginx`, automatic worker processes, `/run/nginx.pid`, 768 worker connections, sendfile, TCP optimizations, 65-second keepalive, access and error logs, gzip, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Configures `server_tokens off`, rate limits `login: 10r/m` and `api: 30r/m`, 1k client body limit, 10-second client/send timeouts, TLS 1.2 and 1.3, TLS session caching, an explicit ECDHE/DHE cipher list, and preferred server ciphers.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets` with mode `0700`.
   - Reads encrypted item `nginx_secrets/site` and writes its `token` field to `/etc/nginx/secrets/site_token`.
   - Creates document roots and deploys `index.html` files for all three sites:
     - `ci.cluster.local`: `/var/www/ci.cluster.local/index.html`, source `ci.cluster.local/index.html`
     - `status.cluster.local`: `/var/www/status.cluster.local/index.html`, source `status.cluster.local/index.html`
     - `test.cluster.local`: `/var/www/test.cluster.local/index.html`, source `test.cluster.local/index.html`
   - Each document root is configured with mode `0755` and group `nginx`; each index file with mode `0644` and group `nginx`, subject to verification against the underlying resource analysis.
   - Iterations: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`.
   - Resource counts: 1 package, 2 templates, 1 service, 4 directories, 1 file, and 3 cookbook files. No `group` resources are present in this recipe; group names are ownership attributes only.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-cert`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with mode `0755` and `/etc/ssl/private` with mode `0710`; the configured defaults are `/etc/ssl/certs` and `/etc/ssl/private`.
   - Generates certificates for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
   - Each certificate is self-signed, valid for 365 days, uses an RSA 2048 key, and has the corresponding hostname as its common name.
   - Each private key is generated locally with an unencrypted key (`-nodes`), then assigned mode `0640`, owner `root`, and group `ssl-cert`.
   - Generated files:
     - `ci.cluster.local`: `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`
     - `status.cluster.local`: `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`
     - `test.cluster.local`: `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`
   - Iterations: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, each with mode `0755` and group `root`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` once for each site:
     - `ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`, linked to `/etc/nginx/sites-enabled/ci.cluster.local`
     - `status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`, linked to `/etc/nginx/sites-enabled/status.cluster.local`
     - `test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`, linked to `/etc/nginx/sites-enabled/test.cluster.local`
   - Removes `/etc/nginx/sites-enabled/default`.
   - Each virtual host listens on HTTP `80` and HTTPS `443`, redirects HTTP to HTTPS, enables HTTP/2, uses its site-specific root and certificate, applies TLS 1.2/1.3, HSTS, security headers, gzip, `try_files`, sensitive-path denial, and site-specific logs.
   - Iterations: `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`, `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-cert`.

**Service dependencies**:
- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: referenced with action `nothing`; no explicit restart or reload is shown
- UFW: enabled by execute command
- HTTP: port `80`
- HTTPS: port `443`
- SSH: service `ssh`

**Chef platform support**: Ubuntu `>= 18.04`; CentOS `>= 7.0`.

## Credentials

**Detection Summary**: 1 supplied or retrieved credential across 1 consuming recipe, plus 3 locally generated TLS private keys. TLS certificates are generated security-sensitive artifacts but are not authentication credentials.

**Source**:
  - **Provider**: Internal Chef encrypted data bag for the site token; local OpenSSL generation for TLS keys and certificates
  - **URL**: None detected
  - **Path**: `data_bags/nginx_secrets/site.json` and `nginx_secrets/site`; generated TLS artifacts under `/etc/ssl/certs` and `/etc/ssl/private`

### Site Token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Original access expression: `site_secret['token']`
  - Data bag lookup: `nginx_secrets/site`
  - Encrypted field: `token`
  - Encrypted item identifier field: `id` (value not exposed)
  - Destination: `/etc/nginx/secrets/site_token`
- **Source file(s)**:
  - Definition/storage: `data_bags/nginx_secrets/site.json`
  - Lookup and consumption: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Encrypted Chef data bag
- **Usage context**: Writes the retrieved token to `/etc/nginx/secrets/site_token`, intended to be root-owned with mode `0600`.
- **Secret origin**: Retrieved externally from the encrypted Chef data bag; it is not generated locally.
- **Migration guidance**: Store the token in Ansible Vault or an approved AAP/secret-management integration. Do not place the literal value in defaults, templates, task output, or source control. Preserve the encrypted data-bag item identifier and access policy without exposing its value.

### TLS Private Keys

- **Variable(s)**: Per-site `key_file`
- **Inputs**:
  - `ci.cluster.local`: `/etc/ssl/private/ci.cluster.local.key`
  - `status.cluster.local`: `/etc/ssl/private/status.cluster.local.key`
  - `test.cluster.local`: `/etc/ssl/private/test.cluster.local.key`
  - Certificate path attribute: `node['nginx']['ssl']['private_key_path']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Locally generated filesystem keys
- **Usage context**: nginx TLS private keys
- **Secret origin**: Generated locally during execution by OpenSSL; no operator-supplied credential is required.
- **Key properties**: RSA 2048, generated with `-nodes`, mode `0640`, owner `root`, group `ssl-cert`.
- **Migration guidance**: Use `community.crypto` or an equivalent certificate-management approach. Store stable keys in Ansible Vault or an approved certificate-management system when regeneration would be undesirable.

### TLS Certificates

- **Variable(s)**: Per-site `cert_file`
- **Inputs**:
  - `ci.cluster.local`: `/etc/ssl/certs/ci.cluster.local.crt`
  - `status.cluster.local`: `/etc/ssl/certs/status.cluster.local.crt`
  - `test.cluster.local`: `/etc/ssl/certs/test.cluster.local.crt`
  - Certificate path attribute: `node['nginx']['ssl']['certificate_path']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Locally generated filesystem certificates
- **Usage context**: nginx HTTPS listeners
- **Secret origin**: Generated locally during execution; no operator-supplied credential is required.
- **Properties**: Self-signed X.509 certificates, RSA 2048, valid for 365 days, with the corresponding site hostname as the common name.

No Vault, CyberArk, AWS Secrets Manager, Conjur, environment-variable secret, embedded database credential, or hardcoded password was detected.

## Checks for the Migration

**Files to verify**:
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
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`

**Service endpoints to check**:
- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- SSH firewall allowance: service `ssh`
- Nginx PID file: `/run/nginx.pid`
- Unix socket: none configured

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render
- Total `site.conf.erb` renders: 3

No explicit nginx reload or restart notification is shown after configuration or certificate changes. Validate nginx configuration before any deliberate reload.

## Pre-flight checks:
```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl is-enabled nginx
systemctl is-enabled fail2ban
ps aux | grep '[n]ginx'
ps aux | grep '[f]ail2ban'

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' /etc/nginx/conf.d/security.conf

# Security and firewall validation
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
ufw status verbose
ufw status numbered

# ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log

# status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log

# test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log

# TLS key ownership and permissions
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

# Site-token permissions; do not print its contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
```

Expected results:

- `nginx -t` succeeds.
- Each HTTP endpoint returns `301` to HTTPS.
- Each HTTPS endpoint returns a successful response, normally `200`.
- Each certificate subject contains its corresponding hostname.
- Each generated certificate is valid for approximately 365 days from generation.
- TLS keys are owned by `root:ssl-cert` with mode `640`.
- The site token file is owned by `root:root` with mode `600`.
- UFW is active with default incoming deny and SSH, HTTP, and HTTPS allowed.
- No command prints or exposes the site token or any other secret value.