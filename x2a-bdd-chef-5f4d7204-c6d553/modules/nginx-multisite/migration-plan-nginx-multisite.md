---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx with three SSL-enabled virtual sites—**ci.cluster.local**, **status.cluster.local**, and **test.cluster.local**. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies nginx, firewall, SSH, and kernel security settings; generates self-signed certificates; deploys static site content and virtual-host configurations; redirects HTTP to HTTPS; and writes a token retrieved from an encrypted Chef data bag to `/etc/nginx/secrets/site_token` as a sensitive root-owned file with mode `0600`.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

The `nginx_sites` data bag contains exactly three site instances used by the `nginx`, `ssl`, and `sites` recipes.

- **ci.cluster.local**: CI static site
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/ci.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/ci.cluster.local`
  - Access log: `/var/log/nginx/ci.cluster.local_access.log`
  - Error log: `/var/log/nginx/ci.cluster.local_error.log`
  - Static content source: `ci/index.html`
  - Static content destination: `/var/www/ci.cluster.local/index.html`

- **status.cluster.local**: Status static site
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/status.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/status.cluster.local`
  - Access log: `/var/log/nginx/status.cluster.local_access.log`
  - Error log: `/var/log/nginx/status.cluster.local_error.log`
  - Static content source: `status/index.html`
  - Static content destination: `/var/www/status.cluster.local/index.html`

- **test.cluster.local**: Test static site
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - SSL: Enabled
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Site configuration: `/etc/nginx/sites-available/test.cluster.local`
  - Enabled link: `/etc/nginx/sites-enabled/test.cluster.local`
  - Access log: `/var/log/nginx/test.cluster.local_access.log`
  - Error log: `/var/log/nginx/test.cluster.local_error.log`
  - Static content source: `test/index.html`
  - Static content destination: `/var/www/test.cluster.local/index.html`

**Security areas**:

- **fail2ban**
  - Enabled by `default['security']['fail2ban']['enabled'] = true`
  - Installs and enables the `fail2ban` service
- **ufw**
  - Enabled by `default['security']['ufw']['enabled'] = true`
  - Applies a default deny policy and permits SSH, HTTP, and HTTPS
- **ssh**
  - Disables root login through `default['security']['ssh']['disable_root'] = true`
  - Disables password authentication through `default['security']['ssh']['password_auth'] = false`

## File Structure

```text
cookbooks/nginx-multisite/
├── attributes/
│   └── default.rb
├── recipes/
│   ├── default.rb
│   ├── security.rb
│   ├── nginx.rb
│   ├── ssl.rb
│   └── sites.rb
├── resources/
│   └── lineinfile.rb
└── templates/
    └── default/
        ├── fail2ban.jail.local.erb
        ├── nginx.conf.erb
        ├── security.conf.erb
        ├── site.conf.erb
        └── sysctl-security.conf.erb

data_bags/
├── nginx_secrets/
│   └── site.json
└── nginx_sites/
    ├── ci.cluster.local.json
    ├── status.cluster.local.json
    └── test.cluster.local.json
```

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

No provider file is used by the reachable execution flow. The analyzed `cookbooks/nginx-multisite/resources/lineinfile.rb` custom resource is not invoked by these recipes.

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

No static file under `files/default/*` or `files/*` is present in the supplied directory listing. The recipes reference `ci/index.html`, `status/index.html`, and `test/index.html` through `cookbook_file`; those source files must be supplied separately when implementing the Ansible role.

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order from `cookbooks/nginx-multisite/recipes/default.rb`:

1. `security`
2. `nginx`
3. `ssl`
4. `sites`

### 1. `security` (`cookbooks/nginx-multisite/recipes/security.rb`)

- Installs the `fail2ban` and `ufw` packages.
- Enables and starts `service[fail2ban]`.
- Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
  - Default ban time: `3600` seconds
  - Find window: `600` seconds
  - Maximum retries: `3`
  - SSH protection on `ssh`
  - nginx HTTP authentication, request-limit, and bot-search protection on `http,https`
  - A changed template schedules a delayed fail2ban restart.
