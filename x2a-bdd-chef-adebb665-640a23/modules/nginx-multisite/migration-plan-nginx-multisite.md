---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook installs and configures nginx, fail2ban, UFW, OpenSSL, and CA certificates for three SSL-enabled sites: **ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It applies nginx, SSH, kernel, firewall, and fail2ban hardening; creates static site roots and index files; generates local self-signed certificates; deploys HTTP-to-HTTPS virtual hosts; stores an encrypted nginx token at `/etc/nginx/secrets/site_token`; and enables nginx on ports 80 and 443. Port 80 redirects to HTTPS on port 443, while HTTPS requests are served normally.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static nginx HTTPS site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; index `/var/www/ci.cluster.local/index.html`; configuration `/etc/nginx/sites-available/ci.cluster.local`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`

- **status.cluster.local**: Static nginx HTTPS site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; index `/var/www/status.cluster.local/index.html`; configuration `/etc/nginx/sites-available/status.cluster.local`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`

- **test.cluster.local**: Static nginx HTTPS site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: SSL enabled; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; index `/var/www/test.cluster.local/index.html`; configuration `/etc/nginx/sites-available/test.cluster.local`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`

Security configuration is separate from site instances:

- `fail2ban.enabled: true`
- `ufw.enabled: true`
- `ssh.disable_root: true`
- `ssh.password_auth: false`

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

No provider files are used. The `lineinfile` custom resource file is not referenced by the execution tree and is excluded.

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

No static file appears in the supplied directory listing. The recipes reference dynamic `cookbook_file` sources `ci/index.html`, `status/index.html`, and `test/index.html`; those source files are not present in the supplied inventory and must not be invented.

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
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`; changes trigger a delayed fail2ban restart.
   - Configures SSH, nginx HTTP-authentication, nginx request-limit, and nginx bot-search fail2ban jails.
   - Applies UFW default-deny policy and allows SSH `22/tcp`, HTTP `80/tcp`, and HTTPS `443/tcp`; enables UFW idempotently.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`; changes trigger delayed `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Applies reverse-path filtering, ICMP redirect and source-routing restrictions, martian logging, ICMP restrictions, IPv6 disabling, SYN-cookie protection, and TCP backlog/retry tuning.
   - Sets `PermitRootLogin no` when `node['security']['ssh']['disable_root']` is true.
   - Sets `PasswordAuthentication no` when `node['security']['ssh']['password_auth']` is false.
   - Restarts `sshd` only when SSH settings change.
   - Resource totals: `package` 1, `service` 2, `template` 2, `execute` 8.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`; changes trigger delayed nginx reload.
   - Configures nginx to use worker user `nginx`, `worker_processes auto`, PID `/run/nginx.pid`, 768 worker connections, standard access/error logs, gzip, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`; changes trigger delayed nginx reload.
   - Configures `server_tokens off`, request-rate zones `login: 10r/m` and `api: 30r/m`, buffer restrictions, `client_max_body_size 1k`, 10-second client/send timeouts, TLS 1.2 and 1.3, and SSL session caching.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` as `root:root` mode `0700`.
   - Retrieves encrypted data bag `nginx_secrets/site`, key `token`, and writes it to `/etc/nginx/secrets/site_token` as a sensitive `root:root` mode `0600` file.
   - Iterates over the following sites:
     - **ci.cluster.local**: Reads `nginx_sites/ci.cluster.local`; creates `/var/www/ci.cluster.local` mode `0755`, and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html` as `nginx:nginx` mode `0644`.
     - **status.cluster.local**: Reads `nginx_sites/status.cluster.local`; creates `/var/www/status.cluster.local` mode `0755`, and deploys `status/index.html` to `/var/www/status.cluster.local/index.html` as `nginx:nginx` mode `0644`.
     - **test.cluster.local**: Reads `nginx_sites/test.cluster.local`; creates `/var/www/test.cluster.local` mode `0755`, and deploys `test/index.html` to `/var/www/test.cluster.local/index.html` as `nginx:nginx` mode `0644`.
   - Resource totals: `package` 1, `template` 2, `service` 1, `directory` 4, `file` 1, `cookbook_file` 3.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` as `root:root` mode `0755`.
   - Creates `/etc/ssl/private` as `root:ssl-cert` mode `0710`.
   - Generates a 2048-bit RSA self-signed certificate valid for 365 days for each SSL-enabled site:
     - **ci.cluster.local**: certificate `/etc/ssl/certs/ci.cluster.local.crt`; key `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: certificate `/etc/ssl/certs/status.cluster.local.crt`; key `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: certificate `/etc/ssl/certs/test.cluster.local.crt`; key `/etc/ssl/private/test.cluster.local.key`.
   - Sets generated private keys to `root:ssl-cert` mode `0640`.
   - Skips generation when both certificate and key already exist.
   - Each successful generation triggers a delayed nginx reload.
   - The analyzed subject contains the duplicated locality field `/L=Example/L=Example`; this is an implementation anomaly requiring confirmation. The remaining subject components identify the site through `CN=<site_name>`.
   - Resource totals: `package` 1, `group` 1, `directory` 2, `execute` 3.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` as `root:root` mode `0755`.
   - Renders and enables the following virtual hosts:
     - **ci.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local`; links `/etc/nginx/sites-enabled/ci.cluster.local` to that file; uses root `/var/www/ci.cluster.local`, certificate `/etc/ssl/certs/ci.cluster.local.crt`, and key `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local`; links `/etc/nginx/sites-enabled/status.cluster.local` to that file; uses root `/var/www/status.cluster.local`, certificate `/etc/ssl/certs/status.cluster.local.crt`, and key `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local`; links `/etc/nginx/sites-enabled/test.cluster.local` to that file; uses root `/var/www/test.cluster.local`, certificate `/etc/ssl/certs/test.cluster.local.crt`, and key `/etc/ssl/private/test.cluster.local.key`.
   - Each virtual host listens on HTTP port `80`, redirects HTTP requests to HTTPS port `443`, and serves HTTPS normally with HTTP/2.
   - Configures site roots, TLS, HSTS, security headers, gzip, `try_files $uri $uri/ =404`, and protection for `.htaccess`, `.git`, and `.svn`.
   - Creates site-specific access and error logs.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Template, link, and default-site changes trigger delayed nginx reloads.
   - Resource totals: `directory` 2, `template` 3, `link` 3, `file` 1.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`

