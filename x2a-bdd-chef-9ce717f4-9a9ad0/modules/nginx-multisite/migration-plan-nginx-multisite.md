---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook deploys and secures Nginx with three HTTPS-enabled sites: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs Nginx, Fail2ban, UFW, OpenSSL, and CA certificates; applies firewall, SSH, kernel, and Nginx security settings; creates site document roots and index files; generates locally controlled self-signed TLS certificates and private keys; renders one virtual-host configuration per site; and enables the corresponding site links. Site definitions are sourced from the `nginx_sites` data bag. An encrypted `nginx_secrets/site` data bag is looked up by the Nginx recipe, although the execution-tree evidence does not verify a subsequent write of its token to the expected token file.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **`ci.cluster.local`**: HTTPS-enabled static Nginx site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - Available configuration: `/etc/nginx/sites-available/ci.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
    - Index file: `/var/www/ci.cluster.local/index.html`
    - SSL enabled: `true`

- **`status.cluster.local`**: HTTPS-enabled static Nginx site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - Available configuration: `/etc/nginx/sites-available/status.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
    - Index file: `/var/www/status.cluster.local/index.html`
    - SSL enabled: `true`

- **`test.cluster.local`**: HTTPS-enabled static Nginx site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - Available configuration: `/etc/nginx/sites-available/test.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
    - Index file: `/var/www/test.cluster.local/index.html`
    - SSL enabled: `true`

**Security configuration collections**:

- **`fail2ban`**
  - Enabled: `true`
  - Package and service: `fail2ban`

- **`ufw`**
  - Enabled: `true`
  - Default incoming policy: deny
  - Allowed services: SSH, HTTP, and HTTPS

- **`ssh`**
  - `disable_root`: `true`
  - `password_auth`: `false`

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

No provider files are used. The `resources/lineinfile.rb` custom resource is not part of the reachable execution tree.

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

No static file path under `files/` is present in the supplied directory listing. The recipes deploy dynamic `index.html` files through `cookbook_file`; their source paths are constructed from `site_folder` and are not listed as cookbook files in the supplied source inventory.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order from `cookbooks/nginx-multisite/recipes/default.rb`:

1. `security.rb`
2. `nginx.rb`
3. `ssl.rb`
4. `sites.rb`

There are no external recipe includes or custom-resource providers in the reachable execution flow.

1. **Security hardening** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs the `fail2ban` and `ufw` packages.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Applies UFW commands in order:
     - `ufw --force default deny`
     - `ufw allow ssh`
     - `ufw allow http`
     - `ufw allow https`
     - `ufw --force enable`
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Defines `execute[reload_sysctl]` with action `nothing`; no notification to execute it is shown.
   - Disables root SSH login when `node['security']['ssh']['disable_root']` is true.
   - Disables SSH password authentication when `node['security']['ssh']['password_auth'] == false`.
   - Defines `service[sshd]` with action `nothing`; no restart or reload notification is shown.
   - Resources: package (1), service (2), template (2), execute (8).

2. **Nginx installation and base configuration** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with mode `0700`.
   - Looks up the encrypted `nginx_secrets/site` data bag item and exposes its encrypted `id` and `token` fields to the recipe. The supplied execution-tree evidence does not show a file resource or other write operation for `/etc/nginx/secrets/site_token`; any token-file deployment must therefore be treated as unverified.
   - Reads `data_bag('nginx_sites')` and processes the following explicit items:
     - **`ci.cluster.local`**:
       - Creates `/var/www/ci.cluster.local`.
       - Deploys the site index to `/var/www/ci.cluster.local/index.html`.
       - Uses source constructed from `site_folder/index.html`.
     - **`status.cluster.local`**:
       - Creates `/var/www/status.cluster.local`.
       - Deploys the site index to `/var/www/status.cluster.local/index.html`.
       - Uses source constructed from `site_folder/index.html`.
     - **`test.cluster.local`**:
       - Creates `/var/www/test.cluster.local`.
       - Deploys the site index to `/var/www/test.cluster.local/index.html`.
       - Uses source constructed from `site_folder/index.html`.
   - Each `cookbook_file` uses mode `0644` and action `create`.
   - Resources: package (1), template (2), service (1), directory (4 including the secrets directory), cookbook_file (3), plus the encrypted data bag lookup.

3. **SSL package and certificate generation** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates the certificate directory from `node['nginx']['ssl']['certificate_path']`, defaulting to `/etc/ssl/certs`, with mode `0755`.
   - Creates the private-key directory from `node['nginx']['ssl']['private_key_path']`, defaulting to `/etc/ssl/private`, with mode `0710` and group `ssl-cert`.
   - Reads `data_bag('nginx_sites')` and evaluates these items:
     - **`ci.cluster.local`**: `ssl_enabled: true`; generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **`status.cluster.local`**: `ssl_enabled: true`; generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **`test.cluster.local`**: `ssl_enabled: true`; generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - No site is skipped by the `ssl_enabled` condition.
   - Each certificate is self-signed, generated with RSA 2048-bit material and a 365-day validity period.
   - Each private key is set to mode `0640`, owned by `root`, and assigned to group `ssl-cert`.
   - Resources: package (1), group (1), directory (2), execute (3).

4. **Nginx virtual hosts and site enablement** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both with mode `0755`.
   - Reads `data_bag('nginx_sites')` and renders the following configurations:
     - **`ci.cluster.local`**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/ci.cluster.local`
       - Document root: `/var/www/ci.cluster.local`
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Private key: `/etc/ssl/private/ci.cluster.local.key`
       - SSL enabled: `true`
       - Creates `/etc/nginx/sites-enabled/ci.cluster.local`
     - **`status.cluster.local`**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/status.cluster.local`
       - Document root: `/var/www/status.cluster.local`
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Private key: `/etc/ssl/private/status.cluster.local.key`
       - SSL enabled: `true`
       - Creates `/etc/nginx/sites-enabled/status.cluster.local`
     - **`test.cluster.local`**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/test.cluster.local`
       - Document root: `/var/www/test.cluster.local`
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Private key: `/etc/ssl/private/test.cluster.local.key`
       - SSL enabled: `true`
       - Creates `/etc/nginx/sites-enabled/test.cluster.local`
   - Each site template is rendered with mode `0644`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - No Nginx reload or restart notification is shown after virtual-host files or links are changed.
   - Resources: directory (2), template (3), link (3), file (1).

