---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` and one Redis instance identified as `redis` on port `6379`. The analyzed Memcached attributes confirm 64 MB memory, TCP/UDP port `11211`, wildcard binding, 1,024 maximum connections, 1 MB maximum object size, `1024` ulimit, and empty experimental and extra option lists. The reachable execution tree does not contain the `memcached_instance` provider or the `redisio` and `redisio::enable` recipes. Redis settings such as authentication, `/run/redis`, `/var/log/redis`, `/etc/redis/6379.conf`, and cleanup directives are reported by the source plan but require source-level verification before implementation. The Ansible migration must explicitly replace the unavailable dependency behavior.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service managed by the `memcached_instance[memcached]` custom resource
  - Location/Path: Platform-specific Memcached configuration path; not exposed by the reachable files
  - Port/Socket: TCP `11211`, UDP `11211`, listening on `0.0.0.0`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Ulimit: `1024`
    - Experimental options: empty
    - Extra CLI options: empty
    - Threads: sourced from `node['memcached']['threads']`; no analyzed default is available
    - User: reported as `service_user`, but requires source-level verification
    - Actions: reported as start and enable; verify against the custom resource source

- **`redis`**: Redis server collection item reported at port `6379`
  - Location/Path: Reported configuration path `/etc/redis/6379.conf`; requires source-level verification
  - Port/Socket: TCP `6379`; no Unix socket is reported, but this is unverified
  - Key Config:
    - Password authentication is reported as enabled; the literal value is intentionally omitted and requires source-level verification
    - PID directory: reported as `/run/redis`; requires source-level verification
    - Log directory: reported as `/var/log/redis`; ownership and mode require source-level verification
    - Replication-related cleanup is reported for `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`
    - Redis installation and enablement must replace the missing `redisio` and `redisio::enable` recipes

The Redis server collection contains one configured item: the reported Redis server definition with port `6379`. The port and associated Redis settings must be confirmed from `cookbooks/cache/recipes/default.rb` before deployment.

## File Structure

Only files present in the supplied directory listing and reachable execution flow are included.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is listed in the supplied execution tree. The `memcached_instance` custom resource is used, but its provider implementation is not available among the reachable files.

**Templates:**
```text
```

No templates are listed in the supplied execution tree. This absence is not independently verified by the structured summary.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are listed in the supplied execution tree. This absence is not independently verified by the structured summary.

The following files are intentionally excluded because they are not referenced by the reachable `cache` execution flow:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached recipe.
   - Assigns the Redis server collection, reportedly containing one Redis item on port `6379`.
   - Assigns the Redis base PID directory, reportedly `/run/redis`.
   - Includes the missing `redisio` installation/configuration recipe.
   - Creates the reported Redis log directory `/var/log/redis`.
   - Runs `ruby_block[fix_redis_config]`.
   - Includes the missing `redisio::enable` recipe.
   - Reported Redis authentication configuration uses `node['redisio']['servers'][0]['requirepass']`; the source-level assignment and literal value are not reproduced.

   **Redis attribute assignments reported by the source plan:**
   - `node['redisio']['servers']`: one item with port `6379`
   - `node['redisio']['servers'][0]['requirepass']`: sensitive authentication value, omitted
   - `node['redisio']['servers'][0]['replicaservestaledata']`: `nil`
   - `node['redisio']['base_piddir']`: `/run/redis`

   **Redis log directory reported by the source plan:**
   - Path: `/var/log/redis`
   - Owner: `redis`
   - Group: `redis`
   - Mode: `0755`
   - Recursive creation: enabled
   - These properties require source-level verification.

   **`ruby_block[fix_redis_config]` reported behavior:**
   - Checks whether `/etc/redis/6379.conf` exists.
   - If present, reads the file and removes lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified content back.
   - Does not declare a service restart or reload notification.
   - The path and cleanup behavior require source-level verification.
   - The Ansible equivalent must tolerate an absent configuration file.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource: `memcached_instance[memcached]`.
   - Applies analyzed attribute values:
     - Memory: `64` MB
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - Maximum object size: `1m`
     - Ulimit: `1024`
     - Experimental options: empty list
     - Extra CLI options: empty list
   - Uses `node['memcached']['threads']`; no default value is present in the analyzed attribute file.
   - The resource-level user, actions, and remaining properties require verification from the unavailable provider/resource analysis.
   - The Ansible implementation must install the platform-appropriate Memcached package, manage the platform-specific configuration, and start and enable the service.

3. **`redisio`** (dependency recipe unavailable; expected path not present in the supplied file structure):
   - The top-level recipe includes `redisio`, but its implementation is missing.
   - The Ansible replacement must install the platform-appropriate Redis package.
   - Create or use the `redis` service account as required by the target platform.
   - Configure the reported Redis instance on port `6379` only after source verification.
   - Implement the reported authentication, PID, log directory, configuration path, and cleanup behavior only after source verification.
   - Manage the Redis service without inferring an unavailable Chef service resource or exact service unit name.

4. **`redisio::enable`** (dependency recipe unavailable; expected path not present in the supplied file structure):
   - The top-level recipe attempts to include this recipe after the Redis log directory and cleanup block.
   - The Ansible replacement must enable and start the target Redis service.
   - The exact package and service unit names must be selected for the target operating system.

No `.each` loops are present in the supplied reachable execution flow. The Redis server collection is represented as one reported item with port `6379`.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- A platform-appropriate package providing Memcached; exact package name is not exposed by the reachable files
- A platform-appropriate package providing Redis; exact package name is not exposed by the reachable files

No exact package names may be claimed from the missing dependency recipes.

**Service dependencies**:
- Memcached must be enabled and started.
- Redis must be enabled and started as the replacement for the missing `redisio::enable` behavior.

**Supported platforms declared by metadata**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

The metadata support and dependency constraints require confirmation from the source metadata because they are not present in the supplied file listing.

## Credentials

**Detection Summary**: 1 reported credential in 1 source file; detection requires source-level verification.

**Source**:
  - **Provider**: None detected in the reachable execution flow. The `memcached_instance` provider implementation is unavailable.
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`

