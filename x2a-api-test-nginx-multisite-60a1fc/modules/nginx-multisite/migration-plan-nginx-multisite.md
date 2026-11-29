---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a web server for three SSL-enabled sites: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies SSH, firewall, kernel, fail2ban, and nginx security settings; generates self-signed certificates; deploys site document roots and HTML files; configures HTTP-to-HTTPS redirects, security headers, rate limits, TLS settings, and firewall rules; and writes an encrypted nginx site token to `/etc/nginx/secrets/site_token`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static files using `try_files $uri $uri/ =404`; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; content source `ci/index.html`; content destination `/var/www/ci.cluster.local/index.html`; access log `/var/log/nginx/ci.cluster.local_access.log`; error log `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static files using `try_files $uri $uri/ =404`; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; content source `status/index.html`; content destination `/var/www/status.cluster.local/index.html`; access log `/var/log/nginx/status.cluster.local_access.log`; error log `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; HTTPS serves static files using `try_files $uri $uri/ =404`; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; content source `test/index.html`; content destination `/var/www/test.cluster.local/index.html`; access log `/var/log/nginx/test.cluster.local_access.log`; error log `/var/log/nginx/test.cluster.local_error.log`

**Security configuration**:

- **fail2ban**
  - Enabled: `node['security']['fail2ban']['enabled'] = true`
  - Service: `fail2ban`
  - Configuration: `/etc/fail2ban/jail.local`

- **ufw**
  - Enabled: `node['security']['ufw']['enabled'] = true`
  - Default policy: deny
  - Allowed services: SSH, HTTP, HTTPS
  - Firewall is enabled non-interactively

- **ssh**
  - Root login disabled: `node['security']['ssh']['disable_root'] = true`
  - Password authentication disabled: `node['security']['ssh']['password_auth'] = false`
  - Configuration: `/etc/ssh/sshd_config`

## File Structure

The following files are used by the selected cookbook's reachable execution flow.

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

No provider file is used by the reachable execution flow. The structurally identified `resources/lineinfile.rb` file is not invoked by any recipe and is excluded.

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

No static file paths under `files/` were present in the supplied directory listing. The recipes reference dynamic `cookbook_file` sources named `ci/index.html`, `status/index.html`, and `test/index.html`; these files must be supplied in the Ansible role or content repository.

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
   - The Ansible role should preserve this order with:
     ```yaml
     - import_tasks: security.yml
     - import_tasks: nginx.yml
     - import_tasks: ssl.yml
     - import_tasks: sites.yml
     ```

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures fail2ban with ban time `3600`, find time `600`, maximum retries `3`, backend `auto`, SSH protection, nginx HTTP authentication protection, nginx request-limit protection, and nginx bot-search protection.
   - Uses `/var/log/auth.log` for SSH and nginx access/error log patterns for nginx jails.
   - Sets the UFW default policy to deny.
   - Allows SSH on `22/tcp`, HTTP on `80/tcp`, and HTTPS on `443/tcp`.
   - Enables UFW non-interactively.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Configures reverse-path filtering, disabled ICMP redirects, disabled source routing, martian packet logging, ignored ICMP echo requests, ignored directed broadcasts, disabled IPv6, TCP SYN cookies, and TCP backlog and retry settings.
   - Reloads `/etc/sysctl.d/99-security.conf` with `sysctl -p` when the sysctl template changes.
   - When enabled, changes `/etc/ssh/sshd_config` to `PermitRootLogin no`.
   - When password authentication is disabled, changes `/etc/ssh/sshd_config` to `PasswordAuthentication no`.
   - Restarts `sshd` only when either SSH hardening setting changes.
   - Resource totals: one package declaration containing two packages, two services (`fail2ban` and `sshd`), two templates, six unconditional or notification-related `execute` resources, and two conditional SSH-hardening `execute` resources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Configures worker user `nginx`, automatic worker processes, PID file `/run/nginx.pid`, `768` worker connections, standard access and error logs, gzip, `/etc/nginx/conf.d/*.conf`, and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures `server_tokens off`, login request rate limiting at `10r/m`, API request rate limiting at `30r/m`, 1K client body and header buffers, 1K maximum body size, `2 1k` large client header buffers, 10-second client body, client header, and send timeouts, TLS `1.2` and `1.3`, a 10m shared SSL session cache, a 10m SSL session timeout, an explicit ECDHE/DHE cipher list, and server cipher preference.
   - Enables and starts nginx. Template changes trigger a delayed nginx reload.
   - Creates `/etc/nginx/secrets` owned by `root:root` with mode `0700`.
   - Loads the encrypted data bag item `nginx_secrets/site` and writes its `token` value to `/etc/nginx/secrets/site_token`, owned by `root:root` with mode `0600`.
   - Creates `/var/www/ci.cluster.local`, owned by `nginx:nginx` with mode `0755`, and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
   - Creates `/var/www/status.cluster.local`, owned by `nginx:nginx` with mode `0755`, and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
   - Creates `/var/www/test.cluster.local`, owned by `nginx:nginx` with mode `0755`, and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
   - Iterations: site content processing runs for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
   - Loads `data_bag_item('nginx_sites', 'ci.cluster.local')`, `data_bag_item('nginx_sites', 'status.cluster.local')`, and `data_bag_item('nginx_sites', 'test.cluster.local')`.
   - Resource totals: one package, two templates, one service, four directories, one sensitive file, and three `cookbook_file` resources.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` owned by `root:root` with mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert` with mode `0710`.
   - Generates a self-signed RSA 2048-bit certificate valid for 365 days for `ci.cluster.local`.
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
   - Generates a self-signed RSA 2048-bit certificate valid for 365 days for `status.cluster.local`.
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
   - Generates a self-signed RSA 2048-bit certificate valid for 365 days for `test.cluster.local`.
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
   - Uses subject values containing `C=US`, `ST=Example`, `L=Example`, `O=Example Org`, `OU=IT`, the site-specific common name, and `emailAddress=admin@example.com`.
   - Sets private keys to mode `0640` and ownership `root:ssl-cert`.
   - Skips certificate generation when both the certificate and key already exist.
   - Each generated certificate triggers a delayed nginx reload.
   - Iterations: certificate generation runs for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both owned by `root:root` with mode `0755`.
   - Iterations: directory creation runs for `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local`.
   - Creates the symlink `/etc/nginx/sites-enabled/ci.cluster.local` targeting `/etc/nginx/sites-available/ci.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local`.
   - Creates the symlink `/etc/nginx/sites-enabled/status.cluster.local` targeting `/etc/nginx/sites-available/status.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local`.
   - Creates the symlink `/etc/nginx/sites-enabled/test.cluster.local` targeting `/etc/nginx/sites-available/test.cluster.local`.
   - Passes `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file` to the site template.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Template, symlink, and default-site removal changes trigger delayed nginx reloads.
   - Iterations: virtual-host configuration runs for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban` is enabled and started.
- `nginx` is enabled and started.
- `sshd` is restarted only when SSH hardening changes and is otherwise defined with action `nothing`.

**Ansible collection/modules likely required**:

- `ansible.builtin.package`
- `ansible.builtin.service`
- `ansible.builtin.template`
- `ansible.builtin.file`
- `ansible.builtin.copy`
- `ansible.builtin.command`
- `ansible.builtin.shell` where shell conditionals are required
- `community.general.ufw`
- `ansible.posix.sysctl`
- `community.crypto.openssl_privatekey`
- `community.crypto.x509_certificate`

## Credentials

**Detection Summary**: 2 sensitive artifact categories detected across 2 recipe/data-bag flows.

**Source provider**:

- Chef encrypted data bag: `nginx_secrets/site`, loaded by `cookbooks/nginx-multisite/recipes/nginx.rb`.
- Internal/local OpenSSL generation: certificates and private keys are generated locally by `cookbooks/nginx-multisite/recipes/ssl.rb`.
- Vault URL: None detected.
- CyberArk integration: None detected.
- HashiCorp Vault integration: None detected.
- AWS Secrets Manager integration: None detected.
- Environment-variable secrets: None detected.
- Hardcoded passwords, API keys, or database credentials: None detected.

### Encrypted nginx site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag `nginx_secrets`, item `site`
- **Usage context**: The decrypted `token` value is written to `/etc/nginx/secrets/site_token`.
- **Destination permissions**: Owner `root`, group `root`, mode `0600`
- **Encrypted keys identified by metadata**: `id`, `token`
- **Ansible migration**: Store the token in Ansible Vault or an AAP credential/secret integration. Do not place it in an ordinary role variable file. Use `no_log: true` when writing the destination file.

### Generated TLS private keys

- **Variable(s)**:
  - `key_file`
  - `node['nginx']['ssl']['private_key_path']`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
  - `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally by OpenSSL; not loaded from a secret manager
