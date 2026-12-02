---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for virtual sites defined in the `nginx_sites` Chef data bag. It installs and configures nginx, fail2ban, UFW, OpenSSL, and system security hardening; creates per-site document roots, index files, virtual-host configurations, optional self-signed TLS certificates, and site symlinks; disables root SSH login and SSH password authentication; and stores an encrypted site token at `/etc/nginx/secrets/site_token`. Site names and document roots are dynamic and must be obtained from the `nginx_sites` data bag before migration. Execution order is security, nginx installation, SSL preparation, and virtual-site configuration.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

The cookbook does not contain literal site names. Runtime instances are the items in the `nginx_sites` data bag. Exact item names and values were not supplied and must be extracted before migration.

Each data-bag item must provide:

- `id`: Site/server name.
- `document_root`: Filesystem directory served by nginx.
- `ssl_enabled`: Boolean controlling TLS generation and HTTPS configuration.

For every runtime site item, configure:

- **`<site_name>`**: nginx virtual host.
  - Location/Path: `<document_root>`
  - Port/Socket: TCP `80`; TCP `443` when `ssl_enabled` is `true`
  - Key Config: HTTP serving, optional HTTP-to-HTTPS redirect, HTTP/2 HTTPS, security headers, gzip, `try_files`, per-site access and error logs
  - Site configuration: `/etc/nginx/sites-available/<site_name>`
  - Enabled link: `/etc/nginx/sites-enabled/<site_name>`
  - Index file: `<document_root>/index.html`
  - Certificate when SSL is enabled: `/etc/ssl/certs/<site_name>.crt`
  - Private key when SSL is enabled: `/etc/ssl/private/<site_name>.key`

### Security instances

- **fail2ban**: Intrusion prevention service.
  - Package: `fail2ban`
  - Service: `fail2ban`
  - Configuration: `/etc/fail2ban/jail.local`
  - State: Enabled and started
  - Jails: `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`

- **ufw**: Host firewall.
  - Package: `ufw`
  - Default incoming policy: Deny
  - Allowed ports: SSH, `80/tcp`, and `443/tcp`
  - State: Enabled

- **sshd**: Hardened SSH service.
  - Configuration: `/etc/ssh/sshd_config`
  - `PermitRootLogin`: `no`
  - `PasswordAuthentication`: `no`
  - Restart behavior: Delayed restart after a changed SSH setting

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

No provider files are used by the execution tree. The analyzed `resources/lineinfile.rb` custom resource is not invoked by any executed recipe and is excluded from the migration file list.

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