- Applies UFW configuration:
  - Runs `ufw --force default deny` when the default policy is not already deny.
  - Runs `ufw allow ssh` when `22/tcp` is not already allowed.
  - Runs `ufw allow http` when `80/tcp` is not already allowed.
  - Runs `ufw allow https` when `443/tcp` is not already allowed.
  - Runs `ufw --force enable` when UFW is not already active.
- Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
  - Configures reverse-path filtering.
  - Disables IPv4 and IPv6 ICMP redirects.
  - Disables source routing.
  - Enables martian packet logging.
  - Ignores ICMP echo requests and broadcast pings.
  - Disables IPv6 on all, default, and loopback interfaces.
  - Enables TCP SYN cookies and configures TCP backlog and retry parameters.
  - A changed template schedules `execute[reload_sysctl]`.
- Executes `sysctl -p /etc/sysctl.d/99-security.conf` only when notified by a changed sysctl template.
- Disables root SSH login when `security.ssh.disable_root` is `true` by setting `PermitRootLogin no` in `/etc/ssh/sshd_config`.
- Disables SSH password authentication when `security.ssh.password_auth` is `false` by setting `PasswordAuthentication no` in `/etc/ssh/sshd_config`.
- Declares `service[sshd]` with action `nothing`; SSH is restarted only after either SSH hardening command changes the configuration.
- Security collection items are expanded as:
  - **fail2ban**: package, service, and jail configuration.
  - **ufw**: default deny, SSH, HTTP, HTTPS, and activation commands.
  - **ssh**: root-login and password-authentication hardening.

**Resources**: 1 package declaration installing 2 packages, 2 services, 2 templates, and 8 execute resources consisting of 5 UFW commands, 1 sysctl reload, and 2 SSH hardening commands.

### 2. `nginx` (`cookbooks/nginx-multisite/recipes/nginx.rb`)

- Installs the `nginx` package.
- Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
  - Worker user: `nginx`
  - Worker processes: `auto`
  - PID file: `/run/nginx.pid`
  - Worker connections: `768`
  - Access log: `/var/log/nginx/access.log`
  - Error log: `/var/log/nginx/error.log`
  - Gzip enabled
  - Includes `/etc/nginx/conf.d/*.conf`
  - Includes `/etc/nginx/sites-enabled/*`
  - A changed template schedules a delayed nginx reload.
- Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
  - Hides the nginx version.
  - Defines the `login` rate-limit zone at `10r/m`.
  - Defines the `api` rate-limit zone at `30r/m`.
  - Sets client body and header buffers to `1K`/`1k`.
  - Sets maximum client body size to `1k`.
  - Sets large header buffers to `2 1k`.
  - Sets client body, header, and send timeouts to `10`.
  - Enables TLS `1.2` and `1.3`.
  - Applies the specified ECDHE/DHE cipher list.
  - Uses an SSL session cache of `shared:SSL:10m`.
  - Sets an SSL session timeout of `10m`.
  - A changed template schedules a delayed nginx reload.
- Enables and starts `service[nginx]`.
- Creates `/etc/nginx/secrets` recursively with owner/group `root:root` and mode `0700`.
- Loads the encrypted data bag item using:
  ```ruby
  Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')
  ```
- Writes the retrieved `site_secret['token']` value to `/etc/nginx/secrets/site_token` with owner/group `root:root`, mode `0600`, and sensitive handling.
- Iterates over the three site items:

  - **ci.cluster.local**
    - Reads `data_bags/nginx_sites/ci.cluster.local.json`.
    - Creates `/var/www/ci.cluster.local` recursively.
    - Sets directory owner/group to `nginx:nginx` and mode `0755`.
    - Deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
    - Sets file owner/group to `nginx:nginx` and mode `0644`.

  - **status.cluster.local**
    - Reads `data_bags/nginx_sites/status.cluster.local.json`.
    - Creates `/var/www/status.cluster.local` recursively.
    - Sets directory owner/group to `nginx:nginx` and mode `0755`.
    - Deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
    - Sets file owner/group to `nginx:nginx` and mode `0644`.

  - **test.cluster.local**
    - Reads `data_bags/nginx_sites/test.cluster.local.json`.
    - Creates `/var/www/test.cluster.local` recursively.
    - Sets directory owner/group to `nginx:nginx` and mode `0755`.
    - Deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
    - Sets file owner/group to `nginx:nginx` and mode `0644`.

