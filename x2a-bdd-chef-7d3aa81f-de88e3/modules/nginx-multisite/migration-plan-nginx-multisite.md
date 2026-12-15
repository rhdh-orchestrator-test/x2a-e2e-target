---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for three SSL-enabled sites—`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`—on HTTP port `80` and HTTPS port `443`. The reachable execution flow installs nginx, OpenSSL, CA certificates, fail2ban, and UFW; applies security configuration; generates local RSA certificates; deploys site content and virtual-host configurations; removes the default nginx site; and writes an encrypted site token to `/etc/nginx/secrets/site_token`. Template contents, most resource metadata, certificate guards and notifications, cookbook metadata, and supported platforms require verification against the underlying cookbook before implementation is finalized.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

The cookbook reads three items from the `nginx_sites` data bag. All three sites have SSL enabled.

- **ci.cluster.local**: CI site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port: `80` HTTP and `443` HTTPS
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Access log: `/var/log/nginx/ci.cluster.local_access.log`
  - Error log: `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: Status site
  - Location/Path: `/var/www/status.cluster.local`
  - Port: `80` HTTP and `443` HTTPS
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Access log: `/var/log/nginx/status.cluster.local_access.log`
  - Error log: `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: Test site
  - Location/Path: `/var/www/test.cluster.local`
  - Port: `80` HTTP and `443` HTTPS
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Access log: `/var/log/nginx/test.cluster.local_access.log`
  - Error log: `/var/log/nginx/test.cluster.local_error.log`

**Security configuration**:

- **fail2ban**
  - Enabled: `true`
  - Package: `fail2ban`
  - Service: enabled and started
  - Configuration destination: `/etc/fail2ban/jail.local`

- **ufw**
  - Enabled: `true`
  - Package: `ufw`
  - Default policy: deny
  - Allowed ports: SSH `22/tcp`, HTTP `80/tcp`, HTTPS `443/tcp`
  - Firewall: enabled

- **ssh**
  - `disable_root: true`
  - `password_auth: false`
  - Root SSH login is disabled.
  - SSH password authentication is disabled.
  - `sshd` is restarted only when either setting changes.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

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

No provider files are used by the reachable execution flow. The `resources/lineinfile.rb` custom resource exists in the cookbook but is not invoked by any recipe shown in the execution tree and is not part of this module's active migration flow.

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

- `ci/index.html`
- `status/index.html`
- `test/index.html`

These source files are not present in the supplied directory listing. The Ansible migration must provide equivalent files separately or preserve them as explicit unresolved inputs. Their contents must not be invented.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order.

1. **Default entry recipe** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Ansible task-file or role ordering must preserve this sequence.

2. **Security hardening** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Deploys `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Applies UFW default deny and allows `22/tcp`, `80/tcp`, and `443/tcp`.
   - Enables UFW.
   - Deploys `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies SSH hardening:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - Uses an `sshd` restart handler only when SSH settings change.
   - The exact template contents, modes, guards, and notification behavior require verification against the recipe and template sources.
   - The planned security template behavior includes fail2ban SSH and nginx jails, sysctl network hardening, and related security settings, but these directives must be confirmed from the template contents before implementation.

3. **Base nginx installation and site content** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Deploys `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Deploys `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets`.
   - Loads the encrypted data bag item `nginx_secrets/site`.
   - Writes its `token` field to `/etc/nginx/secrets/site_token`.
   - Creates site content directories and deploys site content for:
     - `ci.cluster.local` from `ci/index.html` to `/var/www/ci.cluster.local/index.html`
     - `status.cluster.local` from `status/index.html` to `/var/www/status.cluster.local/index.html`
     - `test.cluster.local` from `test/index.html` to `/var/www/test.cluster.local/index.html`
   - The site content sources are missing from the supplied listing and must be supplied as migration inputs.
   - The exact nginx template directives, ownership, modes, and reload notifications require verification against the source files.

   **Expanded site iterations:**
   - **`ci.cluster.local`**
     - Data bag item: `nginx_sites/ci.cluster.local`
     - Document root: `/var/www/ci.cluster.local`
     - SSL enabled: `true`
     - Content source: `ci/index.html`
     - Destination: `/var/www/ci.cluster.local/index.html`
   - **`status.cluster.local`**
     - Data bag item: `nginx_sites/status.cluster.local`
     - Document root: `/var/www/status.cluster.local`
     - SSL enabled: `true`
     - Content source: `status/index.html`
     - Destination: `/var/www/status.cluster.local/index.html`
   - **`test.cluster.local`**
     - Data bag item: `nginx_sites/test.cluster.local`
     - Document root: `/var/www/test.cluster.local`
     - SSL enabled: `true`
     - Content source: `test/index.html`
     - Destination: `/var/www/test.cluster.local/index.html`

4. **SSL package installation and certificate generation** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs`.
   - Creates `/etc/ssl/private`.
   - Generates one local RSA 2048-bit certificate and private key for each SSL-enabled site.
   - Uses the site hostname as the certificate common name.
   - Uses a validity period of `365` days and the configured certificate subject email.
   - Sets generated private keys to owner `root`, group `ssl-cert`, and mode `0640`.
   - Ansible should use `community.crypto.openssl_privatekey` and `community.crypto.x509_certificate`, or an equivalent controlled implementation.
   - The existing-file guard and nginx reload notification require verification against the source recipe.

   **Expanded certificate iterations:**
   - **`ci.cluster.local`**
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Private key: `/etc/ssl/private/ci.cluster.local.key`
     - Common name: `ci.cluster.local`
   - **`status.cluster.local`**
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Private key: `/etc/ssl/private/status.cluster.local.key`
     - Common name: `status.cluster.local`
   - **`test.cluster.local`**
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Private key: `/etc/ssl/private/test.cluster.local.key`
     - Common name: `test.cluster.local`
   - Certificate generation must preserve existing certificates and keys where the source recipe confirms that both files already exist.

