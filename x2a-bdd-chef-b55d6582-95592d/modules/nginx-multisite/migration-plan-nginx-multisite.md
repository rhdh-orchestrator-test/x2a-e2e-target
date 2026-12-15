---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a multisite HTTPS web server for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies host and nginx security settings; retrieves an encrypted nginx site token; creates site document roots and static content; generates local self-signed TLS certificates; renders and enables nginx virtual hosts; and removes the default nginx site. Template internals and several resource metadata details are retained as reported by the original plan but should be verified against the source cookbook before implementation.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **ci.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/ci.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
    - Private key: `/etc/ssl/private/ci.cluster.local.key`
    - Static source: `ci/index.html`
    - Static destination: `/var/www/ci.cluster.local/index.html`
    - HTTP redirects to HTTPS with status `301`

- **status.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/status.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
    - Private key: `/etc/ssl/private/status.cluster.local.key`
    - Static source: `status/index.html`
    - Static destination: `/var/www/status.cluster.local/index.html`
    - HTTP redirects to HTTPS with status `301`

- **test.cluster.local**: Static HTTPS virtual host
  - Location/Path: `/var/www/test.cluster.local`
  - Port/Socket: HTTP `80`; HTTPS `443`
  - Key Config:
    - SSL enabled: `true`
    - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
    - Private key: `/etc/ssl/private/test.cluster.local.key`
    - Static source: `test/index.html`
    - Static destination: `/var/www/test.cluster.local/index.html`
    - HTTP redirects to HTTPS with status `301`

Security attributes used by `recipes/security.rb`:

- `node['security']['fail2ban']['enabled'] = true`
- `node['security']['ufw']['enabled'] = true`
- `node['security']['ssh']['disable_root'] = true`
- `node['security']['ssh']['password_auth'] = false`

These security namespaces are not processed through a Chef `.each` loop.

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
├── templates/
│   └── default/
│       ├── fail2ban.jail.local.erb
│       ├── nginx.conf.erb
│       ├── security.conf.erb
│       ├── site.conf.erb
│       └── sysctl-security.conf.erb
└── files/
    └── default/
        └── [no supplied files]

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

No provider files or used custom-resource providers are present in the execution flow.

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

No static files are present in the supplied cookbook listing. The recipes reference these `cookbook_file` sources, which must be supplied during migration:

```text
ci/index.html
status/index.html
test/index.html
```

**Data bags:**
```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **security** (`cookbooks/nginx-multisite/recipes/security.rb`)
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures UFW with a default deny policy and allows SSH, HTTP, and HTTPS.
   - Renders `sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies reverse-path filtering, redirect and source-route rejection, martian logging, ICMP restrictions, IPv6 disabling, SYN-cookie protection, and TCP backlog/retry settings. These template directives are unverified against the supplied structured analysis.
   - Applies SSH hardening:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - Declares `service[sshd]` for conditional restart.
   - Resource summary: one package declaration for two packages, two services, two templates, eight execute resources.
   - Ownership, modes, notification timing, and exact command guards are reported by the original plan but are unverified against the supplied structured analysis.

2. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`)
   - Installs the `nginx` package.
   - Renders `nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts nginx.
   - Creates `/etc/nginx/secrets`.
   - Retrieves `site_secret['token']` from the encrypted `nginx_secrets/site` data bag item and writes it to `/etc/nginx/secrets/site_token`.
   - Creates document roots and deploys static files:
     - `ci.cluster.local`: `/var/www/ci.cluster.local/index.html`
     - `status.cluster.local`: `/var/www/status.cluster.local/index.html`
     - `test.cluster.local`: `/var/www/test.cluster.local/index.html`
   - Resource summary: one package, two templates, one service, four directories, one file, and three cookbook files.
   - The reported nginx settings include worker user `nginx`, automatic worker processes, PID `/run/nginx.pid`, 768 worker connections, standard access/error logs, gzip, and includes for `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`. These template internals are unverified against the supplied structured analysis.
   - Ownership, modes, recursive directory creation, and notification timing are unverified against the supplied structured analysis.

3. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`)
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` and `/etc/ssl/private`.
   - Generates locally created, self-signed RSA 2048 certificates valid for 365 days:
     - `ci.cluster.local`: certificate `/etc/ssl/certs/ci.cluster.local.crt`; key `/etc/ssl/private/ci.cluster.local.key`
     - `status.cluster.local`: certificate `/etc/ssl/certs/status.cluster.local.crt`; key `/etc/ssl/private/status.cluster.local.key`
     - `test.cluster.local`: certificate `/etc/ssl/certs/test.cluster.local.crt`; key `/etc/ssl/private/test.cluster.local.key`
   - Applies key ownership `root:ssl-cert` and mode `0640` as reported by the original plan.
   - Resource summary: one package declaration for two packages, one group, two directories, and three execute resources.
   - Directory ownership, modes, generation guards, and notification timing are unverified against the supplied structured analysis.

4. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`)
   - Creates `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled`.
   - Renders `site.conf.erb` three times:
     - `ci.cluster.local` to `/etc/nginx/sites-available/ci.cluster.local`
     - `status.cluster.local` to `/etc/nginx/sites-available/status.cluster.local`
     - `test.cluster.local` to `/etc/nginx/sites-available/test.cluster.local`
   - Creates enabled-site links:
     - `/etc/nginx/sites-enabled/ci.cluster.local` → `/etc/nginx/sites-available/ci.cluster.local`
     - `/etc/nginx/sites-enabled/status.cluster.local` → `/etc/nginx/sites-available/status.cluster.local`
     - `/etc/nginx/sites-enabled/test.cluster.local` → `/etc/nginx/sites-available/test.cluster.local`
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Reported virtual-host behavior for all three sites includes HTTP-to-HTTPS redirects, HTTPS with HTTP/2, TLS 1.2 and 1.3, HSTS, security headers, gzip, `try_files $uri $uri/ =404`, and denial of `.htaccess`, `.git`, and `.svn` paths. These template internals are unverified against the supplied structured analysis.
   - Resource summary: two directories, three templates, three links, and one file.
   - Ownership, modes, and notification timing are unverified against the supplied structured analysis.

## Dependencies

**External cookbook dependencies**: None declared in the supplied `metadata.rb`.

**Supported platforms**:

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

**Required commands**:

- `ufw`
- `sysctl`
- `sed`
- `openssl`
- `chmod`
- `chown`

## Credentials

**Detection Summary**: 1 externally retrieved credential detected in 1 reachable recipe and 1 encrypted data bag item. TLS private keys and certificates are also generated locally during execution and are not operator-supplied credentials.

**Source**:
  - **Provider**: `Chef::EncryptedDataBagItem` using the internal Chef encrypted data bag provider
  - **URL**: None
  - **Path**: `nginx_secrets/site`
  - **Secret-store authentication**: The cookbook relies on Chef encrypted data bag access; no separate secret-store authentication value is identified in the supplied plan.
  - **Migration source**: Ansible Vault or an approved AAP/external secret-management integration

### Nginx Site Token

- **Variable(s)**: `site_secret['token']`
- **Inputs**:
  - Secret-store access expression: `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`
  - Secret field access expression: `site_secret['token']`
  - Data bag: `nginx_secrets`
  - Data bag item: `site`
  - Encrypted fields identified by the catalog: `id`, `token`
  - Destination: `/etc/nginx/secrets/site_token`
  - Destination owner: `root`
  - Destination group: `root`
  - Destination mode: `0600`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Chef encrypted data bag
- **Usage context**: Writes the retrieved token to a root-owned nginx secrets file. The supplied recipes do not reference that file from an nginx template or command after creation.
- **Migration handling**: Store the token in Ansible Vault or an approved AAP credential/secret integration. Retrieval and deployment tasks must use `no_log: true`. Do not print or expose the token during checks.

### TLS Material

The cookbook generates TLS material locally during execution. These generated artifacts do not require operator-supplied credentials.

- **Variables**:
  - `key_file`
  - `cert_file`
  - `node['nginx']['ssl']['private_key_path']`
  - `node['nginx']['ssl']['certificate_path']`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/ssl.rb`
  - `cookbooks/nginx-multisite/attributes/default.rb`
  - `cookbooks/nginx-multisite/recipes/sites.rb`
- **Current storage**: Locally generated files
- **Generated private keys**:
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/private/status.cluster.local.key`
  - `/etc/ssl/private/test.cluster.local.key`
- **Generated certificates**:
  - `/etc/ssl/certs/ci.cluster.local.crt`
  - `/etc/ssl/certs/status.cluster.local.crt`
  - `/etc/ssl/certs/test.cluster.local.crt`
- **Generation properties**:
  - Self-signed
  - RSA 2048
  - Valid for 365 days
  - Subject CN matches the site hostname
  - Key owner `root`
  - Key group `ssl-cert`
  - Key mode `0640`

No Vault, CyberArk, AWS Secrets Manager, Conjur, Chef Vault, environment-variable secret, database password, API key, or embedded database connection string was detected.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/etc/ssl/private/test.cluster.local.key`
- `/var/www/ci.cluster.local/index.html`
- `/var/www/status.cluster.local/index.html`
- `/var/www/test.cluster.local/index.html`

