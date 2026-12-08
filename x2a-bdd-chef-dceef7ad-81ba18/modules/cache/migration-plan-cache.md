---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two cache services: the Memcached instance `memcached` on TCP/UDP port `11211` and the Redis instance `6379` on TCP port `6379`. Memcached is started and enabled through the `memcached_instance` custom resource using dependency cookbook defaults. Redis uses authentication, `/run/redis` for PID state, `/var/log/redis` for logs, and `/etc/redis/6379.conf` for configuration. Five replication-related directives are removed from the Redis configuration. The referenced `redisio` recipes and the Memcached provider are unavailable in the supplied execution tree, so their exact package names, service resources, and generated configuration details must be resolved before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Provider-dependent configuration; log path attribute is `/var/log/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; not defined in the supplied attributes
    - ULimit: `1024`
    - User: `service_user`
    - Experimental options: empty list
    - Extra CLI options: empty list
    - Actions: `start`, `enable`
    - Version: `nil`; no explicit version configured
    - Exact package, configuration path, service unit, and generated command-line arguments require the missing provider implementation

- **6379**: Redis server instance
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`
  - Key Config:
    - Authentication: Redis `requirepass` is set from a hardcoded cookbook value; the value is not reproduced
    - Log directory owner: `redis`
    - Log directory group: `redis`
    - Log directory mode: `0755`
    - Log directory creation: recursive
    - Removed directives:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Exact package, service resource, and provider implementation require the missing `redisio` recipes

## File Structure

The following files are the only files used or directly referenced by the supplied reachable execution flow.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**

No provider file is present in the supplied execution tree. The Memcached recipe uses the `memcached_instance` custom resource, but its provider implementation is not included in the supplied file list.

**Templates:**

No templates are rendered by the supplied reachable execution flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bag is referenced by the selected cookbook’s reachable execution flow. The repository catalog contains unrelated `nginx_secrets` and `nginx_sites` entries, but they are not part of the `cache` migration.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency with `include_recipe 'memcached'`.
   - The include resolves to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server definition for port `6379`:
     - `node.default['redisio']['servers']`
     - Server port: `'6379'`
     - Redis authentication field: `'requirepass'`, containing a hardcoded secret that must not be copied into the migration output
     - `replicaservestaledata`: `nil`
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the referenced recipe is unavailable.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - If `/etc/redis/6379.conf` exists, reads the file, removes lines beginning with the five specified directives, and writes the modified content back.
   - Does not create `/etc/redis/6379.conf` when absent.
   - Does not explicitly notify Redis to restart or reload after modifying the configuration.
   - Includes `redisio::enable`; the referenced recipe is unavailable and is intended to enable the Redis service at boot.
   - No `.each` loops are present.

2. **default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates `memcached_instance['memcached']`.
   - Uses the following resolved attributes:
     - Memory: `node['memcached']['memory']` → `64`
     - TCP port: `node['memcached']['port']` → `11211`
     - UDP port: `node['memcached']['udp_port']` → `11211`
     - Listen address: `node['memcached']['listen']` → `0.0.0.0`
     - Maximum connections: `node['memcached']['maxconn']` → `1024`
     - User: `service_user`
     - Maximum object size: `node['memcached']['max_object_size']` → `1m`
     - Threads: `node['memcached']['threads']` → not defined in the supplied attributes
     - Experimental options: empty list
     - Extra CLI options: empty list
     - ULimit: `node['memcached']['ulimit']` → `1024`
   - Applies actions `start` and `enable`.
   - Provider details are unavailable; package names, configuration paths, service unit names, and generated arguments must not be inferred.
   - No `.each` loops are present.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- Memcached package: not explicitly named or verified in the supplied recipes or provider.
- Redis package: unavailable because the referenced `redisio` recipes are missing.
- Do not claim distribution-specific package names until the missing dependency implementations or target operating-system requirements are verified.

**Service dependencies**:
- Memcached is started and enabled by `memcached_instance['memcached']`.
- Redis enablement is delegated to the unavailable `redisio::enable` recipe.
- No explicit Redis restart or reload notification is present.

## Credentials

**Detection Summary**: 1 credential detected in 1 reachable source file.

**Source**:
  - **Provider**: Internal cookbook configuration; hardcoded Chef recipe value
  - **URL**: Not detected
  - **Path**: `cookbooks/cache/recipes/default.rb`, within `node.default['redisio']['servers'][0]['requirepass']`

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Server port: `'6379'`
  - Authentication field: `'requirepass'`
  - PID directory: `node.default['redisio']['base_piddir']`, set to `/run/redis`
