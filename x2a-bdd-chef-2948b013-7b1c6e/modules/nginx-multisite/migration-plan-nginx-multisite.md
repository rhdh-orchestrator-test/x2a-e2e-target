---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx with three SSL-enabled virtual sites: **ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; configures nginx security settings; generates self-signed certificates; deploys site document roots and virtual-host links; stores an encrypted site token at `/etc/nginx/secrets/site_token`; disables SSH root login and password authentication; and applies kernel security settings.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: CI static site
  - Location/Path: `/var/www/ci.cluster.local`
  - HTTP port: `80`
  - HTTPS port: `443`
  - SSL: enabled
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Access log: `/var/log/nginx/ci.cluster.local_access.log`
  - Error log: `/var/log/nginx/ci.cluster.local_error.log`
  - Static source: `ci/index.html`
  - Data bag fields: `id`, `document_root`, `ssl_enabled`

- **status.cluster.local**: Status static site
  - Location/Path: `/var/www/status.cluster.local`
  - HTTP port: `80`
  - HTTPS port: `443`
  - SSL: enabled
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Access log: `/var/log/nginx/status.cluster.local_access.log`
  - Error log: `/var/log/nginx/status.cluster.local_error.log`
  - Static source: `status/index.html`
  - Data bag fields: `id`, `document_root`, `ssl_enabled`

- **test.cluster.local**: Test static site
  - Location/Path: `/var/www/test.cluster.local`
  - HTTP port: `80`
  - HTTPS port: `443`
  - SSL: enabled
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Access log: `/var/log/nginx/test.cluster.local_access.log`
  - Error log: `/var/log/nginx/test.cluster.local_error.log`
  - Static source: `test/index.html`
  - Data bag fields: `id`, `document_root`, `ssl_enabled`

The `security` attribute namespace contains these configured areas:

- **fail2ban**
  - Attribute: `node['security']['fail2ban']['enabled'] = true`
  - Package: `fail2ban`
  - Service: `fail2ban`
  - Note: the reachable recipe does not use the enabled value as a conditional.

- **ufw**
  - Attribute: `node['security']['ufw']['enabled'] = true`
  - Package: `ufw`
  - Policy: default deny
  - Allowed services: SSH, HTTP, HTTPS
  - Note: the reachable recipe does not use the enabled value as a conditional.

- **ssh**
  - Disable root login: `true`
  - Password authentication: `false`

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

No provider file is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by any executed recipe.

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

No static files are present in the supplied directory listing. The `nginx.rb` recipe references these cookbook-file sources, which must be supplied to the Ansible role:

```text
ci/index.html
status/index.html
test/index.html
```

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `security`.
   - Includes `nginx`.
   - Includes `ssl`.
   - Includes `sites`.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Applies UFW default-deny policy and allows SSH, HTTP, and HTTPS.
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Reloads sysctl settings when the sysctl template changes.
   - Disables SSH root login because `node['security']['ssh']['disable_root']` is `true`.
   - Disables SSH password authentication because `node['security']['ssh']['password_auth'] == false`.
   - Declares `service[sshd]` with action `nothing`; SSH restarts only after an SSH configuration change.
   - Effective resources: 1 package resource containing 2 packages, 2 service resources, 2 templates, and 8 execute resources. The 8 execute resources are 5 UFW commands, 1 sysctl reload command, and 2 conditional SSH commands.
   - Template contents and detailed fail2ban/sysctl settings require verification against the template files.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads the encrypted data bag item with:
     ```ruby
     Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')
     ```
   - Writes the retrieved `token` field to `/etc/nginx/secrets/site_token` with owner `root:root`, mode `0600`, and sensitive handling.
   - Looks up the `nginx_sites` data bag items in these expanded iterations:
     - **ci.cluster.local**: creates `/var/www/ci.cluster.local` and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
     - **status.cluster.local**: creates `/var/www/status.cluster.local` and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
     - **test.cluster.local**: creates `/var/www/test.cluster.local` and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
   - Each document root is owned by `nginx:nginx`, mode `0755`, recursive. Each deployed index file is owned by `nginx:nginx`, mode `0644`.
   - Effective resources: 1 package, 2 templates, 1 service, 4 directories, 1 file, and 3 cookbook files.
   - Template contents and detailed nginx directives require verification against the template files.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` with owner `root:ssl-cert`, mode `0710`.
   - Generates certificates and keys in these expanded iterations:
     - **ci.cluster.local**:
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Private key: `/etc/ssl/private/ci.cluster.local.key`
       - Generates a self-signed RSA certificate and key when both files do not already exist.
       - Sets the key to mode `0640`, owner `root`, group `ssl-cert`.
     - **status.cluster.local**:
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Private key: `/etc/ssl/private/status.cluster.local.key`
       - Generates a self-signed RSA certificate and key when both files do not already exist.
       - Sets the key to mode `0640`, owner `root`, group `ssl-cert`.
     - **test.cluster.local**:
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Private key: `/etc/ssl/private/test.cluster.local.key`
       - Generates a self-signed RSA certificate and key when both files do not already exist.
       - Sets the key to mode `0640`, owner `root`, group `ssl-cert`.
   - Each certificate-generation command notifies `service[nginx]` to reload at the delayed phase.
   - Effective resources: 1 package resource containing 2 packages, 1 group, 2 directories, and 3 execute resources.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root:root`, mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root:root`, mode `0755`.
   - Renders the virtual-host template in these expanded iterations:
     - **ci.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/ci.cluster.local`
       - Document root: `/var/www/ci.cluster.local`
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Key: `/etc/ssl/private/ci.cluster.local.key`
       - SSL enabled: `true`
       - Link: `/etc/nginx/sites-enabled/ci.cluster.local`
     - **status.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/status.cluster.local`
       - Document root: `/var/www/status.cluster.local`
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Key: `/etc/ssl/private/status.cluster.local.key`
       - SSL enabled: `true`
       - Link: `/etc/nginx/sites-enabled/status.cluster.local`
     - **test.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/test.cluster.local`
       - Document root: `/var/www/test.cluster.local`
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Key: `/etc/ssl/private/test.cluster.local.key`
       - SSL enabled: `true`
       - Link: `/etc/nginx/sites-enabled/test.cluster.local`
   - Removes `/etc/nginx/sites-enabled/default`.
   - Template and link changes notify nginx reload at the delayed phase.
   - Effective resources: 2 directories, 3 templates, 3 links, and 1 file.
   - Detailed listener behavior, redirects, TLS directives, headers, logging, and security directives require verification against `site.conf.erb`.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**Chef/platform compatibility**:
- Chef version: `>= 16.0`
- Ubuntu: `>= 18.04`
- CentOS: `>= 7.0`

**System package dependencies**:
- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `nginx`
- `fail2ban`
- `sshd`

**Network dependencies and configured ports**:
- TCP `22`: SSH allowed by UFW.
- TCP `80`: HTTP listener and UFW allow rule.
- TCP `443`: HTTPS listener and UFW allow rule.
- No Unix sockets are configured by this cookbook.
- No interface-specific bind address is configured; nginx uses its default listening address.

## Credentials

**Detection Summary**: 1 externally retrieved credential and 3 locally generated TLS private keys detected across 2 source files and 1 encrypted data bag.

**Source provider**:
- **Provider**: Internal Chef encrypted data bag provider.
- **Lookup**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
- **Path**: `nginx_secrets/site`
- **Source files**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **URL**: None detected.

### Site Token

- **Variable(s)**:
  - `site_secret`
  - `site_secret['token']`
- **Inputs**:
  - Secret-store access expression:
    ```ruby
    Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')
    ```
  - Retrieved field:
    ```ruby
    site_secret['token']
    ```
  - Destination: `/etc/nginx/secrets/site_token`
  - Owner and group: `root:root`
  - Mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag.
- **Usage context**: The retrieved token is written to a local nginx secrets file. The supplied recipes do not reference that file from the nginx templates or later commands.
- **Migration guidance**:
  - Store the token in Ansible Vault or an AAP credential/secret mechanism.
  - Use `no_log: true` for tasks handling the token.
  - Do not print the token in task output.
  - Preserve owner `root`, group `root`, and mode `0600`.

### TLS Private Keys

- **Variable(s)**: None; keys are generated as local command outputs.
- **Inputs**:
  - Site names: `ci.cluster.local`, `status.cluster.local`, `test.cluster.local`
  - Local OpenSSL generation commands from `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally during execution; not retrieved from a secret store.
- **Generated outputs**:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Usage context**: TLS private keys for the three nginx HTTPS virtual hosts.
- **Permissions**:
  - Directory: `/etc/ssl/private`, owner `root:ssl-cert`, mode `0710`
  - Key files: owner `root:ssl-cert`, mode `0640`
- **Migration guidance**: These artifacts do not require operator-supplied credentials. Generate them locally only if that matches the target environment; otherwise provision them through the approved certificate and key-management process without exposing their contents.

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` must be absent
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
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

**Service endpoints to check**:
- `ci.cluster.local`: TCP `80`, TCP `443`
- `status.cluster.local`: TCP `80`, TCP `443`
- `test.cluster.local`: TCP `80`, TCP `443`
- SSH: TCP `22`
- Unix sockets: none configured

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render

## Pre-flight checks:

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Expected services
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban
systemctl is-active sshd

# Nginx configuration
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# ci.cluster.local
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local

# status.cluster.local
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local

# test.cluster.local
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local

# TLS certificates
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

# Secret file metadata only; do not print its contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token

# Firewall
ufw status verbose
ufw status numbered

# SSH hardening
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config
sshd -t

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
```