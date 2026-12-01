---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures nginx as a multi-site HTTPS web server on Ubuntu or CentOS. It installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies security and SSH configuration; creates three sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`); generates self-signed certificates; deploys site content and virtual-host configuration; and stores an encrypted nginx site token at `/etc/nginx/secrets/site_token`. The reachable recipe execution order is `security`, `nginx`, `ssl`, then `sites`.

## Service Type and Instances

**Service Type**: Web Server

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**Configured Instances**:

The cookbook processes these three `nginx_sites` data bag items.

- **ci.cluster.local**: HTTPS static site
  - Location/Path: `/var/www/ci.cluster.local`
  - HTTP port: `80`, redirected to HTTPS
  - HTTPS port: `443`
  - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
  - Private key: `/etc/ssl/private/ci.cluster.local.key`
  - Content source: `ci/index.html`
  - Access log: `/var/log/nginx/ci.cluster.local_access.log`
  - Error log: `/var/log/nginx/ci.cluster.local_error.log`
  - Data bag item: `nginx_sites/ci.cluster.local`
  - SSL: enabled

- **status.cluster.local**: HTTPS static site
  - Location/Path: `/var/www/status.cluster.local`
  - HTTP port: `80`, redirected to HTTPS
  - HTTPS port: `443`
  - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
  - Private key: `/etc/ssl/private/status.cluster.local.key`
  - Content source: `status/index.html`
  - Access log: `/var/log/nginx/status.cluster.local_access.log`
  - Error log: `/var/log/nginx/status.cluster.local_error.log`
  - Data bag item: `nginx_sites/status.cluster.local`
  - SSL: enabled

- **test.cluster.local**: HTTPS static site
  - Location/Path: `/var/www/test.cluster.local`
  - HTTP port: `80`, redirected to HTTPS
  - HTTPS port: `443`
  - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
  - Private key: `/etc/ssl/private/test.cluster.local.key`
  - Content source: `test/index.html`
  - Access log: `/var/log/nginx/test.cluster.local_access.log`
  - Error log: `/var/log/nginx/test.cluster.local_error.log`
  - Data bag item: `nginx_sites/test.cluster.local`
  - SSL: enabled

**Security configuration**:

The recipe references the following configurable security namespaces. The supplied validation does not verify the defaults in `attributes/default.rb`; confirm these values before migration:

- `fail2ban`: expected to be enabled, with package and service `fail2ban`
- `ufw`: expected to be enabled with a default deny policy and SSH, HTTP, and HTTPS allowed
- `ssh.disable_root`: referenced by the recipe and expected to control `PermitRootLogin`
- `ssh.password_auth`: referenced by the recipe and expected to control `PasswordAuthentication`
- nginx worker and SSL path settings: referenced by the cookbook but not verified from the supplied attribute analysis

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

No provider is used by the reachable execution flow. The analyzed `resources/lineinfile.rb` custom resource is not invoked by these recipes.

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

No static file under `files/default/` or `files/` appears in the supplied directory listing. The recipes reference these dynamic `cookbook_file` sources, which must be supplied separately for the Ansible role:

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

1. `default` (`cookbooks/nginx-multisite/recipes/default.rb`)
2. `security` (`cookbooks/nginx-multisite/recipes/security.rb`)
3. `nginx` (`cookbooks/nginx-multisite/recipes/nginx.rb`)
4. `ssl` (`cookbooks/nginx-multisite/recipes/ssl.rb`)
5. `sites` (`cookbooks/nginx-multisite/recipes/sites.rb`)

Detailed template-content settings below are based on the original source description. The supplied structured validation confirms the template files and destinations but does not independently verify all template directives.

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Preserves the dependency order required by the migration.
   - Resources: four `include_recipe` declarations.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Renders `cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb` to `/etc/fail2ban/jail.local`.
   - Configures the described `sshd`, `nginx-http-auth`, `nginx-limit-req`, and `nginx-botsearch` fail2ban jails.
   - Configures UFW with default incoming deny and allows:
     - SSH on `22/tcp`
     - HTTP on `80/tcp`
     - HTTPS on `443/tcp`
   - Enables UFW.
   - Renders `cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf`.
   - Applies the sysctl file with `sysctl -p /etc/sysctl.d/99-security.conf` after changes.
   - Conditionally sets `PermitRootLogin no` in `/etc/ssh/sshd_config` when the referenced `disable_root` setting is enabled.
   - Conditionally sets `PasswordAuthentication no` in `/etc/ssh/sshd_config` when the referenced `password_auth` setting requires it.
   - Restarts `sshd` when SSH configuration changes.
   - Resources: one package declaration, two service declarations, two templates, and eight execute declarations.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Renders `cookbooks/nginx-multisite/templates/default/nginx.conf.erb` to `/etc/nginx/nginx.conf`.
   - Renders `cookbooks/nginx-multisite/templates/default/security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Enables and starts the `nginx` service.
   - Configures `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Reads the encrypted Chef data bag item `nginx_secrets/site`.
   - Writes the decrypted `token` field to `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - Processes the following site content iterations:
     - **ci.cluster.local**:
       - Creates `/var/www/ci.cluster.local` with owner `nginx`, group `nginx`, and mode `0755`.
       - Deploys `ci/index.html` to `/var/www/ci.cluster.local/index.html`.
       - Sets the content file owner to `nginx`, group to `nginx`, and mode to `0644`.
     - **status.cluster.local**:
       - Creates `/var/www/status.cluster.local` with owner `nginx`, group `nginx`, and mode `0755`.
       - Deploys `status/index.html` to `/var/www/status.cluster.local/index.html`.
       - Sets the content file owner to `nginx`, group to `nginx`, and mode to `0644`.
     - **test.cluster.local**:
       - Creates `/var/www/test.cluster.local` with owner `nginx`, group `nginx`, and mode `0755`.
       - Deploys `test/index.html` to `/var/www/test.cluster.local/index.html`.
       - Sets the content file owner to `nginx`, group to `nginx`, and mode to `0644`.
   - Reloads nginx after relevant configuration or content changes.
   - Verified resource total: 12 resource instances, excluding data bag lookups:
     - 1 package
     - 2 templates
     - 1 service
     - 4 directories
     - 1 file
     - 3 `cookbook_file` resources

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Generates certificates only when the corresponding certificate and key do not already exist.
   - Expands the SSL generation loop into these three iterations:
     - **ci.cluster.local**:
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Key: `/etc/ssl/private/ci.cluster.local.key`
       - Common name: `ci.cluster.local`
     - **status.cluster.local**:
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Key: `/etc/ssl/private/status.cluster.local.key`
       - Common name: `status.cluster.local`
     - **test.cluster.local**:
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Key: `/etc/ssl/private/test.cluster.local.key`
       - Common name: `test.cluster.local`
   - Uses self-signed RSA 2048-bit certificates with a 365-day lifetime.
   - Sets generated key files to mode `0640` and owner `root:ssl-cert`.
   - Reloads nginx after certificate generation.
   - Resources: one package declaration, one group, two directories, and three certificate-generation execute declarations.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root:root` and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root:root` and mode `0755`.
   - Renders the virtual-host template in these three iterations:
     - **ci.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/ci.cluster.local`
       - Link: `/etc/nginx/sites-enabled/ci.cluster.local`
       - Target: `/etc/nginx/sites-available/ci.cluster.local`
       - Document root: `/var/www/ci.cluster.local`
       - Certificate: `/etc/ssl/certs/ci.cluster.local.crt`
       - Key: `/etc/ssl/private/ci.cluster.local.key`
     - **status.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/status.cluster.local`
       - Link: `/etc/nginx/sites-enabled/status.cluster.local`
       - Target: `/etc/nginx/sites-available/status.cluster.local`
       - Document root: `/var/www/status.cluster.local`
       - Certificate: `/etc/ssl/certs/status.cluster.local.crt`
       - Key: `/etc/ssl/private/status.cluster.local.key`
     - **test.cluster.local**:
       - Template: `cookbooks/nginx-multisite/templates/default/site.conf.erb`
       - Destination: `/etc/nginx/sites-available/test.cluster.local`
       - Link: `/etc/nginx/sites-enabled/test.cluster.local`
       - Target: `/etc/nginx/sites-available/test.cluster.local`
       - Document root: `/var/www/test.cluster.local`
       - Certificate: `/etc/ssl/certs/test.cluster.local.crt`
       - Key: `/etc/ssl/private/test.cluster.local.key`
   - Configures HTTP port `80` and HTTPS port `443` for all three sites.
   - Redirects HTTP requests to HTTPS.
   - Removes `/etc/nginx/sites-enabled/default`.
   - Reloads nginx after template, link, or default-site removal changes.
   - Resources: two directories, three templates, three links, and one file.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- `fail2ban`
