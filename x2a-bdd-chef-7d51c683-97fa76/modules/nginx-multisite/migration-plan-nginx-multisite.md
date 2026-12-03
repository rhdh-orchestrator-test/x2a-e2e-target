---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures an Nginx web server with dynamically defined virtual hosts sourced from the `nginx_sites` data bag. It installs and configures Nginx, Fail2ban, UFW, OpenSSL, SSH hardening, kernel network hardening, optional self-signed TLS certificates, per-site document roots, static index files, security headers, rate limiting, and per-site logs. No actual `nginx_sites` item names or values are present in the supplied plan, so the migration cannot enumerate site instances, document roots, SSL states, certificate paths, static-file sources, or individual site checks until those values are provided.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:

No concrete site instances can be listed because the `nginx_sites` data-bag item names and values were not supplied. The cookbook dynamically loads them with:

```ruby
data_bag('nginx_sites').each do |item_name|
```

The migration must obtain and enumerate the exact data-bag items before implementation. Site names must not be invented.

Each supplied site definition must include:

- **`id`**: Virtual-host name, certificate filename component, enabled-site link name, and log filename component.
- **`document_root`**: Nginx document root and destination for the site’s `index.html`.
- **`ssl_enabled`**: Determines whether the site receives HTTPS and a self-signed certificate.

The security services configured by the cookbook are:

- **`fail2ban`**: Intrusion-prevention service using `/etc/fail2ban/jail.local`.
- **`ufw`**: Host firewall allowing SSH, HTTP, and HTTPS.
- **`sshd`**: SSH service hardened to disable root login and password authentication when the corresponding recipe conditions are enabled.

The supplied execution tree confirms unconditional Fail2ban and UFW resources. The asserted `enabled` attribute defaults require verification against `attributes/default.rb` and are not treated as confirmed.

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

No provider file is used by the execution tree. `resources/lineinfile.rb` is mentioned by structural analysis but is not invoked by any recipe and is not an executed migration component.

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

No static files under `files/default` or `files` are listed. The `cookbook_file` resource references per-site files such as `<site_folder>/index.html`, but those files are not present in the supplied directory listing.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `security.rb`.
   - Includes `nginx.rb`.
   - Includes `ssl.rb`.
   - Includes `sites.rb`.
   - Execution order must be preserved: security, Nginx installation, certificate generation, then virtual-host deployment.

2. **`security`** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs `fail2ban` and `ufw`.
   - Enables and starts `fail2ban`.
   - Deploys `/etc/fail2ban/jail.local` from `fail2ban.jail.local.erb`, mode `0644`, with delayed Fail2ban restart.
   - Configures UFW with:
     - Default incoming policy: deny.
     - TCP `22`: allowed.
     - TCP `80`: allowed.
     - TCP `443`: allowed.
     - Firewall enabled.
   - Deploys `/etc/sysctl.d/99-security.conf` from `sysctl-security.conf.erb`, mode `0644`, with delayed `sysctl -p /etc/sysctl.d/99-security.conf`.
   - Applies SSH hardening when the recipe conditions are true:
     - `PermitRootLogin no`.
     - `PasswordAuthentication no`.
     - Delayed `sshd` restart.
   - The exact Fail2ban jail definitions, sysctl values, and attribute-controlled conditions require verification against the template and attribute source files. The original plan’s detailed values are not confirmed by the supplied structured analysis.

3. **`nginx`** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package without pinning a version.
   - Deploys `/etc/nginx/nginx.conf` from `nginx.conf.erb`, mode `0644`, with delayed Nginx reload.
   - Deploys `/etc/nginx/conf.d/security.conf` from `security.conf.erb`, mode `0644`, with delayed Nginx reload.
   - Enables and starts `nginx`.
   - Creates `/etc/nginx/secrets` with owner `root`, group `root`, and mode `0700`.
   - Writes `/etc/nginx/secrets/site_token` with owner `root`, group `root`, and mode `0600`.
   - Loads site definitions from the `nginx_sites` data bag.
   - For every supplied site item:
     - Reads the site identifier and document root.
     - Creates the configured document root recursively with owner and group `nginx`, mode `0755`.
     - Derives the static-file source directory from the first component of the site name.
     - Deploys `<document_root>/index.html` from the corresponding cookbook file with owner and group `nginx`, mode `0644`.
   - No actual site names or static-file sources are available for loop expansion.