- **Usage context**: TLS private keys for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
- **Generated files**:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Permissions**: Directory `/etc/ssl/private` is `root:ssl-cert` mode `0710`; each key is `root:ssl-cert` mode `0640`
- **Certificate type**: Self-signed, RSA 2048, valid for 365 days
- **Ansible migration**: Use `community.crypto.openssl_privatekey` and `community.crypto.x509_certificate`. Protect private-key tasks and output with `no_log: true` where appropriate.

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
- `/etc/nginx/sites-enabled/default` must not exist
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
- SSH port `22`
- Unix socket: none configured

**Templates rendered**:

- `fail2ban.jail.local.erb`: 1 render
- `nginx.conf.erb`: 1 render
- `security.conf.erb`: 1 render
- `sysctl-security.conf.erb`: 1 render
- `site.conf.erb`: 3 renders
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks:

```bash
# Package and service status
dpkg-query -W nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# nginx configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|ssl_protocols|ssl_ciphers|client_max_body_size' \
  /etc/nginx/conf.d/security.conf
test ! -e /etc/nginx/sites-enabled/default

# ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: ci.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates

# status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: status.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates

# test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: test.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates

# Expected site behavior:
# HTTP returns 301 with a Location header pointing to HTTPS.
# HTTPS normally returns 200 OK for the deployed index file.
# Each certificate subject contains the matching site's CN.

# UFW and security validation
ufw status verbose
ufw status numbered
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t

sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog

# Expected values include:
# net.ipv4.conf.default.rp_filter = 1
# net.ipv4.conf.all.rp_filter = 1
# net.ipv4.conf.all.accept_redirects = 0
# net.ipv6.conf.all.disable_ipv6 = 1
# net.ipv4.tcp_syncookies = 1
# net.ipv4.tcp_max_syn_backlog = 2048

# Secret and TLS permissions
stat -c '%U %G %a %n' /etc/nginx/secrets
stat -c '%U %G %a %n' /etc/nginx/secrets/site_token
stat -c '%U %G %a %n' /etc/ssl/private
stat -c '%U %G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U %G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U %G %a %n' /etc/ssl/private/test.cluster.local.key

# Expected permissions:
# /etc/nginx/secrets: root root 700
# /etc/nginx/secrets/site_token: root root 600
# /etc/ssl/private: root ssl-cert 710
# Each private key: root ssl-cert 640
# Do not print the token value.

# Network listening checks
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN

# Expected result: nginx listens on TCP ports 80 and 443.

# Log checks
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