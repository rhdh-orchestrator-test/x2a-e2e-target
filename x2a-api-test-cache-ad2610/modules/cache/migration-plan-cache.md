---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the Memcached instance `memcached` on TCP and UDP port `11211`, and the Redis server on port `6379`. The Memcached custom resource is configured to start and enable the service, but its provider implementation, service account values, package setup, and filesystem side effects are not present in the supplied file inventory and must be confirmed separately. Redis is configured with password authentication, `/run/redis` as its PID base directory, `/var/log/redis` as its log directory, and cleanup of selected replication directives from `/etc/redis/6379.conf`. The `redisio` installation and enablement recipes are unavailable and require separate implementation verification during migration.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Memory `64` MB; listen address `0.0.0.0`; maximum connections `1024`; maximum object size `1m`; ulimit `1024`; experimental options `[]`; additional CLI options `[]`; actions `start` and `enable`
  - Threads: `node['memcached']['threads']`; no default value is available in the supplied attribute analysis
  - Package: `memcached`
  - Version: `nil`; no explicit package version requested
  - Service user and group: Passed to the custom resource, but exact values are unresolved because the provider implementation is not included

- **redis-6379**: Redis server
  - Location/Path: `/etc/redis/6379.conf`, `/run/redis`, `/var/log/redis`
  - Port/Socket: TCP `6379`
  - Key Config: Password authentication enabled; Redis service account `redis`; `replicaservestaledata` set to `nil`
  - Password: Source value is `redis_secure_password_123`; migrate to Ansible Vault or an external secret manager
  - Post-configuration cleanup: Removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` when present

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is present in the supplied file listing. The `memcached_instance` custom resource is referenced, but its provider implementation is not included in the reachable file set.

**Templates:**
```text
```

No templates are rendered.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the reachable `cache` execution flow. The repository catalog entries `nginx_secrets/site` and `nginx_sites/*` are unrelated to this cookbook and must not be migrated as cache credentials or configuration.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Sets `node['redisio']['servers']` to one Redis server definition on port `6379`.
   - Sets the Redis password attribute to `redis_secure_password_123`.
   - Sets `replicaservestaledata` to `nil`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the referenced recipe is not present in the supplied file inventory.
   - Creates `directory[/var/log/redis]` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled.
   - Executes `ruby_block[fix_redis_config]`.
   - If `/etc/redis/6379.conf` exists, removes the following directives and rewrites the file:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - If `/etc/redis/6379.conf` does not exist, performs no configuration change.
   - Includes `redisio::enable`; the referenced recipe is not present in the supplied file inventory.
   - Directly declared resources: one `directory`, one `ruby_block`, and three `include_recipe` resources.
   - The Redis group must exist before `/var/log/redis` ownership is applied; whether it is created by the unavailable Redis dependency must be confirmed.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Declares `memcached_instance[memcached]`.
   - Configures memory to `64` MB.
   - Configures TCP port `11211`.
   - Configures UDP port `11211`.
   - Binds to `0.0.0.0`.
   - Configures maximum connections to `1024`.
   - Passes the service user and service group values to the custom resource; their actual values are not available in the supplied files.
   - Configures maximum object size `1m`.
   - Reads the thread count from `node['memcached']['threads']`; no default is supplied in the available attribute analysis.
   - Configures experimental options as `[]`.
   - Configures additional CLI options as `[]`.
   - Configures ulimit `1024`.
   - Applies actions `start` and `enable`.
   - The custom resource provider is not present, so package installation, account creation, log directory creation, runtime directory creation, and exact service implementation must be confirmed separately before migration.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- `memcached`
- Redis package: unresolved because the `redisio` recipe is unavailable; determine the correct package for the target operating system

**Service dependencies**:
- Memcached service `memcached`, started and enabled by `memcached_instance[memcached]`
- Redis service, intended to be installed and configured by `redisio` and enabled by `redisio::enable`; the exact service unit is unresolved

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
- **Provider**: Hardcoded
- **URL**: None detected
- **Path**: None detected
- **Data bag or vault**: None referenced

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['password']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Value in source**: `redis_secure_password_123`
- **Current storage**: Hardcoded Chef attribute value
- **Usage context**: Redis password authentication for the server on port `6379`; the unavailable `redisio` implementation is expected to generate the corresponding `requirepass` configuration
- **Migration handling**: Store the value in Ansible Vault or an external secret manager. Do not retain the literal password in plaintext in role files, inventory, or rendered configuration.

No encrypted data bags, Chef Vault items, CyberArk or Conjur lookups, environment-variable secrets, TLS certificate references, database connection strings, or other credential namespaces were detected in the reachable cookbook flow.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- `/var/log/memcached`
- `/var/run/memcached`

**Service endpoints to check**:
- Memcached `memcached`: TCP `0.0.0.0:11211`
- Memcached `memcached`: UDP `0.0.0.0:11211`
- Redis `redis-6379`: TCP `0.0.0.0:6379`
- Unix sockets: none configured or referenced

**Templates rendered**:
- None; zero Chef templates are rendered

**Configuration transformations**:
- Remove the following exact directive lines from `/etc/redis/6379.conf`:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

## Pre-flight checks:

```bash
# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
pgrep -a memcached

# Memcached instance: TCP endpoint 0.0.0.0:11211
ss -tlnp | grep ':11211'
printf "version\r\n" | nc -w 2 127.0.0.1 11211
printf "stats\r\n" | nc -w 2 127.0.0.1 11211

# Memcached instance: UDP endpoint 0.0.0.0:11211
ss -ulnp | grep ':11211'

# Memcached directories
stat -c '%A %U:%G %n' /var/log/memcached
stat -c '%A %U:%G %n' /var/run/memcached

# Redis instance: redis-6379
systemctl status redis
systemctl is-enabled redis
systemctl is-active redis
systemctl list-units --type=service | grep -E 'redis|redis-server'
pgrep -a redis

# Redis instance: TCP endpoint 0.0.0.0:6379
ss -tlnp | grep ':6379'

# Redis configuration
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Confirm removed replication directives are absent
if grep -Eq '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf; then
  echo "Unexpected removed Redis directives remain"
  exit 1
fi

# Redis directories
stat -c '%A %U:%G %n' /var/log/redis
stat -c '%A %U:%G %n' /run/redis
```

Use the migrated Redis secret through Ansible Vault or a protected environment variable:

```bash
export REDIS_PASSWORD='retrieve-from-ansible-vault'

# Redis instance: redis-6379 authenticated ping
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" PING

# Redis instance: redis-6379 server information
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO server

# Redis instance: redis-6379 write/read test
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" SET migration_check ok
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" GET migration_check
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" DEL migration_check
```

```bash
# Memcached logs
journalctl -u memcached --no-pager -n 100
journalctl -u memcached --no-pager -n 100 | grep -iE 'error|fail|fatal'

# Redis logs
journalctl -u redis --no-pager -n 100
journalctl -u redis --no-pager -n 100 | grep -iE 'error|fail|fatal'
```

The Redis service unit must be confirmed on the target operating system because the supplied `redisio` and `redisio::enable` recipes are unavailable.