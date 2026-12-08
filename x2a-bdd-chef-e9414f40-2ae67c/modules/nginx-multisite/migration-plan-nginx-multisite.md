---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx with three SSL-enabled virtual hosts—**ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**—on HTTP port `80` and HTTPS port `443`, with HTTP-to-HTTPS redirects and self-signed certificates. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies nginx, firewall, SSH, kernel, and fail2ban configuration; creates site document roots and content; generates certificates; enables virtual hosts; and retrieves a token from an encrypted Chef data bag before writing it as plaintext with restrictive permissions to `/etc/nginx/secrets/site_token`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect; self-signed RSA certificate; certificate `/etc/ssl/certs/ci.cluster.local.crt`; private key `/etc/ssl/private/ci.cluster.local.key`; configuration `/etc/nginx/sites-available/ci.cluster.local`; enabled link `/etc/nginx/sites-enabled/ci.cluster.local`; logs `/var/log/nginx/ci.cluster.local_access.log` and `/var/log/nginx/ci.cluster.local_error.log`

- **status.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect; self-signed RSA certificate; certificate `/etc/ssl/certs/status.cluster.local.crt`; private key `/etc/ssl/private/status.cluster.local.key`; configuration `/etc/nginx/sites-available/status.cluster.local`; enabled link `/etc/nginx/sites-enabled/status.cluster.local`; logs `/var/log/nginx/status.cluster.local_access.log` and `/var/log/nginx/status.cluster.local_error.log`

- **test.cluster.local**: SSL-enabled nginx virtual host
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`, HTTPS `443`
  - Key Config: HTTP-to-HTTPS redirect; self-signed RSA certificate; certificate `/etc/ssl/certs/test.cluster.local.crt`; private key `/etc/ssl/private/test.cluster.local.key`; configuration `/etc/nginx/sites-available/test.cluster.local`; enabled link `/etc/nginx/sites-enabled/test.cluster.local`; logs `/var/log/nginx/test.cluster.local_access.log` and `/var/log/nginx/test.cluster.local_error.log`

Security configuration groups:

- **fail2ban**: enabled by default; package and service are both `fail2ban`
- **ufw**: enabled by default; allows SSH, HTTP, and HTTPS
- **ssh**: disables root login and password authentication

## File Structure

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

No provider files are used by the reachable execution flow.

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

No static file under `files/` is present in the supplied directory listing. The recipes reference dynamic `cookbook_file` sources `ci/index.html`, `status/index.html`, and `test/index.html`; these source files must be supplied separately for an equivalent Ansible deployment.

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
   - The migration must preserve this execution order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs the `fail2ban` and `ufw` packages.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures the `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails. The detailed jail settings should be treated as unverified unless the template contents are available.
   - Applies UFW default-deny policy and allows SSH `22/tcp`, HTTP `80/tcp`, and HTTPS `443/tcp`.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies the SSH settings `PermitRootLogin no` and `PasswordAuthentication no` because the corresponding attributes are enabled.
   - Declares `sshd` for notification-driven restart.
   - Resource summary: one package resource, two service declarations, two templates, and eight execute resources.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with restrictive permissions.
   - Loads `nginx_secrets/site` from an encrypted Chef data bag and writes its `token` field to `/etc/nginx/secrets/site_token`.
   - Creates the three document roots:
     - `/var/www/ci.cluster.local`
     - `/var/www/status.cluster.local`
     - `/var/www/test.cluster.local`
   - Deploys the three content sources:
     - `ci/index.html` to `/var/www/ci.cluster.local/index.html`
     - `status/index.html` to `/var/www/status.cluster.local/index.html`
     - `test/index.html` to `/var/www/test.cluster.local/index.html`
   - Iterations: three site iterations, explicitly `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
   - Resource summary: one package, two templates, one service, four directories, one file, and three `cookbook_file` resources.
   - Detailed nginx directives and ownership/mode values should be treated as unverified unless the referenced templates and resource properties are available.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` and `/etc/ssl/private`.
   - Uses the configured paths:
     - `node['nginx']['ssl']['certificate_path']`: `/etc/ssl/certs`
     - `node['nginx']['ssl']['private_key_path']`: `/etc/ssl/private`
   - Generates certificates and keys for `ci.cluster.local`:
     - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
     - Key: `/etc/ssl/private/ci.cluster.local.key`
   - Generates certificates and keys for `status.cluster.local`:
     - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
     - Key: `/etc/ssl/private/status.cluster.local.key`
   - Generates certificates and keys for `test.cluster.local`:
     - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
     - Key: `/etc/ssl/private/test.cluster.local.key`
   - Certificate generation is skipped when the corresponding certificate and key already exist.
   - Iterations: three certificate iterations, explicitly `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
   - The analyzed command generates self-signed RSA certificates with 2048-bit keys, no passphrase, and approximately 365-day validity. Other certificate details should be verified against the actual command.
   - Resource summary: one package, one group, two directories, and three execute resources.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available`.
   - Creates `/etc/nginx/sites-enabled`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`.
   - Links `/etc/nginx/sites-enabled/ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`.
   - Links `/etc/nginx/sites-enabled/status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`.
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` for `test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`.
   - Links `/etc/nginx/sites-enabled/test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Iterations: three site iterations, explicitly `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
   - Each site is configured with document root, certificate path, private-key path, and `ssl_enabled: true`.
   - The analyzed structure confirms HTTP and HTTPS listeners and the redirect flow. Detailed TLS, HSTS, headers, gzip, logging, and access-control directives should be verified against `site.conf.erb`.
   - Resource summary: two directories, three templates, three links, and one file.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata; this claim is unverified without metadata analysis.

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