4. **`ssl`** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates`.
   - Creates the `ssl-cert` group.
   - Creates the certificate directory from `node['nginx']['ssl']['certificate_path']`, normally `/etc/ssl/certs`, with owner `root`, group `root`, mode `0755`.
   - Creates the private-key directory from `node['nginx']['ssl']['private_key_path']`, normally `/etc/ssl/private`, with owner `root`, group `ssl-cert`, mode `0710`.
   - For each supplied site whose `ssl_enabled` value is `true`, generates:
     - Certificate: `/etc/ssl/certs/<site_name>.crt`
     - Private key: `/etc/ssl/private/<site_name>.key`
   - Certificate generation uses a 2,048-bit RSA key, 365-day validity, no passphrase, and an OpenSSL subject containing the site name.
   - Existing certificate and key files prevent regeneration.
   - Certificate generation triggers a delayed Nginx reload.
   - Actual SSL-enabled site names are unavailable and must be supplied before migration.

5. **`sites`** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Creates `/etc/nginx/sites-available` with owner `root`, group `root`, mode `0755`.
   - Creates `/etc/nginx/sites-enabled` with owner `root`, group `root`, mode `0755`.
   - For each supplied site:
     - Renders `/etc/nginx/sites-available/<site_name>` from `site.conf.erb`, mode `0644`.
     - Uses the site name, document root, SSL state, certificate path, and key path as template variables.
     - Creates `/etc/nginx/sites-enabled/<site_name>` as a link to the corresponding available-site file.
     - Reloads Nginx after configuration or link changes.
   - Deletes `/etc/nginx/sites-enabled/default`.
   - The template’s exact security headers, TLS settings, HSTS behavior, rate limits, and other rendered values require verification against `site.conf.erb` and `security.conf.erb`.
   - No actual site names are available for loop expansion.

## Dependencies

**External cookbook dependencies**: None listed in the supplied `metadata.rb`.

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

The recipes use UFW and Debian-style Nginx site directories, so the target distribution must be validated before migration.

**System package dependencies**:

- `nginx`
- `fail2ban`
- `ufw`
- `openssl`
- `ca-certificates`

**Service dependencies**:

- `fail2ban`
- `nginx`
- `sshd`

**Network endpoints**:

- SSH: TCP `22`
- HTTP: TCP `80`
- HTTPS: TCP `443`

## Credentials

**Detection Summary**: One possible credential source is referenced by the recipe, but the supplied structured analysis does not independently confirm the encrypted data-bag load.

**Source**:
  - **Provider**: Chef encrypted data bag, pending source verification
  - **URL**: Not applicable
  - **Path**: `nginx_secrets/site`

### Nginx Site Token

- **Variable**: `site_secret['token']`
- **Source file**: `cookbooks/nginx-multisite/recipes/nginx.rb`
- **Current storage**: Claimed Chef encrypted data bag; verify `Chef::EncryptedDataBagItem.load('nginx_secrets', 'site')` in the source.
- **Usage context**: Written to `/etc/nginx/secrets/site_token`.
- **File permissions**: Owner `root`, group `root`, mode `0600`.
- **Migration storage**: Ansible Vault, AAP credentials, or an equivalent secret backend.
- **Migration handling**: Deploy with mode `0600` and use `no_log: true`.

### Site Configuration Data

- **Variables**: `id`, `document_root`, `ssl_enabled`
- **Source**: `nginx_sites` data-bag items
- **Current storage**: Chef data bag
- **Usage context**: Defines virtual-host names, document roots, static-file paths, and SSL behavior.
- **Migration handling**: Represent as protected Ansible variables if the contents are confidential.

### TLS Private Keys

- **Variable**: Dynamically computed `key_file`
- **Source file**: `cookbooks/nginx-multisite/recipes/ssl.rb`
- **Current storage**: Generated locally by OpenSSL
- **Path pattern**: `/etc/ssl/private/<site_name>.key`
- **Usage context**: Nginx HTTPS private key
- **Permissions**: Owner `root`, group `ssl-cert`, mode `0640`

No Vault, CyberArk, Conjur, AWS Secrets Manager, environment-variable secret, database credential, or hardcoded password was confirmed.

## Checks for the Migration

**Files to verify**:

- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config`
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/secrets/site_token`
- `/etc/nginx/sites-available/<site_name>` for every supplied site item
- `/etc/nginx/sites-enabled/<site_name>` for every supplied site item
- `/etc/nginx/sites-enabled/default` must be absent
- `<document_root>/index.html` for every supplied site
- `/etc/ssl/certs/<site_name>.crt` for every SSL-enabled site
- `/etc/ssl/private/<site_name>.key` for every SSL-enabled site
- `/var/log/nginx/access.log`
- `/var/log/nginx/error.log`
- `/var/log/nginx/<site_name>_access.log`
- `/var/log/nginx/<site_name>_error.log`

**Service endpoints to check**:

- TCP `22`: SSH
- TCP `80`: HTTP
- TCP `443`: HTTPS when an SSL-enabled site is configured
- No Unix socket is configured.

**Templates rendered**:

- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local`: once
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf`: once
- `nginx.conf.erb` → `/etc/nginx/nginx.conf`: once
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf`: once
- `site.conf.erb` → `/etc/nginx/sites-available/<site_name>`: once for each supplied site item

