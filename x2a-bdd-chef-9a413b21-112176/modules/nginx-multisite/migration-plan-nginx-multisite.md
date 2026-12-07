---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` installs and configures nginx, Fail2ban, UFW, sysctl protections, and SSH restrictions, then publishes three SSL-enabled sites: **ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. Each site receives a document root, static content, HTTP-to-HTTPS redirection, a locally generated 365-day RSA certificate, an nginx virtual-host configuration, and an enabled-site symlink. An encrypted Chef data bag supplies a site token written to `/etc/nginx/secrets/site_token`. The supplied analysis confirms the execution flow, paths, package names, instances, and rendering counts; platform, Chef-version, and template-content claims are not independently verified.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; source `ci/index.html`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`

- **status.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; source `status/index.html`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`

- **test.cluster.local**: SSL-enabled static nginx site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config: HTTP redirects to HTTPS; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; source `test/index.html`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`

**Security attributes**:

- `node['security']['fail2ban']['enabled']`: `true`
- `node['security']['ufw']['enabled']`: `true`
- `node['security']['ssh']['disable_root']`: `true`
- `node['security']['ssh']['password_auth']`: `false`

The Fail2ban and UFW resources are present in the reachable execution flow. The SSH settings control the corresponding conditionals. The analysis does not establish whether the declared Ubuntu and CentOS platform ranges are supported.

## File Structure

Only files used or referenced by the selected cookbook's reachable execution flow are listed below.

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

No static file path under `files/default/*` or `files/*` is present in the supplied directory listing. The migration must provide or otherwise account for these referenced `cookbook_file` sources:

- `ci/index.html`
- `status/index.html`
- `test/index.html`

**Data bags referenced by the reachable flow:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `security`, `nginx`, `ssl`, and `sites` in that order.
   - Execution order is: `security` → `nginx` → `ssl` → `sites`.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures the named Fail2ban jails `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`. The detailed jail parameters in the template are not independently verified from the supplied structured analysis.
   - Applies UFW default deny policy and allows SSH, HTTP, and HTTPS when the corresponding rules are absent.
   - Enables UFW when it is inactive.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Configures reverse-path filtering, ICMP and source-routing protections, martian logging, IPv6 restrictions, SYN-cookie protection, and TCP tuning; rendered directive content is not independently verified.
   - Reloads sysctl settings with `sysctl -p /etc/sysctl.d/99-security.conf` when the sysctl template changes.
   - When enabled by attributes, changes `/etc/ssh/sshd_config` to disable root login and password authentication.
   - Restarts `sshd` only when SSH settings change.
   - Uses handlers for Fail2ban restart, sysctl reload, and SSH restart.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads `nginx_secrets/site` using `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the retrieved `site_secret['token']` to `/etc/nginx/secrets/site_token` with owner `root:root` and mode `0600`.
   - Reads the site collection from `data_bag('nginx_sites')` and expands it into these three named iterations:
     - **ci.cluster.local**: creates `/var/www/ci.cluster.local` with owner `nginx:nginx`, mode `0755`, and deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html` with mode `0644`.
     - **status.cluster.local**: creates `/var/www/status.cluster.local` with owner `nginx:nginx`, mode `0755`, and deploys `status/index.html` to `/var/www/status.cluster.local/index.html` with mode `0644`.
     - **test.cluster.local**: creates `/var/www/test.cluster.local` with owner `nginx:nginx`, mode `0755`, and deploys `test/index.html` to `/var/www/test.cluster.local/index.html` with mode `0644`.
   - The three site data-bag items have `ssl_enabled: true`.
   - The detailed rendered directives in `nginx.conf.erb` and `security.conf.erb` are not independently verified from the supplied structured analysis.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with mode `0755` and `/etc/ssl/private` with owner `root:ssl-cert` and mode `0710`.
   - Reads the site collection and expands it into these three named iterations:
     - **ci.cluster.local**: generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - All three iterations have `ssl_enabled: true` and therefore generate certificates when both files do not already exist.
   - Each certificate is locally generated with RSA 2048-bit key material and 365-day validity.
   - Each private key is assigned owner `root:ssl-cert` and mode `0640`.
   - Certificate generation notifies nginx to reload.
   - The supplied analysis identifies the certificate subject fields but does not independently verify the rendered certificate command or all subject values.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` with owner `root:root` and mode `0755`.
   - Reads the site collection and expands it into these three named iterations:
     - **ci.cluster.local**: renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local`, using document root `/var/www/ci.cluster.local`, certificate `/etc/ssl/certs/ci.cluster.local.crt`, and key `/etc/ssl/private/ci.cluster.local.key`; creates `/etc/nginx/sites-enabled/ci.cluster.local` pointing to that file.
     - **status.cluster.local**: renders the template to `/etc/nginx/sites-available/status.cluster.local`, using document root `/var/www/status.cluster.local`, certificate `/etc/ssl/certs/status.cluster.local.crt`, and key `/etc/ssl/private/status.cluster.local.key`; creates `/etc/nginx/sites-enabled/status.cluster.local` pointing to that file.
     - **test.cluster.local**: renders the template to `/etc/nginx/sites-available/test.cluster.local`, using document root `/var/www/test.cluster.local`, certificate `/etc/ssl/certs/test.cluster.local.crt`, and key `/etc/ssl/private/test.cluster.local.key`; creates `/etc/nginx/sites-enabled/test.cluster.local` pointing to that file.
   - All three site templates use `server_name` matching the site name, `ssl_enabled: true`, and mode `0644`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Site template rendering and symlink changes notify nginx to reload.
   - The detailed virtual-host behavior, including headers, HSTS, HTTP/2, gzip, TLS directives, CSP, and log directives, is not independently verified from the supplied structured analysis.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started; restarted when `/etc/fail2ban/jail.local` changes
