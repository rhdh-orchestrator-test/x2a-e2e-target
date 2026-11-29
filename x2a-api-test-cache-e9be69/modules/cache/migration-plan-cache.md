---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the `memcached` instance and one Redis instance on port `6379`. Memcached uses 64 MB of memory, TCP/UDP port `11211`, listens on `0.0.0.0`, allows 1,024 connections, and is started and enabled through the `memcached_instance` resource. Redis uses password authentication, stores its PID files under `/run/redis`, creates `/var/log/redis` with ownership `redis:redis` and mode `0755`, removes five replication-related directive families from `/etc/redis/6379.conf`, and is enabled through `redisio::enable`. The Redis dependency and the Memcached provider implementation are unavailable, so their internal package names and service unit names must be verified before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Memcached configuration path is platform-dependent and is not specified by the supplied Chef execution tree
  - Port/Socket: TCP `11211`; UDP `11211`
  - Key Config: 64 MB memory, listens on `0.0.0.0`, maximum 1,024 connections, maximum object size `1m`, `ulimit` `1024`, user `service_user`, empty experimental and additional CLI option lists, actions `start` and `enable`
  - Threads: Value comes from `node['memcached']['threads']`; no default value is defined
  - Log path: `/var/log/memcached`

- **redis-6379**: Redis cache service configured through the `redisio` dependency
  - Location/Path: `/etc/redis/6379.conf`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: Password authentication enabled, password currently hardcoded as `redis_secure_password_123`, PID directory `/run/redis`
  - Log directory: `/var/log/redis`
  - Log directory ownership: `redis:redis`
  - Log directory mode: `0755`
  - Configuration directives removed: `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`
  - Enablement: Performed by `redisio::enable`
  - Redis server entry: `port` `6379`, `requirepass` `redis_secure_password_123`, `replicaservestaledata` `nil`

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

No provider file path was supplied for `memcached_instance`. The Redis `redisio` recipe and `redisio::enable` recipe were not found and are not listed.

**Templates:**
```text
```

No templates are rendered by the reachable execution flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Sets the Redis server list to one explicit server entry on port `6379`.
   - Sets the Redis password to `redis_secure_password_123`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the unavailable `redisio` recipe for Redis installation and configuration.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Includes the unavailable `redisio::enable` recipe to enable Redis.

   The Redis attributes assigned by this recipe are:
   ```ruby
   node.default['redisio']['servers'] = [
     {
       'port' => '6379',
       'requirepass' => 'redis_secure_password_123',
       'replicaservestaledata' => nil,
     }
   ]
   node.default['redisio']['base_piddir'] = '/run/redis'
   ```

   The `redisio` and `redisio::enable` recipe files are unavailable. Their internal packages, templates, resources, and exact service unit name must not be inferred from this wrapper recipe.

   The `ruby_block[fix_redis_config]` operation:
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the complete file when present.
   - Removes complete lines beginning with `replica-serve-stale-data`.
   - Removes complete lines beginning with `replica-read-only`.
   - Removes complete lines beginning with `repl-ping-replica-period`.
   - Removes complete lines beginning with `client-output-buffer-limit`.
   - Removes complete lines beginning with `replica-priority`.
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - Does nothing when the file does not exist.
   - Does not explicitly notify or restart Redis.

   The Ansible implementation should use idempotent `ansible.builtin.replace` tasks, with one task per directive or an equivalent carefully scoped expression, while preserving deletion of matching lines rather than assigning replacement values.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes one `memcached_instance['memcached']` custom resource.
   - Configures the instance named `memcached`.
   - Passes memory `64`.
   - Passes TCP port `11211`.
   - Passes UDP port `11211`.
   - Passes listen address `0.0.0.0`.
   - Passes maximum connections `1024`.
   - Passes user `service_user`.
   - Passes maximum object size `1m`.
   - Passes the unresolved value of `node['memcached']['threads']`; no numeric value is defined.
   - Passes empty `experimental_options`.
   - Passes empty `extra_cli_options`.
   - Passes `ulimit` `1024`.
   - Applies actions `start` and `enable`.
   - Uses a provider whose file path was not supplied.

   The Ansible implementation must:
   - Verify the dependency’s actual package behavior before selecting a package name.
   - Manage Memcached with 64 MB memory, TCP/UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and `ulimit` `1024`.
   - Preserve the `service_user` setting.
   - Start and enable the Memcached service.
   - Explicitly resolve how the missing `threads` value is handled without inventing a numeric default.

## Attributes

The supplied Memcached defaults are defined in `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`:

| Attribute | Value |
|---|---:|
| `node['memcached']['version']` | `nil` |
| `node['memcached']['memory']` | `64` |
| `node['memcached']['port']` | `11211` |
| `node['memcached']['udp_port']` | `11211` |
| `node['memcached']['listen']` | `0.0.0.0` |
| `node['memcached']['maxconn']` | `1024` |
| `node['memcached']['max_object_size']` | `1m` |
| `node['memcached']['experimental_options']` | `[]` |
| `node['memcached']['extra_cli_options']` | `[]` |
| `node['memcached']['ulimit']` | `1024` |
| `node['memcached']['logfilepath']` | `/var/log/memcached` |

