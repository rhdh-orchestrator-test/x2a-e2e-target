---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for three SSL-enabled sites—**ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies host-security and nginx configuration; generates local self-signed certificates; deploys site document roots and index files; creates virtual-host configurations and enabled links; stores an encrypted site token at `/etc/nginx/secrets/site_token`; and disables root SSH login and SSH password authentication. Several template-specific directives, guards, and notification relationships require verification against the source templates and resource declarations.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port: `80` redirects to HTTPS; HTTPS listens on `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Static content source: `ci/index.html`
  - Static content destination: `/var/www/ci.cluster.local/index.html`

- **status.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/status.cluster.local`
  - Port: `80` redirects to HTTPS; HTTPS listens on `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Static content source: `status/index.html`
  - Static content destination: `/var/www/status.cluster.local/index.html`

- **test.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/test.cluster.local`
  - Port: `80` redirects to HTTPS; HTTPS listens on `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Static content source: `test/index.html`
  - Static content destination: `/var/www/test.cluster.local/index.html`

### Security configuration

- **fail2ban**
  - Enabled: `true`
  - Package: `fail2ban`
  - Configuration destination: `/etc/fail2ban/jail.local`
  - Service: enabled and started

- **ufw**
  - Enabled: `true`
  - Package: `ufw`
  - Default policy: deny
  - Allowed ports: SSH `22/tcp`, HTTP `80/tcp`, HTTPS `443/tcp`

- **ssh**
  - `disable_root`: `true`
  - `password_auth`: `false`
  - Root SSH login is disabled
  - SSH password authentication is disabled

## File Structure

The following files are reachable or referenced by the cookbook execution flow.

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

The recipes reference dynamic `cookbook_file` sources:

```text
ci/index.html
status/index.html
test/index.html
```

These source files are not present in the supplied directory listing and must be supplied separately as migration inputs.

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
   - Uses four `include_recipe` resources.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs packages `fail2ban` and `ufw` using two package resources.
   - Configures the fail2ban service and renders `fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures UFW default deny, SSH, HTTP, HTTPS, and firewall activation.
   - Renders `sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies the configured SSH hardening for root login and password authentication.
   - Uses package (2), service (2), template (2), and execute (8) resources.
   - The exact fail2ban values, UFW guards, SSH guards, sysctl values, and notification relationships require verification against the recipe and template sources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the retrieved `token` field to `/etc/nginx/secrets/site_token` with owner `root:root`, mode `0600`, and sensitive handling.
   - Processes the following sites:
     - **ci.cluster.local**: creates `/var/www/ci.cluster.local` and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
     - **status.cluster.local**: creates `/var/www/status.cluster.local` and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
     - **test.cluster.local**: creates `/var/www/test.cluster.local` and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
   - Site directories use owner/group `nginx:nginx` and mode `0755`; index files use owner/group `nginx:nginx` and mode `0644`.
   - Uses package (1), template (2), service (1), directory (4), file (1), and cookbook_file (3) resources.
   - The exact nginx directives, service capabilities, guards, and reload notifications require source verification.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with mode `0755`.
   - Creates `/etc/ssl/private` with group `ssl-cert` and mode `0710`.
   - Generates certificates and keys for:
     - **ci.cluster.local**: `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`
     - **status.cluster.local**: `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`
     - **test.cluster.local**: `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`
   - All three sites have `ssl_enabled: true`, so certificate generation runs three times.
   - Generated private keys are assigned owner `root`, group `ssl-cert`, and mode `0640`.
   - Uses package (1), group (1), directory (2), and execute (3) resources.
   - Existing certificate/key pairs are not regenerated when both files already exist.
   - Certificate-generation behavior and reload notifications require verification against the recipe source.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, both owned by `root:root` with mode `0755`.
   - Renders `site.conf.erb` three times:
     - **ci.cluster.local** to `/etc/nginx/sites-available/ci.cluster.local`, referencing `/var/www/ci.cluster.local`, its certificate, and its private key.
     - **status.cluster.local** to `/etc/nginx/sites-available/status.cluster.local`, referencing `/var/www/status.cluster.local`, its certificate, and its private key.
     - **test.cluster.local** to `/etc/nginx/sites-available/test.cluster.local`, referencing `/var/www/test.cluster.local`, its certificate, and its private key.
   - Creates enabled links:
     - `/etc/nginx/sites-enabled/ci.cluster.local`
     - `/etc/nginx/sites-enabled/status.cluster.local`
     - `/etc/nginx/sites-enabled/test.cluster.local`
   - Removes `/etc/nginx/sites-enabled/default`.
   - Uses directory (2), template (3), link (3), and file (1) resources.
   - The site listener, redirect, TLS, header, logging, and static-file behavior requires verification against `site.conf.erb`.

## Dependencies

**External cookbook dependencies**: None specified in the supplied metadata.

**System package dependencies**:
- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `fail2ban`: enabled and started; restart behavior requires source verification.
- `nginx`: enabled and started; reload behavior for configuration, certificates, links, and default-site removal requires source verification.
- `sshd`: not started or enabled by this cookbook; SSH configuration changes may restart it.

## Credentials

**Detection Summary**: 1 externally retrieved credential detected in 1 encrypted data bag and consumed by 1 recipe. Three locally generated TLS private keys are also sensitive runtime artifacts.

**Source**:
  - **Provider**: Chef Encrypted Data Bag
  - **URL**: Not detected
  - **Path**: Data bag `nginx_secrets`, item `site`

### Encrypted nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Retrieved field: `site_secret['token']`
  - Destination path: `/etc/nginx/secrets/site_token`
  - Destination owner/group: `root:root`
  - Destination mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb` — loads the encrypted data bag and writes the token.
  - `data_bags/nginx_secrets/site.json` — encrypted data bag item containing the `token` field.
