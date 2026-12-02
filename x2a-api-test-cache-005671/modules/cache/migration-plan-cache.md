---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` and one Redis instance on port `6379`. Memcached uses 64 MB of memory, TCP and UDP port `11211`, listens on `0.0.0.0`, permits 1,024 connections, and is started and enabled. Redis uses authentication, stores its PID files under `/run/redis`, logs under `/var/log/redis`, and removes selected replication directives from `/etc/redis/6379.conf`. The Redis password is hardcoded in the Chef recipe and must be migrated to Ansible Vault or an approved external secret system.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached caching service
  - Location/Path: Service configuration managed by the `memcached_instance` custom resource; configured log path `/var/log/memcached`
  - Port/Socket: TCP `11211`; UDP `11211`; no Unix socket
  - Key Config: 64 MB memory, `0.0.0.0` listener, maximum 1,024 connections, maximum object size `1m`, user `service_user`, ulimit `1024`, no experimental or extra CLI options, actions `start` and `enable`; threads are supplied by `node['memcached']['threads']` and have no defined default

- **Redis on port `6379`**: Redis caching service
  - Location/Path: `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket
  - Key Config: Authentication enabled, password currently set in the Chef recipe, Redis service intended to be enabled and started, and the following directives removed from the configuration: `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`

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

The `memcached_instance` custom resource is used, but no provider file was included in the supplied reachable-file analysis. Do not invent a provider path in the Ansible migration.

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

The following repository data bags were detected but are not referenced by the reachable `cache` execution flow and must not be migrated as part of this module:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency, resolving to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server definition for port `6379`.
   - Enables Redis authentication with the recipe value currently set to `redis_secure_password_123`.
   - Sets the Redis PID directory to `/run/redis`.
   - Includes the `redisio` dependency.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Removes selected replication-related directives from `/etc/redis/6379.conf` when the file exists.
   - Includes `redisio::enable`.
   - No explicit Redis restart or reload notification is defined.
   - Redis configuration values:
     - Port: `6379`
     - Authentication: enabled
     - `replica-serve-stale-data`: `nil`
   - The Redis dependency recipe was not present in the supplied execution tree, so package, service, template, and provider resources must not be inferred from it.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates exactly one `memcached_instance['memcached']` custom resource.
   - Configures 64 MB memory, TCP port `11211`, UDP port `11211`, listener `0.0.0.0`, maximum 1,024 connections, maximum object size `1m`, user `service_user`, ulimit `1024`, and the configured threads value.
   - Supplies empty experimental and extra CLI option lists.
   - Starts and enables the `memcached` instance.
   - The custom resource provider is not present in the supplied reachable-file analysis.
   - The exact package name is not exposed by the reachable execution tree; the Ansible implementation must select the platform-appropriate verified Memcached package.

3. **`redisio`** (`redisio/recipes/default.rb`, dependency path unavailable):
   - Intended to install and configure the Redis instance on port `6379`.
   - Must preserve Redis authentication, `/run/redis` as the PID directory, `/var/log/redis` as the log directory, and `/etc/redis/6379.conf` as the configuration path.
   - The recipe file was not found, so exact package names, service units, templates, and provider paths must be selected by the Ansible implementation for the target distribution.

4. **`redisio::enable`** (`redisio/recipes/enable.rb`, dependency path unavailable):
   - Represents the final Redis service enablement stage.
   - The Ansible implementation must enable and start the actual Redis service unit installed on the target platform.
   - Restart or reload Redis only when configuration changes and the selected implementation requires it.

### Memcached attributes

Defined in `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`:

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

`node['memcached']['threads']` is referenced by the custom resource but is not defined in the analyzed default attribute file. The Ansible role must expose this as a required migration variable rather than inventing a value.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint specified

**System package dependencies**:

- Exact package names are not exposed by the reachable execution tree.
- The Ansible implementation must install verified, platform-appropriate Memcached and Redis packages.

**Service dependencies**:

- Memcached instance `memcached`, started and enabled by the custom resource.
- Redis instance on port `6379`, intended to be enabled through `redisio::enable`.

## Credentials

**Detection Summary**: 1 credential detected in 1 reachable cookbook file.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None detected
- **Path**: None detected
- **Data bag usage**: None detected in the reachable `cache` execution flow
- **Vault usage**: No Chef Vault, HashiCorp Vault, CyberArk, or environment-variable secret usage detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Literal value**: `redis_secure_password_123`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded in a Chef attribute assignment
- **Usage context**: Redis authentication for the Redis instance on port `6379`
- **Migration handling**: Do not retain the password in plaintext in Ansible role defaults or inventory. Store it in Ansible Vault or an approved external secret system and render it into the Redis configuration with protected permissions.

The detected `nginx_secrets/site` data bag is unrelated to the reachable `cache` execution flow and must not be treated as a Redis or Memcached credential.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached` or the platform-specific Memcached log file derived from `logfilepath`

**Service endpoints to check**:

- Redis TCP port `6379`
- Memcached TCP port `11211`
- Memcached UDP port `11211`
- Memcached listener `0.0.0.0`
- No Redis Unix socket configured
- No Memcached Unix socket configured

**Templates rendered**:

- None; no Chef templates are rendered by the reachable execution flow.

**Configuration mutations**:

- `/etc/redis/6379.conf`: removes `replica-serve-stale-data`
- `/etc/redis/6379.conf`: removes `replica-read-only`
- `/etc/redis/6379.conf`: removes `repl-ping-replica-period`
- `/etc/redis/6379.conf`: removes `client-output-buffer-limit`
- `/etc/redis/6379.conf`: removes `replica-priority`

## Pre-flight checks

Replace `<redis-service-unit>` with the verified Redis service unit installed by the selected target-platform package.

```bash
# Redis service status
systemctl status <redis-service-unit>

# Memcached service status
systemctl status memcached

# Redis process check
ps aux | grep '[r]edis'

# Memcached process check
ps aux | grep '[m]emcached'
```

### Redis instance on port `6379`

```bash
# Authenticated Redis health check
redis-cli -p 6379 -a 'REPLACE_WITH_REDIS_PASSWORD' PING
# Expected: PONG

# Redis server information
redis-cli -p 6379 -a 'REPLACE_WITH_REDIS_PASSWORD' INFO server

# Verify Redis is listening
ss -tlnp | grep ':6379'
lsof -iTCP:6379 -sTCP:LISTEN

# Verify configuration and runtime directories
test -f /etc/redis/6379.conf
test -d /run/redis
ls -ld /run/redis
test -d /var/log/redis
ls -ld /var/log/redis

# Verify removed directives are absent
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
# Expected: no matching output

# Review Redis logs
journalctl -u <redis-service-unit> --no-pager -n 100
```

### Memcached instance `memcached`

```bash
# Verify TCP listener
ss -tlnp | grep ':11211'
lsof -iTCP:11211 -sTCP:LISTEN

# Verify UDP listener
ss -ulnp | grep ':11211'

# Query Memcached statistics
printf "stats\r\nquit\r\n" | nc 127.0.0.1 11211
# Expected: STAT lines followed by END

# Check Memcached version
printf "version\r\nquit\r\n" | nc 127.0.0.1 11211
# Expected: VERSION response

# Verify the process and configured listener
ps aux | grep '[m]emcached'

# Review Memcached logs
journalctl -u memcached --no-pager -n 100
```

### Configuration and security checks

```bash
# Confirm Redis configuration permissions
stat -c '%a %U:%G %n' /etc/redis/6379.conf

# Audit the original Chef source for the hardcoded password.
# Remove the plaintext value from the Ansible implementation.
grep -R "redis_secure_password_123" cookbooks/cache

# Confirm authentication is required
redis-cli -p 6379 PING
# Expected: authentication error when no password is supplied

redis-cli -p 6379 -a 'REPLACE_WITH_REDIS_PASSWORD' PING
# Expected: PONG
```