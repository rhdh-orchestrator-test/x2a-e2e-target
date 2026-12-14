---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two cache services: the Memcached instance named `memcached` on TCP/UDP port `11211`, and one Redis instance on port `6379`. Memcached is installed and managed through the `memcached` dependency and its `memcached_instance` custom resource. Redis is configured through the `redisio` dependency, but the reachable `redisio` recipes are unavailable in this repository snapshot. The wrapper creates `/var/log/redis`, removes selected replication directives from `/etc/redis/6379.conf`, and invokes `redisio::enable`. Redis authentication must be migrated from the Chef recipe assignment to Ansible Vault or another approved secret backend without exposing the secret value.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Package: `memcached`
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; unresolved in the supplied attributes
    - Listen address: `0.0.0.0`
    - Ulimit: `1024`
    - Experimental options: empty list
    - Extra CLI options: empty list
    - Log directory: `/var/log/memcached`
    - Runtime directory: `/var/run/memcached`
    - Service account and group: resolved from `service_user` and `service_group`; exact values are not defined in the supplied files
    - Service behavior: started immediately and enabled at boot

- **redis_6379**: Redis server configured through `node['redisio']['servers']`
  - Location/Path: `/etc/redis/6379.conf`, `/var/log/redis`, `/run/redis`
  - Port/Socket: TCP port `6379`; no Unix socket specified
  - Key Config:
    - Redis port: `6379`
    - Base PID directory: `/run/redis`
    - Authentication: password authentication enabled; the secret must be supplied through Ansible Vault or an approved secret backend
    - Log directory: `/var/log/redis`
    - Log directory owner/group: `redis:redis`
    - Log directory mode: `0755`
    - Service account dependency: the `redis` account must exist before creating `/var/log/redis`
    - Service behavior: enabled through `redisio::enable`; the implementation is unavailable in the repository snapshot
    - Bind address: not specified in the reachable files

## File Structure

**MANDATORY: Preserve this section from the original plan.**

### Recipes

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

### Providers

```text
```

No provider file is included in the supplied reachable-file listing. The Memcached custom resource provider is unavailable for direct inspection.

### Templates

```text
```

No templates are rendered by the reachable files.

### Attributes

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

### Files

```text
```

No static file is deployed by `cookbook_file` or `remote_file`.

### Data Bags

No data bag is referenced by the reachable `cache` execution flow. The repository catalog contains `nginx_secrets/site` and `nginx_sites/*`, but those entries are unrelated to this cookbook and must not be migrated as cache credentials.

## Module Explanation

The cookbook performs operations in this order:

1. **`memcached` dependency** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - The wrapper includes the `memcached` recipe.
   - The dependency invokes `memcached_instance 'memcached'`.
   - Installs the `memcached` package without a pinned version because `node['memcached']['version']` defaults to `nil`.
   - Creates the system group represented by `service_group`, unless the service user already resolves through `getent passwd`.
   - Creates and locks the system user represented by `service_user`, with `manage_home: false`, home `/nonexistent`, comment `Memcached`, shell `/bin/false`, and group `service_group`.
   - Creates `/var/log/memcached` with mode `0755`, owned by `service_user:service_group`.
   - Creates `/var/run/memcached` with mode `0755`, owned by `service_user:service_group`.
   - Starts and enables the `memcached` instance.
   - Configures memory `64` MB, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ulimit `1024`, empty experimental options, and empty extra CLI options.
   - Passes the unresolved value of `node['memcached']['threads']` to the custom resource.
   - The provider implementation is not present, so the exact generated configuration path and service-unit implementation cannot be recovered.
   - Resources: one package, one group, one user, two directories, and one `memcached_instance` custom resource.

2. **Redis server collection and base PID directory** (`cookbooks/cache/recipes/default.rb`):
   - Sets `node.default['redisio']['servers']` to one Redis server definition.
   - Defines the Redis instance as `redis_6379` with port `6379`.
   - Enables Redis password authentication without reproducing the secret value.
   - Sets `replicaservestaledata` to `nil`.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - The Ansible role must represent this as one explicitly named Redis instance rather than an unnamed collection item.

