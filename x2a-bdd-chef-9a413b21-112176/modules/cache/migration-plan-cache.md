---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures a Memcached instance named `memcached` and a Redis instance on port `6379`. Memcached uses 64 MB of memory, listens on all interfaces, and is started and enabled through the `memcached_instance` custom resource. Redis is configured with password authentication, a PID directory of `/run/redis`, and a log directory of `/var/log/redis`; its configuration cleanup removes five replication-related directives. The reachable source does not include the Memcached provider or the `redisio` implementation, so package names, provider behavior, Redis service unit details, templates, and some resource attributes must be verified before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Provider-specific configuration path; unresolved because the custom-resource provider is unavailable
  - Port/Socket: TCP `11211`; UDP `11211`
  - Key Config:
    - Listen address: `0.0.0.0`
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - User: `service_user` (source-derived; provider behavior requires verification)
    - ULimit: `1024`
    - Threads: `node['memcached']['threads']`; no default was present in the supplied attributes file
    - Experimental options: empty list
    - Additional CLI options: empty list
    - Version: `node['memcached']['version']`, default `nil`
    - Actions: start and enable

- **Redis instance on port `6379`**: Redis cache service
  - Location/Path:
    - PID directory: `/run/redis`
    - Log directory: `/var/log/redis`
    - Configuration file: `/etc/redis/6379.conf`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config:
    - Password authentication: enabled through `node.default['redisio']['servers'][0]['requirepass']`; the assignment is source-derived and must be verified against the full recipe
    - Configuration cleanup removes these directives when present:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Redis service enablement: delegated to `redisio::enable`
    - Redis service unit name: unresolved because the `redisio` implementation is unavailable
    - Directory owner, group, mode, and recursive settings for `/var/log/redis`: not confirmed by the supplied structured analysis; verify against the full recipe

## File Structure

Only files used or directly referenced by the reachable execution flow are listed below. Missing `redisio` recipe files and the Memcached provider are not present in the supplied directory listing.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

The `memcached_instance` provider is external to the supplied execution tree. Locate its path in the dependency source before implementing provider-specific behavior.

**Templates:**
```text
```

No rendered templates are present in the supplied reachable execution flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by the reachable recipes.

**Data bags:**

No data bag is referenced by `cookbooks/cache` or its reachable execution flow. The repository catalog entries `nginx_secrets/site` and `nginx_sites/*` belong to unrelated cookbook content and must not be migrated as part of `cache`.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Configures one Redis server entry on port `6379`.
   - Enables Redis password authentication through `node.default['redisio']['servers'][0]['requirepass']`; the full assignment requires verification.
   - Sets `replicaservestaledata` to `nil`; verify this source-derived setting against the full recipe.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`; this is recipe-derived and not confirmed by the supplied attributes analysis.
   - Includes `redisio`; the referenced implementation is unavailable.
   - Creates `directory['/var/log/redis']`; its owner, group, mode, and recursive settings require verification against the full recipe.
   - Runs `ruby_block['fix_redis_config']`:
     - Reads `/etc/redis/6379.conf` if the file exists.
     - Removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
     - Writes the modified file in place.
     - Has no explicit service notification in the supplied plan.
   - Includes `redisio::enable`; the referenced implementation is unavailable.
   - No `.each` loops are present.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates `memcached_instance['memcached']`.
   - Uses the following source-derived values:
     - Memory: `64`
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - User: `service_user`
     - Maximum object size: `1m`
     - Threads: `node['memcached']['threads']`, unresolved
     - Experimental options: empty list
     - Extra CLI options: empty list
     - ULimit: `1024`
     - Actions: start and enable
   - The provider path, package name, configuration path, service unit, user handling, and restart behavior are not available and must be resolved from the dependency source.
   - No `.each` loops are present.

3. **`redisio`** (`redisio/recipes/default.rb`, referenced but unavailable):
   - The main recipe includes `redisio`.
   - The supplied execution tree does not contain the recipe.
   - Redis package names, versions, provider behavior, service unit, configuration templates, data directory, log filename, restart behavior, and runtime-file ownership are unresolved.
   - The Ansible implementation must inspect the original `redisio` cookbook or selected target role before implementation.

4. **`redisio::enable`** (`redisio/recipes/enable.rb`, referenced but unavailable):
   - The main recipe includes `redisio::enable`.
   - The supplied execution tree reports that the recipe is missing.
   - Implement explicit Redis service enablement only after resolving the actual service unit name.

**Execution sequencing requirements:**

1. Install and configure Memcached through the resolved provider or Ansible implementation.
2. Set Redis recipe-derived attributes before Redis installation and configuration.
3. Install and configure Redis through the selected, verified implementation.
4. Ensure the Redis account and group required by the target implementation exist.
5. Create `/var/log/redis` with the ownership and permissions verified from the full recipe.
6. Modify `/etc/redis/6379.conf`.
7. Enable Redis after its configuration is valid.
8. Do not add an unconditional Redis restart. If the target implementation requires one, restart only when the configuration changes.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint shown

**System package dependencies**:

- Exact package names and versions are not exposed by the supplied source.
- Memcached package installation is delegated to the unavailable `memcached_instance` provider.
- Redis package installation is delegated to the unavailable `redisio` recipe.
- Do not select package names or versions until the provider and Redis implementation are verified.

**Service dependencies**:

- Memcached service: started and enabled by `memcached_instance['memcached']`.
- Redis service: enabled by the missing `redisio::enable` recipe.
- Redis service unit name: unresolved.
- Memcached service unit name: provider-specific and unresolved.

## Credentials

**Detection Summary**: 1 potentially hardcoded credential detected in 1 source file; the assignment must be confirmed against the full recipe analysis.

**Source**:
  - **Provider**: Hardcoded Chef node attribute, subject to verification
  - **URL**: None detected
  - **Path**: None detected
  - **Source file**: `cookbooks/cache/recipes/default.rb`

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - `node.default['redisio']['servers']`
  - Redis server collection index `0`
  - Redis port value `6379`
  - `node.default['redisio']['base_piddir']` set to `/run/redis`
- **Source file(s)**:
  - Defined or assigned in: `cookbooks/cache/recipes/default.rb`
  - Consumed by: Redis configuration for the instance on port `6379`
- **Current storage**: Hardcoded Chef recipe attribute assignment, if confirmed by the full recipe
- **Usage context**: Redis password authentication for the instance listening on port `6379`
- **Secret origin**: Supplied in the Chef recipe rather than retrieved from an external secret store; confirm this origin from the complete recipe
- **Migration handling**: Store the value in Ansible Vault or an AAP-managed credential. Do not place it in task files, role defaults, inventory, generated source-controlled configuration, command arguments, or logs. Use `no_log: true` for secret-consuming tasks.

The encrypted data bag `data_bags/nginx_secrets/site.json` is unrelated to this cookbook and must not be used as the Redis password source.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- The Memcached configuration file created by the resolved provider; exact path unresolved
- Redis data and log paths created by the resolved `redisio` implementation

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis Unix socket: none specified
- Redis bind address: not specified in the reachable source

**Templates rendered**:

- None identified; rendered-template count: `0`

**Configuration modifications**:

- `/etc/redis/6379.conf` is modified by `ruby_block['fix_redis_config']`.
- The block removes:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

## Pre-flight checks

```bash
# Memcached service: resolve the exact unit from the Memcached provider first.
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Memcached TCP endpoint.
ss -ltnp | grep ':11211'
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Memcached UDP endpoint.
ss -lunp | grep ':11211'

