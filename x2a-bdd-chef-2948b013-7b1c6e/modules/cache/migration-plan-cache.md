---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: Memcached and Redis. The entry recipe includes Memcached, configures Redis on port `6379` with authentication sourced from a hardcoded Chef attribute that must be migrated to protected secret storage, creates `/var/log/redis`, removes selected replication-related directives from `/etc/redis/6379.conf`, and enables Redis through the unavailable `redisio` dependency. Memcached runs on TCP and UDP port `11211`, listens on `0.0.0.0`, uses 64 MB of memory, allows 1,024 connections, and is started and enabled.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path:
    - Log directory: `/var/log/memcached`
    - Runtime directory: `/var/run/memcached`
  - Port/Socket:
    - TCP port: `11211`
    - UDP port: `11211`
    - Listen address: `0.0.0.0`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; no default is defined in the reachable attribute file
    - Ulimit: `1024`
    - Experimental options: `[]`
    - Extra CLI options: `[]`
    - Service user: `service_user`
    - Service group: `service_group`
    - Action: start and enable
    - Package: `memcached`
    - Package version: `node['memcached']['version']`; default is `nil`, so the platform package-manager version is used

- **redis-6379**: Redis instance configured on port `6379`
  - Location/Path:
    - Configuration file: `/etc/redis/6379.conf`
    - PID directory: `/run/redis`
    - Log directory: `/var/log/redis`
  - Port/Socket:
    - TCP port: `6379`
    - Unix socket: none specified
    - Bind address: not specified in the reachable files
  - Key Config:
    - Authentication: Redis `requirepass` is configured from a hardcoded value in `cookbooks/cache/recipes/default.rb`; migrate it to protected secret storage
    - Configuration cleanup removes:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Redis installation and configuration are delegated to the unavailable `redisio` dependency recipes
    - Redis is enabled through `redisio::enable`
    - Exact Redis systemd service name is not established by the reachable files and must be discovered on the target system

There is one configured Memcached instance named `memcached` and one Redis configuration named `redis-6379`. No collection iteration is present in the reachable recipes.

## File Structure

The following files are reachable or directly used by the selected cookbook execution flow. The Redis dependency recipe files are not listed because the execution tree explicitly reports them as unavailable.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

No provider file path was supplied for `memcached_instance`; do not invent a provider path. The custom resource implementation is external to the listed reachable files.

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

The following catalog files are intentionally excluded because the selected cookbook does not reference them:

- `data_bags/nginx_secrets/site.json`
- `data_bags/nginx_sites/ci.cluster.local.json`
- `data_bags/nginx_sites/status.cluster.local.json`
- `data_bags/nginx_sites/test.cluster.local.json`

The SELinux recipes are also excluded because they are not in the reachable execution flow.

## Module Explanation

The cookbook performs operations in this order:

1. **cache::default** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached recipe.
   - Sets Redis server configuration for port `6379`.
   - Sets `node.default['redisio']['servers'][0]['requirepass']` from a hardcoded recipe value; the value is not reproduced here and must be migrated as a protected secret.
   - Sets `replicaservestaledata` to `nil`.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`.
   - Resources declared in this recipe:
     - `directory[/var/log/redis]`: 1
     - `ruby_block[fix_redis_config]`: 1
     - `include_recipe`: 3
       - `memcached`
       - `redisio`
       - `redisio::enable`
   - No `group[redis]` resource is declared in the reachable execution tree.

   **Redis configuration cleanup**:
   - Reads `/etc/redis/6379.conf` only when the file exists.
   - Removes complete configuration lines for:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified file back.
   - The Ansible migration should use an idempotent configuration-editing task or managed Redis configuration template.
   - The migration must preserve the conditional behavior so that a missing `/etc/redis/6379.conf` does not itself cause a failure.

   **Unavailable Redis dependency recipes**:
   - `redisio`
   - `redisio::enable`

   Their package names, templates, service names, providers, and restart handlers are not established by the reachable files and must be obtained from the target Redis role or package-management design.

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance['memcached']`.
   - Configures memory as `64` MB.
   - Configures TCP port `11211`.
   - Configures UDP port `11211`.
   - Configures listen address `0.0.0.0`.
   - Configures maximum connections `1024`.
   - Uses `service_user` and `service_group`.
   - Configures maximum object size `1m`.
   - Reads the thread count from `node['memcached']['threads']`; no default is present in the listed attribute file.
   - Sets experimental options to `[]`.
   - Sets extra CLI options to `[]`.
   - Sets ulimit to `1024`.
   - Starts and enables the service.
   - Resources in this recipe:
     - `memcached_instance['memcached']`: 1

3. **Memcached package and account setup** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Installs package `memcached` using `node['memcached']['version']`.
   - Uses no explicit package version when the attribute value is `nil`.
   - Creates the system group referenced by `service_group` unless the service user already resolves through `getent`.
   - Creates and locks the system user referenced by `service_user`.
   - Assigns the user to `service_group`.
   - Sets home to `/nonexistent`, shell to `/bin/false`, disables home management, and sets the comment to `Memcached`.
   - Creates `/var/log/memcached` with owner `service_user`, group `service_group`, and mode `0755`.
   - Creates `/var/run/memcached` with owner `service_user`, group `service_group`, and mode `0755`.
   - Resources in this recipe:
     - `package`: 1
     - `group`: 1
     - `user`: 1
     - `directory`: 2

