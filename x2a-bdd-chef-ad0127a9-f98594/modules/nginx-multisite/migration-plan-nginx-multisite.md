---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures an nginx web server with dynamically discovered virtual-host sites sourced from the `nginx_sites` Chef data bag. It installs and configures nginx, optional self-signed TLS certificates, static site content, security headers, rate limits, Fail2ban, UFW, SSH hardening, and kernel network-security settings. The execution order is `security`, `nginx`, `ssl`, then `sites`. No individual `nginx_sites` item names or values were supplied; they must be exported and inventoried before site-specific Ansible entries, certificate resources, templates, links, and validation checks can be finalized.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

No concrete site instances were present in the supplied analysis. Site instances are dynamically loaded from the `nginx_sites` data bag and must not be invented.

The data-bag inventory must provide, at minimum:

- `id`: nginx `server_name` and site name
- `document_root`: site document root
- `ssl_enabled`: controls HTTPS and certificate generation

For every discovered data-bag item, create an explicit Ansible site entry with:

- **Site name**: value of `id`
  - Location/Path: value of `document_root`
  - Port/Socket: HTTP `80`; HTTPS `443` when `ssl_enabled` is true
  - Key Config: static source `<site_name.split('.')[0]>/index.html`
  - Certificate: `/etc/ssl/certs/<site_name>.crt` when TLS is enabled
  - Private key: `/etc/ssl/private/<site_name>.key` when TLS is enabled
  - Access log: `/var/log/nginx/<site_name>_access.log`
  - Error log: `/var/log/nginx/<site_name>_error.log`

### Security services

- **fail2ban**
  - Installs, enables, and starts the `fail2ban` service.
  - Configuration path: `/etc/fail2ban/jail.local`
- **ufw**
  - Installs UFW.
  - Default incoming policy: deny.
  - Allows SSH, HTTP, and HTTPS.
  - Enables the firewall.
- **ssh**
  - Disables root SSH login.
  - Disables SSH password authentication.
  - Delayed-restarts `sshd` when either setting changes.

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

No provider files are used by the execution tree. The analyzed `resources/lineinfile.rb` custom resource is not invoked by any executed recipe and is excluded.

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

No static file path under `files/default/` or `files/` is listed. The cookbook uses a dynamic `cookbook_file` source of `<site_folder>/index.html`; the corresponding source files must be located after the site inventory is exported.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Ansible task includes must preserve this order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures Fail2ban defaults:
     - Ban time: `3600`
     - Find time: `600`
     - Maximum retries: `3`
     - Backend: `auto`
   - Configures the following jails:
     - `sshd`: port `ssh`, log `/var/log/auth.log`, ban time `3600`, max retries `3`
     - `nginx-http-auth`: ports `http,https`, log `/var/log/nginx/*error.log`, ban time `3600`, max retries `3`
     - `nginx-limit-req`: ports `http,https`, log `/var/log/nginx/*error.log`, ban time `3600`, max retries `10`
     - `nginx-botsearch`: ports `http,https`, log `/var/log/nginx/*access.log`, ban time `3600`, max retries `2`
   - Configures UFW with default incoming deny and allows:
     - SSH, TCP `22`
     - HTTP, TCP `80`
     - HTTPS, TCP `443`
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Applies reverse-path filtering, redirect and source-route protection, martian logging, ICMP restrictions, IPv6 disablement, and TCP SYN protection.
   - Reloads the sysctl file with:
     ```bash
     sysctl -p /etc/sysctl.d/99-security.conf
     ```
   - Sets `/etc/ssh/sshd_config` to:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - Delayed-restarts `sshd` after SSH configuration changes.
   - Iterations: the UFW rule operations execute for default policy, SSH, HTTP, HTTPS, and firewall enablement.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs `nginx`.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Configures:
     - Worker user `nginx`
     - Worker processes `auto`
     - PID file `/run/nginx.pid`
     - Worker connections `768`
     - Access log `/var/log/nginx/access.log`
     - Error log `/var/log/nginx/error.log`
     - Gzip
     - `/etc/nginx/conf.d/*.conf`
     - `/etc/nginx/sites-enabled/*`
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures nginx version hiding, rate limits, request buffers, timeouts, TLS protocols, session settings, cipher configuration, and server cipher preference.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets` with owner `root:root` and mode `0700`.
   - Writes the encrypted data-bag token to `/etc/nginx/secrets/site_token` with owner `root:root` and mode `0600`.
   - Creates each discovered site document root with owner `nginx:nginx` and mode `0755`.
   - Computes `site_folder = site_name.split('.').first`.
   - Deploys `<site_folder>/index.html` to `<document_root>/index.html` with owner `nginx:nginx` and mode `0644`.
   - Iterations: site document-root and static-file resources remain pending until the exact `nginx_sites` item names and values are inventoried.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner `root:root` and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root:ssl-cert` and mode `0710`.
   - Generates certificates only for discovered sites with `ssl_enabled: true`.
   - Uses:
     - Certificate: `/etc/ssl/certs/<site_name>.crt`
     - Private key: `/etc/ssl/private/<site_name>.key`
   - Generates self-signed RSA `2048` certificates valid for `365` days.
   - Uses the site name as the certificate common name.
   - Applies private-key mode `0640` and ownership `root:ssl-cert`.
   - Skips generation when both certificate and key already exist.
   - Delayed-reloads nginx after certificate generation.
   - Iterations: no SSL-enabled site names were supplied; explicit certificate resources must be added after data-bag inventory.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root:root` and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root:root` and mode `0755`.
   - Iterations: directory creation runs two times for:
     - `/etc/nginx/sites-available`
     - `/etc/nginx/sites-enabled`
   - Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` once per discovered site to `/etc/nginx/sites-available/<site_name>` with mode `0644`.
   - Passes `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file` to the template.
   - Creates `/etc/nginx/sites-enabled/<site_name>` as a link to `/etc/nginx/sites-available/<site_name>`.
   - Configures HTTP on port `80`.
   - SSL-enabled sites redirect HTTP to HTTPS and provide HTTPS on port `443` with HTTP/2, certificates, private keys, and one-year HSTS including subdomains.
   - Non-SSL sites serve HTTP only.
   - Serves `index.html`, `index.htm`, and `index.php`.
   - Adds security headers, gzip, 404 handling, path denial for `.htaccess`, `.git`, and `.svn`, and site-specific access and error logs.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Delayed-reloads nginx when site templates, links, or default-site removal changes.
   - Iterations: exact site names and rendered paths remain pending until the `nginx_sites` data bag is exported.

## Dependencies

**External cookbook dependencies**: None listed.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`
- `nginx`
- `sshd`

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