## Pre-flight checks:

The following checks cannot be expanded to individual site commands until the exact `nginx_sites` item names, document roots, and SSL states are supplied.

```bash
# Service status
systemctl status nginx
systemctl status fail2ban
systemctl status sshd

# Package verification
dpkg -l nginx fail2ban ufw openssl ca-certificates 2>/dev/null || \
rpm -q nginx fail2ban openssl ca-certificates

# Nginx configuration validation
nginx -t
nginx -T
cat /etc/nginx/nginx.conf
cat /etc/nginx/conf.d/security.conf

# Site directory and default-site checks
test -d /etc/nginx/sites-available
test -d /etc/nginx/sites-enabled
test ! -e /etc/nginx/sites-enabled/default

# Firewall
ufw status verbose
ufw status numbered

# Fail2ban
fail2ban-client status
cat /etc/fail2ban/jail.local

# SSH hardening
grep -E '^PermitRootLogin|^PasswordAuthentication' /etc/ssh/sshd_config
sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'

# Sysctl
sysctl -p /etc/sysctl.d/99-security.conf

# Secret permissions
stat -c '%U:%G %a %n' /etc/nginx/secrets/site_token
test "$(stat -c '%a' /etc/nginx/secrets/site_token)" = "600"
test "$(stat -c '%U:%G' /etc/nginx/secrets/site_token)" = "root:root"

# Network listeners
ss -tlnp | grep -E ':(22|80|443)\b'
lsof -iTCP:80 -sTCP:LISTEN
lsof -iTCP:443 -sTCP:LISTEN
```

For each explicitly supplied site, add an individually named check using its actual values:

```bash
cat /etc/nginx/sites-available/<site_name>
readlink -f /etc/nginx/sites-enabled/<site_name>
test -d <document_root>
test -f <document_root>/index.html
grep -E 'server_name|listen|root|ssl_certificate|ssl_certificate_key' \
  /etc/nginx/sites-available/<site_name>
curl -I -H 'Host: <site_name>' http://127.0.0.1/
tail -n 100 /var/log/nginx/<site_name>_access.log
tail -n 100 /var/log/nginx/<site_name>_error.log
```

For each explicitly supplied SSL-enabled site, add:

```bash
test -f /etc/ssl/certs/<site_name>.crt
test -f /etc/ssl/private/<site_name>.key
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -subject -dates
openssl x509 -in /etc/ssl/certs/<site_name>.crt -noout -checkend 86400
curl -k -I --resolve <site_name>:443:127.0.0.1 \
  https://<site_name>/
```

The primary migration blocker is the absence of the actual `nginx_sites` data-bag item names and values. Those values must be supplied before the Ansible role can define or validate every site, document root, SSL state, certificate, link, static-file source, and site-specific endpoint.