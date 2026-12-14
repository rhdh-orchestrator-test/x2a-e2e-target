---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook installs and configures nginx, fail2ban, UFW, OpenSSL, and CA certificates for three SSL-enabled virtual sites: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It applies nginx, kernel, firewall, and SSH security settings; retrieves an encrypted site token; creates site roots and content; generates self-signed certificates; renders HTTP-to-HTTPS virtual hosts; enables the sites; and removes the default nginx site.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; source `ci/index.html`; configuration `/etc/nginx/sites-available/ci.cluster.local`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`; logs `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; source `status/index.html`; configuration `/etc/nginx/sites-available/status.cluster.local`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`; logs `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: SSL-enabled static site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; source `test/index.html`; configuration `/etc/nginx/sites-available/test.cluster.local`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`; logs `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`

**Security settings**:

- `fail2ban.enabled`: `true`
- `ufw.enabled`: `true`
- `ssh.disable_root`: `true`
- `ssh.password_auth`: `false`

These security attributes are configured individually and are not iterated as executable collections.

## File Structure

All paths below are relative to the source root.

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

No custom resource provider is used by the reachable execution flow.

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

No static files were included in the supplied directory listing. The recipes reference `ci/index.html`, `status/index.html`, and `test/index.html` through `cookbook_file`; these files must be supplied separately in the Ansible role or content repository.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. `default` (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Resource: four `include_recipe` resources.

2. `security` (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Delayed-restarts `fail2ban` when its jail configuration changes.
   - Configures the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails. Exact template directives and values should be verified against the supplied template.
   - Executes guarded UFW commands for default deny, SSH, HTTP, HTTPS, and firewall activation.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Delayed-executes `sysctl -p /etc/sysctl.d/99-security.conf` when the sysctl template changes.
   - Applies `PermitRootLogin no` and `PasswordAuthentication no` to `/etc/ssh/sshd_config` when the corresponding settings are enabled.
   - Delayed-restarts `sshd` when either SSH setting changes.
   - Resources: one package resource, two service resources, two template resources, five UFW executes, one sysctl execute, and two conditional SSH executes.

3. `nginx` (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Delayed-reloads nginx when either configuration changes. Exact nginx directives should be verified against the supplied templates.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Retrieves `site_secret['token']` using `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the retrieved token to `/etc/nginx/secrets/site_token` with owner `root:root`, mode `0600`, and sensitive output enabled.
   - Reads the `nginx_sites` collection and performs three site iterations:
     - `ci.cluster.local`: creates `/var/www/ci.cluster.local` and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
     - `status.cluster.local`: creates `/var/www/status.cluster.local` and deploys `status/index.html` to `/var/www/status.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
     - `test.cluster.local`: creates `/var/www/test.cluster.local` and deploys `test/index.html` to `/var/www/test.cluster.local/index.html`, owned by `nginx:nginx` with mode `0644`.
   - Performs one `nginx_sites` data-bag collection access and three site-item lookups.
   - Resources: one package, two templates, one service, four directories, one file, three `cookbook_file` resources, one encrypted secret lookup, and three site lookups.

4. `ssl` (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` owned by `root:root` with mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert` with mode `0710`.
   - Reads the `nginx_sites` collection and performs three SSL iterations:
     - `ci.cluster.local`: generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key` using `execute[generate-ssl-cert-ci.cluster.local]`.
     - `status.cluster.local`: generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key` using `execute[generate-ssl-cert-status.cluster.local]`.
     - `test.cluster.local`: generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key` using `execute[generate-ssl-cert-test.cluster.local]`.
   - Certificate generation is conditional on the certificate and key not already existing.
   - Generated keys are assigned to `root:ssl-cert` with mode compatible with `0640`.
   - Delayed-reloads nginx when a certificate or key is generated.
   - Resources: one package, one group, two directories, three execute resources, one data-bag collection access, and three site lookups.