### Attributes

`cookbooks/nginx-multisite/attributes/default.rb` defines:

```ruby
default['nginx']['ssl']['certificate_path'] = '/etc/ssl/certs'
default['nginx']['ssl']['private_key_path'] = '/etc/ssl/private'
default['security']['fail2ban']['enabled'] = true
default['security']['ufw']['enabled'] = true
default['security']['ssh']['disable_root'] = true
default['security']['ssh']['password_auth'] = false
```

Equivalent migration variables are:

```yaml
nginx_ssl_certificate_path: /etc/ssl/certs
nginx_ssl_private_key_path: /etc/ssl/private

security_fail2ban_enabled: true
security_ufw_enabled: true
security_ssh_disable_root: true
security_ssh_password_auth: false

nginx_sites:
  - name: ci.cluster.local
    document_root: /var/www/ci.cluster.local
    ssl_enabled: true
  - name: status.cluster.local
    document_root: /var/www/status.cluster.local
    ssl_enabled: true
  - name: test.cluster.local
    document_root: /var/www/test.cluster.local
    ssl_enabled: true
```

## Dependencies

**External cookbook dependencies**: None shown.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: referenced with action `nothing`; no restart or reload action is shown

**Firewall dependencies and rules**:

- UFW with default incoming policy deny
- SSH allowed
- HTTP allowed
- HTTPS allowed

## Credentials

**Detection Summary**: Three sensitive material categories detected across four reachable files and one data bag: one encrypted site-token source, three locally generated TLS private keys, and three locally generated TLS certificates.

**Source**:
  - **Provider**: Internal Chef encrypted data bag for the site token; local OpenSSL generation for TLS material
  - **URL**: None detected
  - **Path**: `data_bags/nginx_secrets/site.json`; generated TLS paths under `/etc/ssl/certs` and `/etc/ssl/private`

### Nginx Site Token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Data bag name: `nginx_secrets`
  - Data bag item: `site`
  - Encrypted fields exposed by the item: `id` and `token`
  - Original access expression: `site_secret['token']`
- **Source file(s)**:
  - Defined in: `data_bags/nginx_secrets/site.json`
  - Retrieved and consumed by: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Encrypted Chef data bag
- **Usage context**: The recipe performs the encrypted lookup and creates `/etc/nginx/secrets`; a write of the token to `/etc/nginx/secrets/site_token` with mode `0600` is reported by the structured analysis but is not verifiable from the reachable execution tree. The token value is not reproduced.

### TLS Private Keys