The recipes use UFW and Debian-style nginx site directories. Validate package names, service names, firewall behavior, and nginx paths on CentOS before claiming semantic parity.

## Credentials

**Detection Summary**: One directly detected credential is stored in an encrypted Chef data bag. TLS private keys are also sensitive files generated locally. Template contents, attribute values, and encrypted data-bag usage require source-file verification because the supplied structured analysis does not expose those details.

**Source**:

- **Provider**: Chef encrypted data bag
- **Data bag**: `nginx_secrets`
- **Item**: `site`
- **URL**: None detected
- **Path**: No external vault path detected

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Chef encrypted data-bag item `nginx_secrets/site`
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **Permissions**: `root:root`, mode `0600`
- **Migration storage**: Ansible Vault, AAP credentials, or an approved external secret manager
- **Migration handling**: Use `no_log: true`; never commit the token to plaintext variables.

### TLS private keys

- **Variable(s)**: `/etc/ssl/private/<site_name>.key`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally by OpenSSL
- **Usage context**: nginx HTTPS virtual-host private keys
- **Permissions**: `root:ssl-cert`, mode `0640`
- **Migration handling**: Do not print key contents and preserve the existing-file guard.

### TLS certificates

- **Variable(s)**: `/etc/ssl/certs/<site_name>.crt`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Locally generated self-signed certificates
- **Usage context**: nginx HTTPS virtual hosts
- **Certificate properties**: RSA `2048`, validity `365` days, common name equal to the site name, subject organization `Example Org`
- **Migration handling**: Preserve self-signed generation only when appropriate for the target environment; use approved certificate management for production.

No HashiCorp Vault, CyberArk, AWS Secrets Manager, Conjur, plaintext password, API key, database credential, or environment-variable secret reference was detected.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` must be absent
- `/etc/ssl/certs`
- `/etc/ssl/private`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/auth.log`
- `<document_root>/index.html` for every inventoried site
- `/etc/nginx/sites-available/<site_name>` for every inventoried site
- `/etc/nginx/sites-enabled/<site_name>` for every inventoried site
- `/var/log/nginx/<site_name>_access.log` for every inventoried site
- `/var/log/nginx/<site_name>_error.log` for every inventoried site
- `/etc/ssl/certs/<site_name>.crt` for every inventoried SSL-enabled site
- `/etc/ssl/private/<site_name>.key` for every inventoried SSL-enabled site

**Service endpoints to check**:

- HTTP: TCP port `80`
- HTTPS: TCP port `443` for inventoried SSL-enabled sites
- SSH: TCP port `22`
- nginx PID: `/run/nginx.pid`

**Templates rendered**:

- `fail2ban.jail.local.erb`: once to `/etc/fail2ban/jail.local`
- `nginx.conf.erb`: once to `/etc/nginx/nginx.conf`
- `security.conf.erb`: once to `/etc/nginx/conf.d/security.conf`
- `sysctl-security.conf.erb`: once to `/etc/sysctl.d/99-security.conf`
- `site.conf.erb`: once per inventoried `nginx_sites` item to `/etc/nginx/sites-available/<site_name>`

Before implementation, verify the five template contents, the attributes file, the encrypted data-bag load, and the complete analyzed-file inventory. The supplied validation material identifies these items as not fully represented in the structured analysis.

## Pre-flight checks

No concrete site names were supplied, so site-specific checks cannot be expanded without inventing instances. Export the `nginx_sites` data bag first, then add one named validation block per discovered item.

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# Configuration validation
nginx -t
nginx -T
sshd -t
fail2ban-client ping
fail2ban-client status

# Firewall validation
ufw status verbose
ufw status numbered

# Kernel configuration validation
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
cat /etc/sysctl.d/99-security.conf

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config

# Fail2ban jails
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Listening ports
ss -tlnp | grep -E ':(80|443)\b'

# Default-site removal
test ! -e /etc/nginx/sites-enabled/default

# Secret-file permissions; do not print token contents
stat -c '%U:%G %a %n' /etc/nginx/secrets /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token

# General logs
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/auth.log
```

Expected baseline results:

- `nginx` and `fail2ban` are active and enabled.
- `sshd` is active and passes `sshd -t`.
- `nginx -t` succeeds.
- UFW is active with default incoming deny and TCP ports `22`, `80`, and `443` allowed.
- Root SSH login and password authentication are disabled.
- The four named Fail2ban jails are available.
- nginx listens on port `80` and on port `443` when at least one inventoried site has `ssl_enabled: true`.
- The default nginx site is absent.
- `/etc/nginx/secrets` is `root:root` mode `0700`.
- `/etc/nginx/secrets/site_token` is `root:root` mode `0600`.
- Site-specific HTTP, HTTPS, certificate, key, document-root, symlink, and log checks must be added individually after exact site names and values are exported from `nginx_sites`.