The Redis values are assigned directly in `cookbooks/cache/recipes/default.rb`:

| Attribute | Value |
|---|---|
| `node['redisio']['servers']` | One entry for port `6379` |
| `node['redisio']['servers'][0]['requirepass']` | `redis_secure_password_123` |
| `node['redisio']['servers'][0]['replicaservestaledata']` | `nil` |
| `node['redisio']['base_piddir']` | `/run/redis` |

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, with no version constraint

**System package dependencies**:
- No direct `package` resources are visible in the selected cookbook or the reachable Memcached recipe.
- The `memcached_instance` provider and unavailable `redisio` recipes may install packages internally.
- No exact package name is confirmed by the supplied execution tree.
- Do not claim `memcached`, `redis`, or `redis-server` as confirmed package resources without inspecting the dependency implementations.

**Service dependencies**:
- Memcached is requested with actions `start` and `enable`.
- Redis enablement is delegated to the unavailable `redisio::enable` recipe.
- No explicit restart or reload resource is visible.
- The exact service unit names must be verified from the installed dependencies.

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
- **Provider**: Hardcoded Chef attribute
- **URL**: None detected
- **Path**: None detected
- **Secret value**: `redis_secure_password_123`

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded in the recipe
- **Usage context**: Redis password authentication for `redis-6379`
- **Ansible migration recommendation**: Store the value in Ansible Vault as `redis_requirepass` and use the vaulted variable in Redis configuration. Do not commit the literal password to role defaults or templates.

No data bags are referenced by the selected cookbook’s reachable execution flow. Repository-level data bag entries for `nginx_secrets/site` and `nginx_sites/*` are unrelated and are excluded.

No Chef Vault, `data_bag_item`, encrypted data bag lookup, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret, TLS certificate, private key, database connection string, or additional hardcoded token was detected.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- Memcached’s platform-specific service configuration file, after identifying its dependency-provided path

**Service endpoints to check**:
- Memcached `memcached`: TCP `0.0.0.0:11211`
- Memcached `memcached`: UDP `0.0.0.0:11211`
- Redis `redis-6379`: TCP port `6379`
- Unix sockets: None specified
- Redis bind address: Not specified by the selected cookbook

**Templates rendered**:
- None; render count `0`

## Pre-flight checks

```bash
# Verify the cookbook source files
test -f cookbooks/cache/recipes/default.rb
test -f migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
test -f migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb

# Memcached instance: memcached
# Confirm the dependency-provided service unit before running these commands.
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Verify Memcached TCP endpoint
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
ss -tlnp | grep ':11211'

# Verify Memcached UDP endpoint
ss -ulnp | grep ':11211'

# Verify Memcached process and runtime arguments
ps aux | grep '[m]emcached'

# Confirm:
# - The service is enabled and active.
# - TCP port 11211 is listening.
# - UDP port 11211 is listening.
# - The process binds to the intended address or equivalent binding.
# - The process uses 64 MB of memory.
# - The process runs as service_user where supported by the dependency.

# Redis instance: redis-6379
# Determine the exact service unit from the redisio dependency before running these commands.
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>
systemctl is-active <redis-service-unit>

# Verify Redis port and process
ss -tlnp | grep ':6379'
ps aux | grep '[r]edis'

# Verify Redis authentication without exposing the password in shell history
REDISCLI_AUTH='<vaulted-redis-password>' redis-cli -p 6379 PING

# Verify unauthenticated access is rejected
redis-cli -p 6379 PING

# Verify Redis configuration and removed directives
test -f /etc/redis/6379.conf
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Verify Redis directories
ls -ld /run/redis
ls -ld /var/log/redis

# Expected:
# - Redis is enabled and active.
# - Redis listens on TCP port 6379.
# - Authenticated PING returns PONG.
# - Unauthenticated PING returns an authentication-required error.
# - The directive search returns no matching lines.
# - /run/redis exists according to the Redis dependency.
# - /var/log/redis exists with owner redis:redis and mode 0755.

# Inspect Redis logging configuration and service logs
grep -nE '^(logfile|syslog-enabled|loglevel)' /etc/redis/6379.conf
journalctl -u <redis-service-unit> --lines 100 --no-pager

# Use the exact logfile value reported by Redis when checking file-based logs.

# Run the Ansible role a second time and verify idempotence:
# - /var/log/redis remains unchanged.
# - The five prohibited Redis directive families are not reintroduced.
# - memcached remains enabled and active.
# - redis-6379 remains enabled and active.
# - The Redis password is sourced from Ansible Vault rather than plaintext role variables.
```