The recipes reference dynamic `cookbook_file` sources such as `<site_folder>/index.html`, but no corresponding static files are present in the supplied directory listing. The migration must obtain site content separately or replace the Chef `cookbook_file` behavior with explicit content, templates, archives, or a source repository.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The Ansible role must preserve this order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures fail2ban defaults:
     - Bantime: `3600`
     - Find time: `600`
     - Max retries: `3`
     - Backend: `auto`
   - Configures the `sshd` jail on `ssh` using `/var/log/auth.log`.
   - Configures `nginx-http-auth` on `http,https` using the error log.
   - Configures `nginx-limit-req` on `http,https` using the error log with max retries `10`.
   - Configures `nginx-botsearch` on `http,https` using the access log with max retries `2`.
   - Applies UFW commands in this order:
     1. `ufw --force default deny`
     2. `ufw allow ssh`
     3. `ufw allow http`
     4. `ufw allow https`
     5. `ufw --force enable`
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Configures reverse-path filtering, disables ICMP redirects and source routing, enables martian logging, ignores ICMP echo requests and broadcast pings, disables IPv6, enables TCP SYN cookies, and sets the specified TCP backlog and retry values.
   - Runs `sysctl -p /etc/sysctl.d/99-security.conf` only after the sysctl file changes.
   - Sets `PermitRootLogin no` and `PasswordAuthentication no` in `/etc/ssh/sshd_config` when the corresponding attributes are enabled.
   - Restarts `sshd` through delayed notification after either SSH setting changes.
   - Resource count: `package` 1, `service` 2, `template` 2, and `execute` 8 when both SSH settings are enabled: 5 UFW commands, 1 sysctl reload, and 2 conditional SSH commands.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Configures worker user `nginx`, automatic worker processes, `/run/nginx.pid`, `768` worker connections, standard nginx logs, gzip, `/etc/nginx/mime.types`, `/etc/nginx/conf.d/*.conf`, and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures `server_tokens off`, request-rate zones `login` at `10r/m` and `api` at `30r/m`, request buffer limits, `client_max_body_size 1k`, 10-second client and send timeouts, shared SSL session caching, TLS `1.2` and `1.3`, explicit ECDHE/DHE ciphers, and server cipher preference.
   - Enables and starts the `nginx` service with reload, restart, and status support.
   - Creates `/etc/nginx/secrets` as `root:root` with mode `0700`.
   - Loads the encrypted data-bag item `nginx_secrets/site` and writes `site_secret['token']` to `/etc/nginx/secrets/site_token` as `root:root` with mode `0600`.
   - Reads runtime items from the `nginx_sites` data bag.
   - For every runtime item named by its `id`, derives `site_folder` from the text before the first dot, creates the specified `document_root` as `nginx:nginx` with mode `0755`, and deploys `<document_root>/index.html` from `<site_folder>/index.html` as `nginx:nginx` with mode `0644`.
   - Resource count: `package` 1, `template` 2, `service` 1, one fixed `directory` plus one runtime directory per site, one `file`, and one runtime `cookbook_file` per site.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` as `root:root` with mode `0755`.
   - Creates `/etc/ssl/private` as `root:ssl-cert` with mode `0710`.
   - Uses `/etc/ssl/certs` as the certificate path and `/etc/ssl/private` as the private-key path.
   - For every runtime site whose `ssl_enabled` value is `true`, generates a self-signed RSA 2048-bit certificate valid for 365 days:
     - Certificate: `/etc/ssl/certs/<site_name>.crt`
     - Key: `/etc/ssl/private/<site_name>.key`
     - Subject CN: `<site_name>`
     - Email: `admin@example.com`
     - Key ownership and mode: `root:ssl-cert`, `0640`
   - Skips certificate generation when both certificate and key already exist.
   - Reloads nginx after newly generated certificate or key files.
   - Resource count: `package` 1, `group` 1, `directory` 2, and one certificate-generation `execute` per SSL-enabled site.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` as `root:root` with mode `0755`.
   - Creates `/etc/nginx/sites-enabled` as `root:root` with mode `0755`.
   - For every runtime site, renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>` with mode `0644`.
   - Configures document root, `index.html`, `index.htm`, and `index.php`.
   - Configures security headers, gzip, `try_files`, `.htaccess` denial, `.git` and `.svn` denial, and per-site access and error logs.
   - SSL-enabled sites listen on port `80`, redirect HTTP to HTTPS with status `301`, and listen on `443 ssl http2` with HSTS for `31536000` seconds including subdomains.
   - Non-SSL sites serve HTTP on port `80` without HTTPS or certificate directives.
   - Creates `/etc/nginx/sites-enabled/<site_name>` as a symlink to `/etc/nginx/sites-available/<site_name>`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Reloads nginx after changed site templates, links, or default-site deletion.
   - Resource count: `directory` 2, one runtime `template` per site, one runtime `link` per site, and one `file`.

## Dependencies

**External cookbook dependencies**: None listed.

**System package dependencies**: `fail2ban`, `ufw`, `nginx`, `openssl`, `ca-certificates`

**Service dependencies**: `fail2ban`, `nginx`, `sshd`

**Supported platforms**: Ubuntu `>= 18.04`; CentOS `>= 7.0`

**External Chef data dependencies**:

- Encrypted data bag: `nginx_secrets`, item `site`
- Plain data bag: `nginx_sites`

## Credentials

**Detection Summary**: 1 credential detected across `cookbooks/nginx-multisite/recipes/nginx.rb` and the encrypted Chef data-bag reference.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: None detected
- **Path**: Data bag `nginx_secrets`, item `site`
- **Secret field**: `token`

### Site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Chef encrypted data bag loaded with `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **File permissions**: `root:root`, mode `0600`
- **Migration storage**: Ansible Vault or an AAP credential
- **Migration handling**: Deploy with `no_log: true` and mode `0600`

No Chef Vault, CyberArk, Conjur, AWS Secrets Manager, environment-variable secrets, hardcoded passwords, database credentials, or API keys were detected. TLS private keys are generated locally and must be protected as sensitive files.

## Checks for the Migration

**Files to verify**:

