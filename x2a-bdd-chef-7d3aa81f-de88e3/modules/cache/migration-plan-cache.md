---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook reaches Memcached and Redis configuration paths. The available execution flow includes the Memcached dependency recipe and its `memcached_instance[memcached]` custom resource, followed by Redis configuration, a Redis log directory, a configuration-repair Ruby block, and Redis enablement. Memcached defaults include TCP/UDP port `11211`, a `64` MB memory limit, and a `0.0.0.0` listen address. Redis is intended to use port `6379`, `/run/redis`, `/var/log/redis`, and `/etc/redis/6379.conf`, but the Redis assignments and the missing `redisio` implementations are not verifiable from the supplied structured analysis. The Redis authentication input must be migrated to Ansible Vault or an external secret backend without reproducing the secret value.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached custom-resource instance
  - Location/Path: Memcached log path `/var/log/memcached`; runtime path `/var/run/memcached`
  - Port/Socket: TCP `11211`; UDP `11211`; listen address `0.0.0.0`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; no default is present in the analyzed attribute file
    - Experimental options: empty list
    - Additional CLI options: empty list
    - Ulimit: `1024`
    - Service user: `service_user`
    - Actions: start and enable
    - Package name, service implementation, generated configuration path, and provider behavior: unresolved because the custom-resource provider is unavailable

- **Redis server**: Redis instance referenced by the Redis configuration flow
  - Location/Path: Intended PID directory `/run/redis`; intended log directory `/var/log/redis`; intended configuration file `/etc/redis/6379.conf`
  - Port/Socket: Intended TCP port `6379`; no Unix socket configured in the reachable recipe
  - Key Config:
    - Redis server collection and port `6379`: not verifiable from the supplied structured analysis
    - Redis authentication through `requirepass`: credential input is referenced by the original plan, but its assignment and hardcoded status are not verifiable from the supplied structured analysis
    - Replication-related configuration cleanup: the Ruby block is present, but its exact directives and behavior are not verifiable from the supplied structured analysis
    - Redis package name, service name, account creation, and provider behavior: unresolved because `redisio` and `redisio::enable` recipe files are unavailable

## File Structure

Only files participating in the reachable execution flow or defining values consumed by that flow are listed below.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is present in the supplied reachable-file listing. The `memcached_instance[memcached]` custom resource is used, but its provider implementation is unavailable.

**Templates:**
```text
```

No templates are rendered by the reachable recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

The following files are present in the repository listing but are not part of the selected cookbook's reachable execution flow and must not be migrated as executed components:

- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/disabled.rb`
- `migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/enforcing.rb`
- `migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/permissive.rb`
- All listed `data_bags/*` files, because none are referenced by the reachable recipes

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`, resolved to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - References Redis configuration through the `redisio` attribute space. The original plan identifies one Redis server on port `6379`, but the server collection and detailed assignment are not verifiable from the supplied structured analysis.
   - References the Redis PID directory `/run/redis`; this value is not verifiable from the supplied structured analysis.
   - Includes `redisio`; the referenced recipe file is unavailable.
   - Creates `directory[/var/log/redis]`. The original plan identifies owner `redis`, group `redis`, mode `0755`, and recursive creation, but these properties are not verifiable from the supplied structured analysis.
   - Executes `ruby_block[fix_redis_config]`. The block reads `/etc/redis/6379.conf` if present and rewrites it after configuration cleanup according to the original plan, but the configuration path and exact removed directives are not verifiable from the supplied structured analysis.
   - Includes `redisio::enable`; the referenced recipe file is unavailable.
   - No service restart or reload notification is confirmed for the Ruby block.
   - Reachable include operations, in order:
     1. `memcached`
     2. `redisio`
     3. `redisio::enable`

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance[memcached]`.
   - Requests start and enable actions.
   - Uses the Memcached defaults explicitly present in `attributes/default.rb`: memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, empty experimental options, empty extra CLI options, and ulimit `1024`.
   - Consumes `node['memcached']['threads']`, which has no default in the supplied attribute file.
   - Uses service user `service_user`.
   - Provider implementation, package installation behavior, service name, configuration path, and generated files are unresolved.

3. **`redisio` installation/configuration** (`redisio` recipe reference):
   - The recipe file is not available in the supplied execution tree.
   - The original plan identifies intended Redis inputs of port `6379`, authentication, PID directory `/run/redis`, log directory `/var/log/redis`, and configuration file `/etc/redis/6379.conf`; these details require confirmation against the missing recipe implementation.
   - The Ansible migration must obtain or replace the missing implementation before finalizing Redis package, service, account, and template behavior.

4. **`redisio::enable` Redis enablement** (`redisio::enable` recipe reference):
   - The recipe file is not available in the supplied execution tree.
   - Its intended position is after the Redis configuration-repair block.
   - The Ansible equivalent should enable Redis only after the final configuration has been applied and validated.

## Attributes

The Memcached dependency defines these defaults:

| Attribute | Value | Migration use |
|---|---:|---|
| `node['memcached']['version']` | `nil` | No explicit Memcached package version |
| `node['memcached']['memory']` | `64` | Memcached memory limit in MB |
| `node['memcached']['port']` | `11211` | Memcached TCP port |
| `node['memcached']['udp_port']` | `11211` | Memcached UDP port |
| `node['memcached']['listen']` | `0.0.0.0` | Bind address |
| `node['memcached']['maxconn']` | `1024` | Maximum client connections |
| `node['memcached']['max_object_size']` | `1m` | Maximum object size |
| `node['memcached']['experimental_options']` | `[]` | No experimental options |
| `node['memcached']['extra_cli_options']` | `[]` | No extra CLI options |
| `node['memcached']['ulimit']` | `1024` | File/process limit passed to the resource |
| `node['memcached']['logfilepath']` | `/var/log/memcached` | Memcached log directory |

`node['memcached']['threads']` is consumed by the custom resource but is not defined in the supplied default attribute file. The Ansible migration must expose it as an unresolved variable rather than silently assigning a value.

The original plan identifies Redis settings under `node['redisio']`, including a server on port `6379` and base PID directory `/run/redis`. These assignments are not verifiable from the supplied structured analysis and must be confirmed when the missing `redisio` implementation is obtained.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- Memcached package name and installation behavior are unresolved because the custom-resource provider is unavailable. The excluded `_package.rb` file must not be treated as executed evidence.
- Redis package name is unresolved because the `redisio` recipe was not found.
- No package version is explicitly configured; `node['memcached']['version']` is `nil`.

**Service dependencies**:

- Memcached is intended to be started and enabled through `memcached_instance[memcached]`.
- Redis is intended to be enabled through `redisio::enable`, but the exact service resource and service name are unavailable.

## Credentials

**Detection Summary**: 1 Redis authentication credential candidate detected in 1 source file; assignment and hardcoded status are unverified against the supplied structured analysis.

**Source**:
  - **Provider**: Internal Chef attribute/configuration input; no external secret provider, Chef Vault lookup, encrypted data bag lookup, HashiCorp Vault, CyberArk, or AWS Secrets Manager reference was detected
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`

### Redis authentication password

- **Variable(s)**: Redis server entry `requirepass` under `node['redisio']['servers']`
- **Inputs**: Redis server port `6379`, intended Redis configuration path `/etc/redis/6379.conf`, and the `requirepass` input assigned or consumed by `cookbooks/cache/recipes/default.rb`; the exact assignment is not verifiable from the supplied structured analysis
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — identified as the source location for the Redis configuration input
  - `cookbooks/cache/recipes/default.rb` — identified as the location where the configuration is passed into the Redis execution path
- **Current storage**: Source-level Chef configuration input; whether the value is literally hardcoded is unverified
- **Usage context**: Intended Redis client authentication through the Redis `requirepass` setting
- **Secret origin**: Supplied through the Chef configuration input if the referenced assignment is confirmed; no external retrieval or local generation mechanism was detected
- **Migration handling**: Store the value in Ansible Vault or an external secrets backend. Do not place the value in inventory, `group_vars`, task files, templates, command arguments, or generated logs.

The unrelated repository data bags are not referenced by the selected cookbook and must not be included:

- `nginx_secrets/site`
- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- Memcached configuration generated by the replacement implementation
- Redis configuration generated by the replacement implementation

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis server instance: intended TCP port `6379`, pending confirmation
- Redis server instance: no Unix socket configured in the reachable recipe
- Redis PID directory: intended `/run/redis`, pending confirmation

**Templates rendered**:

- None identified; render count `0`

## Pre-flight checks

```bash
# Memcached instance: memcached
systemctl status memcached

# Memcached TCP endpoint
ss -tlnp | grep ':11211'
lsof -iTCP:11211 -sTCP:LISTEN

# Memcached UDP endpoint
ss -ulnp | grep ':11211'

# Memcached protocol
printf "version\r\n" | nc -w 2 127.0.0.1 11211
# Expected output includes VERSION

printf "stats\r\n" | nc -w 2 127.0.0.1 11211
# Confirm STAT lines are returned and the response ends with END

# Memcached paths
ls -ld /var/log/memcached
ls -ld /var/run/memcached
```

```bash
# Redis server instance
# Confirm the actual service name before running service-specific checks.
systemctl status redis
systemctl status redis-server

# Redis TCP endpoint
ss -tlnp | grep ':6379'
lsof -iTCP:6379 -sTCP:LISTEN

# Redis process
ps aux | grep '[r]edis-server'

# Redis PID directory
ls -ld /run/redis

# Redis configuration
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# If the configuration-repair directives are confirmed, verify their absence.
! grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Redis authentication without exposing the credential
redis-cli -p 6379 ping
# Expected authentication failure if requirepass is active

# Supply the vaulted credential through a protected runtime environment.
REDISCLI_AUTH="${REDIS_AUTH_PASSWORD}" redis-cli -p 6379 ping
# Expected output: PONG

REDISCLI_AUTH="${REDIS_AUTH_PASSWORD}" redis-cli -p 6379 INFO server
# Expected output includes Redis server information

# Redis log directory
ls -ld /var/log/redis
```

```bash
# Redis logs; use the confirmed service name on the target.
journalctl -u redis --no-pager -n 100
journalctl -u redis-server --no-pager -n 100

# Configuration and authentication failures
journalctl -u redis --no-pager | grep -Ei 'error|fatal|authentication'
journalctl -u redis-server --no-pager | grep -Ei 'error|fatal|authentication'
```

The Redis package name, service name, account creation behavior, configuration properties, and exact authentication assignment must be confirmed before finalizing the Ansible role because the `redisio` and `redisio::enable` source files are missing from the supplied execution tree.