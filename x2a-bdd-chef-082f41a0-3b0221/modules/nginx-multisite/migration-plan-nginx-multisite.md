---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures Nginx with three SSL-enabled virtual sites—`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs and starts Nginx, Fail2ban, UFW, OpenSSL, and CA certificates; configures HTTP-to-HTTPS redirects, self-signed certificates, static document roots, security hardening, and site activation; and stores an encrypted site token at `/etc/nginx/secrets/site_token`. The migration must preserve the three named sites, generated TLS material, firewall and SSH hardening, Fail2ban jails, sysctl settings, and encrypted-secret handling.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled static Nginx site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80` redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Nginx configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - SSL enabled: `true`

- **status.cluster.local**: SSL-enabled static Nginx site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80` redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Nginx configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - SSL enabled: `true`

- **test.cluster.local**: SSL-enabled static Nginx site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80` redirected to HTTPS; HTTPS `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Nginx configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - SSL enabled: `true`

**Security namespaces**:

- **fail2ban**
  - Enabled: `true`
  - Service: `fail2ban`
- **ufw**
  - Enabled: `true`
  - Default policy: deny
  - Allowed services: SSH, HTTP, HTTPS
- **ssh**
  - Disable root login: `true`
  - Password authentication: `false`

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

No provider files are used by the execution tree. The structurally detected `resources/lineinfile.rb` custom resource is not invoked by the reachable recipe flow and is excluded.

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

No static file path under `files/` is present in the supplied cookbook directory listing. The recipes use three dynamic `cookbook_file` resources for `index.html`; each source path is constructed from the site folder and must be resolved or supplied in the Ansible role.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **Default recipe** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Resource: four `include_recipe` declarations.

2. **Security hardening** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs packages `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures global ban time `3600`, find time `600`, maximum retries `3`, backend `auto`, and the jails `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`.
   - Configures UFW with default deny and allows SSH, HTTP, and HTTPS before enabling it.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Configures reverse-path filtering, ICMP and source-routing protections, martian logging, IPv6 disabling, TCP SYN cookies, backlog settings, and SYN retry settings.
   - Defines `execute[reload_sysctl]` with action `nothing`; no trigger is shown in the execution tree.
   - Disables root SSH login and password authentication using the configured `sshd_config` edits.
   - Defines `service[sshd]` with action `nothing`; no restart or reload notification is shown.
   - Resources: `package` (2), `service` (2), `template` (2), `execute` (8).

3. **Nginx installation and global configuration** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs package `nginx`.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Configures user `nginx`, automatic worker processes, PID `/run/nginx.pid`, worker connections `768`, standard access and error logs, gzip, MIME types, `/etc/nginx/conf.d/*.conf`, and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Configures disabled server tokens, login and API rate limits, small request buffers, a `1k` maximum request body, ten-second client and send timeouts, TLS 1.2/1.3, the configured cipher list, a `10m` shared SSL session cache, and a `10m` SSL session timeout.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` with mode `0700`.
   - Retrieves encrypted data bag item `nginx_secrets/site`, including the catalogued fields `id` and `token`.
   - Writes the retrieved token to `/etc/nginx/secrets/site_token` with mode `0600`. Ownership is not asserted because no root group resource was verified.
   - Creates document roots and deploys dynamic `index.html` files:
     - `ci.cluster.local`: `/var/www/ci.cluster.local/index.html`, source `#{site_folder}/index.html`.
     - `status.cluster.local`: `/var/www/status.cluster.local/index.html`, source `#{site_folder}/index.html`.
     - `test.cluster.local`: `/var/www/test.cluster.local/index.html`, source `#{site_folder}/index.html`.
   - Creates each document root with mode `0755` and each deployed `index.html` with mode `0644`.
   - Resources: `package` (1), `template` (2), `service` (1), `directory` (4), `file` (1), `cookbook_file` (3).

4. **SSL package, directories, and certificate generation** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs packages `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with mode `0755`.
   - Creates `/etc/ssl/private` with mode `0710` and group `ssl-cert`.
   - Generates self-signed RSA 2048-bit certificates without passphrases, valid for `365` days:
     - `ci.cluster.local`: certificate `/etc/ssl/certs/ci.cluster.local.crt`, key `/etc/ssl/private/ci.cluster.local.key`, subject CN `ci.cluster.local`.
     - `status.cluster.local`: certificate `/etc/ssl/certs/status.cluster.local.crt`, key `/etc/ssl/private/status.cluster.local.key`, subject CN `status.cluster.local`.
     - `test.cluster.local`: certificate `/etc/ssl/certs/test.cluster.local.crt`, key `/etc/ssl/private/test.cluster.local.key`, subject CN `test.cluster.local`.
   - Sets each private key to mode `0640` and ownership `root:ssl-cert`.
   - Uses the fixed non-secret certificate identity `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com`.
   - Iterations: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`.
   - Resources: `package` (1), `group` (1), `directory` (2), `execute` (3).

5. **Virtual host configuration and site activation** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both with mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` and creates the matching enabled link:
     - `ci.cluster.local`: configuration `/etc/nginx/sites-available/ci.cluster.local`, link `/etc/nginx/sites-enabled/ci.cluster.local`, root `/var/www/ci.cluster.local`, certificate and key paths for `ci.cluster.local`.
     - `status.cluster.local`: configuration `/etc/nginx/sites-available/status.cluster.local`, link `/etc/nginx/sites-enabled/status.cluster.local`, root `/var/www/status.cluster.local`, certificate and key paths for `status.cluster.local`.
     - `test.cluster.local`: configuration `/etc/nginx/sites-available/test.cluster.local`, link `/etc/nginx/sites-enabled/test.cluster.local`, root `/var/www/test.cluster.local`, certificate and key paths for `test.cluster.local`.
   - Configures HTTP port `80` listeners with HTTPS redirects and HTTP/2 SSL port `443` listeners.
   - Configures site roots, index files, TLS 1.2/1.3, HSTS, security headers, gzip, `try_files`, denied `.ht`, `.git`, and `.svn` paths, and site-specific access and error logs.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Iterations: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`.
   - Resources: `directory` (2), `template` (3), `link` (3), `file` (1).

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**: `fail2ban`, `ufw`, `nginx`, `openssl`, `ca-certificates`

