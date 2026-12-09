---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for three SSL-enabled sites—**ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies security hardening; generates self-signed certificates; deploys static site content; renders nginx virtual hosts; and creates enabled-site symlinks. The encrypted data bag lookup for a site token is confirmed, but the analyzed execution tree does not confirm a resource that writes the retrieved token to a file. Template contents and static source-file existence require verification against the complete source repository.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static SSL-enabled nginx virtual host
  - Location/Path: Document root `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443` with HTTP/2
  - Key Config:
    - HTTP redirects to HTTPS
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
    - Static source: `ci/index.html`
    - Static destination: `/var/www/ci.cluster.local/index.html`

- **status.cluster.local**: Static SSL-enabled nginx virtual host
  - Location/Path: Document root `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443` with HTTP/2
  - Key Config:
    - HTTP redirects to HTTPS
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
    - Static source: `status/index.html`
    - Static destination: `/var/www/status.cluster.local/index.html`

- **test.cluster.local**: Static SSL-enabled nginx virtual host
  - Location/Path: Document root `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443` with HTTP/2
  - Key Config:
    - HTTP redirects to HTTPS
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
    - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
    - Static source: `test/index.html`
    - Static destination: `/var/www/test.cluster.local/index.html`

**Security collection items**:

- **fail2ban**
  - Package installed.
  - Service enabled and started.
  - Configuration rendered to `/etc/fail2ban/jail.local`.

- **ufw**
  - Package installed.
  - Default policy configured as deny.
  - SSH, HTTP, and HTTPS access allowed.
  - Firewall enabled non-interactively.

- **ssh**
  - Root login disabled through `PermitRootLogin no`.
  - Password authentication disabled through `PasswordAuthentication no`.
  - `sshd` is restarted only when either setting changes.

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

No provider file is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes.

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

