---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook provisions an Nginx web server with data-bag-driven virtual sites, UFW rules for SSH/HTTP/HTTPS, Fail2ban, kernel security settings, SSH hardening, document roots, static index files, generated self-signed certificates, and per-site Nginx configurations. The default recipe executes `security`, `nginx`, `ssl`, and `sites` in that order. The `nginx_sites` data-bag item names and values are not present in the supplied analysis and must be exported before the migration can produce named site entries or complete per-site tasks.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **nginx**
  - Purpose: Web server hosting virtual sites
  - Location/Path: `/etc/nginx/nginx.conf`
  - Port/Socket: Conventional HTTP `80` and HTTPS `443`; actual listeners must be confirmed from rendered configuration
  - Key Config: `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`
  - Service state: Enabled and started

- **fail2ban**
  - Purpose: Host intrusion-prevention service
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: None
  - Key Config: `security.fail2ban.enabled = true`
  - Service state: Enabled and started

- **ufw**
  - Purpose: Host firewall
  - Location/Path: UFW system configuration
  - Port/Socket: SSH `22`, HTTP `80`, HTTPS `443`
  - Key Config: Default incoming policy deny; SSH, HTTP, and HTTPS allowed; `security.ufw.enabled = true`

- **sshd**
  - Purpose: SSH access
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: Conventional SSH port `22`
  - Key Config: `PermitRootLogin no`; `PasswordAuthentication no`
  - Service state: Referenced with action `nothing`; no restart or reload is declared

- **nginx_sites data-bag sites**
  - Purpose: Dynamic Nginx virtual-site definitions
  - Location/Path: Chef data bag `nginx_sites`
  - Port/Socket: Determined by each rendered site configuration
  - Key Config: Each item supplies `document_root`, `ssl_enabled`, and `site_folder`
  - Instance names: Not supplied by the analysis and must be exported before migration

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

No static files were identified as deployed by a `cookbook_file` resource with a concrete path. The Nginx recipe deploys dynamic index files whose source and destination depend on unavailable `nginx_sites` values.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The Ansible role must preserve this logical order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Executes `ufw --force default deny`.
   - Executes `ufw allow ssh`.
   - Executes `ufw allow http`.
   - Executes `ufw allow https`.
   - Executes `ufw --force enable`.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Defines `sysctl -p /etc/sysctl.d/99-security.conf` as an execute resource with action `nothing`; no notification or subscription invoking it is shown.
   - When `security.ssh.disable_root` is true, disables root SSH login with:
     ```bash
     sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
     ```
   - When `security.ssh.password_auth` is false, disables password authentication with:
     ```bash
     sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
     ```
   - Defines the `sshd` service with action `nothing`.
   - Execute resources: 8 total:
     - `ufw_default_deny`
     - `ufw_allow_ssh`
     - `ufw_allow_http`
     - `ufw_allow_https`
     - `ufw_enable`
     - `reload_sysctl`
     - `disable root login`
     - `disable password auth`

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets`.
   - Writes `site_secret['token']` to `/etc/nginx/secrets/site_token`; the source assignment for `site_secret` is unresolved.
   - Reads the `nginx_sites` data bag.
   - Creates one document-root directory at `config['document_root']` for every exported data-bag item.
   - Deploys one dynamic index file per exported item:
     - Source: `<site_folder>/index.html`
     - Destination: `<document_root>/index.html`
   - Actual site names, document roots, SSL flags, and site folders are unavailable and must be exported before these iterations can be expanded into named tasks.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates the certificate directory from `nginx.ssl.certificate_path`, defaulting to `/etc/ssl/certs`.
   - Creates the private-key directory from `nginx.ssl.private_key_path`, defaulting to `/etc/ssl/private`.
   - Reads the `nginx_sites` data bag.
   - Skips items where `config['ssl_enabled'] == false`.
   - Generates one certificate and key resource per SSL-enabled site. Actual site names cannot be listed until the data bag is exported.
   - Uses RSA `2048`, a `365`-day validity period, and subject:
     ```text
     /C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com
     ```
   - Writes certificates to `/etc/ssl/certs/<site_name>.crt`.
   - Writes keys to `/etc/ssl/private/<site_name>.key`.
   - Applies `chmod 640` and `chown root:ssl-cert` to each generated private key.
   - Directory modes, groups, and template metadata not directly confirmed by the source analysis remain unverified.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available`.
   - Creates `/etc/nginx/sites-enabled`.
   - Reads the `nginx_sites` data bag.
   - Renders one `site.conf.erb` configuration per exported site to `/etc/nginx/sites-available/<site_name>`.
   - Supplies `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file` template variables.
   - Creates `/etc/nginx/sites-enabled/<site_name>` pointing to `/etc/nginx/sites-available/<site_name>`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Actual site names and render counts cannot be determined until the data bag is exported.

## Dependencies

**External cookbook dependencies**: None identified.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: referenced with action `nothing`

**Configuration dependencies**:

- `sites` depends on certificate paths configured by `ssl`.
- SSL-enabled site configurations depend on certificates generated by `ssl`.
- Document roots and index files depend on `nginx_sites`.
- The site token depends on the unresolved `site_secret` source.
- Before implementation, locate the `site_secret` assignment or provider and export the complete `nginx_sites` data bag.

**Chef attribute defaults**:

```yaml
nginx:
  ssl:
    certificate_path: /etc/ssl/certs
    private_key_path: /etc/ssl/private

security:
  fail2ban:
    enabled: true
  ufw:
    enabled: true
  ssh:
    disable_root: true
    password_auth: false
```

## Credentials

**Detection Summary**: One sensitive token reference detected, plus locally generated TLS private keys and certificates. No explicit Chef secret-retrieval API call was detected.

**Source**:
  - **Provider**: Not identified; the assignment/source of `site_secret` is absent
  - **URL**: None detected
  - **Path**: `/etc/nginx/secrets/site_token`
  - **Configuration data**: `data_bag('nginx_sites')` supplies site configuration and is not itself shown as a credential lookup
  - **Secret APIs detected**: None; no `data_bag_item`, `encrypted_data_bag_item`, `chef_vault_item`, Conjur, CyberArk, or Vault call is shown

### Site Token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Unknown; source assignment is not present in the analysis
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **Permissions**: Directory and file permissions are specified as `0700` and `0600` in the plan; ownership metadata is unverified
- **Migration requirement**: Locate the `site_secret` assignment before implementation and store the token in Ansible Vault or the approved AAP credential mechanism

### TLS Private Keys

- **Variable(s)**: `/etc/ssl/private/<site_name>.key`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally by OpenSSL
- **Usage context**: Private key for each SSL-enabled site
- **Permissions**: Mode `0640`, owner `root`, group `ssl-cert`, as enforced by the generated shell commands

### TLS Certificates

- **Variable(s)**: `/etc/ssl/certs/<site_name>.crt`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally as self-signed certificates
- **Usage context**: Referenced by SSL-enabled Nginx site configurations
- **Properties**: RSA 2048-bit key material and approximately 365-day validity

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/secrets`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `<document_root>/index.html` for every exported site
- `/etc/nginx/sites-available/<site_name>` for every exported site
- `/etc/nginx/sites-enabled/<site_name>` for every exported site
- `/etc/ssl/certs/<site_name>.crt` for every SSL-enabled exported site
- `/etc/ssl/private/<site_name>.key` for every SSL-enabled exported site

**Service endpoints to check**:

- SSH: port `22`
- HTTP: port `80`
- HTTPS: port `443`
- Actual Nginx listeners must be confirmed from the rendered configuration

**Templates rendered**:

- `fail2ban.jail.local.erb`: 1 render
- `nginx.conf.erb`: 1 render
- `security.conf.erb`: 1 render
- `sysctl-security.conf.erb`: 1 render
- `site.conf.erb`: 1 render per exported `nginx_sites` item; exact count is unavailable until the data bag is exported

## Pre-flight checks:

Before implementation, export and document every `nginx_sites` item with its exact name, `document_root`, `ssl_enabled`, and `site_folder`. Do not proceed with site-specific task generation until the `site_secret` assignment/provider is also located.

```bash
# Service status
systemctl status fail2ban
systemctl is-enabled fail2ban
systemctl is-active fail2ban

systemctl status nginx
systemctl is-enabled nginx
systemctl is-active nginx

# Firewall validation
ufw status verbose
ufw status numbered

# Expected firewall policy:
# - Default incoming policy: deny
# - SSH allowed
# - HTTP allowed
# - HTTPS allowed

# SSH configuration validation
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config
sshd -t
systemctl status sshd

# Sysctl validation
cat /etc/sysctl.d/99-security.conf
sysctl --system

# Nginx configuration validation
nginx -t
nginx -T
ls -l /etc/nginx/nginx.conf
ls -l /etc/nginx/conf.d/security.conf
grep -nE 'server|listen|include|ssl|root' /etc/nginx/nginx.conf
grep -nE 'server|listen|ssl|security' /etc/nginx/conf.d/security.conf

# Site validation commands must be generated once exact site names are exported.
test -f /etc/nginx/sites-available/<site_name>
test -L /etc/nginx/sites-enabled/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
grep -nE 'server_name|root|listen|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/<site_name>

# Default site removal
test ! -e /etc/nginx/sites-enabled/default

# Document-root validation for each exported site
test -d <document_root>
test -f <document_root>/index.html
stat -c '%a %U %G %n' <document_root>
stat -c '%a %U %G %n' <document_root>/index.html

# SSL validation for each exported site with ssl_enabled=true
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key
stat -c '%a %U %G %n' /etc/ssl/certs/<site_name>.crt
stat -c '%a %U %G %n' /etc/ssl/private/<site_name>.key
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -issuer -dates
openssl rsa -in /etc/ssl/private/<site_name>.key -check -noout

# Secret-file validation without printing the token
test -d /etc/nginx/secrets
test -f /etc/nginx/secrets/site_token
stat -c '%a %U %G %n' /etc/nginx/secrets
stat -c '%a %U %G %n' /etc/nginx/secrets/site_token

# Endpoint validation after hostnames and listeners are confirmed
curl -I -H 'Host: <site_name>' http://127.0.0.1/
curl -k -I --resolve <site_name>:443:127.0.0.1 \
  https://<site_name>/

# Network listeners
ss -tlnp | grep nginx
ss -tlnp | grep ':22'
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'

# Logs
journalctl -u nginx --no-pager -n 100
journalctl -u fail2ban --no-pager -n 100
journalctl -u sshd --no-pager -n 100
fail2ban-client status
```

The site-specific commands containing `<site_name>` and `<document_root>` must be expanded into individually named checks after the `nginx_sites` data bag is exported.