5. `sites` (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, owned by `root:root` with mode `0755`.
   - Reads the `nginx_sites` collection and performs three site iterations:
     - `ci.cluster.local`: renders `site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and links `/etc/nginx/sites-enabled/ci.cluster.local` to it.
     - `status.cluster.local`: renders `site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and links `/etc/nginx/sites-enabled/status.cluster.local` to it.
     - `test.cluster.local`: renders `site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and links `/etc/nginx/sites-enabled/test.cluster.local` to it.
   - Each site uses its matching document root, certificate, private key, and hostname.
   - Template and link changes delayed-reload nginx.
   - Removes `/etc/nginx/sites-enabled/default` and delayed-reloads nginx when the file changes.
   - The supplied plan describes HTTP port `80`, HTTPS port `443`, HTTP-to-HTTPS redirects, HTTP/2, TLS settings, security headers, gzip, `try_files`, protected paths, and site-specific logs; these template details require verification against `site.conf.erb`.
   - Resources: two directories, three templates, three links, one file, one data-bag collection access, and three site lookups.

## Dependencies

**External cookbook dependencies**: None declared in the supplied `metadata.rb`.

**System package dependencies**: `fail2ban`, `ufw`, `nginx`, `openssl`, `ca-certificates`

**Service dependencies**:
- `fail2ban`: enabled and started; restarted when `/etc/fail2ban/jail.local` changes
- `nginx`: enabled and started; reloaded when nginx configuration, certificates, virtual-host files, links, or the default-site removal changes
- `sshd`: restarted when SSH hardening settings change

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Custom resources**: None used by the reachable execution flow. `resources/lineinfile.rb` is not referenced by an executed recipe.

## Credentials

**Detection Summary**: 1 credential detected across 1 encrypted data-bag item and 1 recipe.

**Source**:
  - **Provider**: Chef encrypted data bags
  - **URL**: Not applicable
  - **Path**: `data_bags/nginx_secrets/site.json`
  - **Access expression**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`

### Encrypted nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**: Encrypted data-bag `nginx_secrets/site`; original access expression `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`; field `token`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb` — retrieves the encrypted item and writes the token
  - `data_bags/nginx_secrets/site.json` — stores the encrypted `token` field
- **Current storage**: Chef encrypted data bag
- **Consumption location**: `/etc/nginx/secrets/site_token`
- **File permissions**: `root:root`, mode `0600`
- **Usage context**: The token is deployed for nginx-related use. The supplied recipe writes the file but does not reference it from the nginx templates.
- **Secret origin**: Retrieved externally from the Chef encrypted data bag; it is not generated locally.
- **Encryption metadata**: The data bag is confirmed encrypted and contains `token`; the previously stated cipher is unverified and must not be treated as confirmed without data-bag metadata.
- **Migration handling**: Do not copy the token into Ansible variable files, command output, task output, or logs. Preserve the external secret-store lookup or an equivalent secret-management integration.

### Non-secret configuration data

The following plain data-bag items are configuration, not credentials:

- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

Their fields are `id`, `document_root`, and `ssl_enabled`.

No Vault, CyberArk, AWS Secrets Manager, Chef Vault, Conjur, environment-variable secret, hardcoded password, API key, database credential, or embedded database connection string was detected.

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
- `/etc/nginx/sites-enabled/default` — must be absent
- `/etc/nginx/secrets/site_token`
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

- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- SSH firewall allowance: TCP `22`

**Unix sockets**: None configured.

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render
- `site.conf.erb`: 3 total renders

## Pre-flight checks

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
sshd -t

# Listening ports
ss -tlnp | grep -E ':(80|443)\b'
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN

# Firewall
ufw status verbose
ufw status numbered

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# SSH hardening
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config

# Sysctl
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies

# Default site removal
test ! -e /etc/nginx/sites-enabled/default

# Secret file presence and permissions; do not print its contents
test -f /etc/nginx/secrets/site_token
stat -c '%A %U %G %n' /etc/nginx/secrets/site_token
stat -c '%A %U %G %n' /etc/nginx/secrets
```

### `ci.cluster.local`

```bash
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/ | head

test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log
```

Expected result: HTTP returns a `301` redirect, HTTPS returns `200 OK`, and the deployed site content is returned.

### `status.cluster.local`

```bash
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -s --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/ | head

test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local
tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log
```

Expected result: HTTP returns a `301` redirect, HTTPS returns `200 OK`, and the deployed site content is returned.

### `test.cluster.local`

```bash
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k -s --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/ | head

test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local
tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log
```

Expected result: HTTP returns a `301` redirect, HTTPS returns `200 OK`, and the deployed site content is returned.

### TLS certificates

```bash
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

stat -c '%A %U %G %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%A %U %G %n' /etc/ssl/private/status.cluster.local.key
stat -c '%A %U %G %n' /etc/ssl/private/test.cluster.local.key
```

Expected subjects are `CN=ci.cluster.local`, `CN=status.cluster.local`, and `CN=test.cluster.local`. Key files should be owned by `root:ssl-cert` with mode compatible with `0640`.