- `ufw`
- `nginx`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`: enabled and started
- `nginx`: enabled and started
- `sshd`: restarted when SSH hardening changes require it

**Network dependencies**:

- `22/tcp`: SSH
- `80/tcp`: HTTP
- `443/tcp`: HTTPS

## Credentials

**Detection Summary**: 1 credential detected in 1 encrypted Chef data bag item.

**Source**:
  - **Provider**: Internal Chef encrypted data bag
  - **URL**: None detected
  - **Path**: `nginx_secrets/site`

### Nginx Site Token

- **Variable**: `site_secret['token']`
- **Source file(s)**:
  - `cookbooks/nginx-multisite/recipes/nginx.rb`
  - `data_bags/nginx_secrets/site.json`
- **Current storage**: Encrypted Chef data bag item
- **Data bag**: `nginx_secrets`
- **Item**: `site`
- **Encrypted field**: `token`
- **Usage context**: Written to `/etc/nginx/secrets/site_token`
- **Destination ownership**: `root:root`
- **Destination mode**: `0600`
- **Logging protection**: The Chef file resource is marked sensitive

The supplied validation confirms that the item is encrypted but does not verify AES-256-CBC, initialization-vector metadata, or version metadata. Those encryption details are therefore not asserted here.

The Ansible implementation should store the token in Ansible Vault or an AAP credential/secret integration and deploy it with owner `root`, group `root`, and mode `0600`. The Chef ciphertext should not be copied directly to the target unless compatible decryption is intentionally retained.

No TLS private key is stored in a data bag. The cookbook generates the three private keys locally.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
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
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/default` should be absent

