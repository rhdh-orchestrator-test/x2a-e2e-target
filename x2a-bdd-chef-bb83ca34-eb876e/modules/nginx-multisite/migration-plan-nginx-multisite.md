---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a multisite HTTPS web server on Ubuntu 18.04+ or CentOS 7+, with three SSL-enabled virtual hosts: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, OpenSSL, CA certificates, Fail2Ban, and UFW; creates locally generated self-signed certificates; deploys site roots and nginx server blocks; retrieves an encrypted site token from the Chef encrypted data bag and writes the decrypted token to `/etc/nginx/secrets/site_token`; and applies SSH, firewall, kernel, and nginx security configuration. Exact template directives, static source filenames, and some notification relationships require template/resource-level verification.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

All three sites are defined in the `nginx_sites` data bag and have `ssl_enabled: true`.

- **ci.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/ci.cluster.local`
  - HTTP endpoint: port `80`, redirected to HTTPS
  - HTTPS endpoint: port `443`, configured for HTTP/2
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Content destination: `/var/www/ci.cluster.local/index.html`
  - Static source: dynamically derived as `#{site_folder}/index.html`; exact source path is not confirmed by the supplied analysis

- **status.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/status.cluster.local`
  - HTTP endpoint: port `80`, redirected to HTTPS
  - HTTPS endpoint: port `443`, configured for HTTP/2
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Content destination: `/var/www/status.cluster.local/index.html`
  - Static source: dynamically derived as `#{site_folder}/index.html`; exact source path is not confirmed by the supplied analysis

- **test.cluster.local**: Static HTTPS site
  - Location/Path: `/var/www/test.cluster.local`
  - HTTP endpoint: port `80`, redirected to HTTPS
  - HTTPS endpoint: port `443`, configured for HTTP/2
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Content destination: `/var/www/test.cluster.local/index.html`
  - Static source: dynamically derived as `#{site_folder}/index.html`; exact source path is not confirmed by the supplied analysis

**Security collection items**:

- **fail2ban**
  - Enabled: `true`
  - Installs and starts `fail2ban`
  - Deploys `/etc/fail2ban/jail.local`

- **ufw**
  - Enabled: `true`
  - Installs `ufw`
  - Configures default incoming deny and allows SSH, HTTP, and HTTPS

- **ssh**
  - `disable_root: true`
  - `password_auth: false`
  - Disables root SSH login and SSH password authentication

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

No custom resource provider is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes and is excluded.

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