- **Current storage**: Encrypted data bag; deployed as a root-readable file.
- **Usage context**: Stores an nginx site token at `/etc/nginx/secrets/site_token`. The supplied cookbook does not reference this file from the nginx templates or virtual-host configuration.
- **Handling**: Preserve sensitive handling. Do not expose the retrieved value in Ansible output, logs, diffs, checks, or command-line arguments.

### TLS private keys

- **Variable(s)**: `/etc/ssl/private/ci.cluster.local.key`, `/etc/ssl/private/status.cluster.local.key`, `/etc/ssl/private/test.cluster.local.key`
- **Inputs**: Site names and local OpenSSL generation parameters; no operator-supplied secret value is required.
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb` — generates the certificates and private keys.
  - `cookbooks/nginx-multisite/recipes/sites.rb` — references the generated key paths in virtual-host configurations.
- **Current storage**: Locally generated files.
- **Generation method**: OpenSSL RSA 2048-bit self-signed certificate generation.
- **Permissions**: Owner `root`, group `ssl-cert`, mode `0640`; private-key directory mode `0710`.
- **Usage context**: Referenced by the HTTPS virtual-host configurations.
- **Handling**: Treat the generated private keys as sensitive files even though they are generated locally.

## Checks for the Migration

**Files to verify**:
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets`
- `/etc/nginx/secrets/site_token`
- `/var/www/ci.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local`
- `/var/www/test.cluster.local/index.html`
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
- `/etc/nginx/sites-enabled/default` — must be absent
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/ci.cluster.local_access.log`
- `/var/log/nginx/ci.cluster.local_error.log`
- `/var/log/nginx/status.cluster.local_access.log`
- `/var/log/nginx/status.cluster.local_error.log`
- `/var/log/nginx/test.cluster.local_access.log`
- `/var/log/nginx/test.cluster.local_error.log`

**Service endpoints to check**:
- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- SSH: `22/tcp`, allowed through UFW

**Templates rendered**:
- `fail2ban.jail.local.erb` — 1 time
- `nginx.conf.erb` — 1 time
- `security.conf.erb` — 1 time
- `sysctl-security.conf.erb` — 1 time
- `site.conf.erb` — 3 times:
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

# Configuration validation
nginx -t
sshd -t

# Common nginx files
test -f /etc/nginx/nginx.conf
test -f /etc/nginx/conf.d/security.conf
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf

# ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1:80
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

# status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
curl -I -H 'Host: status.cluster.local' http://127.0.0.1:80
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

# test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
curl -I -H 'Host: test.cluster.local' http://127.0.0.1:80
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Legacy site
test ! -e /etc/nginx/sites-enabled/default

# Certificate identity and key permissions
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private

# Encrypted token file; do not print its contents
test -d /etc/nginx/secrets
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets /etc/nginx/secrets/site_token

# UFW
ufw status verbose
ufw status numbered

# fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# Listening ports and logs
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
test -f /var/log/nginx/access.log
test -f /var/log/nginx/error.log
test -f /var/log/nginx/ci.cluster.local_access.log
test -f /var/log/nginx/ci.cluster.local_error.log
test -f /var/log/nginx/status.cluster.local_access.log
test -f /var/log/nginx/status.cluster.local_error.log
test -f /var/log/nginx/test.cluster.local_access.log
test -f /var/log/nginx/test.cluster.local_error.log

# Service logs
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
```

Migration is complete when nginx validation succeeds, **ci.cluster.local**, **status.cluster.local**, and **test.cluster.local** redirect HTTP to HTTPS and serve their document roots, all certificates and private keys exist with the expected permissions, UFW allows ports `22`, `80`, and `443`, and fail2ban and SSH hardening are active. Template-specific directives and resource notifications must be confirmed against the cookbook source before being treated as migration requirements.