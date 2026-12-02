---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` configures an nginx web server with security hardening, Fail2ban, UFW firewall rules, SSH restrictions, kernel network settings, optional self-signed TLS certificates, virtual hosts, and static site content. The reported execution order is `security` → `nginx` → `ssl` → `sites`. The supplied analysis does not include the cookbook attributes, template contents, platform metadata, or the actual `nginx_sites` data bag items; those values must be verified and supplied before site-specific migration tasks can be completed.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **nginx**
  - Purpose: Web server and HTTP/HTTPS virtual-host service.
  - Location/Path: `/etc/nginx`
  - Port/Socket: TCP `80`; TCP `443` when SSL-enabled sites are configured; PID file `/run/nginx.pid`
  - Key Config: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-available`, and `/etc/nginx/sites-enabled`. Reported settings include worker user `nginx`, automatic worker processes, 768 worker connections, gzip, TLS 1.2/1.3, request limits, rate zones, and security headers. Template contents require verification.

- **fail2ban**
  - Purpose: Intrusion prevention for SSH and nginx log-based jails.
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: Monitors SSH, HTTP, and HTTPS logs.
  - Key Config: Reported jails are `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch`. Reported defaults include ban time `3600`, find time `600`, and backend `auto`; template contents require verification.

- **ufw**
  - Purpose: Host firewall.
  - Location/Path: UFW system configuration.
  - Port/Socket: Allows TCP `22`, `80`, and `443`.
  - Key Config: Reported default incoming policy is `deny`, with UFW enabled after SSH, HTTP, and HTTPS rules are applied.

- **sshd**
  - Purpose: SSH administration service.
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: TCP `22`
  - Key Config: Reported settings are `PermitRootLogin no` and `PasswordAuthentication no`; the source attributes require verification.

- **nginx site instances**
  - Purpose: Site-specific HTTP and optional HTTPS virtual hosts.
  - Location/Path: Configured document roots from the `nginx_sites` data bag; configurations under `/etc/nginx/sites-available/<site_name>`.
  - Port/Socket: TCP `80`; TCP `443` for SSL-enabled sites.
  - Key Config: Each reported item contains `id`, `document_root`, and `ssl_enabled`, but the actual data bag item names and values were not supplied. Exact site instances cannot be enumerated without inventing data.

- **SSL certificate instances**
  - Purpose: Self-signed certificates for SSL-enabled sites.
  - Location/Path: `/etc/ssl/certs/<site_name>.crt` and `/etc/ssl/private/<site_name>.key`
  - Port/Socket: Used by TCP `443`.
  - Key Config: Reported certificate validity is 365 days, using RSA 2048-bit keys and the subject format configured by the recipe. Certificate-generation behavior requires verification against the recipe and attributes.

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

No provider files are used by the execution tree.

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

