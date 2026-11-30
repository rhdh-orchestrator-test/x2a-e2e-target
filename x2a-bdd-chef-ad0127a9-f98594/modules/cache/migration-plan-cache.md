---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures a cache layer with one Memcached instance named `memcached` and one Redis server on port `6379`. The source-level recipe and attributes identify Memcached settings including TCP/UDP port `11211`, a `64` MB memory limit, `0.0.0.0` listening address, and `1024` maximum connections. Redis is configured with a hardcoded password, `/run/redis` as its PID directory, `/var/log/redis` as its log directory, and cleanup of five replication-related directives from `/etc/redis/6379.conf`. The Redis recipes and Memcached custom-resource provider are unavailable in the supplied execution tree, so those implementation details and the Redis service name require verification during migration.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Resource: `memcached_instance[memcached]`
  - Memory: `64` MB
  - Location/Path: Platform-specific Memcached configuration path; not available because the custom-resource provider was not supplied
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: Maximum connections `1024`; maximum object size `1m`; service user `service_user`; ulimit `1024`
  - Threads: `node['memcached']['threads']`; no default is defined in the supplied attributes file
  - Experimental options: Empty list
  - Extra CLI options: Empty list
  - Actions: Start and enable

- **Redis server on port 6379**: Redis cache service
  - Location/Path: `/etc/redis/6379.conf`
  - Port/Socket: TCP port `6379`; no Unix socket configured or referenced
  - PID directory: `/run/redis`
  - Log directory: `/var/log/redis`
  - Log directory owner/group: `redis:redis`
  - Log directory mode: `0755`
  - Authentication: `requirepass` set from the hardcoded source value `redis_secure_password_123`
  - Post-configuration cleanup: Removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` when present
  - Service behavior: Intended to be configured, started, and enabled through `redisio` and `redisio::enable`; the exact service name and provider behavior require verification

The Redis server collection contains one item: **Redis server on port `6379`**.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file was supplied in the execution tree for `memcached_instance`. The custom-resource provider must therefore be treated as an unavailable implementation detail during migration.

**Templates:**
```text
```

No rendered `.erb` templates were supplied or referenced.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files deployed through `cookbook_file` or `remote_file` were supplied.

The following files are present in the directory listing but are not shown as executed in the execution tree:

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/disabled.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/enforcing.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/permissive.rb
```

The supplied structured summary reports seven analyzed files, but the available file listing does not identify all seven. File-count accounting requires source-analysis verification.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached default recipe:
     `include_recipe 'memcached'`.
   - Executes `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server entry: **Redis server on port `6379`**.
   - Sets the Redis password to `redis_secure_password_123`.
   - Sets `replicaservestaledata` to `nil`.
   - Sets the Redis PID directory to `/run/redis`.
   - Includes the Redis configuration recipe with `include_recipe 'redisio'`.
   - The `redisio` recipe is not present in the supplied execution tree. Its exact installation, configuration, package, and service resources must be verified or explicitly recreated in Ansible.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Runs `ruby_block[fix_redis_config]`.
   - If `/etc/redis/6379.conf` exists, removes complete configuration lines for:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Includes `redisio::enable`.
   - The `redisio::enable` recipe is not present in the supplied execution tree. The Ansible implementation must verify the actual Redis service name before enabling and starting the service.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates the custom resource `memcached_instance[memcached]`.
   - Configures memory to `64` MB.
   - Configures TCP port `11211`.
   - Configures UDP port `11211`.
   - Configures listen address `0.0.0.0`.
   - Configures maximum connections to `1024`.
   - Configures service user `service_user`.
   - Configures maximum object size to `1m`.
   - Reads the thread count from `node['memcached']['threads']`; no default is present in the supplied attributes file.
   - Sets experimental options to an empty list.
   - Sets extra CLI options to an empty list.
   - Configures ulimit to `1024`.
   - Requests the Memcached service to start and enable.
   - The custom-resource provider is not present, so its package, configuration-file path, service-unit name, and exact implementation behavior require platform verification.

3. **Redis server on port `6379`**:
   - The Redis server collection contains exactly one configured item.
   - Redis configuration must occur before `/var/log/redis` validation and the post-configuration cleanup.
   - The cleanup must remove the five specified directives from `/etc/redis/6379.conf`.
   - Redis must be enabled and started after configuration.
   - The source recipe does not explicitly notify or restart Redis after `ruby_block[fix_redis_config]`; the Ansible implementation should restart or reload Redis when its configuration changes.

## Dependencies

**External cookbook dependencies**:

- `memcached`, executed from `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `redisio`, referenced by `cookbooks/cache/recipes/default.rb`; recipe file unavailable
- `redisio::enable`, referenced by `cookbooks/cache/recipes/default.rb`; recipe file unavailable

**System package dependencies**:

- Memcached package: exact package name is not confirmed because the `memcached_instance` provider is unavailable
- Redis server package: exact package name is not confirmed because the `redisio` recipes are unavailable

The supplied executed recipes contain no explicit `package` resources. Do not infer package names from this cookbook alone. Verify the platform package names before implementation.

**Service dependencies**:

- Memcached: started and enabled by `memcached_instance[memcached]`
- Redis server on port `6379`: intended to be configured and enabled through `redisio` and `redisio::enable`; exact service name and provider behavior require verification

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
  - **Provider**: Hardcoded in a Chef recipe; no Vault, CyberArk, data bag, encrypted data bag, or external secret-manager integration was detected
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`

### Redis authentication password

- **Variable**: `node.default['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded directly in the Chef recipe
- **Usage context**: Sets the Redis `requirepass` value for the Redis server on port `6379`
- **Source value**: `redis_secure_password_123`
- **Migration requirement**: Store the password in Ansible Vault or another approved AAP secret store. Do not place it in plaintext in `defaults/main.yml`, task files, migration logs, or source-controlled rendered configuration.

No `data_bag_item`, `encrypted_data_bag_item`, `chef_vault_item`, `ChefVault::Item`, `conjur_variable`, CyberArk integration, secret environment variables, TLS certificates, private keys, or database connection strings were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- The platform-specific Memcached configuration file
- The verified Redis service unit
- The verified Memcached service unit

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis server on port `6379`: TCP port `6379`
- Unix sockets: none configured or referenced

**Templates rendered**:

- No templates rendered
- Render count: `0`

**Resource and restart behavior**:

- Memcached instance `memcached` must be started and enabled.
- Redis server on port `6379` must be configured, started, and enabled after the service name is verified.
- `/var/log/redis` must be recursive, owned by `redis:redis`, and mode `0755`.
- Changes to `/etc/redis/6379.conf` must trigger a Redis reload or restart.
- The five specified replication-related directives must be absent after cleanup.

## Pre-flight checks

```bash
# Confirm the platform and available service units
systemctl list-unit-files | grep -E 'memcached|redis'
systemctl --type=service --all | grep -E 'memcached|redis'

# Confirm required commands are available
command -v systemctl
command -v ss
command -v nc
command -v redis-cli
```

### Memcached instance `memcached`

```bash
# Service status
systemctl status memcached

# Verify the service is enabled
systemctl is-enabled memcached

# Verify the process
ps aux | grep '[m]emcached'

# Verify TCP listening on 0.0.0.0:11211
ss -tlnp | grep '0.0.0.0:11211'

# Verify UDP listening on 0.0.0.0:11211
ss -ulnp | grep '0.0.0.0:11211'

# Verify Memcached responds over TCP
printf "stats\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Verify memory and connection settings where exposed
printf "stats settings\r\nquit\r\n" | nc -w 2 127.0.0.1 11211 | \
  grep -E 'limit_maxbytes|maxconns'

# Inspect recent Memcached logs
journalctl -u memcached --no-pager -n 50
```

Expected results:

- The `memcached` service is active.
- `systemctl is-enabled memcached` returns `enabled`.
- TCP and UDP port `11211` are listening on the configured address where supported.
- The statistics response is returned successfully.
- The exposed memory capacity corresponds to `64` MB.
- The exposed maximum connection limit corresponds to `1024`.

### Redis server on port `6379`

Use the verified Redis service name in place of `redis` if the platform uses a different unit.

```bash
# Service status
systemctl status redis

# Verify the service is enabled
systemctl is-enabled redis

# Verify the Redis process
ps aux | grep '[r]edis-server'

# Verify Redis is listening on TCP port 6379
ss -tlnp | grep ':6379'

# Verify the Redis configuration file exists
test -f /etc/redis/6379.conf

# Verify the Redis PID directory
test -d /run/redis
ls -ld /run/redis

# Verify the Redis log directory, ownership, and mode
test -d /var/log/redis
stat -c '%U %G %a %n' /var/log/redis

# Verify the authentication directive without exposing its value
grep -Eq '^[[:space:]]*requirepass[[:space:]]+' /etc/redis/6379.conf

# Verify removed directives are absent
! grep -Eq '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)([[:space:]]|$)' \
  /etc/redis/6379.conf

# Verify unauthenticated access is rejected
redis-cli -p 6379 PING

# Verify authenticated access using the secret retrieved from Ansible Vault
REDISCLI_AUTH='<retrieve-from-Ansible-Vault>' redis-cli -p 6379 PING

# Inspect recent Redis logs
journalctl -u redis --no-pager -n 50
```

Expected results:

- The verified Redis service is active and enabled.
- Redis listens on TCP port `6379`.
- `/run/redis` exists.
- `/var/log/redis` exists, is owned by `redis:redis`, and has mode `0755`.
- The `requirepass` directive is present without exposing its value in logs.
- All five specified replication-related directives are absent.
- Unauthenticated `PING` is rejected.
- Authenticated `PING` returns:

```text
PONG
```

### Network verification for both named instances

```bash
# Memcached TCP and Redis TCP
ss -tlnp | grep -E ':(11211|6379)'

# Memcached UDP
ss -ulnp | grep ':11211'

# Confirm the expected processes own the ports
lsof -nP -iTCP:11211 -sTCP:LISTEN
lsof -nP -iUDP:11211
lsof -nP -iTCP:6379 -sTCP:LISTEN
```

### Configuration and filesystem verification

```bash
# Redis configuration values without printing the password
grep -E '^(port|dir|pidfile)' /etc/redis/6379.conf
grep -Eq '^[[:space:]]*requirepass[[:space:]]+' /etc/redis/6379.conf

# Redis directories
ls -ld /run/redis /var/log/redis

# Disk capacity for Redis runtime and log directories
df -h /run/redis /var/log/redis

# Check service failures
systemctl --failed
journalctl -p warning..alert --since "15 minutes ago" --no-pager
```