No static file path under `files/` was present in the supplied directory listing. The recipes reference dynamic `cookbook_file` sources derived from `#{site_folder}/index.html`; the corresponding source files must be supplied in the Ansible role or deployment artifact.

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
   - The Ansible role should preserve this sequence with:
     ```yaml
     - import_tasks: security.yml
     - import_tasks: nginx.yml
     - import_tasks: ssl.yml
     - import_tasks: sites.yml
     ```

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures Fail2Ban defaults including ban time `3600`, find time `600`, maximum retries `3`, backend `auto`, SSH protection, nginx authentication protection, nginx request-rate-limit protection, and nginx bot-search protection. These template details should be verified against the template contents.
   - Sets UFW default incoming policy to deny.
   - Allows `22/tcp`, `80/tcp`, and `443/tcp`.
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Configures reverse-path filtering, disabled IPv4 and IPv6 redirects, disabled source routing, martian packet logging, ignored ICMP echo requests and broadcasts, disabled IPv6, TCP SYN-cookie protection, and TCP backlog and SYN retry settings; these directives require template verification.
   - Applies SSH hardening:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - Uses `/etc/ssh/sshd_config` checks before changing the SSH settings.
   - Declares `sshd` as a notification target with `action :nothing`.
   - Resource counts: package `1`, services `2`, templates `2`, execute resources `8` (five UFW commands, one sysctl reload, and two SSH commands).

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Loads `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the decrypted `site_secret['token']` value to `/etc/nginx/secrets/site_token` with owner `root:root` and mode `0600`, while suppressing sensitive logging.
   - Creates the following site roots:
     - `/var/www/ci.cluster.local`, owned by `nginx:nginx`, mode `0755`
     - `/var/www/status.cluster.local`, owned by `nginx:nginx`, mode `0755`
     - `/var/www/test.cluster.local`, owned by `nginx:nginx`, mode `0755`
   - Deploys one `cookbook_file` to each site destination:
     - `/var/www/ci.cluster.local/index.html`
     - `/var/www/status.cluster.local/index.html`
     - `/var/www/test.cluster.local/index.html`
   - The exact source names are dynamically derived from `#{site_folder}/index.html` and are not confirmed by the supplied analysis.
   - Resource counts: package `1`, templates `2`, service `1`, directories `4`, file `1`, and cookbook files `3`.
   - The supplied execution summary does not fully verify all template-to-service notification relationships.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` owned by `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert`, mode `0710`.
   - Generates a self-signed RSA 2048-bit certificate and private key for `ci.cluster.local`:
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
     - Common Name: `ci.cluster.local`
     - Validity: `365` days
     - Key mode: `0640`
     - Key owner/group: `root:ssl-cert`
   - Generates a self-signed RSA 2048-bit certificate and private key for `status.cluster.local`:
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
     - Common Name: `status.cluster.local`
     - Validity: `365` days
     - Key mode: `0640`
     - Key owner/group: `root:ssl-cert`
   - Generates a self-signed RSA 2048-bit certificate and private key for `test.cluster.local`:
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
     - Common Name: `test.cluster.local`
     - Validity: `365` days
     - Key mode: `0640`
     - Key owner/group: `root:ssl-cert`
   - Skips certificate generation when both files for the site already exist.
   - Resource counts: package `1`, group `1`, directories `2`, execute resources `3`.
   - The supplied execution summary does not fully verify all certificate-generation notification relationships.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root:root`, mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root:root`, mode `0755`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local` with mode `0644`.
   - Links `/etc/nginx/sites-enabled/ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local` with mode `0644`.
   - Links `/etc/nginx/sites-enabled/status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local` with mode `0644`.
   - Links `/etc/nginx/sites-enabled/test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Resource counts: directories `2`, templates `3`, links `3`, and file resources `1`.
   - All three rendered configurations are expected to provide HTTP port `80`, HTTPS port `443`, site-specific roots, and site-specific certificate paths because `ssl_enabled` is `true`.
   - HSTS, security headers, Gzip, `try_files`, denied paths, and per-site log paths are not confirmed without template contents.
   - The supplied execution summary does not fully verify all template, link, and deletion notification relationships.

**Attribute defaults** (`cookbooks/nginx-multisite/attributes/default.rb`):

- `node['nginx']['ssl']['certificate_path']`: `/etc/ssl/certs`
- `node['nginx']['ssl']['private_key_path']`: `/etc/ssl/private`
- `node['security']['fail2ban']['enabled']`: `true`
- `node['security']['ufw']['enabled']`: `true`
- `node['security']['ssh']['disable_root']`: `true`
- `node['security']['ssh']['password_auth']`: `false`

The Ansible migration should expose equivalent variables and explicit site definitions for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: restarted when SSH hardening changes
- UFW: enabled

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Network ports**:

- `22/tcp`: SSH
- `80/tcp`: HTTP
- `443/tcp`: HTTPS

## Credentials

**Detection Summary**: 1 externally stored credential detected in 1 data bag and consumed in 1 recipe. Three locally generated TLS private keys are also sensitive generated artifacts.

**Source**:
  - **Provider**: Internal Chef encrypted data bag
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`

### Encrypted nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Data bag name: `'nginx_secrets'`
  - Data bag item name: `'site'`
  - Secret field: `'token'`
  - Retrieval expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Consumer expression: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - File owner/group: `root:root`
  - File mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef `encrypted_data_bag`
- **Usage context**: The recipe retrieves the encrypted data bag item, obtains the decrypted token field, and writes the decrypted value to `/etc/nginx/secrets/site_token`. The supplied analysis does not confirm usage of that file within the nginx templates.
- **Migration handling**: Store the token in Ansible Vault or an approved AAP credential/external secret integration. Write it with mode `0600` and suppress task output. Keep secret-store authentication separate from the retrieved token.

### TLS private keys

- **Variable(s)**: Generated locally for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
- **Inputs**:
  - Certificate paths:
    - `/etc/ssl/private/ci.cluster.local.key`
    - `/etc/ssl/private/status.cluster.local.key`
    - `/etc/ssl/private/test.cluster.local.key`
  - Generation method: local OpenSSL execution
  - Key type/size: RSA 2048
  - Key owner/group: `root:ssl-cert`
  - Key mode: `0640`
  - Private-key directory mode: `0710`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated local files
- **Usage context**: TLS private keys used by the three nginx virtual hosts. These artifacts do not require operator-supplied credentials; they are generated locally during execution.

### TLS certificates