**Resources**: 1 package, 2 templates, 1 service, 4 directories, 1 file, and 3 cookbook files. Data bag access consists of 1 encrypted secret lookup and the three named site items.

### 3. `ssl` (`cookbooks/nginx-multisite/recipes/ssl.rb`)

- Installs the `openssl` and `ca-certificates` packages.
- Creates the `ssl-cert` group.
- Creates `/etc/ssl/certs` with owner/group `root:root` and mode `0755`.
- Creates `/etc/ssl/private` with owner/group `root:ssl-cert` and mode `0710`.
- Processes the three SSL-enabled sites:

  - **ci.cluster.local**
    - Generates `/etc/ssl/certs/ci.cluster.local.crt`.
    - Generates `/etc/ssl/private/ci.cluster.local.key`.
    - Uses a 2048-bit RSA self-signed certificate valid for `365` days.
    - Sets common name `ci.cluster.local`.
    - Sets the configured email subject field.
    - Sets key owner/group to `root:ssl-cert` and mode `640`.
    - Skips generation when both files already exist.
    - Schedules a delayed nginx reload after generation.

  - **status.cluster.local**
    - Generates `/etc/ssl/certs/status.cluster.local.crt`.
    - Generates `/etc/ssl/private/status.cluster.local.key`.
    - Uses a 2048-bit RSA self-signed certificate valid for `365` days.
    - Sets common name `status.cluster.local`.
    - Sets the configured email subject field.
    - Sets key owner/group to `root:ssl-cert` and mode `640`.
    - Skips generation when both files already exist.
    - Schedules a delayed nginx reload after generation.

  - **test.cluster.local**
    - Generates `/etc/ssl/certs/test.cluster.local.crt`.
    - Generates `/etc/ssl/private/test.cluster.local.key`.
    - Uses a 2048-bit RSA self-signed certificate valid for `365` days.
    - Sets common name `test.cluster.local`.
    - Sets the configured email subject field.
    - Sets key owner/group to `root:ssl-cert` and mode `640`.
    - Skips generation when both files already exist.
    - Schedules a delayed nginx reload after generation.

The generated certificate commands use `openssl req -x509`, RSA `2048`, and `365` days, followed by key permission and ownership commands. No operator-supplied credential is required; the private keys are generated locally during execution.

**Resources**: 1 package declaration installing 2 packages, 1 group, 2 directories, and 3 certificate-generation execute resources.

### 4. `sites` (`cookbooks/nginx-multisite/recipes/sites.rb`)

- Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` with owner/group `root:root` and mode `0755`.
- Renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` and creates an enabled link for each site:

  - **ci.cluster.local**
    - Renders to `/etc/nginx/sites-available/ci.cluster.local`.
    - Variables:
      - `server_name`: `ci.cluster.local`
      - `document_root`: `/var/www/ci.cluster.local`
      - `ssl_enabled`: `true`
      - `cert_file`: `/etc/ssl/certs/ci.cluster.local.crt`
      - `key_file`: `/etc/ssl/private/ci.cluster.local.key`
    - Sets mode `0644`.
    - Creates `/etc/nginx/sites-enabled/ci.cluster.local` pointing to `/etc/nginx/sites-available/ci.cluster.local`.
    - Template and link changes schedule delayed nginx reloads.

  - **status.cluster.local**
    - Renders to `/etc/nginx/sites-available/status.cluster.local`.
    - Variables:
      - `server_name`: `status.cluster.local`
      - `document_root`: `/var/www/status.cluster.local`
      - `ssl_enabled`: `true`
      - `cert_file`: `/etc/ssl/certs/status.cluster.local.crt`
      - `key_file`: `/etc/ssl/private/status.cluster.local.key`
    - Sets mode `0644`.
    - Creates `/etc/nginx/sites-enabled/status.cluster.local` pointing to `/etc/nginx/sites-available/status.cluster.local`.
    - Template and link changes schedule delayed nginx reloads.

  - **test.cluster.local**
    - Renders to `/etc/nginx/sites-available/test.cluster.local`.
    - Variables:
      - `server_name`: `test.cluster.local`
      - `document_root`: `/var/www/test.cluster.local`
      - `ssl_enabled`: `true`
      - `cert_file`: `/etc/ssl/certs/test.cluster.local.crt`
      - `key_file`: `/etc/ssl/private/test.cluster.local.key`
    - Sets mode `0644`.
    - Creates `/etc/nginx/sites-enabled/test.cluster.local` pointing to `/etc/nginx/sites-available/test.cluster.local`.
    - Template and link changes schedule delayed nginx reloads.

- Deletes `/etc/nginx/sites-enabled/default` and schedules a delayed nginx reload when the deletion occurs.
- Each rendered site configuration provides:
  - HTTP listener on port `80`
  - HTTP-to-HTTPS redirect
  - HTTPS listener on port `443`
  - HTTP/2
  - Site-specific document root, certificate, key, and logs
  - TLS `1.2` and `1.3`
  - One-year HSTS with `includeSubDomains`
  - `X-Frame-Options: DENY`
  - `X-Content-Type-Options: nosniff`
  - `X-XSS-Protection`
  - `Referrer-Policy`
  - Content-Security-Policy
  - Gzip compression
  - `try_files` handling with a `404` fallback
  - Blocking of `.htaccess`, `.git`, and `.svn` paths

**Resources**: 2 directories, 3 templates, 3 links, and 1 file.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Chef version requirement**: Chef `>= 16.0`

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: declared and restarted only after SSH configuration changes

**Network access configured**:

- SSH: port `22`
- HTTP: port `80`
- HTTPS: port `443`

## Credentials

**Detection Summary**: 1 credential detected in 1 source file, backed by 1 encrypted data bag item.

**Source**:

- **Provider**: Internal Chef encrypted data bag
- **URL**: None detected
- **Path**: `nginx_secrets/site`
- **Encryption classification**: Encrypted source item loaded through `Chef::EncryptedDataBagItem.load(...)`

### nginx site token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression:
    ```ruby
    Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')
    ```
  - Retrieved secret expression:
    ```ruby
    site_secret['token']
    ```
  - Destination:
    ```text
    /etc/nginx/secrets/site_token
    ```
  - Known non-secret connection and lookup details:
    - Data bag: `nginx_secrets`
    - Data bag item: `site`
    - Destination directory: `/etc/nginx/secrets`
    - Directory owner/group: `root:root`
    - Directory mode: `0700`
    - Destination file owner/group: `root:root`
    - Destination file mode: `0600`
- **Source file(s)**:
  - Consumed in `cookbooks/nginx-multisite/recipes/nginx.rb`
  - Data bag catalog entry: `data_bags/nginx_secrets/site.json`
- **Current storage**: Encrypted Chef data bag at the source; retrieved token is written to a sensitive, root-owned destination file. The destination file itself is not indicated to be encrypted.
- **Usage context**: Writes the retrieved token to `/etc/nginx/secrets/site_token`. No explicit consumer of that file is shown in the analyzed execution flow.
- **Secret origin**: Retrieved externally from the encrypted Chef data bag. During migration, retrieve it from Ansible Vault or another approved secret backend. Do not treat the generated certificate and private-key artifacts as operator-supplied credentials; they are generated locally by the SSL recipe.
- **Ansible migration guidance**:
  - Keep the token in Ansible Vault or an approved AAP credential/secret backend.
  - Use `no_log: true` on the task that writes the token.
  - Preserve owner `root`, group `root`, and mode `0600`.
  - Do not print the token in debug output or rendered logs.