**Service dependencies**:

- `fail2ban`: Enabled and started; restarted when `/etc/fail2ban/jail.local` changes.
- `nginx`: Enabled and started; reloaded when nginx configuration, certificates, site templates, links, or default-site removal changes.
- `sshd`: Declared with no default action; restarted when SSH hardening changes configuration.

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 directly detected secret and 6 generated TLS artifacts across 3 sites.

**Source**:
  - **Provider**: Chef encrypted data bag
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`
  - **Referenced encrypted key**: `token`
  - **Plain configuration data bags**: `nginx_sites/ci.cluster.local`, `nginx_sites/status.cluster.local`, `nginx_sites/test.cluster.local`

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Encrypted item key: `token`
  - Destination: `/etc/nginx/secrets/site_token`
  - File owner/group: `root:root`
  - File mode: `0600`
- **Source file(s)**:
  - Consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Retrieved from `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag; materialized as a sensitive file on the managed host
- **Usage context**: Secret token is written for nginx/application use. The supplied recipes do not show the token being referenced by nginx templates.
- **Migration guidance**: Store the value in Ansible Vault or an AAP credential/secret integration. Do not place it in plaintext variables or logs.

### Generated TLS private keys

- **Variable(s)**: `key_file`
- **Inputs**:
  - **ci.cluster.local**: `/etc/ssl/private/ci.cluster.local.key`
  - **status.cluster.local**: `/etc/ssl/private/status.cluster.local.key`
  - **test.cluster.local**: `/etc/ssl/private/test.cluster.local.key`
