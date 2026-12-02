---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two cache instances: Memcached named `memcached` and Redis on port `6379`. The Memcached dependency creates and enables a Memcached instance with TCP and UDP port `11211`. The main recipe assigns Redis settings, includes the unavailable `redisio` and `redisio::enable` dependencies, creates `/var/log/redis`, removes selected replication directives from `/etc/redis/6379.conf`, and enables Redis. Redis package names, service names, provider paths, and templates must be confirmed from the selected Ansible role or collection because the Redis dependency implementation is not present in the supplied execution tree. The hardcoded Redis password must be migrated to Ansible Vault or an approved secret store.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Location/Path: Provider-managed configuration path; not specified by the supplied cookbook files
  - Port/Socket: TCP `11211`; UDP `11211`; listen address `0.0.0.0`
  - Key Config: Memory `64`; maximum connections `1024`; maximum object size `1m`; threads from `node['memcached']['threads']`, whose value is not present in the supplied attributes file; user `service_user`; ulimit `1024`; experimental options and additional CLI options are empty; actions are `start` and `enable`
  - Implementation: The `memcached_instance[memcached]` custom resource owns configuration and service lifecycle. Its provider is not included in the supplied execution tree.

- **Redis on port `6379`**: Password-protected Redis cache service
  - Location/Path: `/etc/redis/6379.conf`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: Password authentication enabled through `requirepass`; password is `redis_secure_password_123` in the Chef recipe and must be vaulted during migration; PID directory `/run/redis`; log directory `/var/log/redis`, owner `redis`, group `redis`, mode `0755`
  - Configuration cleanup: Remove complete lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`
  - Service behavior: Configure, enable, and start Redis through the selected Ansible Redis implementation

No `.each` loops or collection iterations are present. The Redis server collection contains one explicitly configured server definition for port `6379`.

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

No provider file path was supplied for `memcached_instance[memcached]`. Identify the implementation from the installed Memcached Ansible collection or role during migration. No Redis provider path was supplied.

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

No static files are deployed by `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached`, resolving to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server definition to `node['redisio']['servers']`:
     - Port `6379`
     - Password `redis_secure_password_123`
     - `replicaservestaledata` set to `nil`
   - Sets the Redis base PID directory to `/run/redis`.
   - Includes `redisio`. The `redisio` recipe file is unavailable in the supplied execution tree, so package names, service resources, templates, and exact provider behavior must be confirmed from the selected Ansible Redis role or collection.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`. These properties are recipe-derived requirements and should be verified against the detailed source analysis.
   - Executes `ruby_block[fix_redis_config]`, which conditionally reads `/etc/redis/6379.conf`, removes complete lines beginning with the five specified directives, and writes the modified file back.
   - Includes `redisio::enable`. The recipe file is unavailable in the supplied execution tree; implement equivalent Redis enablement and startup after configuration cleanup.
   - Resources identified:
     - `directory`: `/var/log/redis`
     - `ruby_block`: `fix_redis_config`
     - `include_recipe`: `memcached`, `redisio`, `redisio::enable`
   - No `group[redis]` Chef resource is confirmed by the supplied structured execution tree. The Redis service account must exist before the log directory is created, but account creation is an inferred migration prerequisite unless independently confirmed.