- **Variable(s)**: Generated certificates for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
- **Inputs**:
  - `/etc/ssl/certs/ci.cluster.local.crt`
  - `/etc/ssl/certs/status.cluster.local.crt`
  - `/etc/ssl/certs/test.cluster.local.crt`
  - Generation method: local OpenSSL execution
  - Validity: `365` days
  - Common Names: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated local files
- **Usage context**: Self-signed development certificates used by the three nginx virtual hosts. These artifacts do not require operator-supplied credentials.

No additional credential types are confirmed by the supplied recipe and attribute analysis. Template-level scans for hardcoded secrets, Chef Vault lookups, and environment-variable secrets were not supplied and remain unverified.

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
- `/etc/nginx/sites-enabled/default` should not exist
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

**Service endpoints to check**:

- SSH: port `22`
- `ci.cluster.local`: ports `80` and `443`
- `status.cluster.local`: ports `80` and `443`
- `test.cluster.local`: ports `80` and `443`

No Unix socket is configured by this cookbook.

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: **1 render**
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: **1 render**
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: **1 render**
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: **1 render**
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: **1 render**

Total template render operations: **7**

## Pre-flight checks

```bash
# Package and service status
dpkg -l nginx openssl ca-certificates fail2ban ufw 2>/dev/null || \
  rpm -q nginx openssl ca-certificates fail2ban ufw

systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Enablement and activity
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban

# nginx configuration validation
nginx -t

grep -E '^(user|worker_processes|pid|worker_connections|keepalive_timeout|gzip)' \
  /etc/nginx/nginx.conf

grep -E '^(server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers)' \
  /etc/nginx/conf.d/security.conf

# SSH hardening
grep -E '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config

# Listener checks
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
```

Expected result: `nginx -t` reports valid syntax, nginx and Fail2Ban are active and enabled, and nginx listens on ports `80` and `443`.

### `ci.cluster.local`

```bash
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink /etc/nginx/sites-enabled/ci.cluster.local

grep -E 'server_name|listen|root|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/ci.cluster.local

test -f /var/www/ci.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/ci.cluster.local/index.html

openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key

curl -I --resolve ci.cluster.local:80:127.0.0.1 \
  http://ci.cluster.local/

curl -k -I --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/

tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log
```

Expected results:

- HTTP returns `301`.
- The redirect target begins with `https://ci.cluster.local/`.
- HTTPS returns a successful response, normally `200`.
- The certificate subject contains `CN=ci.cluster.local`.

### `status.cluster.local`

```bash
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink /etc/nginx/sites-enabled/status.cluster.local

grep -E 'server_name|listen|root|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/status.cluster.local

test -f /var/www/status.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/status.cluster.local/index.html

openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key

curl -I --resolve status.cluster.local:80:127.0.0.1 \
  http://status.cluster.local/

curl -k -I --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/

tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log
```

Expected results:

- HTTP returns `301`.
- The redirect target begins with `https://status.cluster.local/`.
- HTTPS returns a successful response, normally `200`.
- The certificate subject contains `CN=status.cluster.local`.

### `test.cluster.local`

```bash
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink /etc/nginx/sites-enabled/test.cluster.local

grep -E 'server_name|listen|root|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/test.cluster.local

test -f /var/www/test.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/test.cluster.local/index.html

openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

curl -I --resolve test.cluster.local:80:127.0.0.1 \
  http://test.cluster.local/

curl -k -I --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/

tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log
```

Expected results:

- HTTP returns `301`.
- The redirect target begins with `https://test.cluster.local/`.
- HTTPS returns a successful response, normally `200`.
- The certificate subject contains `CN=test.cluster.local`.

### TLS and SNI checks

```bash
openssl s_client -connect 127.0.0.1:443 \
  -servername ci.cluster.local </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates

openssl s_client -connect 127.0.0.1:443 \
  -servername status.cluster.local </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates

openssl s_client -connect 127.0.0.1:443 \
  -servername test.cluster.local </dev/null 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates
```

Expected result: each SNI hostname returns its corresponding certificate.

### Secret file checks

Do not print the token value.

```bash
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets
```

Expected result:

- `/etc/nginx/secrets/site_token` is owned by `root:root`.
- File mode is `600`.
- Directory mode is `700`.

### UFW checks

```bash
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'
```

Expected result:

- UFW is active.
- The default incoming policy is deny.
- SSH on `22/tcp` is allowed.
- HTTP on `80/tcp` is allowed.
- HTTPS on `443/tcp` is allowed.