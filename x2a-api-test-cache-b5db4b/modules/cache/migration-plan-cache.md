---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache instances: the Memcached instance named `memcached` and one Redis server on port `6379`. Memcached is started and enabled through the `memcached_instance` custom resource. Redis is configured with a password stored directly in the Chef recipe, uses `/run/redis` for its PID directory, creates `/var/log/redis`, and removes five replication-related directive classes from `/etc/redis/6379.conf`. The RedisIO recipes and Memcached provider implementation are unavailable in the supplied execution tree, so package names, service unit names, and some implementation details must be resolved separately. Redis enablement is intended through the missing `redisio::enable` recipe but cannot be confirmed from the supplied files.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Memory: `64` MB
  - Location/Path: Platform-specific Memcached configuration path; not available from the supplied provider
  - TCP Port: `11211`
  - UDP Port: `11211`
  - Listen address: `0.0.0.0`
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Threads: No explicit default is defined in the supplied attributes file
  - Experimental options: Empty list
  - Extra CLI options: Empty list
  - Ulimit: `1024`
  - Version: `nil`; no explicit version is selected
  - Service account: `service_user`, as supplied to the custom resource
  - Actions: Start and enable

- **Redis server on port `6379`**: Redis cache service
  - Location/Path: `/etc/redis/6379.conf`
  - Port: `6379`
  - PID directory: `/run/redis`
  - Log directory: `/var/log/redis`
  - Log directory owner: `redis`
  - Log directory group: `redis`
  - Log directory mode: `0755`
  - Log directory creation: Recursive
  - Authentication: Password required; the source password is hardcoded in the Chef recipe and must be migrated to Ansible Vault or an approved AAP credential
  - Configuration changes: Removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` directives when the configuration file exists
  - Service enablement: Intended through the unavailable `redisio::enable` recipe; exact service name and implementation are unverified

The detailed values above are source-level details from the supplied migration plan and attribute analysis. The execution summary does not independently verify every resource property because the RedisIO recipes and Memcached provider are unavailable.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

Only files used by the supplied reachable execution flow are listed below. The RedisIO recipe files referenced by the cookbook were reported as unavailable and therefore are not listed as executable files.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file was supplied in the reachable execution tree. The `memcached_instance` custom resource is used, but its provider implementation is not available in the listed files.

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

No static file is deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bag is referenced by the reachable execution flow. The repository catalog contains `nginx_secrets/site` and `nginx_sites` items, but they are unrelated to this cookbook and must not be migrated as cache credentials or configuration.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the `memcached` recipe.
   - Assigns one Redis server definition for the Redis server on port `6379`.
   - Assigns the Redis PID directory as `/run/redis`.
   - Includes the unavailable `redisio` recipe. Its package installation, configuration generation, PID handling, and service implementation must be reproduced explicitly in Ansible.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes the `fix_redis_config` Ruby block against `/etc/redis/6379.conf`.
   - Includes the unavailable `redisio::enable` recipe. Redis service enablement is intended but cannot be confirmed from the supplied recipe files.

   **Redis server iteration**:
   - Iterates once for the Redis server on port `6379`.
   - Configures port `6379`.
   - Configures a password through `requirepass`; the plaintext value is redacted from this migration plan.
   - Sets `replicaservestaledata` to `nil`.

   **`fix_redis_config` behavior**:
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the complete file when present.
   - Removes lines matching:
     - `^replica-serve-stale-data.*$`
     - `^replica-read-only.*$`
     - `^repl-ping-replica-period.*$`
     - `^client-output-buffer-limit.*$`
     - `^replica-priority.*$`
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - The Ansible implementation must preserve the conditional behavior and should use `ansible.builtin.replace` or a controlled template. Redis should be notified only when content changes.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates the custom resource `memcached_instance['memcached']`.
   - Passes the following values:
     - Memory: `64`
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - Service user: `service_user`
     - Maximum object size: `1m`
     - Threads: No explicit default in the supplied attributes file
     - Experimental options: `[]`
     - Extra CLI options: `[]`
     - Ulimit: `1024`
     - Actions: `[:start, :enable]`
   - The provider implementation is unavailable. The Ansible role must reproduce the observable behavior by installing Memcached, applying the listed settings, and starting and enabling the service.
   - The exact Memcached package, configuration file, and service unit names must be verified for the target operating system.

3. **Memcached default attributes** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`):
   - Defines Memcached version as `nil`.
   - Defines memory as `64`.
   - Defines TCP and UDP ports as `11211`.
   - Defines the listen address as `0.0.0.0`.
   - Defines maximum connections as `1024`.
   - Defines maximum object size as `1m`.
   - Defines experimental options and extra CLI options as empty lists.
   - Defines ulimit as `1024`.
   - Defines `logfilepath` as `/var/log/memcached`.
   - The `logfilepath` attribute is not passed explicitly by the reachable recipe and should not be managed unless required by the selected Memcached package implementation.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- Memcached package: exact package name is unavailable because the custom resource provider is missing; verify the platform-specific package for Ubuntu `>= 18.04` and CentOS `>= 7.0`.
- Redis package: exact package name is unavailable because the RedisIO recipes are missing; verify the platform-specific package before implementation.
- No package dependency is established for `sysctl`, `systemd`, or directory names.

**Service dependencies**:
- Memcached service for instance `memcached`: exact unit name is provider-dependent and must be verified.
- Redis service for instance `6379`: exact unit name is RedisIO/platform-dependent and must be verified.
- The `redis` user and group must exist before applying ownership to `/var/log/redis`; their creation cannot be attributed to an analyzed Chef resource.
- Redis service startup must occur after `/etc/redis/6379.conf` and `/run/redis` are configured.