- **Source file(s)**:
  - Generated in `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Referenced in `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally on the managed host by the `openssl` command
- **Usage context**: TLS private keys for the three nginx HTTPS virtual hosts
- **Permissions**: `root:ssl-cert`, mode `0640`
- **Secret origin**: Generated locally; no operator-supplied credential is required
- **Migration guidance**: Preserve restrictive ownership and permissions. If generated centrally, protect the private-key material with Ansible Vault or an external certificate-management system.

### Generated TLS certificates

- **Variable(s)**: `cert_file`
- **Inputs**:
  - **ci.cluster.local**: `/etc/ssl/certs/ci.cluster.local.crt`
  - **status.cluster.local**: `/etc/ssl/certs/status.cluster.local.crt`
  - **test.cluster.local**: `/etc/ssl/certs/test.cluster.local.crt`
- **Source file(s)**:
  - Generated in `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Referenced in `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally on the managed host
- **Usage context**: TLS certificates for nginx HTTPS virtual hosts
- **Certificate properties**: Self-signed RSA 2048-bit certificates valid for 365 days
- **Secret origin**: Generated locally; no operator-supplied credential is required
- **Migration guidance**: Production migration should normally replace these certificates with CA-issued certificates or certificates supplied through a secure certificate-management workflow.

No hardcoded password, API key, database connection string, Chef Vault lookup, CyberArk lookup, Conjur lookup, or secret-related environment variable was detected.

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
- `/etc/nginx/sites-enabled/default` absent
- `/etc/nginx/secrets/site_token`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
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

- `ci.cluster.local:80`
- `ci.cluster.local:443`
- `status.cluster.local:80`
- `status.cluster.local:443`
- `test.cluster.local:80`
- `test.cluster.local:443`
- SSH `22/tcp`
- Unix sockets: None configured
- nginx binds to default interfaces because virtual-host templates specify ports without explicit IP addresses.

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb`:
  - `/etc/nginx/sites-available/ci.cluster.local`: 1 render
  - `/etc/nginx/sites-available/status.cluster.local`: 1 render
  - `/etc/nginx/sites-available/test.cluster.local`: 1 render
  - Total: 3 renders

## Pre-flight checks

```bash
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
  rpm -q nginx fail2ban ufw openssl ca-certificates

systemctl status nginx
systemctl status fail2ban
systemctl status sshd
nginx -t
ufw status verbose
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6
ss -tlnp | grep -E ':80|:443'
```

### ci.cluster.local

```bash
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1:80
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
```

Expected behavior: HTTP redirects to `https://ci.cluster.local/...`; HTTPS returns a successful response subject to the deployed index file; the certificate common name is `ci.cluster.local`.

### status.cluster.local

```bash
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1:80
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
```

Expected behavior: HTTP redirects to `https://status.cluster.local/...`; HTTPS returns a successful response subject to the deployed index file; the certificate common name is `status.cluster.local`.

### test.cluster.local

```bash
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1:80
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates
```

Expected behavior: HTTP redirects to `https://test.cluster.local/...`; HTTPS returns a successful response subject to the deployed index file; the certificate common name is `test.cluster.local`.

### Secret and TLS permissions

```bash
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key
```

Verify the token is `root:root` mode `600` and all private keys are `root:ssl-cert` mode `640`. Do not print secret contents.

### Firewall, services, logs, and idempotence

```bash
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'
systemctl is-active nginx
systemctl is-active fail2ban
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
systemctl reload nginx
nginx -t
```

Verify UFW is active with default incoming policy `deny`, ports 22, 80, and 443 are allowed, nginx listens on ports 80 and 443, and the expected nginx and fail2ban logs are present.

Run the Ansible playbook a second time and verify that existing certificates are not regenerated, UFW rules are not duplicated, SSH settings are not rewritten unnecessarily, services remain active, the token file remains mode `0600`, and all site symlinks continue to target their corresponding files in `/etc/nginx/sites-available`.