- **Source file(s)**:
  - Defined in: `cookbooks/cache/recipes/default.rb`
  - Consumed by: the included `redisio` configuration implementation, which is unavailable in the supplied tree
- **Current storage**: Hardcoded in the Chef recipe
- **Secret origin**: Supplied as a hardcoded cookbook value; no external retrieval or local generation was detected
- **Usage context**: Configures Redis client authentication for the instance on port `6379`
- **Migration handling**:
  - Store the value in Ansible Vault or an external secret manager.
  - Do not place it in `defaults/main.yml`, ordinary variables, generated logs, or version-controlled templates.
  - Use `no_log: true` for tasks that may handle or display it.
  - Preserve Redis `requirepass` behavior for port `6379`.
  - The migration’s secret-store authentication, if required by the selected secret manager, must remain separate from the retrieved Redis password.

No secret-manager URL, secret path, data bag lookup, TLS certificate, private key, API key, environment-variable lookup, Chef Vault lookup, CyberArk integration, Conjur lookup, or database credential was detected in the reachable execution flow.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- `/var/log/memcached`
- Memcached provider-dependent configuration path, once the provider is identified

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `0.0.0.0:6379`
- Unix sockets: none configured or referenced

**Templates rendered**:
- None; no templates are rendered by the supplied reachable recipes.

**Configuration transformations to verify**:
- `/etc/redis/6379.conf` exists before applying the edit.
- No active lines beginning with any of these directives remain:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`
- `/var/log/redis` has owner `redis`, group `redis`, and mode `0755`.
- Redis uses `/run/redis` for PID state.

## Pre-flight checks

```bash
# Identify actual service unit names supplied by the unresolved dependencies
systemctl list-unit-files | grep -E '^(memcached|redis)'
```

### Memcached instance `memcached`

```bash
# Service status, using the resolved unit name if it differs
systemctl status memcached

# Confirm the TCP listener
ss -ltnp | grep ':11211'

# Confirm the UDP listener
ss -lunp | grep ':11211'

# Confirm binding to the configured address
ss -ltnp | grep '0.0.0.0:11211'

# Basic Memcached protocol check
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Confirm the expected protocol response
# VERSION ...

# Verify the configured log path if created by the provider
ls -ld /var/log/memcached

# Confirm enablement
systemctl is-enabled memcached
```

Expected Memcached state:
- Running and enabled
- Listening on TCP `0.0.0.0:11211`
- Listening on UDP `0.0.0.0:11211`
- Protocol check returns a response beginning with `VERSION`

### Redis instance `6379`

```bash
# Locate the actual Redis service unit
systemctl list-unit-files | grep -E '^redis'

# Check the resolved Redis service unit
systemctl status <resolved-redis-service-unit>

# Confirm the TCP listener
ss -ltnp | grep ':6379'

# Confirm the PID directory
ls -ld /run/redis

# Confirm the configuration file
test -f /etc/redis/6379.conf
```

Test Redis authentication without placing the credential in shell history. Supply the protected value through the execution environment or an equivalent protected mechanism:

```bash
redis-cli -h 127.0.0.1 -p 6379 PING
```

Expected result after protected authentication is supplied:

```text
PONG
```

Validate removal of the five directives:

```bash
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
```

Expected result: no matching output.

Validate Redis operation using the protected authentication mechanism:

```bash
redis-cli -h 127.0.0.1 -p 6379 INFO server
```

Check the Redis log directory:

```bash
ls -ld /var/log/redis
find /var/log/redis -maxdepth 1 -type f -print
```

Confirm Redis enablement:

```bash
systemctl is-enabled <resolved-redis-service-unit>
```

Expected result:

```text
enabled
```

### Combined process and configuration checks

```bash
ps aux | grep '[m]emcached'
ps aux | grep '[r]edis-server'

# Confirm both cache ports are listening
ss -ltnp | grep -E ':(11211|6379)\b'

# Confirm Redis log directory ownership and mode
stat -c '%U:%G %a %n' /var/log/redis
```

Expected directory result:

```text
redis:redis 755 /var/log/redis
```

The migration is complete only when the `memcached` instance is running and enabled on TCP/UDP port `11211`, Redis instance `6379` is running and enabled on port `6379`, Redis authentication is enforced using protected secret storage, `/run/redis` is used for PID state, `/var/log/redis` has the required ownership and mode, and all five specified Redis directives are absent from `/etc/redis/6379.conf`.