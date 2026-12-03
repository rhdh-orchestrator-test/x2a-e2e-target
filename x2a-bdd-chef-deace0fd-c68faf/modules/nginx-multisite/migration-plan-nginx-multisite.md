---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a multisite web server with HTTP and HTTPS virtual hosts, self-signed TLS certificates, static document roots, security headers, rate limits, Fail2ban, UFW, SSH hardening, and kernel network security settings. The entry recipe executes `security`, `nginx`, `ssl`, and `sites` in that order. Site names and site-specific settings are loaded dynamically from the `nginx_sites` Chef data bag; the supplied analysis does not contain the data bag item names, so those items must be exported before the Ansible role can be fully parameterized.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

No concrete site instance names are present in the supplied cookbook analysis. Site instances are loaded dynamically from the `nginx_sites` data bag by:

- `cookbooks/nginx-multisite/recipes/nginx.rb`
- `cookbooks/nginx-multisite/recipes/ssl.rb`
- `cookbooks/nginx-multisite/recipes/sites.rb`

Do not invent site names. Export the `nginx_sites` data bag and represent every item explicitly in Ansible variables. Each item must provide:

- **Site name**: `site['id']`
- **Document root**: `site['document_root']`
- **TLS enabled**: `site['ssl_enabled']`

Each site item creates:

- `/etc/nginx/sites-available/<site_name>`
- `/etc/nginx/sites-enabled/<site_name>`
- `/var/log/nginx/<site_name>_access.log`
- `/var/log/nginx/<site_name>_error.log`
- `<document_root>/index.html`

TLS-enabled items additionally create:

- `/etc/ssl/certs/<site_name>.crt`
- `/etc/ssl/private/<site_name>.key`

The prefix before the first dot in `<site_name>` identifies the static source file:

```text
<site_name_prefix>/index.html
```

For example, `www.example.com` uses `www/index.html`. These source files are not present in the supplied directory listing and must be provided separately.

### Security instances

- **fail2ban**
  - Package: `fail2ban`
  - Service: enabled and started
  - Configuration: `/etc/fail2ban/jail.local`
- **ufw**
  - Package: `ufw`
  - Default incoming policy: deny
  - Allowed services: SSH, HTTP, HTTPS
  - Firewall: enabled
- **ssh**
  - Root login: disabled
  - Password authentication: disabled
  - Restart: delayed and conditional on configuration changes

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

No provider files are used by the execution tree. The structural analysis mentions `resources/lineinfile.rb`, but no custom `lineinfile` resource is used in the execution flow.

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

