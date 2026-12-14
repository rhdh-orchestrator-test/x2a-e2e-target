---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures Memcached and Redis. Memcached uses the `memcached_instance[memcached]` custom resource with TCP and UDP port `11211`, a `64 MB` memory limit, `1024` maximum connections, `1m` maximum object size, `0.0.0.0` listen address, and start/enable actions. Redis has one configured server on port `6379`, authentication enabled through `node['redisio']['servers'][0]['requirepass']`, a base PID directory of `/run/redis`, a log directory of `/var/log/redis`, and post-configuration cleanup of selected replica and buffer directives. The Redis recipes are missing, and the Memcached provider and some package/account details are unavailable from the reachable execution tree; those values must be resolved or explicitly supplied in the Ansible implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Package: `memcached`
  - Location/Path: `/var/log/memcached`; `/var/run/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Memory: `64 MB`
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - ULimit: `1024`
    - Threads: `node['memcached']['threads']`; unresolved in the available default attributes
    - User and group: `service_user` and `service_group`; helper expansion is unavailable
    - Experimental options: empty list
    - Extra CLI options: empty list
    - Actions: start and enable
    - Package version: `node['memcached']['version']`, default `nil`, so the platform package-manager version is used

- **redis-6379**: Redis server definition configured on port `6379`
  - Location/Path: `/etc/redis/6379.conf`; `/run/redis`; `/var/log/redis`
  - Port/Socket: TCP port `6379`; no Unix socket specified
  - Key Config:
    - Authentication enabled through `node['redisio']['servers'][0]['requirepass']`
    - Base PID directory: `/run/redis`
    - Log directory: `/var/log/redis`
    - `replica-serve-stale-data` is explicitly assigned `nil`
    - `/etc/redis/6379.conf` is modified after Redis setup
    - Redis package, service name, bind address, and exact provider behavior are unresolved because the `redisio` recipes are missing

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

No provider file is available in the supplied execution tree. Memcached is represented by the `memcached_instance` custom resource, but its provider implementation is not included.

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

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bag is referenced by the reachable execution flow. Repository entries such as `nginx_secrets/site` and `nginx_sites/*` are unrelated and must not be migrated with `cache`.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached recipe.
   - Assigns one Redis server definition to `node['redisio']['servers']`, with port `6379` and authentication through `node['redisio']['servers'][0]['requirepass']`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the `redisio` installation/configuration recipe, which is missing from the repository.
   - Creates `/var/log/redis`; ownership `redis:redis`, mode `0755`, recursive creation enabled. These resource properties are reported by the original plan but are not independently verifiable from the reachable execution summary.
   - Executes `ruby_block['fix_redis_config']`.
   - Includes `redisio::enable`, which is also missing.
   - Execution order: Memcached inclusion, Redis assignments, missing `redisio` recipe, Redis log directory, Redis configuration cleanup, then missing `redisio::enable`.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance[memcached]`.
   - Configures memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ULimit `1024`, empty experimental options, and empty extra CLI options.
   - Uses `service_user` as the user; the helper expansion is unavailable.
   - Consumes `node['memcached']['threads']`, which is not defined in the supplied default attribute file.
   - Starts and enables the Memcached instance.
   - The custom-resource provider is absent; implement the equivalent with explicit package, account, directory, configuration, and service tasks.

3. **Memcached package and filesystem preparation** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - The original plan attributes a `memcached` package, service group, service user, log directory, and runtime directory to this recipe. These details are not shown in the reachable execution summary and must be treated as unverified until the recipe is separately confirmed.
   - Intended package: `memcached`; version `node['memcached']['version']`, default `nil`.
   - Intended account setup: system `service_group`, followed by locked system user `service_user`, home management disabled, home `/nonexistent`, comment `Memcached`, shell `/bin/false`.
   - Intended directories:
     - `/var/log/memcached`, owned by `service_user:service_group`, mode `0755`
     - `/var/run/memcached`, owned by `service_user:service_group`, mode `0755`
   - Preserve these settings only if confirmed from the source recipe or deployment requirements.

4. **Redis configuration cleanup** (`ruby_block['fix_redis_config']` in `cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Removes complete lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified configuration back.
   - Implement this idempotently with a template or narrowly scoped line-removal tasks without deleting unrelated configuration.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint; recipe unavailable

**System package dependencies**:
- `memcached`
- Redis package name unresolved because the `redisio` recipe is missing

**Service dependencies**:
- Memcached service, started and enabled by `memcached_instance[memcached]`
- Redis service, enabled by the missing `redisio::enable` recipe; target service name must be selected and verified

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential reference detected in 1 source file; the credential assignment is not independently verifiable from the supplied structured execution analysis.

**Source**:
  - **Provider**: Current source provider is none detected; the Redis password is described as a hardcoded Chef attribute. The migration target should use Ansible Vault or an AAP credential/secret integration.
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`

### Redis authentication password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node['redisio']['servers']`
  - Server port: `node['redisio']['servers'][0]['port']` → `6379`
  - Authentication setting: `node['redisio']['servers'][0]['requirepass']`
  - Redis base PID directory: `node['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - Defined or assigned in `cookbooks/cache/recipes/default.rb`
  - Consumed by the missing `redisio` recipe when generating the Redis configuration
- **Current storage**: Reported as a hardcoded Chef attribute value; the assignment is unverified in the supplied structured analysis
- **Usage context**: Redis server authentication for the server on port `6379`
- **Secret origin**: Existing source value is supplied by the Chef attribute. The migrated value must be retrieved from Ansible Vault or an AAP credential/secret integration, not stored in role defaults, task files, templates, logs, or command-line arguments.
- **Validation status**: Retain the variable name, source path, storage description, and usage context, but do not reproduce or infer the literal secret value.

No Chef encrypted data bag, Chef Vault, CyberArk/Conjur lookup, environment-variable secret, TLS certificate reference, or database connection string was detected in the reachable cookbook flow.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/var/log/memcached`
- `/var/run/memcached`
- `/var/log/redis`
- `/run/redis`
- `/etc/redis/6379.conf`

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis Unix socket: none specified
- Redis bind address: unresolved because `redisio` is missing

**Templates rendered**:
- None; zero templates are rendered by the listed cookbook files

**Configuration mutations**:
- `/etc/redis/6379.conf` is modified by removing the five specified directive classes.

## Pre-flight checks

```bash
# Confirm the target platform and required packages
dpkg-query -W memcached 2>/dev/null || rpm -q memcached

# Memcached service status
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Resolve deployment-specific service account and group values before running these checks
getent passwd "$MEMCACHED_SERVICE_USER"
getent group "$MEMCACHED_SERVICE_GROUP"
ls -ld /var/log/memcached
ls -ld /var/run/memcached

# Memcached process and effective configuration
ps -ef | grep '[m]emcached'
memcached_pid="$(pgrep -o memcached)"
test -n "$memcached_pid"
tr '\0' ' ' < "/proc/$memcached_pid/cmdline"; printf '\n'

# Memcached TCP endpoint
ss -ltnp | grep ':11211'
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Memcached UDP endpoint
ss -lunp | grep ':11211'

# Redis service status; replace with the verified target service name
systemctl status <redis-service-name>
systemctl is-enabled <redis-service-name>
systemctl is-active <redis-service-name>

# Redis endpoint
ss -ltnp | grep ':6379'

# Redis authentication check without placing the secret in shell history
redis-cli -h 127.0.0.1 -p 6379 --askpass PING

# Redis directories and configuration
test -d /run/redis
test -d /var/log/redis
test -f /etc/redis/6379.conf
ls -ld /run/redis
ls -ld /var/log/redis
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Redis logs; replace with the verified target service name
journalctl -u <redis-service-name> --no-pager -n 100

# Final service and port verification
systemctl --failed
ss -ltnp | grep -E ':6379|:11211'
ss -lunp | grep ':11211'
```

Verify the following:

- The `memcached` package is installed.
- The deployment-specific Memcached user and group exist and are not replaced with unverified hardcoded names.
- `/var/log/memcached` and `/var/run/memcached` have the intended ownership and mode `0755`, if the package recipe details are confirmed.
- Memcached is active and enabled, listens on TCP and UDP port `11211`, and reflects the configured listen address, memory limit, maximum connections, maximum object size, and ULimit.
- Redis is active and enabled under the verified target service name.
- Redis listens on TCP port `6379` and responds successfully to an authenticated `PING`.
- `/run/redis`, `/var/log/redis`, and `/etc/redis/6379.conf` exist with the intended ownership and permissions.
- Redis authentication is supplied through the selected secret-management mechanism.
- The five directives targeted by `fix_redis_config` are absent or intentionally managed by the Ansible role.
- Redis logs show successful startup, binding, configuration parsing, authentication setup, and access to the runtime and log directories.
- No failed Memcached- or Redis-related systemd units remain.