2. **`default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates the custom resource `memcached_instance[memcached]`.
   - Configures memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, user `service_user`, and ulimit `1024`.
   - Uses `node['memcached']['threads']` for the thread setting; the supplied attributes file must be checked to confirm its value.
   - Uses empty experimental options and empty additional CLI options.
   - Starts and enables the `memcached` instance.
   - The custom resource provider is not included in the supplied execution tree. The Ansible implementation must install the distribution-appropriate Memcached package, manage equivalent configuration, bind TCP and UDP port `11211`, preserve `service_user` semantics where required, and start and enable the service.

3. **Redis dependency placeholders**:
   - `redisio` and `redisio::enable` are referenced by the Chef recipe but their files are unavailable.
   - The Ansible implementation must map their responsibilities to a verified Redis role or collection:
     - Install Redis using verified distribution-specific package names.
     - Configure Redis on port `6379`.
     - Set the vaulted Redis password.
     - Use `/run/redis` as the PID directory.
     - Create `/var/log/redis` with owner `redis`, group `redis`, and mode `0755`.
     - Remove the five specified configuration directives after `/etc/redis/6379.conf` exists.
     - Enable and start the Redis service.
   - Do not invent package names, service unit names, template paths, or provider paths from the unavailable Chef dependency.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint specified

**System package dependencies**:
- No exact package resources are exposed by the supplied execution tree.
- A verified Memcached package must be selected for Ubuntu `>= 18.04` and CentOS `>= 7.0`.
- A verified Redis package must be selected for Ubuntu `>= 18.04` and CentOS `>= 7.0`.
- Exact package names must be confirmed on the target distributions or by the selected Ansible role or collection before implementation.

**Service dependencies**:
- The `redis` service account must exist before `/var/log/redis` is created.
- Memcached instance `memcached` must be started and enabled.
- Redis instance on port `6379` must be configured, enabled, and started.
- Redis configuration cleanup must occur after `/etc/redis/6379.conf` is created.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
- **Provider**: Hardcoded Chef node attribute
- **URL**: None detected
- **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded as `redis_secure_password_123`
- **Usage context**: Redis `requirepass` authentication for the Redis instance listening on port `6379`
- **Migration handling**:
  - Store the password in Ansible Vault or an approved AAP credential/secret store.
  - Do not commit the plaintext password to the Ansible repository.
  - Reference the vaulted variable when rendering Redis configuration.
  - Apply restrictive permissions to generated Redis configuration files containing the password.

No Chef data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, database connection strings, or additional credential namespaces were detected.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- The Memcached configuration path selected by the verified Ansible implementation

**Service endpoints to check**:
- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance on port `6379`: TCP `:6379`
- Redis Unix socket: none specified

**Templates rendered**:
- None rendered by the supplied Chef recipes
- Any Ansible Redis or Memcached templates introduced during migration must be documented and verified with their render counts

**Configuration transformations**:

Remove these complete directive lines from `/etc/redis/6379.conf` using an idempotent line-oriented operation:

```text
replica-serve-stale-data
replica-read-only
repl-ping-replica-period
client-output-buffer-limit
replica-priority
```

## Pre-flight checks

```bash
# Confirm supported operating system and package manager
. /etc/os-release
printf '%s %s\n' "$ID" "$VERSION_ID"

# Confirm the Redis service account exists before creating its log directory
getent passwd redis

# Confirm the Memcached service unit name
systemctl list-unit-files | grep -E '^memcached([^[:alnum:]_.-]|$)'

# Confirm the Redis service unit name
systemctl list-unit-files | grep -E '^(redis-server|redis)([^[:alnum:]_.-]|$)'
```

### Memcached instance `memcached`

```bash
# Service status
systemctl status memcached

# Verify the Memcached process
pgrep -a memcached

# Verify TCP listening on port 11211
ss -tlnp | grep ':11211'

# Verify UDP listening on port 11211
ss -ulnp | grep ':11211'

# Basic Memcached protocol test
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
# Expected output includes: VERSION

# Verify service enablement
systemctl is-enabled memcached

# Inspect the effective service command and configuration
systemctl show memcached --property=ExecStart
```

### Redis instance on port `6379`

```bash
# Service status; use the verified target unit name if it differs
systemctl status redis-server

# Verify the Redis process
pgrep -a redis

# Verify Redis is listening on port 6379
ss -tlnp | grep ':6379'

# Verify the runtime PID directory
ls -ld /run/redis

# Verify the Redis log directory, owner, group, and mode
stat -c '%A %U %G %n' /var/log/redis
# Expected mode: drwxr-xr-x
# Expected owner: redis
# Expected group: redis

# Verify the Redis configuration exists
test -f /etc/redis/6379.conf

# Verify authenticated access
redis-cli -p 6379 -a '<retrieve-from-Ansible-Vault>' PING
# Expected output: PONG

# Verify unauthenticated access is rejected
redis-cli -p 6379 PING
# Expected output: NOAUTH Authentication required

# Verify port and authentication settings
grep -E '^[[:space:]]*(port|requirepass)[[:space:]]' /etc/redis/6379.conf

# Verify the five cleanup directives are absent
grep -E '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
# Expected output: no matching lines

# Verify Redis service enablement
systemctl is-enabled redis-server
# Expected output: enabled

# Inspect Redis logs
journalctl -u redis-server --no-pager -n 100

# Check Redis health
redis-cli -p 6379 -a '<retrieve-from-Ansible-Vault>' INFO server
redis-cli -p 6379 -a '<retrieve-from-Ansible-Vault>' INFO replication
```

### Shared migration checks

```bash
# Inspect Memcached logs
journalctl -u memcached --no-pager -n 100

# Check disk space for Redis logs and runtime data
df -h /var/log/redis /run/redis
```

Expected outcomes:

- Memcached instance `memcached` is running and enabled.
- Memcached instance `memcached` accepts TCP connections on port `11211`.
- Memcached instance `memcached` listens for UDP traffic on port `11211`.
- Redis on port `6379` is running and enabled.
- Redis accepts authenticated connections on TCP port `6379`.
- `/run/redis` is used as the Redis PID directory.
- `/var/log/redis` exists with owner `redis`, group `redis`, and mode `0755`.
- `/etc/redis/6379.conf` exists.
- The five specified replication-related directives are absent from `/etc/redis/6379.conf`.
- The Redis password is supplied by Ansible Vault or approved AAP secret storage rather than committed as plaintext.