5. **Virtual-host directories and site configurations** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available`.
   - Creates `/etc/nginx/sites-enabled`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` once for each configured site.
   - Creates an enabled symlink for each rendered site.
   - Removes `/etc/nginx/sites-enabled/default`.
   - The exact ownership, modes, symlink behavior, and nginx reload notifications require verification against the source recipe and template.

   **Expanded virtual-host iterations:**
   - **`ci.cluster.local`**
     - Destination: `/etc/nginx/sites-available/ci.cluster.local`
     - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
     - Target: `/etc/nginx/sites-available/ci.cluster.local`
     - `server_name`: `ci.cluster.local`
     - `document_root`: `/var/www/ci.cluster.local`
     - `ssl_enabled`: `true`
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Private key: `/etc/ssl/private/ci.cluster.local.key`
   - **`status.cluster.local`**
     - Destination: `/etc/nginx/sites-available/status.cluster.local`
     - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
     - Target: `/etc/nginx/sites-available/status.cluster.local`
     - `server_name`: `status.cluster.local`
     - `document_root`: `/var/www/status.cluster.local`
     - `ssl_enabled`: `true`
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Private key: `/etc/ssl/private/status.cluster.local.key`
   - **`test.cluster.local`**
     - Destination: `/etc/nginx/sites-available/test.cluster.local`
     - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
     - Target: `/etc/nginx/sites-available/test.cluster.local`
     - `server_name`: `test.cluster.local`
     - `document_root`: `/var/www/test.cluster.local`
     - `ssl_enabled`: `true`
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Private key: `/etc/ssl/private/test.cluster.local.key`

   The source plan expects HTTP listeners on port `80`, HTTPS listeners on port `443`, and HTTP-to-HTTPS redirects for all three sites. HTTP/2, HSTS, security headers, gzip, path blocking, `try_files`, and site-specific logging must be confirmed from `site.conf.erb` before being treated as verified behavior.

## Dependencies

**External cookbook dependencies**: None declared in the supplied analysis; verify against `metadata.rb`.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`
- `nginx`
- `sshd`

**Supported platforms**: Ubuntu `>= 18.04` and CentOS `>= 7.0` are stated in the source plan but require verification against cookbook metadata.

**Network dependencies**:

- SSH: TCP `22`
- HTTP: TCP `80`
- HTTPS: TCP `443`

## Credentials

**Detection Summary**: One encrypted credential is detected in one data bag and consumed in one recipe. Three TLS private keys are generated locally during execution and are not operator-supplied credentials.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: Not detected
- **Path**: `nginx_secrets/site`
- **Encryption classification**: Encrypted
- **Data bag file**: `data_bags/nginx_secrets/site.json`

### nginx site token

- **Variable(s):**
  - `site_secret`
  - `site_secret['token']`
- **Inputs:**
  - `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Data bag item ID: `site`
  - Secret field consumed: `token`
  - Destination: `/etc/nginx/secrets/site_token`
- **Source file(s):**
  - Defined in `data_bags/nginx_secrets/site.json`
  - Consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage:** Encrypted Chef data bag
- **Usage context:** Writes the retrieved token to a root-owned secret file with restricted permissions.
- **Ansible migration:** Store the token in Ansible Vault, an AAP credential, or an approved external secret manager. Retrieval and deployment tasks must use `no_log: true`. The decrypted value must not be placed in ordinary Git-managed variables.

### TLS private keys