**Supported platforms declared by metadata**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
- **Provider**: Hardcoded in the Chef recipe; no Vault, CyberArk, AWS Secrets Manager, or data bag lookup is used by the reachable cache execution flow.
- **URL**: None detected.
- **Path**: None detected.
- **Data bags**: None referenced by this cookbook.

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded plaintext in a Chef recipe
- **Usage context**: Redis `requirepass` authentication for the Redis server on port `6379`
- **Ansible migration**: Store the password in Ansible Vault, an AAP credential, or another approved secret store. Reference it from the Redis configuration without displaying it in task output, logs, shell history, or migration documentation.

No TLS certificate, private key, database connection string, API token, environment-variable secret, Chef Vault lookup, encrypted data bag lookup, or CyberArk/Conjur integration was detected in the reachable execution flow.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- The platform-specific Memcached configuration file for instance `memcached`
- `/var/log/memcached`, only if created or required by the selected Memcached package

**Service endpoints to check**:
- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis server on port `6379`: TCP port `6379`
- Unix sockets: None configured by the supplied cookbook

**Templates rendered**:
- Chef templates: 0
- Supplied Chef recipe flow renders no templates.
- Any Ansible Redis or Memcached templates introduced during migration must be tracked separately and verified.

**Configuration transformations**:
- `/etc/redis/6379.conf` is modified by removing lines beginning with:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

## Pre-flight checks:

```bash
# Confirm the target platform and package manager.
. /etc/os-release
printf '%s %s\n' "$ID" "$VERSION_ID"

# Verify required service accounts and groups before creating Redis-owned paths.
getent group redis
getent passwd redis

# Verify that required ports are available before service startup.
ss -ltnup | grep -E ':(11211|6379)\b' || true

# Verify the Redis configuration path.
test -f /etc/redis/6379.conf || true
```

### Memcached instance `memcached`

```bash
# Verify the platform-specific Memcached unit name before running these checks.
systemctl status memcached

# Confirm Memcached is enabled and running.
systemctl is-enabled memcached
systemctl is-active memcached

# Confirm Memcached is listening on TCP port 11211.
ss -ltnp | grep ':11211'

# Confirm Memcached is listening on UDP port 11211.
ss -lunp | grep ':11211'

# Query Memcached statistics over TCP.
printf "stats\r\nquit\r\n" | nc 127.0.0.1 11211

# Confirm the configured memory and connection limits.
printf "stats settings\r\nquit\r\n" | nc 127.0.0.1 11211 | grep -E 'maxbytes|maxconns'

# Confirm Memcached responds to a set/get operation.
printf "set migration_check 0 60 5\r\nready\r\nget migration_check\r\nquit\r\n" \
  | nc 127.0.0.1 11211

# Expected result includes:
# VALUE migration_check 0 5
# ready
```

Expected Memcached state:
- Instance `memcached` is enabled and running.
- It listens on TCP and UDP port `11211`.
- The maximum connection setting is `1024`.
- The service accepts the configured cache operations.

### Redis server on port `6379`

```bash
# Verify the platform-specific Redis unit name before running these checks.
systemctl status redis || true
systemctl status redis-server || true

# Confirm the Redis PID directory.
ls -ld /run/redis

# Confirm the Redis log directory and ownership.
ls -ld /var/log/redis
stat -c '%U:%G %a %n' /var/log/redis

# Confirm Redis is enabled and active using the verified unit name.
systemctl is-enabled <verified-redis-unit>
systemctl is-active <verified-redis-unit>

# Confirm Redis is listening on TCP port 6379.
ss -ltnp | grep ':6379'

# Set REDIS_PASSWORD from Ansible Vault or the approved AAP secret.
redis-cli -p 6379 -a "$REDIS_PASSWORD" --no-auth-warning PING

# Expected result:
# PONG

# Confirm Redis server information.
redis-cli -p 6379 -a "$REDIS_PASSWORD" --no-auth-warning INFO server

# Confirm Redis authentication is required.
redis-cli -p 6379 PING

# Expected result should indicate that authentication is required,
# rather than returning an unauthenticated PONG.

# Verify the configured Redis port.
grep -E '^[[:space:]]*port[[:space:]]+6379' /etc/redis/6379.conf

# Verify that a password is configured without printing its value.
grep -Eq '^[[:space:]]*requirepass[[:space:]]+[^[:space:]]+' /etc/redis/6379.conf

# Verify removed replication directives are absent.
! grep -Eq '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Check Redis memory and replication information.
redis-cli -p 6379 -a "$REDIS_PASSWORD" --no-auth-warning INFO memory
redis-cli -p 6379 -a "$REDIS_PASSWORD" --no-auth-warning INFO replication
```

Expected Redis state:
- The Redis server on port `6379` is enabled and running using the verified platform-specific unit.
- It listens on TCP port `6379`.
- Authentication is required.
- `/run/redis` exists.
- `/var/log/redis` exists with owner `redis`, group `redis`, and mode `0755`.
- `/etc/redis/6379.conf` exists and does not contain the five removed directive classes.

### Logs and process verification

```bash
# Inspect Redis logs using the verified unit name.
journalctl -u <verified-redis-unit> --no-pager -n 100

# Inspect Memcached logs using the verified unit name.
journalctl -u <verified-memcached-unit> --no-pager -n 100

# Inspect files created under the Redis log directory.
find /var/log/redis -maxdepth 1 -type f -ls

# Verify the Memcached process.
pgrep -a memcached

# Verify the Redis process.
pgrep -a redis-server

# Verify both named service endpoints.
ss -ltnup | grep -E ':(11211|6379)\b'
```

Do not include unrelated `nginx_secrets` or `nginx_sites` data bag content in the cache migration.