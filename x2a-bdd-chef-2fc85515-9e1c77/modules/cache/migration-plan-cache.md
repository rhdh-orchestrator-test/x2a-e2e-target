---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: Memcached through the `memcached_instance[memcached]` custom resource and Redis through the externally referenced but unavailable `redisio` recipes. Memcached uses 64 MB of memory, TCP/UDP port `11211`, listener `0.0.0.0`, and 1,024 maximum connections. Redis is configured as instance `6379` on port `6379`, with authentication, PID directory `/run/redis`, log directory `/var/log/redis`, and a cleanup step that removes five replication-related directives from `/etc/redis/6379.conf`. The Redis dependency implementation is not present, so its package and systemd unit names must be determined separately.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Distributed in-memory cache
  - Location/Path: `/var/log/memcached` log path attribute
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: 64 MB memory, 1,024 maximum connections, 1 MB maximum object size, user `service_user`, ulimit `1024`, empty experimental and extra CLI option lists, start and enable actions
  - Threads: Sourced from `node['memcached']['threads']`; no value is defined in the supplied attributes
  - Templates: None

- **6379**: Redis cache/data store
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`; no Unix socket configured
  - Key Config: Authentication required, password sourced from the Chef recipe, `replicaservestaledata => nil`, and removal of five replication-related directives after Redis configuration
  - Log directory ownership: `redis:redis`
  - Log directory mode: `0755`
  - Log directory creation: Recursive
  - Service state: Must be started and enabled through the equivalent of `redisio::enable`

The `redisio` implementation that installs and configures Redis is unavailable in the supplied execution tree. Package names, service unit names, templates, and provider paths must be determined by separately inspecting that dependency and the target operating system.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
cookbooks/cache/recipes/default.rb

migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb

migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/disabled.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/enforcing.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/permissive.rb
```

**Providers:** None supplied. The `memcached_instance` provider belongs to the Memcached dependency, but its path was not provided.

**Templates:** None supplied.

**Static files:** None supplied.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency by executing `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Sets `node.default['redisio']['servers']` to one Redis server:
     - Instance name: `6379`
     - Port: `6379`
     - Authentication password: `redis_secure_password_123`
     - `replicaservestaledata`: `nil`
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes the unavailable `redisio` recipe. Redis installation and configuration must occur before the log-directory and configuration-cleanup steps.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf` when the file exists.
   - Removes complete active configuration lines for:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Preserves all other generated Redis configuration content.
   - Includes the unavailable `redisio::enable` recipe. The Ansible equivalent must enable and start the Redis service after its actual systemd unit name is identified.
   - Resources: one `directory`, one `ruby_block`, and the included recipes `memcached`, `redisio`, and `redisio::enable`.
   - Iterations: None.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the custom resource `memcached_instance[memcached]`.
   - Configures memory `64` MB.
   - Configures TCP port `11211` and UDP port `11211`.
   - Binds to `0.0.0.0`.
   - Sets maximum connections to `1024`.
   - Sets maximum object size to `1m`.
   - Uses user `service_user`.
   - Sources the thread count from `node['memcached']['threads']`; the supplied attributes do not define this value.
   - Uses empty `experimental_options` and `extra_cli_options` lists.
   - Sets ulimit to `1024`.
   - Starts and enables the `memcached` instance.
   - Resources: one `memcached_instance` custom resource.
   - Templates: None.
   - Iterations: None.