- `nginx`: enabled and started; reloaded when nginx configuration, certificates, site templates, symlinks, or default-site deletion changes
- `sshd`: restarted when SSH authentication settings change

**Version and platform notes**:

- The declared Chef requirement of `>= 16.0` is not verified by the supplied analysis.
- The declared Ubuntu `>= 18.04` and CentOS `>= 7.0` platform support is not verified by the supplied analysis.

## Credentials

**Detection Summary**: 1 externally supplied credential across 1 consuming recipe and 1 referenced encrypted data bag; 3 locally generated TLS private keys.

**Source**:
  - **Provider**: Internal Chef encrypted data bag for the site token; local OpenSSL generation for TLS private keys
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`; generated key paths under `/etc/ssl/private`

### Site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Secret field access expression: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - Destination owner: `root`
  - Destination group: `root`
  - Destination mode: `0600`
- **Source file(s)**:
  - Consumed in: `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Defined in: `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag
- **Usage context**: Retrieves the token and writes it to the local nginx secrets file.
- **Migration handling**: Store the token in Ansible Vault or an approved AAP credential/secret backend. Deploy it with `ansible.builtin.copy` using owner `root`, group `root`, and mode `0600`; suppress task output with `no_log` where appropriate. Do not place the token in plaintext inventory or ordinary variables.

### TLS private key for `ci.cluster.local`

- **Variable(s)**: Generated key path `/etc/ssl/private/ci.cluster.local.key`
- **Inputs**:
  - Site item: `nginx_sites/ci.cluster.local`
  - Enable condition: `ssl_enabled: true`
  - Certificate path: `/etc/ssl/certs/ci.cluster.local.crt`
  - Key path: `/etc/ssl/private/ci.cluster.local.key`
- **Source file(s)**:
  - Consumed/generated in: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Site definition: `data_bags/nginx_sites/ci.cluster.local.json`
- **Current storage**: Locally generated private-key file
- **Source/provider**: Local OpenSSL generation
- **Usage context**: Used by the nginx virtual host for `ci.cluster.local`; protect with owner `root`, group `ssl-cert`, and mode `0640`.
- **Secret origin**: Generated locally during execution; no operator-supplied credential is required.

### TLS private key for `status.cluster.local`

- **Variable(s)**: Generated key path `/etc/ssl/private/status.cluster.local.key`
- **Inputs**:
  - Site item: `nginx_sites/status.cluster.local`
  - Enable condition: `ssl_enabled: true`
  - Certificate path: `/etc/ssl/certs/status.cluster.local.crt`
  - Key path: `/etc/ssl/private/status.cluster.local.key`
- **Source file(s)**:
  - Consumed/generated in: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Site definition: `data_bags/nginx_sites/status.cluster.local.json`
- **Current storage**: Locally generated private-key file
- **Source/provider**: Local OpenSSL generation
- **Usage context**: Used by the nginx virtual host for `status.cluster.local`; protect with owner `root`, group `ssl-cert`, and mode `0640`.
- **Secret origin**: Generated locally during execution; no operator-supplied credential is required.

### TLS private key for `test.cluster.local`

- **Variable(s)**: Generated key path `/etc/ssl/private/test.cluster.local.key`
- **Inputs**:
  - Site item: `nginx_sites/test.cluster.local`
  - Enable condition: `ssl_enabled: true`
  - Certificate path: `/etc/ssl/certs/test.cluster.local.crt`
  - Key path: `/etc/ssl/private/test.cluster.local.key`
- **Source file(s)**:
  - Consumed/generated in: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Site definition: `data_bags/nginx_sites/test.cluster.local.json`
- **Current storage**: Locally generated private-key file
- **Source/provider**: Local OpenSSL generation
- **Usage context**: Used by the nginx virtual host for `test.cluster.local`; protect with owner `root`, group `ssl-cert`, and mode `0640`.
- **Secret origin**: Generated locally during execution; no operator-supplied credential is required.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` should not exist
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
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
- `/var/log/auth.log`

