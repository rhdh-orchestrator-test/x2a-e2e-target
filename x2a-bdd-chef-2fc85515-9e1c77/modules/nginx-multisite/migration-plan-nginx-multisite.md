---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: `nginx-multisite` is a web-server cookbook targeting Ubuntu 18.04+ and CentOS 7+. Its entry recipe executes `security`, `nginx`, `ssl`, and `sites` in that order. The cookbook installs nginx, fail2ban, UFW, OpenSSL, and CA certificates; applies SSH and kernel hardening; creates self-signed certificates; and configures data-bag-driven virtual hosts. Exact `nginx_sites` item names, document roots, SSL flags, and site content are not present in the supplied source and must be supplied as migration inventory data. Attribute defaults, template contents, and the encrypted data-bag credential reference require source verification before implementation.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

- **nginx**
  - Purpose: Main web server and virtual-host provider.
  - Location/Path: `/etc/nginx`
  - Port/Socket: TCP `80`; TCP `443` when SSL-enabled sites are configured.
  - Key Config: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`, `/etc/nginx/sites-available`, and `/etc/nginx/sites-enabled`.
  - Service: `nginx`
  - PID file: `/run/nginx.pid`

- **fail2ban**
  - Purpose: Intrusion prevention for SSH and nginx logs.
  - Location/Path: `/etc/fail2ban/jail.local`
  - Port/Socket: Monitors SSH, HTTP, and HTTPS services.
  - Key Config: Template-derived jail configuration; exact template values require verification.
  - Service: `fail2ban`

- **UFW**
  - Purpose: Host firewall.
  - Location/Path: System firewall configuration.
  - Port/Socket: Allows SSH `22/tcp`, HTTP `80/tcp`, and HTTPS `443/tcp`.
  - Key Config: Default incoming policy deny; firewall enabled.
  - Service: Managed by UFW.

- **sshd**
  - Purpose: SSH access subject to hardening.
  - Location/Path: `/etc/ssh/sshd_config`
  - Port/Socket: TCP `22`
  - Key Config: The source recipe attempts to disable root login and password authentication; attribute guards require verification.
  - Service: `sshd` on Red Hat-family systems or `ssh` on Debian-family systems.

- **Dynamic nginx sites**
  - Purpose: Data-bag-driven virtual hosts.
  - Location/Path: `/etc/nginx/sites-available/<site_name>` and `/etc/nginx/sites-enabled/<site_name>`
  - Port/Socket: TCP `80`; TCP `443` when `ssl_enabled` is true.
  - Key Config: Each site requires `id`, `document_root`, and `ssl_enabled` values from the `nginx_sites` data bag.
  - Exact instances: Not supplied. Site names, document roots, SSL flags, and index-file source directories must be added to Ansible inventory or group variables before migration.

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

No provider files are used by the execution tree. `resources/lineinfile.rb` is mentioned by structural analysis but is not used by the execution tree.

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

No static `files/default/*` files are listed in the supplied cookbook directory. The `nginx.rb` recipe references dynamic `cookbook_file` sources such as `<site_folder>/index.html`; those files require separate discovery and migration if present.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`.
   - Includes `nginx-multisite::nginx`.
   - Includes `nginx-multisite::ssl`.
   - Includes `nginx-multisite::sites`.
   - Ansible execution order must remain security, nginx, SSL, and sites.

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Deploys `/etc/fail2ban/jail.local` from `fail2ban.jail.local.erb`; exact rendered settings require template verification.
   - Configures UFW with default incoming deny, SSH access on `22/tcp`, HTTP access on `80/tcp`, HTTPS access on `443/tcp`, and enabled status.
   - Deploys `/etc/sysctl.d/99-security.conf` from `sysctl-security.conf.erb`; exact sysctl values require template verification.
   - Reloads sysctl settings after configuration changes.
   - Attempts SSH hardening in `/etc/ssh/sshd_config`:
     - `PermitRootLogin no`
     - `PasswordAuthentication no`
   - Restarts the SSH service only when SSH configuration changes.
   - Uses package, service, template, and execute resources as described by the source execution tree.

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Deploys `/etc/nginx/nginx.conf` from `nginx.conf.erb`.
   - Deploys `/etc/nginx/conf.d/security.conf` from `security.conf.erb`.
   - Enables and starts the `nginx` service.
   - Creates `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Writes `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600` if the claimed encrypted data-bag reference is confirmed.
   - Loads runtime sites from the `nginx_sites` data bag.
   - Creates each supplied site’s `document_root` with owner `nginx`, group `nginx`, and mode `0755`.
   - Deploys `<document_root>/index.html` from the corresponding `<site_folder>/index.html` source with owner `nginx`, group `nginx`, and mode `0644`.
   - Exact nginx template settings and credential-loading behavior require verification against the recipe and template files.

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates `/etc/ssl/certs` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/ssl/private` with owner `root`, group `ssl-cert`, and mode `0710`.
   - Reads `nginx_sites` data-bag items and processes only entries whose `ssl_enabled` value is true.
   - Generates `/etc/ssl/certs/<site_name>.crt` and `/etc/ssl/private/<site_name>.key` for every explicitly supplied SSL-enabled site.
   - Uses a self-signed RSA 2048-bit certificate valid for 365 days, subject to verification against the recipe.
   - Sets generated private keys to owner `root`, group `ssl-cert`, and mode `0640`.
   - Reloads nginx after certificate generation.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root`, group `root`, and mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root`, group `root`, and mode `0755`.
   - Loads runtime sites from the `nginx_sites` data bag.
   - Renders `/etc/nginx/sites-available/<site_name>` from `site.conf.erb` for every explicitly supplied site.
   - Creates `/etc/nginx/sites-enabled/<site_name>` pointing to the corresponding available-site file.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - Reloads nginx after virtual-host changes.
   - SSL redirection, TLS settings, headers, logging, document roots, and other rendered site behavior require verification against `site.conf.erb`.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata or execution tree.

**System package dependencies**:
- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:
- `fail2ban`: enabled and started after package installation.
- `nginx`: enabled and started after base configuration deployment.
- `sshd` or `ssh`: restartable after SSH hardening changes.
- `ssl-cert`: system group required for private-key ownership.

**Operating-system support**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

Platform decisions are required for the SSH service name, UFW availability on CentOS, and the nginx worker account. The source template reportedly uses the `nginx` worker user, but this requires verification.

## Credentials

**Detection Summary**: 0 credentials confirmed from the supplied structured validation summary; 1 encrypted-data-bag reference is claimed by the migration plan but requires source verification.

**Source**:
  - **Provider**: Claimed Chef encrypted data bag; not confirmed by the supplied execution tree.
  - **URL**: None detected.
  - **Path**: Claimed data bag `nginx_secrets`, item `site`, field `token`.

### nginx site token

- **Variable**: Claimed `site_secret['token']`
- **Source file(s)**: Claimed `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Claimed `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')`; verify in the recipe source.
- **Destination**: `/etc/nginx/secrets/site_token`
- **Permissions**: Owner `root`, group `root`, mode `0600`
- **Usage context**: The supplied plan states that the token is written to a file and is not interpolated into nginx configuration. This behavior requires recipe verification.
- **Ansible storage**: Use Ansible Vault or an approved secret manager. Apply `no_log: true` to tasks that handle or write the value.

No hardcoded passwords, API keys, database credentials, or external secret-provider references were confirmed.

Generated TLS private keys are sensitive files:
- `/etc/ssl/private/<site_name>.key`
- `/etc/ssl/certs/<site_name>.crt`

## Checks for the Migration

**Files to verify**:
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`, if the credential reference is confirmed
- `/etc/nginx/sites-available/<site_name>` for every migrated site
- `/etc/nginx/sites-enabled/<site_name>` for every migrated site
- `/etc/nginx/sites-enabled/default` must be absent
- `<document_root>/index.html` for every migrated site
- `/etc/ssl/certs/<site_name>.crt` for every SSL-enabled site
- `/etc/ssl/private/<site_name>.key` for every SSL-enabled site
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/<site_name>_access.log`
- `/var/log/nginx/<site_name>_error.log`
- `/var/log/auth.log`

**Service endpoints to check**:
- HTTP: TCP `80`
- HTTPS: TCP `443` for SSL-enabled sites
- SSH: TCP `22`
- nginx PID: `/run/nginx.pid`

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: 1 render.
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: 1 render.
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: 1 render.
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: 1 render.
- `site.conf.erb` → `/etc/nginx/sites-available/<site_name>`: one render per migrated `nginx_sites` item.
- `index.html` files are copied by `cookbook_file`, not rendered from ERB.
- TLS certificates are generated by OpenSSL, not rendered from ERB.

## Pre-flight checks:

```bash
# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban ufw openssl ca-certificates

# Service verification
systemctl is-enabled nginx
systemctl is-active nginx
systemctl is-enabled fail2ban
systemctl is-active fail2ban
systemctl is-active sshd || systemctl is-active ssh

# nginx configuration
nginx -t
nginx -T
test -f /run/nginx.pid
test ! -e /etc/nginx/sites-enabled/default

# Required base files
test -f /etc/nginx/nginx.conf
test -f /etc/nginx/conf.d/security.conf
test -f /etc/fail2ban/jail.local
test -f /etc/sysctl.d/99-security.conf

# Firewall
ufw status verbose
ufw status numbered

# fail2ban
fail2ban-client ping
fail2ban-client status

# SSH hardening
grep -E '^PermitRootLogin no$' /etc/ssh/sshd_config
grep -E '^PasswordAuthentication no$' /etc/ssh/sshd_config
sshd -t

# Kernel configuration
sysctl -p /etc/sysctl.d/99-security.conf

# Network listeners
ss -tlnp | grep -E ':(22|80|443)\b'
```

For every site added to the migration inventory, run:

```bash
test -f /etc/nginx/sites-available/<site_name>
test -L /etc/nginx/sites-enabled/<site_name>
test "$(readlink -f /etc/nginx/sites-enabled/<site_name>)" = \
  "/etc/nginx/sites-available/<site_name>"

test -d <document_root>
test -f <document_root>/index.html

curl -I -H 'Host: <site_name>' http://127.0.0.1/
```

For every SSL-enabled site, additionally run:

```bash
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key

openssl x509 -in /etc/ssl/certs/<site_name>.crt \
  -noout -subject -issuer -dates

stat -c '%U:%G %a %n' \
  /etc/ssl/certs/<site_name>.crt \
  /etc/ssl/private/<site_name>.key

curl -k -I --resolve <site_name>:443:127.0.0.1 \
  https://<site_name>/
```

Expected site behavior:

- SSL-enabled sites redirect HTTP requests to HTTPS.
- SSL-enabled sites listen on TCP `443`.
- Non-SSL sites serve HTTP without an HTTPS listener.
- Site document roots use owner `nginx:nginx` and mode `0755`.
- Site index files use owner `nginx:nginx` and mode `0644`.
- Generated private keys use owner `root:ssl-cert` and mode `0640`.