**Service endpoints to check**:

- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`

**Unix sockets**: None configured.

**Network interfaces**: No explicit bind address is configured. nginx listens using its default behavior on ports `80` and `443`.

**Templates rendered**:

- `fail2ban.jail.local.erb`: 1 render
- `nginx.conf.erb`: 1 render
- `security.conf.erb`: 1 render
- `sysctl-security.conf.erb`: 1 render
- `site.conf.erb`: 3 renders
  - `ci.cluster.local`
  - `status.cluster.local`
  - `test.cluster.local`

## Pre-flight checks

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# nginx configuration validation
nginx -t
nginx -T | grep -E 'ci.cluster.local|status.cluster.local|test.cluster.local'

# Listener verification
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '

# UFW and SSH hardening
ufw status verbose
grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config

# Kernel security settings
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

# Fail2ban verification
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch

# Certificate verification
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -issuer -dates

# Private-key permissions
stat -c '%U %G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U %G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U %G %a %n' /etc/ssl/private/test.cluster.local.key

# Secret-file metadata only; do not print the token
stat -c '%U %G %a %n' /etc/nginx/secrets/site_token
test -s /etc/nginx/secrets/site_token
```

Expected results:

- nginx and fail2ban are enabled and active.
- SSH remains active after configuration changes.
- All five required packages are installed.
- nginx configuration validation succeeds.
- nginx listens on TCP ports `80` and `443`.
- UFW is active with a default deny policy and allows SSH, HTTP, and HTTPS.
- `PermitRootLogin no` and `PasswordAuthentication no` are present.
- The configured sysctl values are active.
- All configured fail2ban jails are loaded.
- Each certificate is self-signed, has a matching hostname CN, and is valid for approximately 365 days.
- Each private key reports `root ssl-cert 640`.
- The token file reports `root root 600`; its contents must never be displayed.

### Site: `ci.cluster.local`

```bash
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/ | head

ls -l /var/www/ci.cluster.local/index.html
ls -l /etc/nginx/sites-available/ci.cluster.local
ls -l /etc/nginx/sites-enabled/ci.cluster.local
ls -l /etc/ssl/certs/ci.cluster.local.crt
ls -l /etc/ssl/private/ci.cluster.local.key
```

Expected results:

- HTTP returns `301`.
- HTTPS returns a successful response, normally `200`.
- The response contains the `ci.cluster.local` site content.
- The document root, virtual-host file, enabled-site link, certificate, and private key exist.

### Site: `status.cluster.local`

```bash
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -s --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/ | head

ls -l /var/www/status.cluster.local/index.html
ls -l /etc/nginx/sites-available/status.cluster.local
ls -l /etc/nginx/sites-enabled/status.cluster.local
ls -l /etc/ssl/certs/status.cluster.local.crt
ls -l /etc/ssl/private/status.cluster.local.key
```

Expected results:

- HTTP returns `301`.
- HTTPS returns a successful response, normally `200`.
- The response contains the `status.cluster.local` site content.
- The document root, virtual-host file, enabled-site link, certificate, and private key exist.

### Site: `test.cluster.local`

```bash
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k -s --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/ | head

ls -l /var/www/test.cluster.local/index.html
ls -l /etc/nginx/sites-available/test.cluster.local
ls -l /etc/nginx/sites-enabled/test.cluster.local
ls -l /etc/ssl/certs/test.cluster.local.crt
ls -l /etc/ssl/private/test.cluster.local.key
```

Expected results:

- HTTP returns `301`.
- HTTPS returns a successful response, normally `200`.
- The response contains the `test.cluster.local` site content.
- The document root, virtual-host file, enabled-site link, certificate, and private key exist.

### Logs

```bash
tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log
tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log
tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log
journalctl -u nginx --since "15 minutes ago"
journalctl -u fail2ban --since "15 minutes ago"
```

Expected result: nginx starts without configuration errors, and requests to all three named sites produce entries in their corresponding access logs.