---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures an nginx web server with data-bag-defined virtual hosts, optional self-signed TLS certificates, static site content, security headers, rate limits, fail2ban, UFW rules, SSH hardening, and kernel network-security settings. Execution order is `security` → `nginx` → `ssl` → `sites`. The supplied analysis does not contain the `nginx_sites` item names or the source mechanism for `site_secret`; these values must be supplied and confirmed before the migration can be fully parameterized.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **nginx**
  - Purpose: Main web server and virtual-host service
  - Location/Path: `/etc/nginx`
  - Port/Socket: TCP `80`; TCP `443` when SSL-enabled sites exist
  - Key Config: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-enabled/*`

- **fail2ban**
  - Purpose: Intrusion prevention for SSH and nginx
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: Monitors SSH, HTTP, and HTTPS logs
  - Key Config: Enabled and started; jails include `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`

- **ufw**
  - Purpose: Host firewall
  - Location/Path: UFW system configuration
  - Port/Socket: Allows SSH, HTTP, and HTTPS
  - Key Config: Default incoming policy is deny; firewall is enabled

- **sshd**
  - Purpose: SSH access service
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: SSH service port
  - Key Config: Root login disabled and password authentication disabled by default

- **SSL certificate and key directories**
  - Purpose: TLS assets for SSL-enabled nginx sites
  - Location/Path: `/etc/ssl/certs`, `/etc/ssl/private`
  - Port/Socket: Used by TCP `443`
  - Key Config: Certificates are self-signed RSA 2048-bit certificates valid for 365 days; private keys use mode `0640` and group `ssl-cert`

- **nginx sites**
  - Purpose: Data-bag-defined virtual hosts and document roots
  - Location/Path: Site-specific `document_root` values supplied through `nginx_sites`
  - Port/Socket: TCP `80`; TCP `443` when `ssl_enabled` is true
  - Key Config: Exact site names, document roots, SSL flags, and `site_folder` values were not supplied. Required paths are:
    - Certificate: `/etc/ssl/certs/<site_name>.crt`
    - Private key: `/etc/ssl/private/<site_name>.key`
    - Available site: `/etc/nginx/sites-available/<site_name>`
    - Enabled site: `/etc/nginx/sites-enabled/<site_name>`
    - Access log: `/var/log/nginx/<site_name>_access.log`
    - Error log: `/var/log/nginx/<site_name>_error.log`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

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

No provider file is used by the execution tree. The analyzed `resources/lineinfile.rb` custom resource is not invoked by any listed recipe.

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

No static file under `files/default` or `files` is shown. The `cookbook_file` resource references a dynamic source such as `<site_folder>/index.html`, but no corresponding static file path is present in the directory listing.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Entry recipe that includes `security.rb`, `nginx.rb`, `ssl.rb`, and `sites.rb` in that order.
   - Ansible must preserve this order through ordered task-file imports.
   - Resources: four `include_recipe` declarations.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails.
   - Applies UFW default-deny policy.
   - Allows SSH, HTTP, and HTTPS.
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Defines `sysctl -p /etc/sysctl.d/99-security.conf` with action `nothing`; no reload notification is shown.
   - Disables root login when `disable_root` is true.
   - Disables password authentication when `password_auth == false`; the supplied plan identifies this as the default branch, but the attribute file contents require confirmation.
   - Declares `sshd` with action `nothing`; no restart or reload is shown.
   - Referenced security defaults require confirmation from `attributes/default.rb`:
     - `security.fail2ban.enabled`
     - `security.ufw.enabled`
     - `security.ssh.disable_root`
     - `security.ssh.password_auth`

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with mode `0700`.
   - Writes `site_secret['token']` to `/etc/nginx/secrets/site_token`; the source mechanism, ownership, and mode must be confirmed because the supplied execution tree does not establish them.
   - Reads site definitions from the `nginx_sites` data bag.
   - For every site item supplied to Ansible, creates its configured `document_root`.
   - Deploys `<site_folder>/index.html` to `<document_root>/index.html` with mode `0644`.
   - Exact `nginx_sites` item names and attributes were not supplied; no site-specific iteration can be expanded until those names are provided.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-cert`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with mode `0755`.
   - Creates `/etc/ssl/private` with mode `0710` and group `ssl-cert`.
   - Reads site definitions from the `nginx_sites` data bag.
   - Skips items whose `ssl_enabled` value is false.
   - For each explicitly supplied SSL-enabled site item, generates:
     - `/etc/ssl/certs/<site_name>.crt`
     - `/etc/ssl/private/<site_name>.key`
   - Uses a self-signed X.509 certificate, RSA `2048`-bit key, `365`-day validity, and no passphrase.
   - Uses the subject `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com`.
   - Applies mode `0640` and owner/group `root:ssl-cert` to private keys.
   - Certificate and private-key path attributes reference `node['nginx']['ssl']['certificate_path']` and `node['nginx']['ssl']['private_key_path']`; their defaults require confirmation from `attributes/default.rb`.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with mode `0755`.
   - Reads site definitions from the `nginx_sites` data bag.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>` with mode `0644`.
   - Supplies `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file` template variables.
   - Creates `/etc/nginx/sites-enabled/<site_name>` symlinks to the corresponding files in `/etc/nginx/sites-available`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - SSL-enabled site configurations listen on port `80`, redirect HTTP to HTTPS with status `301`, and listen on port `443` with HTTP/2.
   - Non-SSL site configurations listen on port `80` without an HTTPS server block.
   - Site configurations include static-file handling, security headers, gzip, `try_files`, `.htaccess` denial, `.git` and `.svn` denial, and site-specific access and error logs.
   - The supplied execution tree shows no nginx reload notification after configuration, certificate, or symlink changes.
   - Exact site names and SSL-enabled items are unavailable and must be supplied before site-specific tasks can be generated.

## Dependencies

**External cookbook dependencies**: None listed.

**System package dependencies**:
- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-cert`

The `ca-cert` package name must be verified on each target distribution because package naming may differ between Ubuntu and CentOS.

**Service dependencies**:
- `fail2ban`
- `nginx`
- `sshd`

The `sshd` service is declared with action `nothing`; no explicit restart or reload is shown.

## Credentials

**Detection Summary**: 1 sensitive value detected, plus locally generated TLS private keys. The `nginx_sites` data bag is configuration input and may contain sensitive deployment details.

**Source**:
  - **Provider**: No external secret provider detected. `site_secret` source mechanism is unknown from the supplied analysis.
  - **URL**: Not applicable
  - **Path**: Chef recipe references `site_secret['token']`; exact lookup path is not shown.

### Site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Unknown; the execution tree does not identify how `site_secret` is populated.
- **Usage context**: Written to `/etc/nginx/secrets/site_token`.
- **Required migration storage**: Ansible Vault or an external secret manager.
- **Required handling**: Do not place the literal token in ordinary variables; deploy it with the verified file mode and ownership from the source resource analysis.

### TLS private keys

- **Variable(s)**: `/etc/ssl/private/<site_name>.key`, `key_file`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally with `openssl`; no external secret provider detected.
- **Usage context**: HTTPS private keys for SSL-enabled nginx sites.
- **Permissions**: Mode `0640`, owner `root`, group `ssl-cert`.
- **Generation**: RSA 2048-bit, self-signed, valid for 365 days.

### nginx site definitions

- **Variable(s)**: `data_bag('nginx_sites')`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
  - `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Chef data bag.
- **Usage context**: Supplies site names, document roots, SSL enablement, and static-content source paths.
- **Sensitive status**: Configuration data; review before migration because it controls certificate and web-root deployment.

**Secret providers detected**:
- HashiCorp Vault: not detected
- CyberArk/Conjur: not detected
- AWS Secrets Manager: not detected
- Chef Vault: not detected
- Encrypted data bag: not explicitly detected
- Hardcoded credentials: no password or API key detected
- Environment-variable secrets: not detected
- Database credentials: not detected

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` must be absent
- `/etc/ssl/certs`
- `/etc/ssl/private`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/<site_name>_access.log`
- `/var/log/nginx/<site_name>_error.log`
- `/etc/ssl/certs/<site_name>.crt` for SSL-enabled site items
- `/etc/ssl/private/<site_name>.key` for SSL-enabled site items
- `<document_root>/index.html` for supplied site items

The `<site_name>` and `<document_root>` placeholders must be replaced with the exact values supplied in Ansible variables.

**Service endpoints to check**:
- HTTP: TCP port `80`
- HTTPS: TCP port `443` when at least one supplied site has `ssl_enabled: true`
- SSH: UFW `ssh` rule
- Unix sockets: None configured

**Templates rendered**:
- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: once
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: once
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: once
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: once
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: once per supplied `nginx_sites` item

## Pre-flight checks:

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-cert 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-cert

# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# nginx configuration validation
nginx -t
nginx -T

# Main nginx configuration
grep -E '^(user|worker_processes|pid)' /etc/nginx/nginx.conf
grep -E 'worker_connections|keepalive_timeout|include /etc/nginx/sites-enabled' \
  /etc/nginx/nginx.conf

# nginx security configuration
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Firewall and kernel security
ufw status verbose
ufw status numbered
sysctl -p /etc/sysctl.d/99-security.conf
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# SSH hardening
grep -E '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config

# fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
cat /etc/fail2ban/jail.local

# Secret file; expected values must be confirmed from the source resource
stat -c '%a %U:%G %n' /etc/nginx/secrets/site_token

# nginx site directories
ls -ld /etc/nginx/sites-available
ls -ld /etc/nginx/sites-enabled
test ! -e /etc/nginx/sites-enabled/default

# Replace these placeholders with every exact supplied site item
SITE_NAME="<site_name>"
DOCUMENT_ROOT="<document_root>"

test -d "$DOCUMENT_ROOT"
test -f "$DOCUMENT_ROOT/index.html"
test -f "/etc/nginx/sites-available/$SITE_NAME"
test -L "/etc/nginx/sites-enabled/$SITE_NAME"
readlink -f "/etc/nginx/sites-enabled/$SITE_NAME"
nginx -T | grep -A 20 -B 5 "server_name $SITE_NAME"

# HTTP endpoint
curl -I -H "Host: $SITE_NAME" http://127.0.0.1/

# HTTPS endpoint and certificate; run when ssl_enabled is true
curl -k -I --resolve "$SITE_NAME:443:127.0.0.1" "https://$SITE_NAME/"
openssl x509 -in "/etc/ssl/certs/$SITE_NAME.crt" -noout -subject -dates
stat -c '%a %U:%G %n' "/etc/ssl/private/$SITE_NAME.key"

# HTTPS redirect; run when ssl_enabled is true
curl -I -H "Host: $SITE_NAME" http://127.0.0.1/

# Site-specific logs
ls -l "/var/log/nginx/${SITE_NAME}_access.log"
ls -l "/var/log/nginx/${SITE_NAME}_error.log"
tail -n 50 "/var/log/nginx/${SITE_NAME}_access.log"
tail -n 50 "/var/log/nginx/${SITE_NAME}_error.log"

# Global nginx logs
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log

# Listening ports
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'

# Process and service state
ps aux | grep '[n]ginx'
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban
```

Expected results include a successful `nginx -t`, active and enabled nginx and fail2ban services, port `80` listening, port `443` listening when SSL-enabled site data exists, absence of the default site, valid site configurations and symlinks, correct certificate and private-key permissions, UFW deny-incoming policy with SSH/HTTP/HTTPS exceptions, and the configured SSH hardening values.