---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` and one Redis instance on port `6379`. Memcached uses 64 MB of memory, TCP/UDP port `11211`, listen address `0.0.0.0`, 1,024 maximum connections, a maximum object size of `1m`, and a dependency-provided service account. Redis is configured with authentication, PID directory `/run/redis`, log directory `/var/log/redis`, and configuration cleanup for five replication-related directives. The Redis implementation recipes and providers are missing from the supplied execution tree, so Redis package names, service names, templates, and provider behavior must be validated before migration.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache server
  - Instance resource: `memcached_instance['memcached']`
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config:
    - Memory: `64` MB
    - Listen address: `0.0.0.0`
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; unresolved because it is not defined in the supplied attributes file
    - Experimental options: empty list
    - Extra CLI options: empty list
    - Ulimit: `1024`
    - Service account and group: dependency-provided `service_user` and `service_group`
    - Actions: `start`, `enable`

- **redis:6379**: Redis cache server
  - Location/Path: `/etc/redis/6379.conf`, `/var/log/redis`, `/run/redis`
  - Port/Socket: TCP `6379`
  - Key Config:
    - Authentication: `requirepass` is assigned from a hardcoded secret in `cookbooks/cache/recipes/default.rb`; the value is omitted
    - PID directory: `/run/redis`
    - Log directory: `/var/log/redis`
    - Configuration file: `/etc/redis/6379.conf`
    - Service enablement: `redisio::enable`
    - Redis listen address: unavailable from the supplied reachable files
    - Removed directives:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

Paths are relative to the source root. The listed files participate in or are referenced by the supplied execution flow. The Memcached `_package.rb` file is present in the source tree, but its invocation is not confirmed by the supplied execution analysis.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

No provider file path is supplied for `memcached_instance[memcached]`. The Redis provider and Redis recipes are also unavailable in the supplied execution tree.

**Templates:**
```text
```

No templates are shown as rendered by the reachable execution flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by the reachable execution flow.

**Data bags:**
```text
```

The supplied data bags are repository catalog entries only. None is referenced by the reachable `cache` execution flow.

## Attributes

The supplied Memcached dependency attributes file defines:

- `node['memcached']['version']`: `nil`
- `node['memcached']['memory']`: `64`
- `node['memcached']['port']`: `11211`
- `node['memcached']['udp_port']`: `11211`
- `node['memcached']['listen']`: `0.0.0.0`
- `node['memcached']['maxconn']`: `1024`
- `node['memcached']['max_object_size']`: `1m`
- `node['memcached']['experimental_options']`: empty list
- `node['memcached']['extra_cli_options']`: empty list
- `node['memcached']['ulimit']`: `1024`
- `node['memcached']['logfilepath']`: `/var/log/memcached`

The Memcached custom resource consumes `node['memcached']['threads']`, but that attribute is not defined in the supplied attributes file. Resolve it from the actual dependency version or expose it as an explicit Ansible variable.

The source recipe assigns the following Redis attributes, but these assignments are source-referenced and not independently confirmed by the supplied configuration analysis:

- `node.default['redisio']['servers']`: one Redis server entry:
  - `port`: `6379`
  - `requirepass`: hardcoded secret, omitted
  - `replicaservestaledata`: `nil`
- `node.default['redisio']['base_piddir']`: `/run/redis`

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached`:
     - `include_recipe 'memcached'`
   - Source-referenced Redis configuration assigns one Redis server on port `6379`, a hardcoded `requirepass` secret, and `replicaservestaledata: nil`.
   - Sets the Redis PID directory to `/run/redis`.
   - Includes `redisio`:
     - `include_recipe 'redisio'`
     - The Redis recipe is missing from the supplied execution tree.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled.
   - Runs `ruby_block['fix_redis_config']` against `/etc/redis/6379.conf`.
   - If the Redis configuration file exists, removes lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified Redis configuration back to the same path.
   - Does not explicitly notify a Redis restart or reload after modifying the file.
   - Includes `redisio::enable`:
     - The recipe is missing from the supplied execution tree.
     - Validate the actual Redis service name before implementing enablement in Ansible.
   - The supplied execution tree confirms the directory and Ruby block resources and the three recipe inclusions. A `group['redis']` resource is not confirmed and must not be added solely from the earlier plan.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource: `memcached_instance['memcached']`.
   - Starts and enables the `memcached` instance.
   - Configures:
     - Memory: `64`
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - User: dependency-provided `service_user`
     - Maximum object size: `1m`
     - Threads: `node['memcached']['threads']`, unresolved in the supplied attributes
     - Experimental options: empty list
     - Extra CLI options: empty list
     - Ulimit: `1024`
   - The custom resource provider path is not supplied. Determine the actual service unit, configuration file, and restart behavior from the installed Memcached cookbook version.

3. **Memcached package and filesystem support** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - This recipe is present in the source tree, but invocation is not confirmed by the supplied execution analysis.
   - If confirmed as part of the dependency implementation, it:
     - Installs package `memcached` at `node['memcached']['version']`; the default version is `nil`, allowing the platform package manager to select the available version.
     - Creates the dependency-provided system group `service_group`.
     - Creates and locks the dependency-provided system user `service_user`.
     - Uses home `/nonexistent`, shell `/bin/false`, comment `Memcached`, and disables home management.
     - Creates `/var/log/memcached` with mode `0755`, owned by `service_user:service_group`.
     - Creates `/var/run/memcached` with mode `0755`, owned by `service_user:service_group`.
   - Confirm these resources before reproducing them in Ansible.

