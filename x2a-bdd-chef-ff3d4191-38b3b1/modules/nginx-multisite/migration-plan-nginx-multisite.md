---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures Nginx with host-security controls, fail2ban, UFW, SSH hardening, SSL directories, optional self-signed certificates, site document roots, and per-site virtual-host configurations. The execution order is `security.rb`, `nginx.rb`, `ssl.rb`, and `sites.rb`. Site names and attributes come from the `nginx_sites` Chef data bag, but no data-bag item names were supplied; migration cannot be completed until those entries are exported and validated as explicit Ansible variables.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **nginx**
  - Purpose: Web server and virtual-host service
  - Location/Path: `/etc/nginx`
  - Port/Socket: Expected TCP ports `80` and `443`; confirm from rendered templates
  - Key Config: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-available`, `/etc/nginx/sites-enabled`
  - Service state: Enabled and started

- **fail2ban**
  - Purpose: Host intrusion-prevention service
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: None
  - Key Config: `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`
  - Service state: Enabled and started

- **ufw**
  - Purpose: Host firewall
  - Location/Path: UFW system configuration
  - Port/Socket: Allows SSH, HTTP, and HTTPS
  - Key Config:
    - Default incoming policy: deny
    - Allow SSH
    - Allow HTTP
    - Allow HTTPS
    - Firewall enabled

- **sshd**
  - Purpose: SSH service
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: TCP port `22`
  - Key Config:
    - `PermitRootLogin no`
    - `PasswordAuthentication no`
  - Service state: The Chef execution tree declares the service with action `nothing`; no restart or reload is shown

- **ssl-cert**
  - Purpose: Group owning generated private keys
  - Location/Path: System group
  - Port/Socket: None
  - Key Config: Generated keys are intended to use group `ssl-cert`

- **Runtime nginx sites**
  - Purpose: Data-bag-defined virtual hosts
  - Location/Path: Site-specific `document_root`, `/etc/nginx/sites-available/<site_name>`, and `/etc/nginx/sites-enabled/<site_name>`
  - Port/Socket: Determined by rendered `site.conf.erb`; TCP ports `80` and `443` are expected only if confirmed by rendered configuration
  - Key Config: Each data-bag item must provide its item name, `document_root`, `ssl_enabled`, `site_folder`, and the corresponding site token context
  - Configured names: None were supplied in the analysis; no site names may be invented

- **Runtime SSL certificates**
  - Purpose: Self-signed certificates for sites with `ssl_enabled: true`
  - Location/Path:
    - Certificates: `/etc/ssl/certs/<site_name>.crt`
    - Private keys: `/etc/ssl/private/<site_name>.key`
  - Port/Socket: None
  - Key Config: RSA 2048-bit, self-signed, 365-day certificates with no passphrase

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

No static files under `files/default/*` or `files/*` are included in the supplied directory listing. The recipe dynamically deploys `<document_root>/index.html`; the migration must provide the corresponding site content through an Ansible role file, template, or externally managed artifact.

## Module Explanation

The cookbook performs operations in this order:

1. `security.rb`
2. `nginx.rb`
3. `ssl.rb`
4. `sites.rb`

### 1. Default entry recipe (`cookbooks/nginx-multisite/recipes/default.rb`)

- Includes `cookbooks/nginx-multisite/recipes/security.rb`
- Includes `cookbooks/nginx-multisite/recipes/nginx.rb`
- Includes `cookbooks/nginx-multisite/recipes/ssl.rb`
- Includes `cookbooks/nginx-multisite/recipes/sites.rb`
- The Ansible role must preserve this execution order through task-file imports or role imports.

### 2. Security configuration (`cookbooks/nginx-multisite/recipes/security.rb`)

- Installs packages `fail2ban` and `ufw`.
- Enables and starts the `fail2ban` service.
- Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
- Applies UFW operations in this order:
  1. Set the default incoming policy to deny.
  2. Allow SSH.
  3. Allow HTTP.
  4. Allow HTTPS.
  5. Enable UFW.
- Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
- Declares `sysctl -p /etc/sysctl.d/99-security.conf` with action `nothing`; no notification invoking it is shown.
- When the default SSH attributes apply, changes `/etc/ssh/sshd_config` to:
  - `PermitRootLogin no`
  - `PasswordAuthentication no`
- Declares `sshd` with action `nothing`; no explicit restart or reload is shown.
- File modes, owners, and groups for these resources require confirmation from the original Chef resources because they are not fully available in the structured execution tree.

### 3. Nginx installation and base configuration (`cookbooks/nginx-multisite/recipes/nginx.rb`)

- Installs the `nginx` package.
- Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
- Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
- Enables and starts the `nginx` service.
- Creates `/etc/nginx/secrets`.
- Writes the protected `site_secret['token']` value to `/etc/nginx/secrets/site_token`.
- The token-writing task must use root ownership, mode `0600`, and `no_log: true` in Ansible. Ownership is not confirmed by the supplied structured analysis and must be verified against the Chef source.
- Reads runtime entries from `data_bag('nginx_sites')`.
- A runtime site entry creates:
  - Its configured `document_root`
  - `<document_root>/index.html`, sourced from `<site_folder>/index.html`
- Actual site names and values are unavailable. The migration input must explicitly define every data-bag item, for example:

```yaml
nginx_sites:
  - name: "<runtime site name>"
    document_root: "<runtime document root>"
    site_folder: "<runtime content folder>"
    ssl_enabled: true
```

### 4. SSL directory and certificate setup (`cookbooks/nginx-multisite/recipes/ssl.rb`)

- Installs the packages represented by the Chef resource `package[openssl ca-cert]`.
- `openssl` is confirmed by the execution tree.
- `ca-cert` is distribution-specific and must be verified against the supported target operating system before migration.
- Creates the `ssl-cert` group.
- Creates `/etc/ssl/certs`.
- Creates `/etc/ssl/private`.
- Reads runtime entries from `data_bag('nginx_sites')`.
- Entries with `ssl_enabled: true` receive dynamically named certificate-generation resources.
- Generated certificate paths:
  - `/etc/ssl/certs/<site_name>.crt`
  - `/etc/ssl/private/<site_name>.key`
- Generated certificate properties:
  - Self-signed
  - RSA 2048-bit key
  - Valid for 365 days
  - No passphrase
  - Common Name equal to the site name
  - Organization `Example Org`
  - Email `admin@example.com`
- Intended private-key properties:
  - Mode `0640`
  - Owner `root`
  - Group `ssl-cert`
- The site names with `ssl_enabled: true` are not supplied and must be obtained before certificate tasks are created.
- Directory modes and group values require confirmation from the original Chef resources.

### 5. Nginx site configuration (`cookbooks/nginx-multisite/recipes/sites.rb`)

- Creates `/etc/nginx/sites-available`.
- Creates `/etc/nginx/sites-enabled`.
- Reads runtime entries from `data_bag('nginx_sites')`.
- Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>`.
- Creates a symlink at `/etc/nginx/sites-enabled/<site_name>` pointing to the corresponding available-site configuration.
- Removes `/etc/nginx/sites-enabled/default`.
- The structured analysis confirms the template destination but does not independently verify the template variables. The following variables are expected from the recipe description and must be confirmed in the Chef source:
  - `server_name`
  - `document_root`
  - `ssl_enabled`
  - `cert_file`
  - `key_file`
- No actual site names were supplied, so individual site configuration files and symlinks cannot yet be enumerated.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-cert` as represented by the Chef execution tree; verify the platform-specific package name before deployment

**Service dependencies**:

- `nginx`
- `fail2ban`
- `sshd`

**Chef metadata**:

- Cookbook: `nginx-multisite`
- Version: `1.0.0`
- Chef version: `>= 16.0`
- Supported Ubuntu: `>= 18.04`
- Supported CentOS: `>= 7.0`

## Credentials

**Detection Summary**: One sensitive token reference was detected across one recipe. The source provider for the token is unknown. The cookbook also reads site configuration from the `nginx_sites` Chef data bag, but no item names or secret fields were supplied.

**Source**:

- **Provider**: Unknown; the source of `site_secret` must be determined
- **URL**: None detected
- **Path**: No Vault, CyberArk, AWS Secrets Manager, explicit data-bag path, or other external secret-provider call was shown

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Unknown Chef variable or object; no `data_bag_item`, `encrypted_data_bag_item`, `chef_vault_item`, or external provider call is shown
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **Required migration storage**: AAP credentials, Ansible Vault, or another approved secret backend
- **Required file protection**: Mode `0600`, root ownership, and `no_log: true` on the writing task
- **Ownership status**: Root/group ownership is not confirmed by the supplied structured analysis and must be checked against the Chef source

### Site data-bag contents

- **Variable(s)**: `document_root`, `ssl_enabled`, `site_folder`, and the data-bag item name used as `site_name`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
  - `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Chef data bag `nginx_sites`
- **Usage context**:
  - Defines site names
  - Defines document roots
  - Defines SSL enablement
  - Defines site content source directories
- **Migration requirement**: Export and validate every data-bag item as an explicit Ansible variable. The supplied analysis does not include the actual item names.

### TLS material

- **Current storage**: Generated locally; no existing certificate or key secret is consumed
- **Generated files**:
  - `/etc/ssl/certs/<site_name>.crt`
  - `/etc/ssl/private/<site_name>.key`
- **Usage context**: Nginx HTTPS virtual-host configuration for SSL-enabled sites

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` must be absent
- `<document_root>/index.html` for every exported site
- `/etc/nginx/sites-available/<site_name>` for every exported site
- `/etc/nginx/sites-enabled/<site_name>` for every exported site
- `/etc/ssl/certs/<site_name>.crt` for every exported SSL-enabled site
- `/etc/ssl/private/<site_name>.key` for every exported SSL-enabled site

**Service endpoints to check**:

- `sshd`: TCP port `22`
- Nginx HTTP: TCP port `80`, conditional on rendered configuration
- Nginx HTTPS: TCP port `443`, conditional on rendered configuration

**Services to verify**:

- `nginx`: enabled and running
- `fail2ban`: enabled and running
- `sshd`: configuration valid; no restart or reload is shown by the Chef execution tree
- `ufw`: enabled with SSH, HTTP, and HTTPS rules

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: once
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` → `/etc/nginx/nginx.conf`: once
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` → `/etc/nginx/conf.d/security.conf`: once
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: once
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/<site_name>`: once per exported `nginx_sites` item
- Actual `site.conf.erb` render count: unavailable until the data-bag entries are supplied
- Certificate-generation count: one per exported item with `ssl_enabled: true`

## Pre-flight checks:

```bash
# Verify supported package names.
dpkg -l nginx fail2ban ufw openssl 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl

# Verify the platform-specific ca-cert package name separately.
dpkg -l ca-cert 2>/dev/null || rpm -q ca-cert

# nginx instance
systemctl status nginx
systemctl is-enabled nginx
systemctl is-active nginx
nginx -t
nginx -T

# fail2ban instance
systemctl status fail2ban
systemctl is-enabled fail2ban
systemctl is-active fail2ban
stat /etc/fail2ban/jail.local

# ufw instance
ufw status verbose
ufw status numbered

# sshd instance
sshd -t
systemctl status sshd 2>/dev/null || systemctl status ssh
grep -E '^[[:space:]]*(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config

# Base Nginx configuration
stat /etc/nginx/nginx.conf
stat /etc/nginx/conf.d/security.conf
grep -E 'listen|server_name|include' /etc/nginx/nginx.conf
grep -E 'server_tokens|add_header|ssl' /etc/nginx/conf.d/security.conf

# Nginx site directories
stat /etc/nginx/sites-available
stat /etc/nginx/sites-enabled
test ! -e /etc/nginx/sites-enabled/default

# Protected Nginx token
stat -c '%a %U %G %n' /etc/nginx/secrets/site_token
# Expected mode: 600.
# Ownership must match the confirmed Chef resource.

# Sysctl configuration
stat /etc/sysctl.d/99-security.conf
sysctl -p /etc/sysctl.d/99-security.conf

# Listening services
ss -tlnp | grep ':22'
ss -tlnp | grep ':80' || true
ss -tlnp | grep ':443' || true

# Endpoint checks are conditional on the rendered Nginx templates.
curl -I http://127.0.0.1:80
curl -k -I https://127.0.0.1:443

# Service logs
journalctl -u nginx --no-pager -n 100
journalctl -u fail2ban --no-pager -n 100
```

The following checks must be instantiated with the exact site names and document roots after `nginx_sites` data-bag entries are exported:

```bash
# For every exported site named <site_name>:
test -f /etc/nginx/sites-available/<site_name>
test -L /etc/nginx/sites-enabled/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
test -d <document_root>
test -f <document_root>/index.html
stat <document_root>/index.html
grep -E 'server_name|root|listen|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/<site_name>
curl -I -H 'Host: <site_name>' http://127.0.0.1:80

# Add these checks when the exported site has ssl_enabled: true:
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -issuer -dates
stat -c '%a %U %G %n' /etc/ssl/private/<site_name>.key
# Expected private-key mode: 640.
# Expected private-key ownership: root/ssl-cert, subject to confirmation.
curl -k -I -H 'Host: <site_name>' https://127.0.0.1:443
```

Expected validation results:

- `nginx -t` succeeds.
- Nginx is active.
- Fail2ban is active and enabled.
- UFW is enabled with SSH, HTTP, and HTTPS allowed.
- Root SSH login is disabled.
- SSH password authentication is disabled.
- The default Nginx site is absent.
- Every exported site has its own configuration file, symlink, document root, and `index.html`.
- Every exported SSL-enabled site has a generated certificate and private key.
- HTTP and HTTPS listener checks pass only when the rendered templates configure ports `80` and `443`.