**Service endpoints to check**:

- `ci.cluster.local`: HTTP `80`, HTTPS `443`
- `status.cluster.local`: HTTP `80`, HTTPS `443`
- `test.cluster.local`: HTTP `80`, HTTPS `443`
- SSH: TCP `22`

**Unix sockets**: None configured.

**Network interfaces**: No explicit bind address is configured.

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/ci.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/status.cluster.local`: 1 render
- `site.conf.erb` → `/etc/nginx/sites-available/test.cluster.local`: 1 render

`site.conf.erb` renders 3 times in total.

## Pre-flight checks

Run these checks after the Ansible role completes.

### Package and service status

```bash
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

systemctl status nginx --no-pager
systemctl status fail2ban --no-pager
systemctl status sshd --no-pager
```

### nginx configuration validation

```bash
nginx -t

grep -E 'worker_processes|worker_connections|access_log|error_log|gzip|sites-enabled' \
  /etc/nginx/nginx.conf

grep -E 'server_tokens|ssl_protocols|ssl_session_cache|client_max_body_size' \
  /etc/nginx/conf.d/security.conf
```

### Site configuration validation

```bash
nginx -T | grep -A 40 -B 5 'server_name ci.cluster.local'
nginx -T | grep -A 40 -B 5 'server_name status.cluster.local'
nginx -T | grep -A 40 -B 5 'server_name test.cluster.local'

test -L /etc/nginx/sites-enabled/ci.cluster.local
test -L /etc/nginx/sites-enabled/status.cluster.local
test -L /etc/nginx/sites-enabled/test.cluster.local

test ! -e /etc/nginx/sites-enabled/default
```

### Content validation

```bash
test -f /var/www/ci.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/ci.cluster.local/index.html

test -f /var/www/status.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/status.cluster.local/index.html

test -f /var/www/test.cluster.local/index.html
stat -c '%U:%G %a %n' /var/www/test.cluster.local/index.html
```

Expected content ownership is `nginx:nginx` with mode `0644`.

### Certificate and key validation

```bash
test -f /etc/ssl/certs/ci.cluster.local.crt
test -f /etc/ssl/private/ci.cluster.local.key
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -noout -subject -dates

test -f /etc/ssl/certs/status.cluster.local.crt
test -f /etc/ssl/private/status.cluster.local.key
openssl x509 -in /etc/ssl/certs/status.cluster.local.crt -noout -subject -dates

test -f /etc/ssl/certs/test.cluster.local.crt
test -f /etc/ssl/private/test.cluster.local.key
openssl x509 -in /etc/ssl/certs/test.cluster.local.crt -noout -subject -dates

stat -c '%U:%G %a %n' /etc/ssl/private/ci.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/status.cluster.local.key
stat -c '%U:%G %a %n' /etc/ssl/private/test.cluster.local.key

