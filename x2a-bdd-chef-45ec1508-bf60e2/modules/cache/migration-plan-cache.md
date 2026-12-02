---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the `memcached` instance on TCP and UDP port `11211`, and one Redis instance on port `6379`. Memcached uses 64 MB of memory, a `0.0.0.0` bind address, 1,024 maximum connections, a 1 MB maximum object size, and a service user of `service_user`; it is started and enabled by the `memcached_instance` custom resource. Redis uses `/run/redis` for PID files, creates `/var/log/redis`, configures the hardcoded password `redis_secure_password_123`, removes selected replication directives from `/etc/redis/6379.conf`, and is enabled after configuration. The `redisio` and `redisio::enable` dependency recipes and the Memcached provider are unavailable in the supplied execution tree, so their exact package names, configuration paths, and Redis service unit name must be verified before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Memcached configuration path is determined by the provider or target distribution and is not shown in the execution tree
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: 64 MB memory, 1,024 maximum connections, 1 MB maximum object size, `service_user`, ulimit `1024`, default threads value unavailable, empty experimental and extra CLI option lists
  - Actions: `start`, `enable`
  - Resource: `memcached_instance[memcached]`

- **6379**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`
  - Key Config: Password stored in Ansible Vault or another approved secret backend; replication-related directives are removed from the configuration when present
  - Actions: Enable after Redis configuration and cleanup
  - Configured collection: `node['redisio']['servers']`
  - Configured entries: Exactly one entry on port `6379`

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

No provider file is shown in the execution tree. The `memcached_instance` provider is external to the listed files and its path was not supplied.

**Templates:**
```text
```

No templates are rendered by the listed recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by the listed recipes.

## Module Explanation

The cookbook performs operations in this order:

1. **cache::default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached`, resolving to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns exactly one Redis server entry to `node['redisio']['servers']`:
     - Redis port: `6379`
     - Redis password: `redis_secure_password_123`
     - `replicaservestaledata`: `nil`
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the dependency recipe is unavailable and its package, service, directory, and template behavior must not be inferred.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Removes complete lines matching `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` when the configuration file exists.
   - Includes `redisio::enable` after configuration cleanup; this recipe is unavailable, so the actual Redis service unit name must be discovered on the target host.
   - Resources represented directly in this recipe: one `directory` resource and one `ruby_block` resource.
   - Iterations: none in the recipe; the Redis collection contains exactly one configured entry, port `6379`.

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance['memcached']`.
   - Starts and enables the `memcached` instance.
   - Configures memory `64` MB.
   - Configures TCP port `11211` and UDP port `11211`.
   - Binds to `0.0.0.0`.
   - Sets maximum connections to `1024`.
   - Sets maximum object size to `1m`.
   - Passes the `service_user` user.
   - Uses the `node['memcached']['threads']` value; no default value is present in the analyzed attribute file.
   - Passes empty `experimental_options` and `extra_cli_options` lists.
   - Sets ulimit to `1024`.
   - The provider is not present in the execution tree and must not be inferred.
   - Ansible implementation must verify the target distribution’s Memcached package name and configuration path before creating installation and configuration tasks.
   - Iterations: none.

3. **redisio** (included by `cookbooks/cache/recipes/default.rb`):
   - The dependency recipe is not present in the execution tree.
   - Exact Redis package name, configuration template, service resource, service unit name, and additional directories are unavailable.
   - Do not add Redis resources beyond the explicitly analyzed `/run/redis`, `/var/log/redis`, and `/etc/redis/6379.conf` paths without verifying the dependency cookbook.

4. **redisio::enable** (included by `cookbooks/cache/recipes/default.rb`):
   - The dependency recipe is not present in the execution tree.
   - Redis must be enabled only after the configuration and cleanup steps complete.
   - The actual Redis service unit name must be identified from the target host before the Ansible service task is finalized.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, with no version constraint

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:
- Memcached package: installed indirectly by the unavailable `memcached_instance` provider; exact package name is not shown and must be verified for the target distribution.
- Redis package: installed indirectly by the unavailable `redisio` recipe; exact package name is not shown and must be verified from the dependency cookbook or target host.

**Service dependencies**:
- Memcached is started and enabled by `memcached_instance[memcached]`.
- Redis is enabled through `redisio::enable`.
- The exact Redis service unit name is unavailable.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
  - **Provider**: Hardcoded
  - **URL**: None detected
  - **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded in the Chef recipe
- **Value**: `redis_secure_password_123`
- **Usage context**: Redis authentication for the instance listening on port `6379`
- **Migration handling**: Store the password in Ansible Vault, an AAP credential, or another approved secret backend. Do not reproduce the plaintext value in a public playbook.

No data bag, Chef Vault, Conjur, CyberArk, environment-variable secret reference, TLS certificate reference, database connection string, or other credential namespace was detected.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- Target-distribution Memcached configuration path, after provider verification
- Redis configuration, package, and service locations, after `redisio` dependency verification

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `0.0.0.0:6379` or the verified Redis bind address
- Redis PID directory: `/run/redis`

**Templates rendered**:
- None shown in the execution tree; render count: `0`

**Configuration modifications**:
- `/etc/redis/6379.conf` is edited by `ruby_block[fix_redis_config]`.
- The following directives are removed when present:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

## Pre-flight checks:
```bash
# Verify Memcached service status and enablement
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Verify Memcached TCP connectivity
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Expected result:
# VERSION <version>

# Verify Memcached settings
printf "stats\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
printf "stats settings\r\nquit\r\n" | nc -w 2 127.0.0.1 11211 | \
  grep -E 'maxbytes|maxconns|port|udpport|num_threads'

# Verify Memcached TCP and UDP listeners
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'

# Verify Memcached process and analyzed log path
ps aux | grep '[m]emcached'
ls -ld /var/log/memcached
```

```bash
# Discover the Redis service unit because redisio::enable is unavailable
systemctl list-unit-files | grep -E 'redis|6379'
systemctl list-units --type=service | grep -E 'redis|6379'

# Substitute the verified unit name below
systemctl status <redis-unit-name>
systemctl is-enabled <redis-unit-name>
systemctl is-active <redis-unit-name>

# Verify Redis configuration, PID, and log paths
test -f /etc/redis/6379.conf
ls -ld /run/redis
ls -ld /var/log/redis

# Verify Redis port 6379 is listening
ss -ltnp | grep ':6379'

# Authenticate using the Ansible Vault-provided password
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" PING

# Expected result:
# PONG

# Verify Redis server information
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO server
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO clients
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO memory

# Confirm authentication is required
redis-cli -h 127.0.0.1 -p 6379 PING

# Expected result:
# An authentication error, not PONG

# Confirm removed replication directives are absent
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Expected result:
# No matching lines

# Inspect Redis logs using the verified service unit
journalctl -u <redis-unit-name> --no-pager -n 100
```

The migration is complete only after the `memcached` instance responds on TCP and UDP port `11211`, the Redis instance on port `6379` returns `PONG` after authentication, `/run/redis` and `/var/log/redis` are present, and the Redis configuration cleanup has been verified in `/etc/redis/6379.conf`.