4. **Memcached default attributes** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`):
   - Defines `node['memcached']['version']` as `nil`.
   - Defines `node['memcached']['memory']` as `64`.
   - Defines `node['memcached']['port']` as `11211`.
   - Defines `node['memcached']['udp_port']` as `11211`.
   - Defines `node['memcached']['listen']` as `0.0.0.0`.
   - Defines `node['memcached']['maxconn']` as `1024`.
   - Defines `node['memcached']['max_object_size']` as `1m`.
   - Defines `node['memcached']['experimental_options']` as `[]`.
   - Defines `node['memcached']['extra_cli_options']` as `[]`.
   - Defines `node['memcached']['ulimit']` as `1024`.
   - Defines `node['memcached']['logfilepath']` as `/var/log/memcached`.
   - No `.each` loops are present. The collection-valued attributes are empty lists and are not iterated over by the reachable recipes.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, without a version constraint

**System package dependencies**:

- `memcached`
- Redis package details are unavailable because the reachable `redisio` recipes are missing

**Service dependencies**:

- Memcached is started and enabled by `memcached_instance['memcached']`
- Redis is enabled through the unavailable `redisio::enable` recipe
- The exact Redis systemd service name is not established by the reachable files and must not be guessed

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None detected
  - **Path**: None detected

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - `node.default['redisio']['servers']`
  - Server port: `'6379'`
  - Authentication field: `'requirepass'`
  - PID directory: `node.default['redisio']['base_piddir']`
  - PID directory value: `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb`: defines the Redis server array and hardcoded authentication value
  - `cookbooks/cache/recipes/default.rb`: passes the Redis configuration into the `redisio` dependency through node attributes
- **Current storage**: Hardcoded Chef attribute value
- **Usage context**: Redis server authentication, ultimately intended to be written into the Redis configuration for port `6379`
- **Migration guidance**: Store the authentication value in Ansible Vault or an AAP-managed credential. Do not place it in the Ansible role, plaintext inventory, rendered logs, or command-line arguments. The literal value is intentionally omitted from this migration plan.

No Chef data bag lookup, encrypted data bag access, Chef Vault access, CyberArk integration, Conjur lookup, environment-variable secret reference, TLS certificate reference, or database connection credential is present in the reachable cookbook flow.

The detected `nginx_secrets/site` encrypted data bag and the three `nginx_sites` items are repository catalog entries only. None is referenced by `cookbooks/cache/recipes/default.rb` or the reachable Memcached dependency flow.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis Unix socket: none specified
- Redis bind address: not specified in the reachable files

**Templates rendered**:

- None; render count: `0`

**Configuration edits**:

- `/etc/redis/6379.conf` is read and modified by `ruby_block[fix_redis_config]` when present.

## Pre-flight checks:

```bash
# Memcached service status
systemctl status memcached

# Memcached process and configured service account
pgrep -a memcached
ps -o user,group,cmd -C memcached

# Memcached TCP connectivity
printf "version\r\n" | nc -w 2 127.0.0.1 11211

# Memcached TCP and UDP listeners
ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'

# Verify Memcached service configuration
systemctl cat memcached

# Verify Memcached directories and ownership
stat -c '%A %U %G %n' /var/log/memcached
stat -c '%A %U %G %n' /var/run/memcached

# Discover the Redis service unit because its name is not established
# by the reachable Chef files
systemctl list-unit-files | grep -E 'redis|redis-server'

# Redis process and selected service status
pgrep -a redis
systemctl status <redis-service-unit>

# Redis TCP listener
ss -tlnp | grep ':6379'

# Redis authentication check; obtain REDISCLI_AUTH from a protected
# Ansible Vault or external secret-store mechanism
REDISCLI_AUTH="${REDISCLI_AUTH_FROM_PROTECTED_STORE}" \
  redis-cli -h 127.0.0.1 -p 6379 PING

# Redis configuration validation
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Redis PID and log directories
stat -c '%A %U %G %n' /run/redis
stat -c '%A %U %G %n' /var/log/redis

# Redis logs
journalctl -u <redis-service-unit> --no-pager -n 100
```

Verify the following results:

- `memcached` is active and running under the configured service account.
- Memcached responds to the TCP `version` request.
- Memcached listens on TCP and UDP port `11211`.
- Memcached uses the configured memory limit of 64 MB and maximum of 1,024 connections.
- `/var/log/memcached` and `/var/run/memcached` exist with mode `0755` and the configured service ownership.
- Redis listens on TCP port `6379`.
- Redis authentication succeeds using the protected migrated secret.
- `/etc/redis/6379.conf` exists after Redis installation and configuration.
- Redis authentication is enabled without exposing the secret.
- The five unwanted Redis directives are absent from `/etc/redis/6379.conf`.
- `/run/redis` and `/var/log/redis` exist and are accessible to the Redis service account.
- Redis logs show successful startup and binding to port `6379`, with no authentication or directory-permission errors.