stat -c '%U:%G %a %n' /etc/ssl/private
```

Expected key ownership is `root:ssl-cert` with mode `0640`. The private-key directory should be `root:ssl-cert` with mode `0710`.

### ci.cluster.local endpoint checks

```bash
curl -I -H 'Host: ci.cluster.local' http://127.0.0.1/
curl -k -I --resolve ci.cluster.local:443:127.0.0.1 https://ci.cluster.local/
curl -k -s -D - --resolve ci.cluster.local:443:127.0.0.1 \
  https://ci.cluster.local/ -o /dev/null | \
  grep -E 'Strict-Transport-Security|X-Frame-Options|X-Content-Type-Options|Content-Security-Policy'
```

Expected HTTP behavior is a redirect to `https://ci.cluster.local/`. HTTPS should return a successful response.

### status.cluster.local endpoint checks

```bash
curl -I -H 'Host: status.cluster.local' http://127.0.0.1/
curl -k -I --resolve status.cluster.local:443:127.0.0.1 https://status.cluster.local/
curl -k -s -D - --resolve status.cluster.local:443:127.0.0.1 \
  https://status.cluster.local/ -o /dev/null | \
  grep -E 'Strict-Transport-Security|X-Frame-Options|X-Content-Type-Options|Content-Security-Policy'
```

Expected HTTP behavior is a redirect to `https://status.cluster.local/`. HTTPS should return a successful response.

### test.cluster.local endpoint checks

```bash
curl -I -H 'Host: test.cluster.local' http://127.0.0.1/
curl -k -I --resolve test.cluster.local:443:127.0.0.1 https://test.cluster.local/
curl -k -s -D - --resolve test.cluster.local:443:127.0.0.1 \
  https://test.cluster.local/ -o /dev/null | \
  grep -E 'Strict-Transport-Security|X-Frame-Options|X-Content-Type-Options|Content-Security-Policy'
```

Expected HTTP behavior is a redirect to `https://test.cluster.local/`. HTTPS should return a successful response.

### Secret file validation

```bash
test -f /etc/nginx/secrets/site_token
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test "$(stat -c '%a' /etc/nginx/secrets/site_token)" = "600"
```

Expected ownership and mode:

```text
root:root
0600
```

### UFW validation

```bash
ufw status verbose
ufw status numbered | grep '22/tcp'
ufw status numbered | grep '80/tcp'
ufw status numbered | grep '443/tcp'
```

Expected state:

- UFW active
- Default incoming policy denied
- SSH allowed
- HTTP allowed
- HTTPS allowed

### SSH hardening validation

```bash
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t
```

Confirm the expected values against the verified attribute configuration before treating these checks as mandatory.

### Sysctl validation

```bash
sysctl net.ipv4.conf.all.rp_filter
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv4.icmp_echo_ignore_all
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv6.conf.all.disable_ipv6

grep -E 'rp_filter|accept_redirects|disable_ipv6|tcp_syncookies' \
  /etc/sysctl.d/99-security.conf
```

### Fail2ban validation

```bash
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-limit-req
fail2ban-client status nginx-botsearch
```

Expected jails:

- `sshd`
- `nginx-http-auth`
- `nginx-limit-req`
- `nginx-botsearch`

### Log validation

```bash
journalctl -u nginx --no-pager -n 50
journalctl -u fail2ban --no-pager -n 50
journalctl -u sshd --no-pager -n 50

tail -n 50 /var/log/nginx/access.log
tail -n 50 /var/log/nginx/error.log

tail -n 50 /var/log/nginx/ci.cluster.local_access.log
tail -n 50 /var/log/nginx/ci.cluster.local_error.log

tail -n 50 /var/log/nginx/status.cluster.local_access.log
tail -n 50 /var/log/nginx/status.cluster.local_error.log

tail -n 50 /var/log/nginx/test.cluster.local_access.log
tail -n 50 /var/log/nginx/test.cluster.local_error.log

tail -n 50 /var/log/auth.log
```

### Listening port validation

```bash
ss -tlnp | grep ':22 '
ss -tlnp | grep ':80 '
ss -tlnp | grep ':443 '

lsof -iTCP:22 -sTCP:LISTEN
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN
```

Expected listeners:

- SSH on TCP `22`
- nginx HTTP on TCP `80`
- nginx HTTPS on TCP `443`