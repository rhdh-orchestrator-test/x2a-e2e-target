---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` configures an nginx web server with security hardening, fail2ban, UFW, SSH settings, optional self-signed SSL certificates, and dynamically generated virtual hosts. The execution order is `security`, `nginx`, `ssl`, and `sites`. Site item names and site-specific values are read from the `nginx_sites` Chef data bag, but no actual data-bag item names were supplied. The migration must obtain those names and values before creating the Ansible site inventory.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

No exact nginx site instance names were provided by the analyzed cookbook. Site instances must be populated from the `nginx_sites` data bag before migration.

Expected variable structure:

```yaml
nginx_sites:
  - name: <actual_site_name>
    document_root: <actual_document_root>
    ssl_enabled: <true_or_false>
```

The example values above are placeholders and must not be treated as configured instances.

For every actual site item, the migration must define:

- **Site name**: Used as the nginx `server_name`, site configuration filename, enabled-site link, certificate filename, and log filename.
- **Document root**: Created as a directory and used as the nginx `root`.
- **SSL enabled**: Controls whether the HTTPS server block and self-signed certificate are created.
- **Certificate path**: `/etc/ssl/certs/<site_name>.crt`
- **Private key path**: `/etc/ssl/private/<site_name>.key`

### Security services

- **fail2ban**: Installed, enabled, and started. Configuration destination: `/etc/fail2ban/jail.local`.
- **ufw**: Installed and configured with a default-deny policy. SSH, HTTP, and HTTPS are allowed.
- **sshd**: Referenced for conditional SSH hardening. The Chef resource has action `nothing`; no automatic restart or reload is shown.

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

No provider files are used by the execution tree.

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

No static files under `files/default` or `files` are listed in the analyzed cookbook. The dynamic `cookbook_file` source for site `index.html` files is not identified in the supplied execution tree.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The Ansible role must preserve this dependency order.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs the `fail2ban` and `ufw` packages.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Applies UFW commands for default deny, SSH access, HTTP access, HTTPS access, and firewall enablement.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Defines the `reload_sysctl` execute resource with action `nothing`; no notification or subscription invoking it is shown.
   - Conditionally disables root SSH login when `node['security']['ssh']['disable_root']` is true.
   - Conditionally disables SSH password authentication when `node['security']['ssh']['password_auth'] == false`.
   - Defines the `sshd` service resource with action `nothing`.
   - Resource summary: 13 resources total, including **8 execute resources**, 2 service resources, 2 template resources, and 1 package resource.
   - The following settings appear in the original plan but require verification against the source files because template and attribute contents were not included in the supplied analysis:
     - fail2ban jail definitions and thresholds.
     - sysctl values.
     - SSH attribute defaults.
     - UFW enablement behavior.
     - File and template modes.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets`.
   - Creates `/etc/nginx/secrets/site_token`.
   - Processes the site collection from the `nginx_sites` data bag:
     - Creates the configured document root.
     - Deploys the corresponding `index.html` using the dynamic `cookbook_file` resource.
   - The supplied analysis does not expose the site item names, token content, token lookup source, template contents, or all resource modes. These values require source verification before migration.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs`.
   - Creates `/etc/ssl/private`.
   - Reads the `nginx_sites` collection and processes only items with `ssl_enabled` set to true.
   - Generates a certificate and private key using the site name:
     - Certificate: `/etc/ssl/certs/<site_name>.crt`
     - Private key: `/etc/ssl/private/<site_name>.key`
   - The original plan describes a self-signed RSA certificate, key ownership, permissions, validity, and subject fields. These details must be confirmed against the complete `ssl.rb` source before being treated as authoritative.
   - Certificate generation must be idempotent in Ansible and must not regenerate an existing valid certificate on every run.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available`.
   - Creates `/etc/nginx/sites-enabled`.
   - Processes each actual item obtained from `nginx_sites`:
     - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>`.
     - Supplies the site name, document root, SSL flag, certificate path, and private-key path as template variables.
     - Creates `/etc/nginx/sites-enabled/<site_name>` as a link to the available-site configuration.
   - Removes `/etc/nginx/sites-enabled/default`.
   - The supplied analysis does not provide actual site names or complete template contents. The HTTP/HTTPS behavior, security headers, rate limits, TLS directives, log paths, and file modes require source-template verification.

### Site loop expansion status

The analyzed execution tree does not include any actual `nginx_sites` data-bag item names. Consequently, no site-specific loop can be safely expanded into named instances. The migration must first export the data-bag items and then create one explicit variable entry and one corresponding task expansion per actual item.

## Dependencies

**External cookbook dependencies**: None are identified in the supplied execution tree. Cookbook metadata was not included, so this must be confirmed against cookbook metadata.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started.
- `nginx`: enabled and started.
- `sshd`: referenced for hardening; no restart or reload action is shown.

**Firewall allowances**:

- SSH
- HTTP
- HTTPS

**Operating-system support**: Ubuntu `>= 18.04` and CentOS `>= 7.0` were stated in the original plan but are not verified by the supplied metadata analysis.

## Credentials

**Detection Summary**: Two credential categories were claimed in the original plan, but the supplied execution analysis does not include credential-detection output. The categories and storage details require verification against the recipe and data-bag sources.

**Source**:

- **Provider**: Claimed internal Chef data-bag value for the site token and locally generated private keys; provider details are not fully exposed by the supplied analysis.
- **URL**: None identified.
- **Path**:
  - Site token destination: `/etc/nginx/secrets/site_token`
  - Private keys: `/etc/ssl/private/<site_name>.key`

### Nginx site token

- **Variable**: Claimed as `site_secret['token']`; exact variable and lookup source require verification.
- **Source file**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Claimed Chef data-bag-derived value; not established by the supplied execution tree.
- **Usage context**: Written to `/etc/nginx/secrets/site_token`.
- **Required mode**: `0600`, subject to source verification.
- **Migration storage**: Ansible Vault, AAP credentials, or an approved external secret manager.
- **Migration requirement**: Do not store the plaintext token in role defaults or committed public variables.

### SSL private keys

- **Variable/path pattern**: `/etc/ssl/private/<site_name>.key`
- **Source file**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Claimed locally generated by OpenSSL; source command requires verification.
- **Usage context**: TLS private key for sites with `ssl_enabled: true`.
- **Claimed permissions**: `root:ssl-cert`, mode `0640`; directory and key details require source verification.
- **Migration storage**: Ansible Vault or a secure certificate-management process when supplied externally. Locally generated keys must not be logged and must be protected with the verified ownership and mode.

### Certificate subject values

The original plan claims the following non-secret certificate values:

- Country: `US`
- State: `Example`
- Locality: `Example`
- Organization: `Example Org`
- Organizational unit: `IT`
- Email: `admin@example.com`
- Common name: dynamic site name

These values require confirmation against the complete SSL-generation command.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` must be absent
- `/etc/nginx/sites-available/<actual_site_name>`
- `/etc/nginx/sites-enabled/<actual_site_name>`
- `<actual_document_root>/index.html`
- `/var/log/nginx/<actual_site_name>_access.log`
- `/var/log/nginx/<actual_site_name>_error.log`
- `/etc/ssl/certs/<actual_site_name>.crt` for SSL-enabled sites
- `/etc/ssl/private/<actual_site_name>.key` for SSL-enabled sites
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`

**Service endpoints to check**:

- HTTP: TCP port `80`
- HTTPS: TCP port `443` for every site with `ssl_enabled: true`
- SSH: UFW service allowance
- Unix sockets: none identified

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: once.
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: once.
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: once.
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: once.
- `site.conf.erb` → `/etc/nginx/sites-available/<actual_site_name>`: once per actual `nginx_sites` item.

The exact number of site-template renders cannot be calculated until the data-bag item names are obtained.

## Pre-flight checks

Run the following checks after the Ansible migration:

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service status
systemctl status nginx
systemctl status fail2ban
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban

# Configuration validation
nginx -t

# Firewall validation
ufw status verbose
ufw status numbered

# SSH hardening validation
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config

# Kernel configuration validation
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv6.conf.all.disable_ipv6
grep -E 'rp_filter|accept_redirects|accept_source_route|tcp_syncookies|disable_ipv6' \
  /etc/sysctl.d/99-security.conf

# Listening ports
ss -tlnp | grep -E ':(80|443)\b'

# fail2ban validation
fail2ban-client status
journalctl -u fail2ban --no-pager -n 50

# nginx log validation
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
```