### Redis Authentication Password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node['redisio']['servers']`
  - Redis port: `node['redisio']['servers'][0]['port']`
  - Redis password field: `node['redisio']['servers'][0]['requirepass']`
  - Redis configuration path used by the reported cleanup block: `/etc/redis/6379.conf`
- **Source file(s)**:
  - Defined or assigned in: `cookbooks/cache/recipes/default.rb`
  - Consumed by: the Redis configuration generated by the missing `redisio` dependency
- **Current storage**: Reported as hardcoded in the Chef recipe; the assignment requires source-level verification
- **Secret origin**: Supplied by the Chef recipe if the reported assignment is confirmed; it is not reported as externally retrieved or locally generated
- **Usage context**: Redis client authentication for the reported Redis instance listening on port `6379`
- **Migration guidance**: Store the value in Ansible Vault or an AAP-managed secret. Do not reproduce it in inventory, normal variables, generated documentation, source control, shell commands, or examples.

### Secret-store Integrations

No references were detected in the reachable execution flow to:

- Chef encrypted data bags
- `data_bag_item`
- `Chef::EncryptedDataBagItem`
- Chef Vault
- CyberArk
- Conjur
- HashiCorp Vault
- AWS Secrets Manager
- Environment-variable secrets in templates
- TLS certificates or private keys

The unrelated `data_bags/nginx_secrets/site.json` file is not used by the reachable `cache` execution flow.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- Platform-specific Memcached configuration file
- `/etc/redis/6379.conf`, if confirmed by source verification
- `/run/redis`, if confirmed by source verification
- `/var/log/redis`, if confirmed by source verification

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `6379`, if confirmed by source verification
- Redis Unix socket: none reported; absence is unverified

**Templates rendered**:
- None listed in the supplied file structure; template absence requires verification

**Configuration transformations to verify**:
- Memcached uses 64 MB memory.
- Memcached uses TCP and UDP port `11211`.
- Memcached binds to `0.0.0.0`.
- Memcached allows `1024` maximum connections.
- Memcached uses `1m` maximum object size and `1024` ulimit.
- Redis authentication is enabled, if confirmed by source verification.
- Redis cleanup directives are absent from `/etc/redis/6379.conf`, if the reported cleanup behavior is confirmed.
- Redis PID and log directory settings match the verified source configuration.

## Pre-flight checks

```bash
# Confirm the target operating system before selecting package and service names.
. /etc/os-release
printf '%s\n' "$PRETTY_NAME"

# Confirm the migrated files exist.
test -f /etc/redis/6379.conf
test -d /run/redis
test -d /var/log/redis

# Confirm Memcached service status.
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Confirm Memcached TCP listening for instance memcached.
ss -ltnp | grep ':11211'

# Confirm Memcached UDP listening for instance memcached.
ss -lunp | grep ':11211'

# Confirm Memcached connectivity for instance memcached.
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Verify Memcached configuration for instance memcached.
# Confirm memory 64 MB, TCP/UDP port 11211, bind 0.0.0.0,
# maximum connections 1024, maximum object size 1m, and ulimit 1024.
```

```bash
# Confirm Redis service status for instance redis.
# Replace redis with the verified distribution-specific unit name if required.
systemctl status redis
systemctl is-enabled redis
systemctl is-active redis

# Confirm Redis TCP listening for instance redis.
ss -ltnp | grep ':6379'

# Verify authenticated Redis access without placing the secret in shell history.
redis-cli -p 6379 -a "$REDIS_PASSWORD" PING

# Verify unauthenticated access is rejected for instance redis.
redis-cli -p 6379 PING

# Verify Redis configuration cleanup if the source behavior is confirmed.
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Verify Redis runtime and log directories if the reported paths are confirmed.
ls -ld /run/redis
ls -ld /var/log/redis
stat -c '%U:%G %a %n' /var/log/redis

# Review Redis logs for instance redis.
journalctl -u redis --no-pager -n 100

# Verify Redis runtime configuration without exposing credentials.
redis-cli -p 6379 -a "$REDIS_PASSWORD" INFO server
redis-cli -p 6379 -a "$REDIS_PASSWORD" CONFIG GET port
```

Expected results:

- Instance `memcached` is enabled, active, and listening on TCP and UDP port `11211`.
- Memcached responds to a local version request.
- Instance `redis` is enabled, active, and listening on TCP port `6379`, if the reported Redis configuration is confirmed.
- Authenticated Redis commands succeed without exposing the password.
- Unauthenticated Redis access is rejected when authentication is enabled.
- The reported replication-related directives are absent when cleanup behavior is confirmed.
- `/var/log/redis` has verified ownership and mode from the source configuration.
- Redis reports port `6379` when that port is confirmed by source verification.