No static files were listed in the supplied file structure. The reported `cookbook_file` resource references dynamic site-specific files such as `<site_folder>/index.html`; those source files were not included and must be located separately.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The reported ordering is security configuration, nginx installation, SSL preparation, and site deployment.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Deploys `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Reported Fail2ban jails are:
     - `sshd`, using `/var/log/auth.log`.
     - `nginx-http-auth`, using `/var/log/nginx/*error.log`.
     - `nginx-limit-req`, using `/var/log/nginx/*error.log`.
     - `nginx-botsearch`, using `/var/log/nginx/*access.log`.
   - Configures UFW with default incoming policy `deny`.
   - Allows SSH on TCP `22`.
   - Allows HTTP on TCP `80`.
   - Allows HTTPS on TCP `443`.
   - Enables UFW.
   - Deploys `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Reported kernel settings include reverse-path filtering, disabled redirects and source routing, martian logging, SYN cookies, TCP retry limits, and IPv6 disablement. These values require verification from the template.
   - Reported sysctl reload command is `sysctl -p /etc/sysctl.d/99-security.conf`; notification behavior requires verification.
   - Reported SSH settings are:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - The source attribute values controlling these settings require verification from `cookbooks/nginx-multisite/attributes/default.rb`.
   - The reported target service for SSH changes is `sshd`; restart notification behavior requires verification.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Deploys `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Deploys `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Loads the reported encrypted data bag item `nginx_secrets/site` and reads field `token`.
   - Writes the reported token to `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - The encrypted data bag reference is not present in the supplied structured execution analysis and must be verified.
   - Iterates over the `nginx_sites` data bag. Actual item names are unavailable, so no site loop can be expanded with exact names.
   - For each verified data bag item, the reported behavior is:
     - Use the item `id` as `site_name`.
     - Create the configured `document_root` with owner `nginx`, group `nginx`, and mode `0755`.
     - Calculate `site_folder` as the first component of `site_name` split on `.`.
     - Deploy `<site_folder>/index.html` to `<document_root>/index.html` with owner `nginx`, group `nginx`, and mode `0644`.
   - The data bag schema and static source-file behavior require verification.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Iterates over the `nginx_sites` data bag.
   - Actual site names and SSL-enabled values are unavailable, so no SSL loop can be expanded with exact names.
   - For every verified item whose `ssl_enabled` value is true, the reported paths are:
     - Certificate: `/etc/ssl/certs/<site_name>.crt`
     - Private key: `/etc/ssl/private/<site_name>.key`
   - The reported certificate command uses a self-signed RSA 2048-bit certificate valid for 365 days.
   - Generated private keys are reported as mode `0640`, owner `root`, and group `ssl-cert`.
   - Certificate-generation and reload notification behavior require verification from the recipe and attributes.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root`, group `root`, and mode `0755`.
   - Iterates over the `nginx_sites` data bag.
   - Actual site names and values are unavailable, so no site loop can be expanded with exact names.
   - For every verified item, the reported behavior is:
     - Deploy `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>`.
     - Use the item `id` as `server_name`.
     - Use `document_root` as the nginx root.
     - Use `ssl_enabled` to select HTTP-only or HTTP/HTTPS behavior.
     - Use `/etc/ssl/certs/<site_name>.crt` and `/etc/ssl/private/<site_name>.key` for SSL-enabled sites.
     - Create `/etc/nginx/sites-enabled/<site_name>` as a link to `/etc/nginx/sites-available/<site_name>`.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - The reported template behavior includes HTTP port `80`, optional HTTPS port `443`, HTTP-to-HTTPS redirects, HTTP/2, HSTS, security headers, gzip, restricted file access, and per-site logs. Template contents require verification.

## Dependencies

**External cookbook dependencies**: None were listed in the supplied execution analysis. Cookbook metadata and platform support were not supplied and require verification.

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
- `ufw`

**Ansible collection considerations**:
- `community.general` for UFW management.
- `community.crypto` for private keys and certificates.
- `ansible.posix` for sysctl management.

These collection and platform requirements are migration recommendations, not independently verified cookbook metadata.

## Credentials

**Detection Summary**: 1 credential reported in 1 recipe; the structured execution analysis does not independently confirm the encrypted data bag operation.

**Source**:
  - **Provider**: Reported Chef encrypted data bag
  - **URL**: None detected
  - **Path**: Data bag `nginx_secrets`, item `site`, field `token`

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Reported Chef encrypted data bag
- **Data bag reference**: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **File permissions**: Owner `root`, group `root`, mode `0600`
- **Migration handling**: Store the token in Ansible Vault or an approved external secret manager. Use `no_log: true` when retrieving and writing it. Do not place it in plaintext inventory or ordinary role defaults.

Generated TLS private keys are sensitive key material but are reported as locally generated rather than retrieved from a credential provider.

## Checks for the Migration

**Files to verify**:
- `cookbooks/nginx-multisite/attributes/default.rb`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssl/certs`
- `/etc/ssl/private`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
- `/etc/nginx/sites-enabled/default` must be absent
- `/run/nginx.pid`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/auth.log`
- Verified site document roots and `index.html` files
- Verified site certificate files
- Verified site private keys
- Verified site configurations and enabled links
- Verified per-site access and error logs

**Service endpoints to check**:
- `sshd`: TCP `22`
- `nginx` HTTP: TCP `80`
- `nginx` HTTPS: TCP `443` when an SSL-enabled site exists
- `nginx` PID: `/run/nginx.pid`

**Templates rendered**:
- `fail2ban.jail.local.erb`: once to `/etc/fail2ban/jail.local`; count requires verification.
- `nginx.conf.erb`: once to `/etc/nginx/nginx.conf`; count requires verification.
- `security.conf.erb`: once to `/etc/nginx/conf.d/security.conf`; count requires verification.
- `sysctl-security.conf.erb`: once to `/etc/sysctl.d/99-security.conf`; count requires verification.
- `site.conf.erb`: once per verified `nginx_sites` item; exact count is unavailable because the data bag contents were not supplied.

## Pre-flight checks:

```bash
# Package and service status
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

systemctl status nginx
systemctl status fail2ban
systemctl status sshd
systemctl status ufw 2>/dev/null || true

# nginx instance
nginx -t
ss -tlnp | grep ':80'
ss -tlnp | grep ':443' || true
test -f /run/nginx.pid
grep -E 'include .*conf.d/\*\.conf|include .*sites-enabled/\*' /etc/nginx/nginx.conf

# fail2ban instance
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# ufw instance
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# sshd instance
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t

# Kernel security configuration
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.accept_redirects
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv6.conf.all.disable_ipv6

# SSL directories and verified SSL site instances
stat -c '%A %U:%G %n' /etc/ssl/certs
stat -c '%A %U:%G %n' /etc/ssl/private

# Replace <site_name> with every verified SSL-enabled site name.
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -dates
openssl rsa -in /etc/ssl/private/<site_name>.key -check -noout

# Secret file without exposing its contents
stat -c '%A %U:%G %n' /etc/nginx/secrets
stat -c '%A %U:%G %n' /etc/nginx/secrets/site_token

# Replace <site_name> and <document_root> with every verified site instance.
test -f /etc/nginx/sites-available/<site_name>
test -L /etc/nginx/sites-enabled/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
grep -E 'server_name <site_name>|root |listen 80|listen 443' \
  /etc/nginx/sites-available/<site_name>

stat -c '%A %U:%G %n' <document_root>
stat -c '%A %U:%G %n' <document_root>/index.html

# SSL-enabled verified site
grep -E 'return 301 https://|listen 443 ssl http2|ssl_certificate |ssl_certificate_key ' \
  /etc/nginx/sites-available/<site_name>
curl -I -H 'Host: <site_name>' http://127.0.0.1/
curl -k -I --resolve <site_name>:443:127.0.0.1 https://<site_name>/

# Non-SSL verified site
grep -E 'listen 80|root ' /etc/nginx/sites-available/<site_name>
curl -I -H 'Host: <site_name>' http://127.0.0.1/

# Logs
journalctl -u nginx --no-pager -n 100
journalctl -u fail2ban --no-pager -n 100
tail -n 100 /var/log/nginx/access.log
tail -n 100 /var/log/nginx/error.log
tail -n 100 /var/log/auth.log

# Replace <site_name> with every verified site instance.
tail -n 50 /var/log/nginx/<site_name>_access.log
tail -n 50 /var/log/nginx/<site_name>_error.log
```

The exact `nginx_sites` data bag items, document roots, SSL settings, static source files, and site names must be obtained before the migration can be considered complete.