No hardcoded passwords, API keys, database credentials, environment-variable secrets, Chef Vault lookups, CyberArk integrations, Conjur lookups, or database connection strings were detected.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available`
- `/etc/nginx/sites-enabled`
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

**Service endpoints to check**:

- `ci.cluster.local`: ports `80` and `443`
- `status.cluster.local`: ports `80` and `443`
- `test.cluster.local`: ports `80` and `443`
- SSH firewall access: port `22`

**Unix sockets**: None configured by this cookbook.

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: 1 time
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: 1 time
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: 1 time
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: 1 time
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: 3 times
  - `/etc/nginx/sites-available/ci.cluster.local`
  - `/etc/nginx/sites-available/status.cluster.local`
  - `/etc/nginx/sites-available/test.cluster.local`

## Pre-flight checks:

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl is-enabled nginx
systemctl is-enabled fail2ban

# nginx configuration
nginx -t
nginx -T | grep -E 'ci\.cluster\.local|status\.cluster\.local|test\.cluster\.local'

# Firewall policy and allowed ports
ufw status verbose
ufw status | grep '22/tcp'
ufw status | grep '80/tcp'
ufw status | grep '443/tcp'

# ci.cluster.local
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/ | head
test -f /var/www/ci.cluster.local/index.html
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
test -L /etc/nginx/sites-enabled/ci.cluster.local
readlink -f /etc/nginx/sites-enabled/ci.cluster.local
tail -n 20 /var/log/nginx/ci.cluster.local_access.log
tail -n 20 /var/log/nginx/ci.cluster.local_error.log

# status.cluster.local
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -s --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/ | head
test -f /var/www/status.cluster.local/index.html
test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
test -L /etc/nginx/sites-enabled/status.cluster.local
readlink -f /etc/nginx/sites-enabled/status.cluster.local
tail -n 20 /var/log/nginx/status.cluster.local_access.log
tail -n 20 /var/log/nginx/status.cluster.local_error.log

# test.cluster.local
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k -s --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/ | head
test -f /var/www/test.cluster.local/index.html
test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
test -L /etc/nginx/sites-enabled/test.cluster.local
readlink -f /etc/nginx/sites-enabled/test.cluster.local
tail -n 20 /var/log/nginx/test.cluster.local_access.log
tail -n 20 /var/log/nginx/test.cluster.local_error.log

# Ports and processes
ss -tlnp | grep ':80'
ss -tlnp | grep ':443'
ps aux | grep '[n]ginx'

# TLS certificates and private-key permissions
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates
stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

# Secret file metadata only; do not print contents
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
systemctl status sshd || systemctl status ssh

# Kernel security
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv4.tcp_syncookies
cat /etc/sysctl.d/99-security.conf

# Fail2ban
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
```

Expected results:

- `nginx` and `fail2ban` are active and enabled.
- `nginx -t` reports successful syntax validation.
- All three site names appear in the nginx configuration.
- UFW is active with a default deny policy and allows ports `22`, `80`, and `443`.
- Each site redirects HTTP to HTTPS and returns a successful HTTPS response.
- Each document root, certificate, private key, and enabled-site link exists.
- Each enabled-site link resolves to its corresponding file in `/etc/nginx/sites-available`.
- nginx listens on ports `80` and `443`.
- Each certificate has the matching site common name and a `365`-day validity period.
- Each private key is owned by `root:ssl-cert` with mode `640`.
- The site token file is non-empty, owned by `root:root`, and has mode `600`; its contents are not displayed.
- Root SSH login and SSH password authentication are disabled.
- Kernel values match `sysctl-security.conf.erb`.
- Configured fail2ban jails are loaded and active, subject to local filter availability.