- **Variable(s):** Generated locally; no operator-supplied variable detected.
- **Inputs:** Site hostname and certificate-generation parameters from the SSL recipe.
- **Source file(s):** Generated by `cookbooks/nginx-multisite/recipes/ssl.rb`.
- **Current storage:** Generated locally on the managed host.
- **Generated files:**
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Usage context:** Used by the corresponding nginx virtual hosts.
- **Origin:** Generated during execution; these artifacts do not require operator-supplied credentials.
- **Handling:** Treat the generated files as sensitive. Preserve owner `root`, group `ssl-cert`, and mode `0640`.

### Non-secret configuration data

The following data bag items are configuration inputs, not credentials:

- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

Expected fields are:

- `id`
- `document_root`
- `ssl_enabled`

No database passwords, API keys, environment-variable secrets, external vault lookups, or embedded database connection credentials were detected.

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
- `/etc/nginx/sites-enabled/default` must not exist
- `/etc/nginx/secrets/site_token`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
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

- `ci.cluster.local`: TCP `80`, TCP `443`
- `status.cluster.local`: TCP `80`, TCP `443`
- `test.cluster.local`: TCP `80`, TCP `443`
- SSH: TCP `22`
- Unix sockets: None configured or detected

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render

`site.conf.erb` renders 3 times total.

## Pre-flight checks:

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Configuration validation
nginx -t
sshd -t

# Effective nginx configuration
nginx -T

# Verify nginx configuration
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf

grep -E 'server_tokens|ssl_protocols|ssl_ciphers|client_max_body_size|client_body_timeout' \
  /etc/nginx/conf.d/security.conf

# Verify ci.cluster.local configuration
grep -E 'listen|server_name|root|ssl_certificate|ssl_certificate_key|Strict-Transport-Security' \
  /etc/nginx/sites-available/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key

# Verify status.cluster.local configuration
grep -E 'listen|server_name|root|ssl_certificate|ssl_certificate_key|Strict-Transport-Security' \
  /etc/nginx/sites-available/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key

# Verify test.cluster.local configuration
grep -E 'listen|server_name|root|ssl_certificate|ssl_certificate_key|Strict-Transport-Security' \
  /etc/nginx/sites-available/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

# The default site must be absent
test ! -e /etc/nginx/sites-enabled/default

# Verify secret-file permissions without displaying the value
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token

# Verify certificates without displaying private material
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates

# Verify security configuration
grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config
grep -E 'net.ipv4.conf.default.rp_filter|net.ipv4.tcp_syncookies|disable_ipv6' \
  /etc/sysctl.d/99-security.conf
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# Verify firewall rules
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# Verify fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth

# Verify listening ports
ss -tlnp | grep ':22'
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
```

### Site-specific HTTP checks

```bash
# ci.cluster.local
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
# Expected: HTTP 301 redirect to HTTPS

# status.cluster.local
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
# Expected: HTTP 301 redirect to HTTPS

# test.cluster.local
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
# Expected: HTTP 301 redirect to HTTPS
```

### Site-specific HTTPS checks

```bash
# ci.cluster.local
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/
# Expected: HTTP 200 if index.html is present

# status.cluster.local
curl -k -I --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/
# Expected: HTTP 200 if index.html is present

# test.cluster.local
curl -k -I --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/
# Expected: HTTP 200 if index.html is present
```

### Site-specific certificate checks

```bash
openssl s_client -connect 127.0.0.1:443 \
  -servername ci.cluster.local </dev/null 2>/dev/null |
  openssl x509 -noout -subject -dates

openssl s_client -connect 127.0.0.1:443 \
  -servername status.cluster.local </dev/null 2>/dev/null |
  openssl x509 -noout -subject -dates

openssl s_client -connect 127.0.0.1:443 \
  -servername test.cluster.local </dev/null 2>/dev/null |
  openssl x509 -noout -subject -dates
```

### Site-specific log checks

```bash
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log

tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log

tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log

tail -n 20 /var/log/nginx/access.log
tail -n 20 /var/log/nginx/error.log
tail -n 20 /var/log/auth.log

journalctl -u fail2ban --no-pager -n 50
journalctl -u nginx --no-pager -n 50
```

### Service and handler checks

```bash
systemctl is-enabled nginx
systemctl is-active nginx

systemctl is-enabled fail2ban
systemctl is-active fail2ban

sshd -t
nginx -t
systemctl reload nginx
systemctl is-active nginx
```

The Ansible implementation should use handlers to match the source notification model:

- Reload nginx after nginx configuration, site template, enabled-link, or generated-certificate changes.
- Restart fail2ban after `/etc/fail2ban/jail.local` changes.
- Reload sysctl values after `/etc/sysctl.d/99-security.conf` changes.
- Restart `sshd` only after SSH hardening settings change.