- **Variable(s)**:
  - `node['nginx']['ssl']['private_key_path']`
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Inputs**:
  - Original attribute access expression: `node['nginx']['ssl']['private_key_path']`
  - Site names: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
  - Source and destination paths are constructed by the SSL recipe
- **Source file(s)**:
  - Attribute defined in: `cookbooks/nginx-multisite/attributes/default.rb`
  - Generated by: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Consumed by: `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally during execution by OpenSSL; no operator-supplied private-key credential is required
- **Usage context**: HTTPS private keys for the three Nginx virtual hosts
- **Permissions**: Mode `0640`, owner `root`, group `ssl-cert`

### TLS Certificates

- **Variable(s)**:
  - `node['nginx']['ssl']['certificate_path']`
  - `/etc/ssl/certs/ci.cluster.local.crt`
  - `/etc/ssl/certs/status.cluster.local.crt`
  - `/etc/ssl/certs/test.cluster.local.crt`
- **Inputs**:
  - Original attribute access expression: `node['nginx']['ssl']['certificate_path']`
  - Site names: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
  - Source and destination paths are constructed by the SSL recipe
- **Source file(s)**:
  - Attribute defined in: `cookbooks/nginx-multisite/attributes/default.rb`
  - Generated by: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Consumed by: `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Generated locally during execution as self-signed certificates; no operator-supplied certificate credential is required
- **Usage context**: HTTPS certificates for the three Nginx virtual hosts
- **Certificate properties**:
  - RSA 2048-bit key
  - Valid for 365 days
  - Subject common name matches the site name
  - Subject email: `admin@example.com`

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token` if the token-file deployment is included in the migration
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` should be absent
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`

**Service endpoints to check**:

- HTTP: port `80`
- HTTPS: port `443`
- SSH: port `22`
- Unix socket: none specified
- Site-specific bind address: none specified

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: **1 render**
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: **1 render**
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: **1 render**
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: **1 render**

Total `site.conf.erb` renders: **3**.

## Pre-flight checks

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Nginx configuration
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# Security and SSH configuration
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
grep -E '^[[:space:]]*PermitRootLogin|^[[:space:]]*PasswordAuthentication' \
  /etc/ssh/sshd_config
sshd -t
systemctl status sshd

# Firewall
ufw status verbose
ufw status numbered

# Fail2ban
fail2ban-client ping
fail2ban-client status
journalctl -u fail2ban --no-pager -n 50

# Network listeners
ss -tlnp | grep -E ':(80|443)\b'
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN

# Default site removal
test ! -e /etc/nginx/sites-enabled/default
```

### Instance: `ci.cluster.local`

```bash
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key

curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
```

Expected result:

- The document root, index file, virtual-host configuration, enabled link, certificate, and private key exist.
- HTTP and HTTPS return a valid response, normally `200 OK`.
- The certificate subject matches `ci.cluster.local`.
- The private key is owned by `root:ssl-cert` with mode `640`.

### Instance: `status.cluster.local`

```bash
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key

curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
```

Expected result:

- The document root, index file, virtual-host configuration, enabled link, certificate, and private key exist.
- HTTP and HTTPS return a valid response, normally `200 OK`.
- The certificate subject matches `status.cluster.local`.
- The private key is owned by `root:ssl-cert` with mode `640`.

### Instance: `test.cluster.local`

```bash
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key

curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key
```

Expected result:

- The document root, index file, virtual-host configuration, enabled link, certificate, and private key exist.
- HTTP and HTTPS return a valid response, normally `200 OK`.
- The certificate subject matches `test.cluster.local`.
- The private key is owned by `root:ssl-cert` with mode `640`.

### Secret-file validation

If the migration implements the reported token-file write, validate metadata without exposing the value:

```bash
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token
```

Expected result:

- The file exists and is non-empty.
- Mode is `600`.
- The secret value is not printed in migration logs.

### TLS and security validation

```bash
stat -c '%U:%G %a %n' \
  /etc/ssl/private/ci.cluster.local.key \
  /etc/ssl/private/status.cluster.local.key \
  /etc/ssl/private/test.cluster.local.key

grep -E '^[[:space:]]*PermitRootLogin|^[[:space:]]*PasswordAuthentication' \
  /etc/ssh/sshd_config
```

Expected result:

```text
PermitRootLogin no
PasswordAuthentication no
```

- All TLS private keys are owned by `root:ssl-cert` with mode `640`.
- All three certificates are self-signed and have a present validity period.
- UFW is active with default incoming deny and allows SSH, HTTP, and HTTPS.
- Fail2ban responds successfully and its service is active.