## Dependencies

**External cookbook dependencies**:

- `memcached`, metadata-constrained to `~> 6.0`; validate against the dependency metadata used for the migration
- `redisio`

**System package dependencies**:

- `memcached`
- Redis package name: not identifiable from the supplied reachable files and must not be inferred

**Service dependencies**:

- Memcached is started and enabled by `memcached_instance['memcached']`.
- Redis enablement is requested through `redisio::enable`, but the exact service name is unavailable.

**Supported platforms from cookbook metadata**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

Validate dependency metadata and platform support before finalizing the target role.

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: None detected
  - **URL**: None detected
  - **Path**: None detected
  - **Original source**: Hardcoded Chef attribute assignment in `cookbooks/cache/recipes/default.rb`
  - **Recommended migration source**: Ansible Vault variable, such as `redis_requirepass`

### Redis Authentication Password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `node.default['redisio']['servers'][0]['port']` → `6379`
  - Redis password field: `node.default['redisio']['servers'][0]['requirepass']`
  - Redis PID directory: `node.default['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb`: defines the Redis server configuration and hardcoded password
  - Missing `redisio` recipe: expected to consume the Redis attributes, but unavailable
- **Current storage**: Hardcoded in a Chef attribute assignment inside the recipe
- **Usage context**: Redis authentication, likely rendered or passed to the missing `redisio` implementation as the `requirepass` configuration
- **Secret origin**: Supplied directly in the original Chef recipe; no external secret provider or retrieval is detected
- **Migration handling**: Store the value in Ansible Vault and render or pass it to Redis without committing the literal secret to the role, inventory, examples, or validation commands

### Unused Data Bag Catalog Entries

The repository catalog contains an encrypted bag `nginx_secrets/site` and plain configuration items under `nginx_sites`. None is referenced by `cookbooks/cache/recipes/default.rb` or the reachable dependency execution tree. These entries must not be migrated as cache credentials or configuration inputs.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/var/log/memcached`
- `/var/run/memcached`
- `/var/log/redis`
- `/etc/redis/6379.conf`
- `/run/redis`

**Service endpoints to check**:

- `memcached`: TCP `11211`
- `memcached`: UDP `11211`
- `redis:6379`: TCP `6379`
- Memcached listen address: `0.0.0.0`
- Redis listen address: unavailable from the supplied reachable files
- Unix sockets: none specified

**Templates rendered**:

- None identified in the reachable execution flow
- Render count: `0` confirmed templates

**Configuration transformations**:

- `ruby_block['fix_redis_config']` modifies `/etc/redis/6379.conf` in place.
- The Ansible equivalent must remove the five specified directives idempotently.
- Decide explicitly whether a Redis restart or reload is required; the Chef resource has no explicit restart notification.

## Pre-flight checks

```bash
# Confirm the source files and unresolved dependency implementation
test -f cookbooks/cache/recipes/default.rb
test -f migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
test -f migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
test -f migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

### `memcached` instance checks

```bash
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'

printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

ls -ld /var/log/memcached
ls -ld /var/run/memcached
```

Verify the effective Memcached configuration contains:

```text
memory: 64 MB
TCP port: 11211
UDP port: 11211
listen address: 0.0.0.0
maximum connections: 1024
maximum object size: 1m
ulimit: 1024
```

If the installed dependency uses a platform-specific service name, replace `memcached` after validating the package and provider implementation.

### `redis:6379` instance checks

```bash
systemctl list-unit-files | grep -E 'redis|redis-server'
```

After identifying the validated Redis unit:

```bash
systemctl status <validated-redis-service-unit>
systemctl is-enabled <validated-redis-service-unit>
systemctl is-active <validated-redis-service-unit>

ss -ltnp | grep ':6379'
```

Authenticate using a protected secret retrieval mechanism without placing the secret in shell history:

```bash
read -s REDISCLI_AUTH
export REDISCLI_AUTH
redis-cli -p 6379 PING
unset REDISCLI_AUTH
```

Expected result:

```text
PONG
```

Validate the Redis configuration and directories:

```bash
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|dir|pidfile)' /etc/redis/6379.conf

ls -ld /var/log/redis
ls -ld /run/redis
```

Verify that the directives removed by `ruby_block['fix_redis_config']` are absent:

```bash
if grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected replication directives remain"
  exit 1
fi
```

Expected directory state:

- `/var/log/redis` exists with mode `0755` and owner/group `redis:redis`
- `/run/redis` exists or is managed by the Redis service with platform-appropriate ownership

Review Redis logs using the validated service unit:

```bash
journalctl -u <validated-redis-service-unit> --no-pager -n 100
```

Check for startup failures, authentication configuration errors, permission errors involving `/run/redis`, and failures writing under `/var/log/redis`.

### Process checks

```bash
ps aux | grep '[m]emcached'
ps aux | grep '[r]edis'
```

Expected result: one active Memcached process and one active Redis process corresponding to the configured instances.