# Inspect the provider-resolved Memcached configuration and verify:
# memory = 64 MB
# port = 11211
# udp_port = 11211
# listen = 0.0.0.0
# max connections = 1024
# max object size = 1m
# ulimit = 1024

# Redis process and endpoint.
ps aux | grep '[r]edis'
ss -ltnp | grep ':6379'

# Redis authentication. Supply REDIS_PASSWORD securely; do not place a
# literal secret in shell history or command files.
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 PING

# Redis configuration file and cleanup directives.
test -f /etc/redis/6379.conf
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Redis directories.
test -d /run/redis
test -d /var/log/redis
stat -c '%A %U:%G %n' /run/redis /var/log/redis

# Resolve the Redis service unit from the target implementation before using
# the following checks.
systemctl list-unit-files | grep -Ei 'redis'
systemctl list-units --type=service | grep -Ei 'redis'
systemctl is-enabled <resolved-redis-service-unit>
systemctl is-active <resolved-redis-service-unit>

# Redis and Memcached logs.
find /var/log/redis -maxdepth 1 -type f -print
journalctl --no-pager -n 50 | grep -i redis
journalctl -u memcached --no-pager -n 50
```

Expected results:

- The `memcached` instance is enabled, active, and listening on TCP and UDP port `11211`.
- Memcached reports a version response over TCP.
- The Memcached configuration contains the verified source-derived values.
- Redis is running and listening on TCP port `6379`.
- Redis authentication succeeds without exposing the credential.
- `/etc/redis/6379.conf` exists and contains none of the five removed directives.
- `/run/redis` exists as the configured Redis PID directory.
- `/var/log/redis` exists with ownership and permissions verified against the full recipe.
- The resolved Redis service is enabled and active.

## Migration Notes and Unresolved Inputs

1. Obtain the complete `redisio` implementation, including its default and enable recipes.
2. Identify verified Redis package names, configuration paths, data and log paths, service unit, ownership, permissions, and restart behavior.
3. Obtain the provider for `memcached_instance`.
4. Confirm the Memcached package name, configuration path, service unit, user handling, thread setting, and restart semantics.
5. Confirm the Redis attribute assignments and password assignment in the full `cookbooks/cache/recipes/default.rb`.
6. Move the Redis password to Ansible Vault or an AAP-managed credential without preserving its literal value.
7. Preserve the source execution order:
   - Memcached setup
   - Redis attribute assignment
   - Redis installation and configuration
   - Redis directory creation
   - Redis configuration cleanup
   - Redis service enablement
8. Do not migrate unrelated `nginx_secrets/site` or `nginx_sites/*` data bags.
