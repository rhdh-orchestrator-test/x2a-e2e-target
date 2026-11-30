---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures an Nginx web server with security hardening, Fail2ban, UFW, sysctl settings, SSH restrictions, optional self-signed TLS certificates, and dynamically generated static-site virtual hosts. The entry recipe executes `security`, `nginx`, `ssl`, and `sites` in that order. Site instances are loaded dynamically from the `nginx_sites` Chef data bag, but the supplied analysis does not include the data bag item names, document roots, or `ssl_enabled` values. Those values must be obtained from the original Chef environment before migration and must not be invented.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **Nginx primary service**: Hosts static sites and HTTP/HTTPS virtual hosts.
  - Location/Path: `/etc/nginx`
  - Port/Socket: TCP/80 and TCP/443 when TLS-enabled sites exist; PID `/run/nginx.pid`
  - Key Config: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-available/*`, and `/etc/nginx/sites-enabled/*`
  - Service actions: Enabled and started; supports reload, restart, and status operations.

- **Fail2ban**: Protects SSH and Nginx using configured jails.
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: SSH, HTTP, and HTTPS
  - Key Config: SSH, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` jails; service enabled and started.

- **UFW**: Denies inbound traffic by default and permits SSH, HTTP, and HTTPS.
  - Location/Path: UFW system configuration
  - Port/Socket: TCP/22, TCP/80, and TCP/443
  - Key Config: Default incoming policy `deny`; firewall enabled.

- **SSH daemon**: Receives SSH connections and is conditionally restarted after hardening changes.
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: TCP/22
  - Key Config: The analyzed recipe intends to set `PermitRootLogin no` and `PasswordAuthentication no`; these attribute-controlled behaviors require source and attribute verification.

- **Dynamic Nginx site instances**: Loaded from the `nginx_sites` data bag.
  - Location/Path: `/etc/nginx/sites-available/<site_name>` and `/etc/nginx/sites-enabled/<site_name>`
  - Port/Socket: TCP/80; TCP/443 when `ssl_enabled` is true
  - Key Config: Each item must provide `id`, `document_root`, and `ssl_enabled`. Exact item names and values are not present in the supplied analysis.

For every discovered site item, the migration must create the configured document root, deploy its `index.html`, render its Nginx configuration, and create the enabled-site symlink. TLS-enabled items additionally require:

- `/etc/ssl/certs/<site_name>.crt`
- `/etc/ssl/private/<site_name>.key`
- HTTP-to-HTTPS redirection
- HTTPS with HTTP/2

The supplied analysis does not provide actual site names. No site-specific instance names can be listed accurately until the `nginx_sites` data bag is exported.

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

No static file paths are present in the supplied file listing. The analyzed `nginx.rb` recipe references dynamic `cookbook_file` sources in the form `<first hostname component>/index.html`. These source files must be located and copied into the Ansible role's `files/` directory.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - The ordering must be preserved because later tasks depend on packages, directories, users, groups, certificates, and the Nginx service created earlier.
   - Resources: four `include_recipe` declarations.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts the `fail2ban` service.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local` with mode `0644`.
   - The analyzed Fail2ban settings are:
     - Default ban time: `3600`.
     - Default find time: `600`.
     - Default maximum retries: `3`.
     - Backend: `auto`.
     - Enabled `sshd` jail on `ssh`, using `/var/log/auth.log`, with maximum retries `3`.
     - Enabled `nginx-http-auth` jail on `http,https`, using `/var/log/nginx/*error.log`, with maximum retries `3`.
     - Enabled `nginx-limit-req` jail on `http,https`, using `/var/log/nginx/*error.log`, with maximum retries `10`.
     - Enabled `nginx-botsearch` jail on `http,https`, using `/var/log/nginx/*access.log`, with maximum retries `2`.
   - A changed Fail2ban configuration delays a restart of `fail2ban`.
   - Configures UFW in this order:
     1. `ufw --force default deny`
     2. `ufw allow ssh`
     3. `ufw allow http`
     4. `ufw allow https`
     5. `ufw --force enable`
   - UFW commands are guarded so they do not repeat when the desired state is already present. Ansible should use `community.general.ufw` where possible.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` with mode `0644`.
   - The analyzed sysctl settings include reverse-path filtering, ICMP redirect and source-route protection, martian logging, ping restrictions, IPv6 disablement, and TCP SYN flood protection:
     - `net.ipv4.conf.default.rp_filter = 1`
     - `net.ipv4.conf.all.rp_filter = 1`
     - `net.ipv4.tcp_syncookies = 1`
     - `net.ipv4.tcp_max_syn_backlog = 2048`
     - `net.ipv4.tcp_synack_retries = 2`
     - `net.ipv4.tcp_syn_retries = 5`
   - A changed sysctl template delays:
     ```bash
     sysctl -p /etc/sysctl.d/99-security.conf
     ```
   - The analyzed SSH hardening commands set:
     ```text
     PermitRootLogin no
     PasswordAuthentication no
     ```
   - Each SSH change is guarded against repetition and delays a restart of `sshd`.
   - The existence and values of the controlling attributes require verification against `attributes/default.rb`; the supplied structured analysis confirms the recipe resources but does not confirm the attribute analysis.
   - Resources include one package declaration, two service resources, two templates, five UFW commands, one sysctl reload, and two conditional SSH commands.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf` with mode `0644`.
   - The analyzed main configuration includes:
     - Worker user `nginx`.
     - Worker processes `auto`.
     - PID `/run/nginx.pid`.
     - Worker connections `768`.
     - Keepalive timeout `65`.
     - Access log `/var/log/nginx/access.log`.
     - Error log `/var/log/nginx/error.log`.
     - Gzip enabled.
     - Includes `/etc/nginx/conf.d/*.conf` and `/etc/nginx/sites-enabled/*`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf` with mode `0644`.
   - The analyzed security configuration includes `server_tokens off`, rate-limit zones named `login` and `api`, restrictive request buffers and body limits, short request timeouts, TLSv1.2 and TLSv1.3, an explicit ECDHE/DHE cipher list, and server cipher preference.
   - Template changes delay an Nginx reload.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Loads `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')` and writes `site_secret['token']` to `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - The structured validation confirms the destination file resource but does not confirm the encrypted data bag provider, item, field, or source-loading operation. These credential details require source-code verification.
   - Reads the `nginx_sites` data bag dynamically. The actual item names are not available and therefore cannot be expanded here without inventing data.
   - For each discovered data bag item:
     - Reads the item using `data_bag_item('nginx_sites', item_name)`.
     - Uses `site['id']` as `site_name`.
     - Creates `config['document_root']` recursively with owner `nginx`, group `nginx`, and mode `0755`.
     - Derives the source directory from `site_name.split('.').first`.
     - Deploys `<first hostname component>/index.html` to `<document_root>/index.html` with owner `nginx`, group `nginx`, and mode `0644`.
   - Dynamic iterations cannot be expanded to actual names until the data bag contents are supplied.
   - Resources: one package, two fixed templates, one service, one fixed secrets directory, one secret file, one dynamic document-root directory, and one dynamic `cookbook_file` deployment per site.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates group `ssl-cert`.
   - Creates `/etc/ssl/certs` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Reads the `nginx_sites` data bag and conditionally generates TLS material only for items whose `ssl_enabled` value is true.
   - Actual TLS-enabled site names are not included in the supplied analysis, so the dynamic iterations cannot be expanded accurately.
   - Each TLS-enabled site uses a resource named `generate-ssl-cert-<site_name>` and generates:
     - `/etc/ssl/certs/<site_name>.crt`
     - `/etc/ssl/private/<site_name>.key`
   - The analyzed command uses a 2048-bit RSA key, no passphrase, 365-day validity, and subject values:
     - Country: `US`
     - State: `Example`
     - Locality: `Example`
     - Organization: `Example Org`
     - Organizational unit: `IT`
     - Common name: `<site_name>`
     - Email: `admin@example.com`
   - The key is set to mode `0640` and ownership `root:ssl-cert`.
   - Generation is skipped when both files already exist.
   - Newly generated material delays an Nginx reload.
   - Ansible should use `community.crypto.openssl_privatekey` and `community.crypto.x509_certificate` where practical.
   - Resources: one package declaration, one group, two directories, and one conditional certificate-generation resource per TLS-enabled site.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root`, group `root`, and mode `0755`.
   - The two explicit loop iterations are:
     - `/etc/nginx/sites-available`
     - `/etc/nginx/sites-enabled`
   - Reads site items from `nginx_sites`; actual site names are not supplied.
   - For each discovered site item, renders `cookbooks/nginx-multisite/templates/default/site.conf.erb` to `/etc/nginx/sites-available/<site_name>` with mode `0644`.
   - Template variables include `server_name`, `document_root`, `ssl_enabled`, `cert_file`, and `key_file`.
   - The analyzed template behavior includes port 80, optional HTTP-to-HTTPS redirection, optional port 443 HTTP/2, TLS configuration, HSTS, static document roots, index files, security headers, gzip, `try_files`, denial of `.htaccess`, `.git`, and `.svn`, and per-site access and error logs.
   - Template changes delay an Nginx reload.
   - For each discovered site item, creates `/etc/nginx/sites-enabled/<site_name>` as a symlink to `/etc/nginx/sites-available/<site_name>`.
   - Link changes delay an Nginx reload.
   - Deletes `/etc/nginx/sites-enabled/default`; deletion delays an Nginx reload.
   - Dynamic site template and link iterations cannot be expanded until actual data bag item names are provided.
   - Resources: two fixed directories, one dynamic template per site, one dynamic link per site, and one default-site deletion resource.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata or execution tree.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `nginx`: enabled and started.
- `fail2ban`: enabled and started.
- `sshd`: restarted conditionally after SSH configuration changes; not enabled or started by this cookbook.

**Operating system dependencies**: Operating-system support was asserted as Ubuntu `>= 18.04` and CentOS `>= 7.0` in the original plan, but the supplied structured analysis contains no metadata confirming those platforms. This information requires verification. UFW behavior on CentOS must be decided explicitly rather than silently replaced with firewalld.

## Credentials

**Detection Summary**: One credential is described in the original plan, but the supplied structured analysis confirms only the destination file resource. The credential source and count require source-code verification.

**Source**:
  - **Provider**: Reported as Chef encrypted data bag; unverified by the supplied structured analysis
  - **Data bag**: `nginx_secrets`
  - **Item**: `site`
  - **Field**: `token`
  - **Path**: `nginx_secrets/site[token]`

### Nginx site token

- **Variable(s)**: `site_secret['token']`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Reported as `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`; source loading requires verification.
- **Destination**: `/etc/nginx/secrets/site_token`
- **Owner and group**: `root:root`
- **Mode**: `0600`
- **Usage context**: Stored for Nginx-related site use. The analyzed configuration does not show a downstream consumer, so the file deployment should be preserved unless source review disproves it.
- **Migration handling**: Store the value in Ansible Vault, an AAP credential, or an external secret manager. Deploy with `no_log: true` and never commit it as plaintext.

### TLS material

- **Variable(s)**: `cert_file`, `key_file`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**:
  - Certificate: `/etc/ssl/certs/<site_name>.crt`
  - Private key: `/etc/ssl/private/<site_name>.key`
- **Current generation method**: Local OpenSSL command, subject to source/template verification.
- **Usage context**: Nginx TLS virtual hosts.
- **Key ownership and mode**: `root:ssl-cert`, `0640`.
- **Certificate validity**: 365 days.
- **Important**: These are self-signed development certificates, not production CA-issued certificates.

No additional Vault, CyberArk, Conjur, AWS Secrets Manager, environment-variable secrets, hardcoded passwords, database credentials, or API keys were identified in the supplied plan.

## Checks for the Migration

**Files to verify**:

- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available/<site_name>`
- `/etc/nginx/sites-enabled/<site_name>`
- `/etc/nginx/sites-enabled/default` must not exist
- `/etc/ssl/certs/<site_name>.crt` for each TLS-enabled site
- `/etc/ssl/private/<site_name>.key` for each TLS-enabled site
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `<document_root>/index.html`
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/<site_name>_access.log`
- `/var/log/nginx/<site_name>_error.log`
- `/var/log/auth.log`

The placeholders must be replaced with every actual `nginx_sites` item and its document root after data bag export.

**Service endpoints to check**:

- TCP/80
- TCP/443 for every TLS-enabled site
- TCP/22
- `/run/nginx.pid`

**Templates rendered**:

- `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb`: 1 render to `/etc/fail2ban/jail.local`
- `cookbooks/nginx-multisite/templates/default/nginx.conf.erb`: 1 render to `/etc/nginx/nginx.conf`
- `cookbooks/nginx-multisite/templates/default/security.conf.erb`: 1 render to `/etc/nginx/conf.d/security.conf`
- `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb`: 1 render to `/etc/sysctl.d/99-security.conf`
- `cookbooks/nginx-multisite/templates/default/site.conf.erb`: 1 render per runtime `nginx_sites` item
- Dynamic `index.html` cookbook file: 1 deployment per runtime `nginx_sites` item
- TLS certificate-generation command: 1 execution per runtime item with `ssl_enabled == true`

The dynamic counts remain unknown until the `nginx_sites` data bag is enumerated.

## Pre-flight checks

Before applying the Ansible role:

1. Export the original `nginx_sites` data bag and provide an explicit variable for every actual item:
   ```yaml
   nginx_sites:
     - id: "<actual site hostname>"
       document_root: "<actual document root>"
       ssl_enabled: true
   ```
2. Verify every actual site item individually. Do not proceed with placeholder site names.
3. Obtain the reported encrypted data bag value and store it securely:
   ```yaml
   nginx_site_token: "<stored in Ansible Vault or AAP>"
   ```
4. Verify the existence and contents of `attributes/default.rb`.
5. Verify the contents of all five templates before relying on detailed directive claims.
6. Verify cookbook source files for every dynamic `<first hostname component>/index.html`.
7. Confirm target operating-system support and determine the required firewall implementation for CentOS.

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Package verification
dpkg-query -W nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Nginx validation
nginx -t
nginx -T | grep -E 'listen 80|listen 443|server_name|ssl_certificate|root '
grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf
grep -E 'server_tokens|limit_req_zone|client_max_body_size|ssl_protocols|ssl_ciphers' \
  /etc/nginx/conf.d/security.conf

# Firewall validation
ufw status verbose
ufw status numbered

# Fail2ban validation
fail2ban-client ping
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
grep -E 'bantime|findtime|maxretry|backend|enabled|port|logpath' \
  /etc/fail2ban/jail.local

# Sysctl validation
sysctl -p /etc/sysctl.d/99-security.conf
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.default.rp_filter
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv6.conf.all.disable_ipv6

# SSH validation
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config
sshd -t

# Secret permissions; do not print the secret
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token

# Listener validation
ss -tlnp | grep -E ':(80|443)\b'
netstat -tulpn 2>/dev/null | grep -E ':(80|443)\b'

# Service logs
journalctl -u nginx --no-pager -n 100
journalctl -u fail2ban --no-pager -n 100
tail -n 100 /var/log/nginx/access.log
tail -n 100 /var/log/nginx/error.log
tail -n 100 /var/log/auth.log
```

For every actual site item, substitute its exact `id` and `document_root`:

```bash
ls -ld <document_root>
ls -l <document_root>/index.html
ls -l /etc/nginx/sites-available/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
tail -n 50 /var/log/nginx/<site_name>_access.log
tail -n 50 /var/log/nginx/<site_name>_error.log
```

Expected site-file results:

- Document root exists with mode `0755`.
- `index.html` exists with mode `0644`.
- Available-site configuration exists with mode `0644`.
- Enabled-site symlink resolves to its matching available-site file.
- Site-specific access and error logs are present.

For every TLS-enabled site:

```bash
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -issuer -dates
stat -c '%U:%G %a %n' /etc/ssl/private/<site_name>.key
openssl x509 -noout -modulus \
  -in /etc/ssl/certs/<site_name>.crt | openssl sha256
openssl rsa -noout -modulus \
  -in /etc/ssl/private/<site_name>.key | openssl sha256
```

The certificate and key modulus hashes must match. The expected private-key ownership and mode are:

```text
root:ssl-cert 640 /etc/ssl/private/<site_name>.key
```

For every TLS-enabled site:

```bash
curl -I -H 'Host: <site_name>' http://127.0.0.1/
curl -k -I --resolve <site_name>:443:127.0.0.1 https://<site_name>/
curl -k -s --resolve <site_name>:443:127.0.0.1 https://<site_name>/ | head
```

Expected behavior:

- TCP/80 returns a `301` redirect to HTTPS.
- TCP/443 returns `200 OK` when `index.html` exists.
- Security headers are present.
- The site-specific certificate is served.

For every HTTP-only site:

```bash
curl -I -H 'Host: <site_name>' http://127.0.0.1/
curl -s -H 'Host: <site_name>' http://127.0.0.1/ | head
```

Expected behavior:

- TCP/80 serves the site directly.
- No HTTPS certificate is required.

Finally, verify the default site was removed:

```bash
test ! -e /etc/nginx/sites-enabled/default
```

The migration is complete only after every actual `nginx_sites` item has been individually checked for its exact site name, document root, HTTP behavior, HTTPS behavior when enabled, certificate and key presence when enabled, configuration file, symlink, and site-specific log files.