**Supported platforms**: Ubuntu `>= 18.04` and CentOS `>= 7.0`; platform support is unverified without the supporting metadata.

**Firewall access**:

- SSH: `22/tcp`
- HTTP: `80/tcp`
- HTTPS: `443/tcp`

## Credentials

**Detection Summary**: 1 credential detected across 1 data-bag source and 1 consuming recipe.

**Source**:
  - **Provider**: Internal Chef encrypted data bag
  - **URL**: None detected
  - **Path**: `data_bags/nginx_secrets/site.json`
  - **Storage**: Chef encrypted data bag using `aes-256-cbc`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`, followed by `site_secret['token']`
- **Source file(s)**:
  - Definition/source: `data_bags/nginx_secrets/site.json`
  - Consumption: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Encrypted Chef data bag; after retrieval, the token is written as plaintext to `/etc/nginx/secrets/site_token`
- **Usage context**: The retrieved token is written to `/etc/nginx/secrets/site_token` with owner `root:root` and mode `0600`
- **Secret origin**: Retrieved externally from the encrypted Chef data bag; it is not operator-supplied as a plaintext Ansible variable and is not generated locally
- **Migration handling**: Do not copy the token into variables, logs, examples, checks, or migration documentation. Preserve the data-bag/provider context and use an equivalent protected secret-store lookup.

The `nginx_sites` data bags contain non-secret configuration values for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, including `id`, `document_root`, and `ssl_enabled`.

No Chef Vault, CyberArk, Conjur, environment-variable secret, embedded database credential, API key, or hardcoded plaintext password was detected.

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
- `/etc/nginx/sites-enabled/default` must be absent
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/nginx/secrets/site_token`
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

- `ci.cluster.local`: ports `80` and `443`
- `status.cluster.local`: ports `80` and `443`
- `test.cluster.local`: ports `80` and `443`
- SSH: port `22`
- Services: `nginx`, `fail2ban`, and `sshd`

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: 1 render
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: 3 renders
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks:

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Configuration validation
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'
sshd -t

# Network and firewall checks
ufw status verbose
ufw status numbered
ss -tlnp | grep -E ':(22|80|443)\b'
```

Expected results:

- `nginx` and `fail2ban` are enabled and active.
- `sshd` is active and configuration validation succeeds.
- nginx configuration validation reports successful syntax and test results.
- UFW is active with default incoming policy `deny`.
- Ports `22/tcp`, `80/tcp`, and `443/tcp` are allowed.
- nginx listens on ports `80` and `443`.

### ci.cluster.local

```bash
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/ | head

test -d /var/www/ci.cluster.local
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local
```

Expected results:

- HTTP returns `301` and redirects to `https://ci.cluster.local/...`.
- HTTPS returns `200`.
- Content is served from `/var/www/ci.cluster.local/index.html`.
- The certificate, key, document root, and enabled-site link exist.

### status.cluster.local

```bash
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/ | head

test -d /var/www/status.cluster.local
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local
```

Expected results:

- HTTP returns `301` and redirects to `https://status.cluster.local/...`.
- HTTPS returns `200`.
- Content is served from `/var/www/status.cluster.local/index.html`.
- The certificate, key, document root, and enabled-site link exist.

### test.cluster.local

```bash
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/ | head

test -d /var/www/test.cluster.local
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local
```

Expected results:

- HTTP returns `301` and redirects to `https://test.cluster.local/...`.
- HTTPS returns `200`.
- Content is served from `/var/www/test.cluster.local/index.html`.
- The certificate, key, document root, and enabled-site link exist.

### TLS certificate checks

```bash
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates

stat -c '%U:%G %a %n' \
  /etc/ssl/private/ci.cluster.local.key \
  /etc/ssl/private/status.cluster.local.key \
  /etc/ssl/private/test.cluster.local.key
```

Expected results:

- Each certificate identifies its corresponding site.
- Each certificate is self-signed and has approximately 365 days of validity.
- Each key is an RSA 2048-bit key.
- Private keys have the expected protected ownership and permissions.

### Secret file checks

```bash
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token
```

Expected result:

```text
root:root 600 /etc/nginx/secrets/site_token
```

Do not print the file contents.

### SSH hardening checks

```bash
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t
```

Expected results:

- Root SSH login is disabled.
- SSH password authentication is disabled.
- `sshd -t` succeeds.

### Kernel security checks

```bash
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
```

Expected values:

```text
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv4.tcp_syncookies = 1
```

### fail2ban checks

```bash
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
```

Expected result:

- The `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails are loaded.
- The `sshd` jail and nginx log monitoring use the configured log files.

### Log checks

```bash
tail -n 20 /var/log/nginx/access.log
tail -n 20 /var/log/nginx/error.log
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log
tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log
tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
```

Expected result:

- Requests to `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` appear in their corresponding access logs.
- nginx logs contain no configuration or certificate errors.
- nginx and fail2ban report successful startup.