3. **Redis installation and configuration dependency** (`redisio` recipe; source unavailable):
   - The execution tree includes `redisio`, but its recipe file is not present.
   - The exact Redis package name and version are unresolved.
   - The exact Redis service unit name is unresolved.
   - The Redis configuration template or generated configuration path is unresolved.
   - Redis user and group creation, data directory, restart behavior, provider resources, and exact start/enable behavior are unresolved.
   - The migration must separately implement Redis installation and configuration while preserving port `6379`, password authentication, and base PID directory `/run/redis`.
   - The Redis service account must exist before `/var/log/redis` is created.

4. **Redis log directory** (`cookbooks/cache/recipes/default.rb`):
   - Creates `/var/log/redis` recursively.
   - Sets owner `redis`, group `redis`, and mode `0755`.
   - The Ansible role must ensure the `redis` service account exists before this task when the target package does not create it.

5. **Redis configuration cleanup** (`cookbooks/cache/recipes/default.rb`, `ruby_block[fix_redis_config]`):
   - Operates on `/etc/redis/6379.conf`.
   - Reads and rewrites the file only when it exists.
   - Removes lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - The Ansible implementation should use `ansible.builtin.replace` or a managed template.
   - The task should not fail solely because `/etc/redis/6379.conf` does not exist.
   - No explicit Chef restart or reload notification is attached to this resource. Ansible should restart Redis only when required by the selected configuration-management implementation and only when the file changes.

6. **Redis enable recipe** (`redisio::enable`; source unavailable):
   - The execution tree includes `redisio::enable`, but its recipe file is not present.
   - The Ansible role must explicitly enable and start the `redis_6379` Redis service.
   - The exact Chef service resource name and implementation cannot be determined from the supplied files.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, with no version constraint

**System package dependencies**:
- `memcached` — exact package visible in the reachable source
- Redis package — unresolved because the `redisio` implementation is unavailable; resolve from the target platform and selected Ansible Redis implementation

**Service dependencies**:
- Memcached service for instance `memcached`
- Redis service for instance `redis_6379`
- Redis service account and group before creating `/var/log/redis`
- Supported platforms declared by cookbook metadata: Ubuntu `>= 18.04` and CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Internal Chef cookbook configuration; no external secret provider or lookup mechanism detected
  - **URL**: None detected
  - **Path**: `cookbooks/cache/recipes/default.rb`

### Redis Authentication Password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `node['redisio']['servers'][0]['port']` → `6379`
  - Redis password field: `node['redisio']['servers'][0]['requirepass']`
  - Redis PID directory: `node.default['redisio']['base_piddir']` → `/run/redis`
- **Source provider**: Internal Chef cookbook configuration; the value is assigned directly in the recipe, with no external secret provider, lookup, data bag, Chef Vault, CyberArk, Conjur, or environment-variable retrieval mechanism detected.
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb`: defines the Redis server collection, port, PID directory, and password field.
  - The unavailable `redisio` recipe is expected to consume the collection; its exact consumer path is unresolved.
- **Current storage**: Hardcoded Chef recipe assignment.
- **Usage context**: Redis client authentication for the `redis_6379` instance on port `6379`.
- **Secret origin**: Supplied by the Chef recipe as a hardcoded value; no external retrieval or local generation is present.
- **Ansible migration**:
  - Store the password in Ansible Vault, an AAP credential, or an approved secret-management backend.
  - Do not place the secret in `defaults/main.yml`, plaintext inventory, task files, shell history, or generated logs.
  - Render or pass the password to Redis using restrictive permissions and the selected Redis implementation’s supported mechanism.
  - Do not expose the password during validation commands or diagnostics.

### Unrelated Data Bag Findings

The catalog contains `nginx_secrets/site`, `nginx_sites/ci.cluster.local`, `nginx_sites/status.cluster.local`, and `nginx_sites/test.cluster.local`. None is referenced by the reachable `cache` execution flow, so these entries must not be included in the cache migration.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/var/log/memcached`
- `/var/run/memcached`
- `/var/log/redis`
- `/etc/redis/6379.conf`
- `/run/redis`
- The selected Ansible Memcached configuration path
- The selected Ansible Redis configuration path