After the actual site names and document roots are obtained, run these checks separately for every named site:

```bash
SITE_NAME="<actual_site_name>"
DOCUMENT_ROOT="<actual_document_root>"

# Site files and content
test -d "$DOCUMENT_ROOT"
test -f "$DOCUMENT_ROOT/index.html"
test -f "/etc/nginx/sites-available/$SITE_NAME"
test -L "/etc/nginx/sites-enabled/$SITE_NAME"
test "$(readlink -f "/etc/nginx/sites-enabled/$SITE_NAME")" = \
  "/etc/nginx/sites-available/$SITE_NAME"

# Site configuration
grep -E "server_name $SITE_NAME|root $DOCUMENT_ROOT|listen 80" \
  "/etc/nginx/sites-available/$SITE_NAME"

# Site logs
test -f "/var/log/nginx/${SITE_NAME}_access.log"
test -f "/var/log/nginx/${SITE_NAME}_error.log"

# HTTP endpoint and content
curl -I -H "Host: $SITE_NAME" "http://127.0.0.1/"
curl -s -H "Host: $SITE_NAME" "http://127.0.0.1/" | head

# Security headers
curl -s -D - -o /dev/null -H "Host: $SITE_NAME" "http://127.0.0.1/" | \
  grep -E 'X-Frame-Options|X-Content-Type-Options|Referrer-Policy|Content-Security-Policy'
```

