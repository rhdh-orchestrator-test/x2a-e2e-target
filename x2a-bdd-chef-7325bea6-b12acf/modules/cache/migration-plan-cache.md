---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` on TCP and UDP port `11211` and one Redis instance on port `6379`. Memcached is declared through the `memcached_instance[memcached]` custom resource and is started and enabled. Redis uses a hardcoded `requirepass` value, `/run/redis` as its PID base directory, `/var/log/redis` as its log directory, and a post-configuration cleanup that removes five replication and buffer directives from `/etc/redis/6379.conf`. The Redis implementation recipes and the Memcached provider are not available in the supplied execution tree, so their exact package names, service names, templates, and provider behavior must be inspected separately before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Memcached configuration path is provider-managed and not specified
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: Memory `64` MB; maximum connections `1024`; maximum object size `1m`; user `service_user`; ulimit `1024`; experimental options empty; additional CLI options empty; worker threads unset by the supplied default attributes
  - Actions: Start and enable
  - Log path attribute: `/var/log/memcached`

- **redis-6379**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID base directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`; no Unix socket specified
  - Key Config: `requirepass` set to the detected hardcoded value; log directory owner `redis`, group `redis`, mode `0755`, created recursively; cleanup removes selected replication and buffer directives
  - Actions: Enablement delegated to `redisio::enable`; exact service name unavailable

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

No provider file path was supplied for `memcached_instance`. The custom resource provider must not be guessed from the available file listing.

**Templates:**

```text
```

No templates are rendered by the supplied recipes.

**Attributes:**

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**

```text
```

No static files are deployed by `cookbook_file` or `remote_file` resources.

The `redisio` and `redisio::enable` implementation recipes are referenced by the cookbook but were not supplied in the execution tree. They must be treated as missing dependencies, not as analyzed files.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached cookbook through `include_recipe 'memcached'`.
   - The included Memcached default recipe executes before the remaining Redis configuration in this recipe.
   - Defines one Redis server entry with port `6379`, the detected `requirepass` value, and `replicaservestaledata: nil`.
   - Sets the Redis PID base directory to `/run/redis`.
   - Includes the unavailable `redisio` recipe for Redis installation and configuration.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Does not contain a verified Chef `group[redis]` resource. The Ansible migration must ensure that the `redis` group exists as an implementation prerequisite before applying directory ownership.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - If the Redis configuration exists, removes complete lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Skips the cleanup when `/etc/redis/6379.conf` does not exist.
   - Does not show a restart or reload notification for the cleanup operation.
   - Finishes by including the unavailable `redisio::enable` recipe.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Declares exactly one custom resource: `memcached_instance[memcached]`.
   - Configures memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, user `service_user`, ulimit `1024`, empty experimental options, and empty additional CLI options.
   - Passes the `threads` attribute without a concrete default because the supplied attributes do not define a numeric value.
   - Applies the `start` and `enable` actions.
   - Delegates installation, configuration-file generation, and service implementation to the unavailable custom resource provider. These behaviors are not independently verified from the supplied provider files because no provider file was supplied.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- No explicit package resources are shown.
- Exact Memcached and Redis package names are unavailable and must not be inferred from the supplied files.
- Installation is delegated to the unavailable Memcached provider and `redisio` implementation.

**Service dependencies**:

- `memcached_instance[memcached]` starts and enables the Memcached service.
- `redisio::enable` enables the Redis service.
- The exact Redis systemd service name is unavailable.
- The `redis` group must exist before `/var/log/redis` ownership is applied in Ansible.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None detected
- **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute assignment
- **Value**: `redis_secure_password_123`
- **Usage context**: Redis `requirepass` authentication for the Redis instance on port `6379`

The Ansible migration must not retain this password in a normal variable file. Store it in Ansible Vault or an AAP credential/secret integration and render it into the Redis configuration with protected permissions.

No Chef data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, API keys, or database connection strings were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- Memcached provider-managed configuration path
- Memcached log path `/var/log/memcached`

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `0.0.0.0:6379`
- Redis PID base directory: `/run/redis`
- Redis Unix socket: None specified
- Memcached Unix socket: None specified

**Templates rendered**:

- None shown or referenced in the supplied execution tree

## Pre-flight checks:

```bash
# Confirm required commands are available
command -v systemctl
command -v ss
command -v lsof
command -v nc
command -v redis-cli

# Confirm the redis group exists before applying log-directory ownership
getent group redis
```

### Memcached instance: `memcached`

```bash
# Verify the custom-resource service
systemctl status memcached
systemctl is-enabled memcached

# Verify the process
ps aux | grep '[m]emcached'

# Verify TCP listening
ss -tlnp | grep ':11211'
lsof -iTCP:11211 -sTCP:LISTEN

# Verify Memcached statistics
printf "stats\r\nquit\r\n" | nc 127.0.0.1 11211

# Verify a basic set/get operation
printf "set migration_check 0 30 5\r\ncheck\r\nget migration_check\r\nquit\r\n" \
  | nc 127.0.0.1 11211

# Verify UDP binding
ss -ulnp | grep ':11211'

# Verify the configured log location
ls -ld /var/log/memcached
```

Expected results:

- The Memcached service is active and enabled.
- TCP port `11211` is listening.
- The statistics request returns `STAT` lines.
- The set/get request returns `STORED` and `check`.
- UDP port `11211` is bound when enabled by the provider.

### Redis instance: `redis-6379`

```bash
# Identify the generated Redis service unit
systemctl list-unit-files | grep -i redis
systemctl list-units --type=service | grep -i redis
ps aux | grep '[r]edis-server'

# Verify the runtime and log directories
test -d /run/redis
ls -ld /run/redis

test -d /var/log/redis
ls -ld /var/log/redis
stat -c '%U:%G %a %n' /var/log/redis

# Verify the Redis listener
ss -tlnp | grep ':6379'
lsof -iTCP:6379 -sTCP:LISTEN

# Use a protected credential source rather than embedding the password in the command
export REDISCLI_AUTH='<retrieve-from-Ansible-Vault-or-AAP-credential>'

# Verify authentication and connectivity
redis-cli -h 127.0.0.1 -p 6379 PING
redis-cli -h 127.0.0.1 -p 6379 INFO server
redis-cli -h 127.0.0.1 -p 6379 SET migration_check chef_to_ansible
redis-cli -h 127.0.0.1 -p 6379 GET migration_check

# Verify the generated configuration
test -f /etc/redis/6379.conf
grep -nE '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Verify Redis logs
journalctl --no-pager -n 100 | grep -i redis
find /var/log/redis -maxdepth 1 -type f -print
```

Expected results:

- The Redis service is active and enabled.
- Redis listens on port `6379`.
- Authenticated `PING` returns `PONG`.
- The set operation returns `OK`.
- The get operation returns `chef_to_ansible`.
- `/etc/redis/6379.conf` exists.
- The following directives are absent after cleanup:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

### Ownership and configuration checks

```bash
# Confirm Redis ownership and mode
stat -c '%U:%G %a %n' /var/log/redis

# Confirm Redis configuration ownership and permissions
ls -l /etc/redis/6379.conf

# Confirm the Redis runtime directory
ls -ld /run/redis

# Confirm the unwanted directives are absent
! grep -qE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
```

The migration is complete only when the `memcached` instance is reachable on TCP and UDP port `11211`, the `redis-6379` instance accepts authenticated connections on port `6379`, `/var/log/redis` has the expected ownership and mode, and all five unwanted Redis directives have been removed from `/etc/redis/6379.conf`.