No static files are listed. The `cookbook_file` resource dynamically references `<site_folder>/index.html`; those files must be supplied separately and must not be added to the migration file structure without confirmation.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The Ansible role must preserve this execution order.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Deploys `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - Configures Fail2ban defaults:
     - Ban time: `3600`
     - Find time: `600`
     - Maximum retries: `3`
     - Backend: `auto`
   - Enables these jails:
     - `sshd`: port `ssh`, log `/var/log/auth.log`, ban time `3600`, retries `3`
     - `nginx-http-auth`: ports `http,https`, log `/var/log/nginx/*error.log`, ban time `3600`, retries `3`
     - `nginx-limit-req`: ports `http,https`, log `/var/log/nginx/*error.log`, ban time `3600`, retries `10`
     - `nginx-botsearch`: ports `http,https`, log `/var/log/nginx/*access.log`, ban time `3600`, retries `2`
   - Restarts Fail2ban when its template changes.
   - Configures UFW with default incoming policy `deny`.
   - Allows TCP ports `22`, `80`, and `443`.
   - Enables UFW.
   - Deploys `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - Configures reverse-path filtering, ICMP and source-routing protections, martian logging, IPv6 disabling, SYN cookies, TCP backlog, and TCP retry settings.
   - Reloads `/etc/sysctl.d/99-security.conf` with:
     ```bash
     sysctl -p /etc/sysctl.d/99-security.conf
     ```
   - Sets `PermitRootLogin no` in `/etc/ssh/sshd_config`.
   - Sets `PasswordAuthentication no` in `/etc/ssh/sshd_config`.
   - Restarts `sshd` only when either SSH setting changes.
   - Declares `sshd` with action `nothing`.
   - Resource summary:
     - `package`: 1 resource installing 2 packages
     - `service`: 2 resources (`fail2ban`, `sshd`)
     - `template`: 2 resources
     - `execute`: 8 resources when documented defaults activate both SSH hardening conditions:
       - `ufw_default_deny`
       - `ufw_allow_ssh`
       - `ufw_allow_http`
       - `ufw_allow_https`
       - `ufw_enable`
       - `reload_sysctl`
       - `disable root login`
       - `disable password auth`

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Deploys `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - Configures:
     - Worker user: `nginx`
     - Worker processes: `auto`
     - PID file: `/run/nginx.pid`
     - Worker connections: `768`
     - `sendfile`, `tcp_nopush`, and `tcp_nodelay`: enabled
     - Keepalive timeout: `65`
     - Access log: `/var/log/nginx/access.log`
     - Error log: `/var/log/nginx/error.log`
     - Gzip: enabled
     - Includes: `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`
   - Deploys `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - Configures:
     - `server_tokens off`
     - `login` rate-limit zone: `10r/m`, `10m`
     - `api` rate-limit zone: `30r/m`, `10m`
     - Request and header buffer limits
     - Maximum request body size: `1k`
     - Client body, client header, and send timeouts: `10`
     - TLS session cache: `shared:SSL:10m`
     - TLS session timeout: `10m`
     - TLS protocols: `TLSv1.2 TLSv1.3`
     - Explicit ECDHE/DHE cipher list with preferred server ciphers
   - Enables and starts nginx.
   - Reloads nginx after global or security configuration changes.
   - Creates `/etc/nginx/secrets` owned by `root:root` with mode `0700`.
   - Loads token `site_secret['token']` from the encrypted Chef data bag `nginx_secrets`, item `site`.
   - Writes the token to `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - Creates each exported site document root with owner `nginx`, group `nginx`, and mode `0755`.
   - Deploys each corresponding static `index.html` with owner `nginx`, group `nginx`, and mode `0644`.
   - Uses the site-name prefix before the first dot to locate the static source file.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` owned by `root:root` with mode `0755`.
   - Creates `/etc/ssl/private` owned by `root:ssl-cert` with mode `0710`.
   - Generates one certificate and private key for every exported site whose `ssl_enabled` value is `true`.
   - Certificate path:
     ```text
     /etc/ssl/certs/<site_name>.crt
     ```
   - Private key path:
     ```text
     /etc/ssl/private/<site_name>.key
     ```
   - Uses a self-signed RSA 2048-bit certificate valid for `365` days with no passphrase.
   - Uses subject:
     ```text
     /C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com
     ```
   - Sets private key mode `0640`, owner `root`, and group `ssl-cert`.
   - Does not regenerate a certificate when both the certificate and key already exist.
   - Reloads nginx after generating a new certificate.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root:root` and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root:root` and mode `0755`.
   - Deploys `cookbooks/nginx-multisite/templates/default/site.conf.erb` once for every exported `nginx_sites` item to:
     ```text
     /etc/nginx/sites-available/<site_name>
     ```
   - Passes `server_name`, `document_root`, `ssl_enabled`, certificate path, and private key path to the template.
   - TLS-enabled sites:
     - Listen on port `80` and redirect to HTTPS with status `301`.
     - Listen on port `443` with TLS and HTTP/2.
     - Use TLS `1.2` and `1.3`.
     - Enable HSTS with `max-age=31536000; includeSubDomains`.
   - Non-TLS sites:
     - Listen on port `80`.
     - Do not redirect to HTTPS.
   - Common site configuration:
     - Index files: `index.html`, `index.htm`, `index.php`
     - Security headers including `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, and `Referrer-Policy`
     - Content Security Policy primarily restricted to `'self'`
     - Gzip enabled with minimum length `1024`
     - `try_files $uri $uri/ =404`
     - Denial of `.htaccess`, `.git`, and `.svn` paths
     - Per-site access and error logs
   - Creates one link per exported site:
     ```text
     /etc/nginx/sites-enabled/<site_name>
     ```
     pointing to:
     ```text
     /etc/nginx/sites-available/<site_name>
     ```
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Reloads nginx after site templates, links, or default-site removal change.

## Dependencies

**External cookbook dependencies**: None listed in the supplied `metadata.rb`.

**Supported operating systems**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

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

**Required data sources**:

- Chef encrypted data bag: `nginx_secrets`, item `site`
- Chef data bag: `nginx_sites`

## Credentials

**Detection Summary**: 1 credential detected directly, plus locally generated TLS private keys. Credential values and concrete site names are not present in the supplied files.

**Source**:

- **Provider**: Chef encrypted data bag
- **URL**: Not detected
- **Path**: `nginx_secrets` data bag, item `site`, field `token`

### Nginx site token

- **Variable**: `site_secret['token']`
- **Source file**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Chef encrypted data bag
- **Data bag reference**:
  ```ruby
  Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')
  ```
- **Destination**: `/etc/nginx/secrets/site_token`
- **Permissions**: `root:root`, mode `0600`
- **Usage context**: Written as a local nginx secret file. No consumer is visible in the supplied templates.
- **Ansible migration**: Store the token in Ansible Vault or an approved external secret manager and deploy it with `no_log: true`.

### TLS private keys

- **Variable/path pattern**: `/etc/ssl/private/<site_name>.key`
- **Source file**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally by `openssl`
- **Usage context**: Referenced by nginx as `ssl_certificate_key`.
- **Permissions**: `root:ssl-cert`, mode `0640`
- **Ansible migration**: Preserve local self-signed generation only for development or explicitly approved environments. Use managed certificate provisioning in production.

### TLS certificates

- **Variable/path pattern**: `/etc/ssl/certs/<site_name>.crt`
- **Source file**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally by `openssl`
- **Usage context**: Referenced by nginx as `ssl_certificate`.
- **Certificate type**: Self-signed RSA 2048-bit certificate valid for `365` days
- **Subject**:
  ```text
  /C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com
  ```

No HashiCorp Vault, CyberArk, Conjur, AWS Secrets Manager, environment-variable secrets, hardcoded passwords, database credentials, or API keys were detected.

## Checks for the Migration

**Files to verify**:

```text
/etc/nginx/nginx.conf
/etc/nginx/conf.d/security.conf
/etc/nginx/secrets/site_token
/etc/fail2ban/jail.local
/etc/sysctl.d/99-security.conf
/etc/ssl/certs
/etc/ssl/private
/etc/nginx/sites-available
/etc/nginx/sites-enabled
/var/log/nginx/access.log
/var/log/nginx/error.log
/var/log/auth.log
```

After exporting the `nginx_sites` data bag, add these paths for every named site:

```text
<document_root>/index.html
/etc/nginx/sites-available/<site_name>
/etc/nginx/sites-enabled/<site_name>
/var/log/nginx/<site_name>_access.log
/var/log/nginx/<site_name>_error.log
```

Add these paths for every named TLS-enabled site:

```text
/etc/ssl/certs/<site_name>.crt
/etc/ssl/private/<site_name>.key
```

**Service endpoints to check**:

- HTTP: TCP port `80`
- HTTPS: TCP port `443` when a TLS-enabled site is configured
- SSH firewall allowance: TCP port `22`
- Unix socket: none
- nginx PID file: `/run/nginx.pid`

**Templates rendered**:

- `fail2ban.jail.local.erb`: once to `/etc/fail2ban/jail.local`
- `nginx.conf.erb`: once to `/etc/nginx/nginx.conf`
- `security.conf.erb`: once to `/etc/nginx/conf.d/security.conf`
- `sysctl-security.conf.erb`: once to `/etc/sysctl.d/99-security.conf`
- `site.conf.erb`: once per exported `nginx_sites` item to `/etc/nginx/sites-available/<site_name>`

## Pre-flight checks

Run these checks after the Ansible role completes.

### Service status

```bash
systemctl status nginx
systemctl status fail2ban
systemctl status sshd
```

Expected state:

- `nginx`: enabled and active
- `fail2ban`: enabled and active
- `sshd`: active

### Package verification

```bash
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates
```

### nginx configuration validation

```bash
nginx -t
nginx -T
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf
```

Expected result:

```text
syntax is ok
test is successful
```

### Site checks

The supplied analysis contains no concrete site names. Export the `nginx_sites` data bag and run the following commands separately with the actual `<site_name>` and `<document_root>` values for every exported item:

```bash
test -d <document_root>
test -f <document_root>/index.html
test -f /etc/nginx/sites-available/<site_name>
test -L /etc/nginx/sites-enabled/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
grep -E 'server_name|listen|root|access_log|error_log' \
  /etc/nginx/sites-available/<site_name>
```

For each non-TLS site:

```bash
curl -I -H 'Host: <site_name>' http://127.0.0.1/
```

Confirm that the response does not unexpectedly redirect to HTTPS.

For each TLS-enabled site:

```bash
curl -k -I -H 'Host: <site_name>' https://127.0.0.1/
curl -I -H 'Host: <site_name>' http://127.0.0.1/
```

Confirm that HTTPS responds successfully and HTTP returns a `301` redirect to HTTPS.

### TLS checks

Run separately for every exported TLS-enabled site:

```bash
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key
stat -c '%A %U:%G %n' \
  /etc/ssl/certs/<site_name>.crt \
  /etc/ssl/private/<site_name>.key
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -dates
openssl x509 -noout -modulus -in /etc/ssl/certs/<site_name>.crt | openssl sha256
openssl rsa -noout -modulus -in /etc/ssl/private/<site_name>.key | openssl sha256
```

The certificate and key modulus hashes must match.

### nginx port checks

```bash
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN
```

Expected result:

- nginx listens on port `80`.
- nginx listens on port `443` when at least one TLS-enabled site is configured.

### Firewall checks

```bash
ufw status verbose
ufw status numbered
ufw status | grep -E '22/tcp|80/tcp|443/tcp'
```

Expected result:

- Default incoming policy is deny.
- TCP ports `22`, `80`, and `443` are allowed.
- UFW is active.

### Fail2ban checks

```bash
fail2ban-client ping
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
```

Expected result:

- Fail2ban reports `pong`.
- All four configured jails are enabled.
- SSH uses `/var/log/auth.log`.
- nginx jails use the configured nginx access and error logs.

### SSH hardening checks

```bash
grep -E '^[[:space:]]*PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config
grep -E '^[[:space:]]*PasswordAuthentication[[:space:]]+no' /etc/ssh/sshd_config
sshd -t
```

Expected result:

- Root login is disabled.
- Password authentication is disabled.
- SSH configuration syntax is valid.

### Sysctl checks

```bash
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
grep -E 'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|disable_ipv6|tcp_syncookies|tcp_max_syn_backlog' \
  /etc/sysctl.d/99-security.conf
```

Expected values include:

```text
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.icmp_echo_ignore_all = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
```