For every named site with `ssl_enabled: true`, run:

```bash
SITE_NAME="<actual_ssl_site_name>"

# Certificate and key
test -f "/etc/ssl/certs/${SITE_NAME}.crt"
test -f "/etc/ssl/private/${SITE_NAME}.key"

# Certificate validation
openssl x509 -in "/etc/ssl/certs/${SITE_NAME}.crt" -noout \
  -subject -issuer -dates
openssl x509 -in "/etc/ssl/certs/${SITE_NAME}.crt" \
  -noout -checkend 2592000

# Key validation
stat -c '%U:%G %a %n' "/etc/ssl/private/${SITE_NAME}.key"

# HTTPS configuration
grep -E 'listen 443|ssl_certificate|ssl_certificate_key|ssl_protocols' \
  "/etc/nginx/sites-available/${SITE_NAME}"

# HTTPS endpoint
curl -k -I -H "Host: $SITE_NAME" "https://127.0.0.1/"

# HTTP-to-HTTPS redirect
curl -s -o /dev/null -D - -H "Host: $SITE_NAME" "http://127.0.0.1/" | \
  grep -E 'HTTP/|Location: https://'

# TLS handshake
openssl s_client -connect "127.0.0.1:443" \
  -servername "$SITE_NAME" </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -dates
```

For every named site with `ssl_enabled: false`, run:

```bash
SITE_NAME="<actual_non_ssl_site_name>"

grep -E "listen 80|server_name $SITE_NAME" \
  "/etc/nginx/sites-available/$SITE_NAME"

curl -I -H "Host: $SITE_NAME" "http://127.0.0.1/"
curl -s -H "Host: $SITE_NAME" "http://127.0.0.1/" | head
```

Before deployment is considered complete, verify the actual `nginx_sites` data-bag item names, document roots, SSL flags, site-token lookup, template directives, attribute defaults, resource modes, package metadata, and credential sources against the complete Chef source.