**Service endpoints to check**:
- `memcached`: TCP `0.0.0.0:11211`
- `memcached`: UDP `0.0.0.0:11211`
- `redis_6379`: TCP port `6379`
- `redis_6379`: no Unix socket specified
- `redis_6379`: bind address unresolved

**Templates rendered**:
- Chef templates: 0
- Ansible templates: implementation-dependent; verify the selected Redis and Memcached configuration templates after migration

## Pre-flight checks

```bash
# Confirm the target platform is supported.
. /etc/os-release
printf '%s\n' "$PRETTY_NAME"

# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Verify Memcached effective settings.
ps -ef | grep '[m]emcached'
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
# Confirm the effective configuration contains:
# - listen address 0.0.0.0
# - TCP port 11211
# - UDP port 11211
# - maximum connections 1024
# - memory 64 MB
# - maximum object size 1m
# - ulimit 1024

# Verify Memcached directories and ownership.
stat -c '%A %U:%G %n' /var/log/memcached
stat -c '%A %U:%G %n' /var/run/memcached

# Redis instance: redis_6379
# Replace the service-name variable with the service selected by the Ansible implementation.
REDIS_SERVICE_NAME='<selected-redis-service-name>'
systemctl status "$REDIS_SERVICE_NAME"
systemctl is-enabled "$REDIS_SERVICE_NAME"
systemctl is-active "$REDIS_SERVICE_NAME"
ss -ltnp | grep ':6379'

# Verify Redis authentication without displaying or embedding the secret.
# Supply REDISCLI_AUTH through a protected Vault/AAP mechanism.
test -n "${REDISCLI_AUTH:-}" || {
  printf '%s\n' 'Redis authentication input is not supplied through the protected mechanism.' >&2
  exit 1
}
redis-cli -h 127.0.0.1 -p 6379 PING
unset REDISCLI_AUTH

# Verify Redis configuration and removed directives without printing secret values.
grep -qE '^port[[:space:]]+6379([[:space:]]|$)' /etc/redis/6379.conf
grep -qE '^[[:space:]]*requirepass([[:space:]]|$)' /etc/redis/6379.conf
! grep -qE '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)([[:space:]]|$)' /etc/redis/6379.conf

# Verify Redis directories and configuration file.
stat -c '%A %U:%G %n' /var/log/redis
stat -c '%A %U:%G %n' /etc/redis/6379.conf
ls -ld /run/redis

# Review Redis logs without printing configuration secrets.
journalctl -u "$REDIS_SERVICE_NAME" --no-pager -n 100

# Verify all required endpoints.
ss -ltnp | grep -E ':(6379|11211)\b'
ss -lunp | grep ':11211'
```

Expected results:

- The `memcached` service is active and enabled.
- The `memcached` instance listens on TCP and UDP port `11211`.
- Memcached uses listen address `0.0.0.0`, memory `64` MB, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
- `/var/log/memcached` and `/var/run/memcached` exist with mode `0755` and the configured Memcached ownership.
- The `redis_6379` service is active and enabled under the selected Redis service name.
- Redis listens on TCP port `6379`.
- Authenticated Redis connectivity returns `PONG` without exposing the password.
- `/var/log/redis` exists with mode `0755` and ownership `redis:redis`.
- `/run/redis` exists when required by the selected Redis implementation.
- `/etc/redis/6379.conf` exists before the cleanup task runs.
- Redis configuration contains port `6379`, enables password authentication without exposing its value, and does not contain the five removed directives.
- Redis logs show successful startup without configuration, listener, or authentication errors.