```text
/etc/fail2ban/jail.local
/etc/sysctl.d/99-security.conf
/etc/ssh/sshd_config
/etc/nginx/nginx.conf
/etc/nginx/conf.d/security.conf
/etc/nginx/secrets/site_token
/etc/nginx/sites-available
/etc/nginx/sites-enabled
/etc/nginx/sites-available/<site_name>
/etc/nginx/sites-enabled/<site_name>
<document_root>/index.html
/etc/ssl/certs/<site_name>.crt
/etc/ssl/private/<site_name>.key
/var/log/nginx/access.log
/var/log/nginx/error.log
/var/log/nginx/<site_name>_access.log
/var/log/nginx/<site_name>_error.log
/var/log/auth.log
```

The `<site_name>` and `<document_root>` values must be replaced with the exact values extracted from `nginx_sites`.

**Service endpoints to check**:

- TCP `80`: nginx HTTP
- TCP `443`: nginx HTTPS when at least one site has `ssl_enabled: true`
- Unix socket: None
- Nginx PID file: `/run/nginx.pid`

**Templates rendered**:

- `fail2ban.jail.local.erb`: once to `/etc/fail2ban/jail.local`
- `nginx.conf.erb`: once to `/etc/nginx/nginx.conf`
- `security.conf.erb`: once to `/etc/nginx/conf.d/security.conf`
- `sysctl-security.conf.erb`: once to `/etc/sysctl.d/99-security.conf`
- `site.conf.erb`: once for every runtime `nginx_sites` item, to `/etc/nginx/sites-available/<site_name>`

The exact number of runtime site renders cannot be determined until the `nginx_sites` data bag is supplied.

## Pre-flight checks:

```bash
# Confirm required services are enabled and active
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban
systemctl is-active sshd

# Verify installed packages
dpkg -l nginx fail2ban ufw openssl ca-certificates
# On CentOS/RHEL-compatible systems:
rpm -q nginx fail2ban ufw openssl ca-certificates

# Validate nginx configuration
nginx -t
nginx -T

# Verify nginx base and security configuration
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip on' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Verify firewall policy
ufw status verbose
ufw status numbered

# Verify SSH hardening
grep -E '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config

# Verify kernel settings
sysctl -p /etc/sysctl.d/99-security.conf
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# Verify fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
grep -E '^\[(sshd|nginx-http-auth|nginx-limit-req|nginx-botsearch)\]' \
  /etc/fail2ban/jail.local

# Verify the encrypted site token without printing its contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token

# Verify listening ports
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
```

Run the following named checks separately for every exact site item extracted from `nginx_sites`:

```bash
# Replace these placeholders with the exact data-bag values.
site_name='<site_name>'
document_root='<document_root>'
ssl_enabled='<ssl_enabled>'

# Verify the document root and index file
test -d "$document_root"
test -f "$document_root/index.html"

# Verify the available and enabled site configuration
test -f "/etc/nginx/sites-available/$site_name"
test -L "/etc/nginx/sites-enabled/$site_name"
readlink -f "/etc/nginx/sites-enabled/$site_name"

# Verify site directives
grep -E 'listen|server_name|root|ssl_certificate|ssl_certificate_key|access_log|error_log' \
  "/etc/nginx/sites-available/$site_name"

# Verify the site's logs
tail -n 50 "/var/log/nginx/${site_name}_access.log"
tail -n 50 "/var/log/nginx/${site_name}_error.log"

# Verify HTTP behavior
curl -I -H "Host: $site_name" http://127.0.0.1/
```

For an SSL-enabled site, additionally run:

```bash
test -f "/etc/ssl/certs/${site_name}.crt"
test -f "/etc/ssl/private/${site_name}.key"
openssl x509 -in "/etc/ssl/certs/${site_name}.crt" -noout -subject -dates
stat -c '%U:%G %a %n' "/etc/ssl/private/${site_name}.key"

curl -k -I --resolve "${site_name}:443:127.0.0.1" \
  "https://${site_name}/"
```

Expected SSL results:

- `/etc/ssl/private/<site_name>.key` is owned by `root:ssl-cert` with mode `640`.
- The certificate is self-signed, RSA 2048-bit, and valid for approximately 365 days.
- HTTP returns `301`.
- The redirect points to `https://<site_name>/`.
- HTTPS returns a successful response when the index file exists.
- HTTPS includes HSTS, `X-Frame-Options`, and `X-Content-Type-Options`.

For a non-SSL site, expected results are:

- HTTP serves the site directly.
- No active HTTPS certificate directives are present.
- No HTTPS redirect is configured.

Verify logs and service activity:

```bash
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/auth.log
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
grep -E ' emerg | alert | crit | error ' /var/log/nginx/error.log
```