No static file path under `files/default` or `files` is present in the supplied directory listing. The recipes use dynamic `cookbook_file` resources for `ci/index.html`, `status/index.html`, and `test/index.html`. Verify these source files exist in the complete source repository before implementing Ansible `copy` or `template` tasks.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **Entry recipe** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `security`.
   - Includes `nginx`.
   - Includes `ssl`.
   - Includes `sites`.
   - The Ansible migration must preserve this execution order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Applies UFW default deny, SSH access, HTTP access, HTTPS access, and non-interactive enablement.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Reloads the sysctl configuration after changes.
   - Sets `PermitRootLogin no` when `node['security']['ssh']['disable_root']` is true.
   - Sets `PasswordAuthentication no` when `node['security']['ssh']['password_auth']` is false.
   - Restarts `sshd` only when SSH configuration changes.
   - Confirmed resource counts:
     - `package`: 1 resource installing 2 packages
     - `service`: 2 resources (`fail2ban`, `sshd`)
     - `template`: 2 resources
     - `execute`: 8 resources
   - The detailed contents of the fail2ban and sysctl templates require verification against the template files before migration. The reported settings include fail2ban jails for SSH, nginx HTTP authentication, nginx request limiting, and nginx bot searches, plus kernel network hardening.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs package `nginx`.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Performs the confirmed encrypted data bag lookup `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - The analyzed execution tree does not confirm a file resource or other subsequent use of the retrieved token. Do not create or validate `/etc/nginx/secrets/site_token` unless the complete source analysis confirms that implementation.
   - Iterates over the following sites:
     - **ci.cluster.local**:
       - Creates `/var/www/ci.cluster.local` with owner/group `nginx:nginx` and mode `0755`.
       - Deploys source `ci/index.html` to `/var/www/ci.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
     - **status.cluster.local**:
       - Creates `/var/www/status.cluster.local` with owner/group `nginx:nginx` and mode `0755`.
       - Deploys source `status/index.html` to `/var/www/status.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
     - **test.cluster.local**:
       - Creates `/var/www/test.cluster.local` with owner/group `nginx:nginx` and mode `0755`.
       - Deploys source `test/index.html` to `/var/www/test.cluster.local/index.html` with owner/group `nginx:nginx` and mode `0644`.
   - Confirmed resource counts before site iteration:
     - `package`: 1
     - `template`: 2
     - `service`: 1
     - `directory`: 1
     - `file`: no confirmed secret-file resource
   - The exact nginx and security template settings require verification from the template contents.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with owner/group `root:root` and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Generates certificates three times:
     - **ci.cluster.local**:
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Key: `/etc/ssl/private/ci.cluster.local.key`
     - **status.cluster.local**:
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Key: `/etc/ssl/private/status.cluster.local.key`
     - **test.cluster.local**:
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Key: `/etc/ssl/private/test.cluster.local.key**
   - Each certificate command generates a 2048-bit RSA self-signed certificate valid for 365 days, uses the site name as the common name, creates an unencrypted private key, sets key mode `0640`, sets ownership to `root:ssl-cert`, and notifies nginx for a delayed reload.
   - Certificate generation is skipped when both the certificate and key already exist.
   - Resource counts:
     - `package`: 1 resource installing 2 packages
     - `group`: 1
     - `directory`: 2
     - `execute`: 3
   - The generated private keys are local execution artifacts, not operator-supplied credentials.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner/group `root:root` and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner/group `root:root` and mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` three times:
     - **ci.cluster.local**:
       - Destination: `/etc/nginx/sites-available/ci.cluster.local`
       - Document root: `/var/www/ci.cluster.local`
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Key: `/etc/ssl/private/ci.cluster.local.key`
       - Symlink: `/etc/nginx/sites-enabled/ci.cluster.local`
     - **status.cluster.local**:
       - Destination: `/etc/nginx/sites-available/status.cluster.local`
       - Document root: `/var/www/status.cluster.local`
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Key: `/etc/ssl/private/status.cluster.local.key`
       - Symlink: `/etc/nginx/sites-enabled/status.cluster.local`
     - **test.cluster.local**:
       - Destination: `/etc/nginx/sites-available/test.cluster.local`
       - Document root: `/var/www/test.cluster.local`
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Key: `/etc/ssl/private/test.cluster.local.key`
       - Symlink: `/etc/nginx/sites-enabled/test.cluster.local`
   - Creates each enabled-site symlink.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Template, link, and deletion changes notify nginx for a delayed reload.
   - Confirmed resource counts:
     - `directory`: 2
     - `template`: 3
     - `link`: 3
     - `file` deletion: 1
   - The detailed virtual-host directives, headers, TLS settings, logs, redirects, and content handling require verification from `site.conf.erb` before being treated as confirmed.

## Dependencies

**External cookbook dependencies**: None declared in the supplied `metadata.rb`.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: restarted only when SSH hardening changes
- UFW: enabled through firewall configuration

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

UFW behavior must be implemented with explicit platform handling because UFW may not be available or conventional on CentOS.

## Credentials

**Detection Summary**: 1 credential detected in 1 consuming recipe and 1 data bag.

**Source**:
  - **Provider**: Chef encrypted data bag
  - **URL**: Not detected
  - **Path**: `nginx_secrets/site`
  - **Metadata**: Encrypted item exposing `id` and `token` fields; secret values are intentionally omitted.

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Retrieved field: `site_secret['token']`
  - Data bag item: `nginx_secrets/site`
- **Source file(s)**:
  - Lookup consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Encrypted data stored in `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag
- **Usage context**: The encrypted data bag lookup and token field are confirmed. A subsequent file write or other use of the retrieved token is not confirmed by the structured execution tree. Any destination or consumer must be verified before migration.
- **Secret origin**: Retrieved externally from the Chef encrypted data bag; it is not generated locally.
- **Ansible migration**: Store the token in Ansible Vault or an AAP credential/secret integration. Do not place the plaintext value in role defaults, task output, or version-controlled variables.