**Service dependencies**:
- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: referenced with action `nothing`; no restart or reload is shown

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

The Ansible implementation must account for platform-specific package names, firewall tooling, service names, and SSH configuration paths.

## Credentials

**Detection Summary**: One retrieved secret value detected across one consuming recipe and one encrypted data bag item. Three TLS private keys are generated locally during execution.

**Source**:
  - **Provider**: Chef encrypted data bag
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`
  - **Referenced fields**: `id`, `token`
  - **Repository catalog classification**: encrypted

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Encrypted data bag lookup: `nginx_secrets/site`
  - Secret field access: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - File mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb` — retrieves the encrypted data bag item and writes the token file
  - `data_bags/nginx_secrets/site.json` — encrypted data bag metadata containing the `id` and `token` fields
- **Current storage**: Chef encrypted data bag, written to `/etc/nginx/secrets/site_token`
- **Usage context**: Local Nginx site or application consumption
- **Ansible migration**: Store the token in Ansible Vault or an external secret-management integration. Do not place it in ordinary role variables, templates, command output, or logs.

### TLS private keys

- **Variable(s)**: Dynamic key paths:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Inputs**:
  - Local certificate-generation command
  - Site-specific `key_file` paths consumed by the virtual host template
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb` — generates the keys locally
  - `cookbooks/nginx-multisite/recipes/sites.rb` — supplies key paths to the virtual host templates
  - `cookbooks/nginx-multisite/templates/default/site.conf.erb` — emits the TLS key directives
- **Current storage**: Generated locally by OpenSSL; not operator-supplied or externally retrieved
- **Usage context**: Nginx TLS private keys
- **Ansible migration**: Generate the keys and self-signed certificates locally with `community.crypto` or an equivalent controlled implementation. Preserve key mode `0640`, ownership `root:ssl-cert`, and private directory mode `0710`.

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`

**Directories to verify**:
- `/etc/nginx/secrets`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/var/www/ci.cluster.local`
- `/var/www/status.cluster.local`
- `/var/www/test.cluster.local`
- `/etc/ssl/certs`
- `/etc/ssl/private`

**Service endpoints to check**:
- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`

**Unix sockets**: None configured or referenced.

**Nginx logs to verify**:
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`

**Templates rendered**:
- `fail2ban.jail.local.erb` — once
- `nginx.conf.erb` — once
- `security.conf.erb` — once
- `sysctl-security.conf.erb` — once
- `site.conf.erb` — three times: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`

## Pre-flight checks:
```bash
# Package and service checks
nginx -v
openssl version
fail2ban-client --version
ufw status verbose
systemctl status nginx
systemctl status fail2ban

# Nginx configuration
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# HTTP redirect checks
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/

# HTTPS checks with self-signed certificates
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Certificate and key checks
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
openssl rsa -in /etc/ssl/private/ci.cluster.local.key -check -noout
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
openssl rsa -in /etc/ssl/private/status.cluster.local.key -check -noout
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates
openssl rsa -in /etc/ssl/private/test.cluster.local.key -check -noout

# Verify private-key permissions without printing key contents
stat -c '%a %U:%G %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%a %U:%G %n' /etc/ssl/private/status.cluster.local.key
stat -c '%a %U:%G %n' /etc/ssl/private/test.cluster.local.key

# Static content and enabled links
test -f /var/www/ci.cluster.local/index.html
test -f /var/www/status.cluster.local/index.html
test -f /var/www/test.cluster.local/index.html
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test ! -e /etc/nginx/sites-enabled/default

# Secret-file metadata only; do not print contents
stat -c '%a %U:%G %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token

# Firewall
ufw status numbered

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# SSH hardening
sshd -t
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config
systemctl status sshd || systemctl status ssh

# Sysctl hardening
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv4.conf.all.send_redirects
sysctl net.ipv4.conf.all.accept_source_route
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog

# Network listeners
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'

# Logs
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
```

Expected validation results:

- HTTP requests for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` return HTTP `301` redirects to their HTTPS URLs.
- HTTPS requests return the expected static-site response and the matching site certificate.
- Certificates have the correct site-specific CNs and each RSA key passes validation.
- Each private key is mode `0640` and owned by `root:ssl-cert`.
- All three `index.html` files exist.
- Each enabled-site link points to its corresponding file in `sites-available`.
- `/etc/nginx/sites-enabled/default` does not exist.
- The token file is non-empty and mode `0600`; its contents must not be printed.
- UFW defaults to deny and permits SSH, HTTP, and HTTPS.
- All four configured Fail2ban jails are present.
- SSH configuration disables root login and password authentication.
- Sysctl values include `rp_filter=1`, `accept_redirects=0`, `send_redirects=0`, `accept_source_route=0`, `icmp_echo_ignore_all=1`, `disable_ipv6=1`, `tcp_syncookies=1`, and `tcp_max_syn_backlog=2048`.
- Nginx listens on TCP ports `80` and `443` and writes requests to the global and site-specific logs.