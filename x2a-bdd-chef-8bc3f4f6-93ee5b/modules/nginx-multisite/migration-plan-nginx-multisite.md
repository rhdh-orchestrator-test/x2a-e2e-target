---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx for three SSL-enabled sites—**ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies SSH, kernel, firewall, and nginx hardening; retrieves an encrypted nginx site token; creates site document roots and index files; generates self-signed 365-day RSA certificates; and configures HTTP-to-HTTPS virtual hosts with security headers, rate limiting, gzip, and per-site logs.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; configuration `/etc/nginx/sites-available/ci.cluster.local`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`; access log `/var/log/nginx/ci.cluster.local_access.log`; error log `/var/log/nginx/ci.cluster.local_error.log`; content `/var/www/ci.cluster.local/index.html` from `ci/index.html`

- **status.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; configuration `/etc/nginx/sites-available/status.cluster.local`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`; access log `/var/log/nginx/status.cluster.local_access.log`; error log `/var/log/nginx/status.cluster.local_error.log`; content `/var/www/status.cluster.local/index.html` from `status/index.html`

- **test.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: Certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; configuration `/etc/nginx/sites-available/test.cluster.local`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`; access log `/var/log/nginx/test.cluster.local_access.log`; error log `/var/log/nginx/test.cluster.local_error.log`; content `/var/www/test.cluster.local/index.html` from `test/index.html`

Security attributes:

- `security.fail2ban.enabled`: `true`; fail2ban resources execute unconditionally.
- `security.ufw.enabled`: `true`; UFW resources execute unconditionally.
- `security.ssh.disable_root`: `true`; root SSH login is disabled.
- `security.ssh.password_auth`: `false`; SSH password authentication is disabled.

## File Structure

The following files are used by the selected cookbook's reachable execution flow.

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

No provider is used by the reachable execution tree. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes and is excluded from the migration scope.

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

No `files/default/*` static files appear in the supplied directory listing. The reachable recipe references these cookbook-file sources, which must be supplied to the Ansible migration:

- `ci/index.html`
- `status/index.html`
- `test/index.html`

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
   - Includes `security`, `nginx`, `ssl`, and `sites` in that order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails.
   - Sets the UFW default policy to deny, allows SSH, HTTP, and HTTPS, and enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies reverse-path filtering, redirect and source-route rejection, martian logging, ICMP protections, IPv6 disabling, SYN-cookie protection, and TCP backlog/retry settings.
   - Reloads sysctl only when the sysctl template changes.
   - Disables root SSH login when `node['security']['ssh']['disable_root']` is `true`.
   - Disables SSH password authentication when `node['security']['ssh']['password_auth']` is `false`.
   - Restarts `sshd` only when either SSH hardening command changes configuration.
   - Resource count: 1 package declaration, 2 services, 2 templates, and 8 execute resources; 13 declarations total.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs nginx and enables and starts the `nginx` service.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Configures nginx worker settings, gzip, included configuration paths, request limits, TLS 1.2/1.3, session caching, and cipher settings.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Retrieves `site_secret['token']` using `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`.
   - Writes the retrieved field to `/etc/nginx/secrets/site_token` with owner `root:root`, mode `0600`, and sensitive handling.
   - Iterates over the following three data bag items from `data_bag('nginx_sites')`:
     - **ci.cluster.local**: Creates `/var/www/ci.cluster.local` with owner `nginx:nginx`, mode `0755`, and `/var/www/ci.cluster.local/index.html` from `ci/index.html` with mode `0644`.
     - **status.cluster.local**: Creates `/var/www/status.cluster.local` with owner `nginx:nginx`, mode `0755`, and `/var/www/status.cluster.local/index.html` from `status/index.html` with mode `0644`.
     - **test.cluster.local**: Creates `/var/www/test.cluster.local` with owner `nginx:nginx`, mode `0755`, and `/var/www/test.cluster.local/index.html` from `test/index.html` with mode `0644`.
   - Resource count: 6 declarations before site-loop expansion and 12 after expansion, excluding the data bag lookup.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner `root:root`, mode `0755`.
   - Creates `/etc/ssl/private` with owner `root:ssl-cert`, mode `0710`.
   - Generates certificates for the following three SSL-enabled sites:
     - **ci.cluster.local**: Generates `/etc/ssl/certs/ci.cluster.local.crt` and `/etc/ssl/private/ci.cluster.local.key`.
     - **status.cluster.local**: Generates `/etc/ssl/certs/status.cluster.local.crt` and `/etc/ssl/private/status.cluster.local.key`.
     - **test.cluster.local**: Generates `/etc/ssl/certs/test.cluster.local.crt` and `/etc/ssl/private/test.cluster.local.key`.
   - Each certificate is self-signed, RSA 2048-bit, valid for 365 days, and uses the site name as its common name. Private keys use mode `0640` and owner/group `root:ssl-cert`.
   - Certificate generation is skipped when both the certificate and key already exist.
   - Certificate changes trigger a delayed nginx reload.
   - Resource count: 1 package, 1 group, 2 directories, and 3 certificate-generation execute resources; 7 declarations total.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`, owned by `root:root` with mode `0755`.
   - Renders virtual-host templates for the following three sites:
     - **ci.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and links `/etc/nginx/sites-enabled/ci.cluster.local` to it.
     - **status.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and links `/etc/nginx/sites-enabled/status.cluster.local` to it.
     - **test.cluster.local**: Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and links `/etc/nginx/sites-enabled/test.cluster.local` to it.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Each rendered site has an HTTP listener on port `80` redirecting to HTTPS, an HTTP/2 HTTPS listener on port `443`, TLS 1.2/1.3, HSTS, security headers, gzip, `try_files $uri $uri/ =404`, blocking for `.htaccess`, `.git`, and `.svn`, and site-specific access and error logs.
   - Template and link changes trigger delayed nginx reloads.
   - Resource count after loop expansion: 2 directories, 3 templates, 3 links, and 1 file; 9 declarations total.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: Enabled and started; restarted after `jail.local` changes.
- `nginx`: Enabled and started; reloaded after nginx configuration, certificate, virtual-host, or link changes.
- `sshd`: Restarted after SSH hardening changes.
- `ufw`: Enabled with `ufw --force enable`.
- `sysctl`: Reloaded with `sysctl -p /etc/sysctl.d/99-security.conf` after sysctl template changes.

## Credentials

**Detection Summary**: 1 credential detected across 1 consuming recipe and 1 encrypted data bag.

**Source**:

- **Provider**: Internal Chef encrypted data bag
- **URL**: None detected
- **Path**: `nginx_secrets/site`
- **Retrieval expression**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
- **Source file**: `cookbooks/nginx-multisite/recipes/nginx.rb`

### Encrypted nginx site token

- **Variable(s)**: `site_secret`, `site_secret['token']`
- **Inputs**:
  - Data bag name: `'nginx_secrets'`
  - Data bag item name: `'site'`
  - Original access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Consumed field expression: `site_secret['token']`
  - Destination: `/etc/nginx/secrets/site_token`
  - Destination owner/group: `root:root`
  - Destination mode: `0600`
  - The Chef file resource is marked `sensitive: true`.
- **Source file(s)**:
  - Retrieval and consumption: `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Encrypted data bag metadata: `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag
- **Usage context**: Writes the retrieved nginx site token to a root-owned local file.
- **Migration recommendation**: Store the value in Ansible Vault or the AAP credential/secrets mechanism. Deploy it with `ansible.builtin.copy` using owner `root`, group `root`, and mode `0600`. Do not place the decrypted value in ordinary inventory or source-controlled variables.

### TLS private keys and certificates

- **Variable(s)**: `node['nginx']['ssl']['certificate_path']`, `node['nginx']['ssl']['private_key_path']`, `cert_file`, `key_file`
- **Inputs**:
  - Certificate directory: `/etc/ssl/certs`
  - Private-key directory: `/etc/ssl/private`
  - Site names: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`
  - Generation command uses `openssl req -x509 -nodes -days 365 -newkey rsa:2048`.
- **Source file(s)**:
  - Generation: `cookbooks/nginx-multisite/recipes/ssl.rb`
  - Consumption: `cookbooks/nginx-multisite/recipes/sites.rb` and `cookbooks/nginx-multisite/templates/default/site.conf.erb`
- **Current storage**: Locally generated certificate and key files
- **Generation origin**: Generated locally during execution; no operator-supplied credential is required.
- **Usage context**: nginx HTTPS termination on port `443`.
- **Permissions**: Private keys use mode `0640` and owner/group `root:ssl-cert`.
- **Migration recommendation**: Preserve self-signed generation for development. For production, use managed certificates or deploy Ansible Vault-protected certificate and key material.

No Chef Vault usage, CyberArk integration, Conjur lookup, environment-variable secret lookup, database credential, API key, or embedded connection string was detected.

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
- `/etc/nginx/sites-enabled/default` should be absent
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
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

**Service endpoints to check**:

- SSH: TCP `22`
- `ci.cluster.local`: TCP `80` and `443`
- `status.cluster.local`: TCP `80` and `443`
- `test.cluster.local`: TCP `80` and `443`
- Unix socket: None configured
- Network bind address: No dedicated IP is specified; nginx listens on ports `80` and `443`.

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: 3 renders:
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks:

```bash
# Package presence
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Firewall status and expected rules
ufw status verbose
ufw status | grep -E '22|80|443'

# Validate nginx configuration
nginx -t

# Verify nginx main configuration
grep -E 'user nginx|worker_processes|worker_connections|keepalive_timeout|access_log|error_log|gzip on|sites-enabled' \
  /etc/nginx/nginx.conf

# Verify nginx security configuration
grep -E 'server_tokens|limit_req_zone|client_max_body_size|client_body_timeout|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Verify fail2ban and sysctl configuration
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf
sysctl -p /etc/sysctl.d/99-security.conf

# Verify SSH hardening
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config

# Verify ci.cluster.local
test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/nginx/sites-available/ci.cluster.local
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/

# Verify status.cluster.local
test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/nginx/sites-available/status.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/

# Verify test.cluster.local
test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/nginx/sites-available/test.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/

# Verify the default site was removed
test ! -e /etc/nginx/sites-enabled/default

# Verify site token permissions without displaying its contents
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
```