The TLS private keys are generated locally by OpenSSL and do not require operator-supplied credentials. No additional Chef Vault, CyberArk, Conjur, environment-variable secret references, database credentials, embedded connection strings, or hardcoded API keys were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/nginx-multisite/recipes/default.rb`
- `cookbooks/nginx-multisite/recipes/security.rb`
- `cookbooks/nginx-multisite/recipes/nginx.rb`
- `cookbooks/nginx-multisite/recipes/ssl.rb`
- `cookbooks/nginx-multisite/recipes/sites.rb`
- `cookbooks/nginx-multisite/attributes/default.rb`
- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`
- `data_bags/nginx_secrets/site.json`
- `data_bags/nginx_sites/ci.cluster.local.json`
- `data_bags/nginx_sites/status.cluster.local.json`
- `data_bags/nginx_sites/test.cluster.local.json`
- Source files `ci/index.html`, `status/index.html`, and `test/index.html`, if present in the complete repository
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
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
- Unix sockets: none configured
- nginx binds to applicable interfaces on ports `80` and `443`

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb`:
  - `/etc/nginx/sites-available/ci.cluster.local`: 1 render
  - `/etc/nginx/sites-available/status.cluster.local`: 1 render
  - `/etc/nginx/sites-available/test.cluster.local`: 1 render
  - Total: 3 renders

## Pre-flight checks

```bash
# Confirm required source files before migration
test -f ci/index.html
test -f status/index.html
test -f test/index.html

# Service status
systemctl status fail2ban
systemctl is-enabled fail2ban
systemctl is-active fail2ban

systemctl status nginx
systemctl is-enabled nginx
systemctl is-active nginx

# Firewall
ufw status verbose
ufw status | grep -E '22/tcp|80/tcp|443/tcp'

# Kernel and SSH hardening
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sshd -t
grep -E '^(PermitRootLogin|PasswordAuthentication) ' /etc/ssh/sshd_config
systemctl status sshd

# Fail2ban configuration
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# nginx configuration
nginx -t
nginx -T | grep -E 'ci.cluster.local|status.cluster.local|test.cluster.local'
test ! -e /etc/nginx/sites-enabled/default

# Listening ports
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN
```

### Site: ci.cluster.local

```bash
# HTTP redirects to HTTPS
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/

# HTTPS responds
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

# Content and certificates
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates

# Virtual host and links
test -L /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/nginx/sites-available/ci.cluster.local

# Site logs
test -f /var/log/nginx/ci.cluster.local_access.log
test -f /var/log/nginx/ci.cluster.local_error.log
```

Expected HTTP behavior is a `301` response with a `Location` header pointing to HTTPS.

### Site: status.cluster.local

```bash
# HTTP redirects to HTTPS
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/

# HTTPS responds
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

# Content and certificates
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates

# Virtual host and links
test -L /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/nginx/sites-available/status.cluster.local

# Site logs
test -f /var/log/nginx/status.cluster.local_access.log
test -f /var/log/nginx/status.cluster.local_error.log
```

Expected HTTP behavior is a `301` response with a `Location` header pointing to HTTPS.

### Site: test.cluster.local

```bash
# HTTP redirects to HTTPS
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/

# HTTPS responds
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Content and certificates
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

# Virtual host and links
test -L /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/nginx/sites-available/test.cluster.local

# Site logs
test -f /var/log/nginx/test.cluster.local_access.log
test -f /var/log/nginx/test.cluster.local_error.log
```

Expected HTTP behavior is a `301` response with a `Location` header pointing to HTTPS.

### TLS and security headers

```bash
curl -k -s -D - --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/ -o /dev/null
curl -k -s -D - --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/ -o /dev/null
curl -k -s -D - --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/ -o /dev/null
```

After verifying the contents of `site.conf.erb`, check for the configured headers, including:

- `Strict-Transport-Security`
- `X-Frame-Options`
- `X-Content-Type-Options`
- `X-XSS-Protection`
- `Referrer-Policy`
- `Content-Security-Policy`

### Logs and disk paths

```bash
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log

df -h /var/www/ci.cluster.local
df -h /var/www/status.cluster.local
df -h /var/www/test.cluster.local
```

Migration completion requires all three named sites to have verified document roots, certificates, virtual host files, enabled links, HTTP-to-HTTPS behavior, HTTPS responses, and site-specific logs. The encrypted token destination must not be included as a completion requirement unless the missing file resource or another confirmed consumer is identified.