**Service endpoints to check**:

- `ci.cluster.local:80`
- `ci.cluster.local:443`
- `status.cluster.local:80`
- `status.cluster.local:443`
- `test.cluster.local:80`
- `test.cluster.local:443`
- SSH TCP port `22`
- nginx PID file `/run/nginx.pid`

**Templates rendered**:

| Template | Destination(s) | Render count |
|---|---|---:|
| `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` | `/etc/fail2ban/jail.local` | 1 |
| `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` | `/etc/nginx/nginx.conf` | 1 |
| `cookbooks/nginx-multisite/templates/default/security.conf.erb` | `/etc/nginx/conf.d/security.conf` | 1 |
| `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` | `/etc/sysctl.d/99-security.conf` | 1 |
| `cookbooks/nginx-multisite/templates/default/site.conf.erb` | `/etc/nginx/sites-available/ci.cluster.local` | 1 |
| `cookbooks/nginx-multisite/templates/default/site.conf.erb` | `/etc/nginx/sites-available/status.cluster.local` | 1 |
| `cookbooks/nginx-multisite/templates/default/site.conf.erb` | `/etc/nginx/sites-available/test.cluster.local` | 1 |

Total `site.conf.erb` renders: **3**.

## Pre-flight checks:

```bash
# Service status
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban
systemctl is-active sshd

# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Configuration validation
nginx -t
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
test -f /etc/nginx/nginx.conf
test -f /etc/nginx/conf.d/security.conf
test ! -e /etc/nginx/sites-enabled/default

# Firewall and SSH checks
ufw status
grep -E '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config
ss -ltnp | grep -E ':(22|80|443)\b'

# nginx PID mechanism
test -f /run/nginx.pid
```

### Site: `ci.cluster.local`

```bash
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local
test "$(readlink /etc/nginx/sites-enabled/ci.cluster.local)" = \
  "/etc/nginx/sites-available/ci.cluster.local"

grep -E 'server_name ci.cluster.local|listen 80|listen 443|root /var/www/ci.cluster.local|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/ci.cluster.local

curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: ci.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
```

Expected results: HTTP redirects to HTTPS, HTTPS responds successfully, and the certificate subject identifies `ci.cluster.local`.

### Site: `status.cluster.local`

```bash
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local
test "$(readlink /etc/nginx/sites-enabled/status.cluster.local)" = \
  "/etc/nginx/sites-available/status.cluster.local"

grep -E 'server_name status.cluster.local|listen 80|listen 443|root /var/www/status.cluster.local|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/status.cluster.local

curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: status.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
```

Expected results: HTTP redirects to HTTPS, HTTPS responds successfully, and the certificate subject identifies `status.cluster.local`.

### Site: `test.cluster.local`

```bash
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local
test "$(readlink /etc/nginx/sites-enabled/test.cluster.local)" = \
  "/etc/nginx/sites-available/test.cluster.local"

grep -E 'server_name test.cluster.local|listen 80|listen 443|root /var/www/test.cluster.local|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/test.cluster.local

curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I -H 'Host: test.cluster.local' https://127.0.0.1/
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates
```

Expected results: HTTP redirects to HTTPS, HTTPS responds successfully, and the certificate subject identifies `test.cluster.local`.