3. **Memcached attributes** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`):
   - Defines `memcached.version` as `nil`.
   - Defines `memcached.memory` as `64`.
   - Defines `memcached.port` as `11211`.
   - Defines `memcached.udp_port` as `11211`.
   - Defines `memcached.listen` as `0.0.0.0`.
   - Defines `memcached.maxconn` as `1024`.
   - Defines `memcached.max_object_size` as `1m`.
   - Defines `memcached.experimental_options` as an empty list.
   - Defines `memcached.extra_cli_options` as an empty list.
   - Defines `memcached.ulimit` as `1024`.
   - Defines `memcached.logfilepath` as `/var/log/memcached`.
   - Does not define `memcached.threads`; the migration must require an explicit target value rather than inventing one.

## Dependencies

**External cookbook dependencies**: `memcached`, `redisio`, `redisio::enable`. The `redisio` and `redisio::enable` recipe files are unavailable in the supplied execution tree.

**System package dependencies**: No package resources or verified package names are present. Do not infer package names from service names. Inspect the missing dependency recipes or select and verify packages for the target operating system before implementation.

**Service dependencies**:
- `memcached` must be started and enabled.
- Redis instance `6379` must be configured, started, and enabled.
- Redis installation/configuration must complete before `/var/log/redis` ownership and `/etc/redis/6379.conf` cleanup are finalized.
- The actual Redis systemd unit must be identified before the migration is executed.

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None
  - **Path**: None

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Literal value**: `redis_secure_password_123`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute assignment
- **Usage context**: Redis client authentication for instance `6379` on port `6379`

Store the password in Ansible Vault or an AAP credential/secret integration. Do not place it in plaintext Ansible defaults.

No data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, private keys, API keys, or database connection strings were detected.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/run/redis`

**Service endpoints to check**:
- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance `6379`: TCP port `6379`
- Redis instance `6379`: no Unix socket configured

**Templates rendered**:
- None; render count: `0`

**Configuration transformations**:
- Remove active `replica-serve-stale-data` lines.
- Remove active `replica-read-only` lines.
- Remove active `repl-ping-replica-period` lines.
- Remove active `client-output-buffer-limit` lines.
- Remove active `replica-priority` lines.

## Pre-flight checks

```bash
# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached

# Memcached TCP endpoint: 0.0.0.0:11211
ss -tlnp | grep ':11211'
lsof -iTCP:11211 -sTCP:LISTEN

# Memcached UDP endpoint: 0.0.0.0:11211
ss -ulnp | grep ':11211'

# Memcached protocol checks
printf "version\r\n" | nc -w 2 127.0.0.1 11211
printf "stats\r\n" | nc -w 2 127.0.0.1 11211

# Memcached configuration checks
printf "stats settings\r\n" | nc -w 2 127.0.0.1 11211 | \
  grep -E 'maxconns|maxconns_fast|item_size_max|num_threads'

# Redis instance: 6379
# Replace the placeholder with the verified Redis systemd unit.
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>

# Redis TCP endpoint: port 6379
ss -tlnp | grep ':6379'
lsof -iTCP:6379 -sTCP:LISTEN

# Redis authentication and basic operation
redis-cli -h 127.0.0.1 -p 6379 -a '<retrieve-from-secure-secret-store>' PING
redis-cli -h 127.0.0.1 -p 6379 -a '<retrieve-from-secure-secret-store>' INFO server
redis-cli -h 127.0.0.1 -p 6379 -a '<retrieve-from-secure-secret-store>' SET migration_check success
redis-cli -h 127.0.0.1 -p 6379 -a '<retrieve-from-secure-secret-store>' GET migration_check
redis-cli -h 127.0.0.1 -p 6379 -a '<retrieve-from-secure-secret-store>' DEL migration_check

# Redis configuration for instance 6379
test -f /etc/redis/6379.conf
grep -E '^(requirepass|port|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# The five removed directives must not remain as active lines
! grep -E '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)[[:space:]]' \
  /etc/redis/6379.conf

# Redis PID directory for instance 6379
ls -ld /run/redis
find /run/redis -maxdepth 1 -type f -ls

# Redis log directory for instance 6379
ls -ld /var/log/redis
stat -c '%U:%G %a %n' /var/log/redis

# Memcached log path attribute
ls -ld /var/log/memcached 2>/dev/null || true

# Service logs
journalctl -u memcached --no-pager -n 50
journalctl -u <redis-service-unit> --no-pager -n 50
```

Expected results:

- Memcached instance `memcached` responds to `version` and `stats`.
- Memcached instance `memcached` listens on TCP and UDP port `11211`.
- Redis instance `6379` responds with `PONG` after authentication.
- Redis instance `6379` accepts a temporary `SET` and returns the stored value.
- Redis instance `6379` listens on port `6379`.
- `/var/log/redis` is owned by `redis:redis` with mode `0755`.
- `/etc/redis/6379.conf` exists and does not contain the five removed active directives.
- Both named instances are enabled and running.