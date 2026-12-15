---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures one Memcached instance named `memcached` and one Redis server configuration on port `6379`. Memcached is configured through the `memcached_instance[memcached]` custom resource with 64 MB of memory, TCP and UDP port `11211`, listen address `0.0.0.0`, and 1,024 maximum connections. Redis is source-derived as requiring authentication, using `/run/redis` and `/var/log/redis`, with cleanup of selected replication directives in `/etc/redis/6379.conf`; however, the referenced `redisio` recipes are unavailable, so the Redis package, service name, provider behavior, and generated configuration details must not be inferred.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service managed by `memcached_instance[memcached]`
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`, UDP `0.0.0.0:11211`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: no explicit attribute value supplied
    - Experimental options: empty
    - Extra CLI options: empty
    - Ulimit: `1024`
    - Service user and group: derived from the dependency cookbook’s `service_user` and `service_group`; literal names are not defined in the supplied files
    - Actions: start and enable

- **redis-6379**: Redis server configuration source-derived from `cookbooks/cache/recipes/default.rb`
  - Location/Path: `/etc/redis/6379.conf`, `/run/redis`, `/var/log/redis`
  - Port/Socket: TCP port `6379`
  - Key Config:
    - Authentication enabled through the Redis `requirepass` setting; the secret value is omitted
    - PID directory base: `/run/redis`
    - Log directory: `/var/log/redis`
    - `replicaservestaledata`: unset
    - Cleanup removes complete lines beginning with:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - The Redis settings are source-derived but cannot be independently verified from the supplied structured execution summary.
    - The Redis server collection contains exactly one item: port `6379`.

## File Structure

The following files are reachable or used by the supplied execution flow. Paths are relative to the source root.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

No provider file was supplied in the reachable file list. The `memcached_instance` custom resource is documented as a custom resource, but its provider implementation is not available in the supplied tree.

**Templates:**
```text
```

No templates are rendered.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bag is referenced by the reachable `cache` execution flow. The following repository catalog entries are not used by this cookbook:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

The supplied validation notes report 11 total analyzed files, while only the eight files and catalog entries listed above are identified by path. The remaining three analyzed files are unavailable or not identified in the supplied inventory and must not be treated as reachable cache inputs.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the `memcached` dependency.
   - Defines one Redis server entry for port `6379`.
   - Sets Redis authentication through `node.default['redisio']['servers'][0]['requirepass']`; the value is omitted.
   - Sets `redisio.base_piddir` to `/run/redis`.
   - Includes the unavailable `redisio` recipe.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled. This Redis resource is source-derived but not independently confirmed by the supplied structured summary.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Removes complete lines matching the five replication-related directive families listed in the Redis instance configuration.
   - Includes the unavailable `redisio::enable` recipe to preserve the intent that Redis is enabled.
   - Resource references reported for the entry recipe:
     - `include_recipe`: `memcached` — 1
     - `include_recipe`: `redisio` — 1
     - `directory`: `/var/log/redis` — 1
     - `ruby_block`: `fix_redis_config` — 1
     - `include_recipe`: `redisio::enable` — 1
   - The exact Redis package, service name, provider behavior, and generated template path are unavailable.
   - Iterations: the Redis server collection contains one item, **port 6379**.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the single custom resource `memcached_instance[memcached]`.
   - Configures memory from `node['memcached']['memory']` as `64`.
   - Configures TCP port from `node['memcached']['port']` as `11211`.
   - Configures UDP port from `node['memcached']['udp_port']` as `11211`.
   - Configures listen address from `node['memcached']['listen']` as `0.0.0.0`.
   - Configures maximum connections from `node['memcached']['maxconn']` as `1024`.
   - Uses the dependency cookbook’s `service_user`.
   - Configures maximum object size from `node['memcached']['max_object_size']` as `1m`.
   - Reads `node['memcached']['threads']`; no explicit value is supplied.
   - Uses empty experimental and extra option lists.
   - Configures ulimit from `node['memcached']['ulimit']` as `1024`.
   - Applies `start` and `enable` actions.
   - The custom-resource provider implementation is unavailable, so the migration must reproduce the observable configuration with explicit Ansible tasks.
   - The structured execution summary exposes the custom resource but does not independently confirm the package, user, group, or directory resources described by `_package.rb`.

3. **`memcached` package and filesystem preparation** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - This file is listed in the supplied source inventory, but its resources are not shown in the structured execution-flow summary.
   - The source-derived package resource is `package[memcached]`.
   - Installs package `memcached` without a version pin because `node['memcached']['version']` defaults to `nil`.
   - Creates the dependency cookbook’s `service_group` as a system group when the service user does not already exist.
   - Creates and locks the dependency cookbook’s `service_user` as a system user with:
     - Primary group: `service_group`
     - Home: `/nonexistent`
     - Shell: `/bin/false`
     - Comment: `Memcached`
     - No managed home directory
   - Creates `/var/log/memcached` with the service user and group and mode `0755`.
   - Creates `/var/run/memcached` with the service user and group and mode `0755`.
   - These package, account, and filesystem details are source-derived from the listed `_package.rb` path but are not independently confirmed by the supplied structured execution summary.
   - Iterations: none.

## Attributes

The reachable attribute file is:

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

Relevant defaults:

| Attribute | Value |
|---|---:|
| `memcached.version` | `nil` |
| `memcached.memory` | `64` |
| `memcached.port` | `11211` |
| `memcached.udp_port` | `11211` |
| `memcached.listen` | `0.0.0.0` |
| `memcached.maxconn` | `1024` |
| `memcached.max_object_size` | `1m` |
| `memcached.experimental_options` | `[]` |
| `memcached.extra_cli_options` | `[]` |
| `memcached.ulimit` | `1024` |
| `memcached.logfilepath` | `/var/log/memcached` |

No explicit `memcached.threads` default is present. The migration must preserve the unresolved input rather than assign a value.

Redis values are assigned directly in:

```text
cookbooks/cache/recipes/default.rb
```

Known source-derived Redis configuration:

| Setting | Value or behavior |
|---|---|
| Redis port | `6379` |
| Redis password | Hardcoded source value, omitted |
| Redis PID directory base | `/run/redis` |
| Redis log directory | `/var/log/redis` |
| Redis server collection size | `1` |
| `replicaservestaledata` | Unset |

## Dependencies

**External cookbook dependencies**:

- `memcached`, executed through its `default` recipe
- `redisio`, referenced by the entry recipe
- `redisio::enable`, referenced by the entry recipe

The supplied execution tree reports the Redis recipe files as unavailable.

**System package dependencies**:

- `memcached`
- Redis package: not identifiable from the supplied reachable files

**Service dependencies**:

- Memcached is started and enabled by `memcached_instance[memcached]`.
- Redis is intended to be enabled through `redisio::enable`; the exact service name is unavailable.
- The Redis service account is expected by the source-derived `/var/log/redis` directory task, but the account-creation implementation is unavailable.

## Credentials

**Detection Summary**: 1 source-derived credential identified in 1 source file; the hardcoded-password finding is not independently verifiable from the supplied structured credential analysis.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe, source-derived
  - **URL**: None detected
  - **Path**: None detected
  - **Data bag usage**: None detected
  - **External secret lookup**: None detected
  - **Generated secret**: None detected

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection index: first and only configured server
  - Redis port: `node.default['redisio']['servers'][0]['port']` → `6379`
  - Password setting: `node.default['redisio']['servers'][0]['requirepass']`
  - Configuration consumer: `/etc/redis/6379.conf`
- **Source file(s)**:
  - Defined in `cookbooks/cache/recipes/default.rb`
  - Consumed by the Redis configuration generated by the referenced `redisio` recipe, whose source is unavailable
- **Current storage**: Hardcoded in the Chef recipe, according to the source-derived plan; the supplied structured credential analysis does not independently confirm the assignment
- **Usage context**: Redis client authentication through the Redis `requirepass` directive
- **Ansible migration requirement**: Store the value in Ansible Vault or an AAP credential/secret variable. Do not place it in role defaults, plaintext inventory, generated documentation, command history, or logs.

No TLS certificate, private key, database connection string, API token, Chef Vault lookup, data bag lookup, or environment-variable secret lookup was detected.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Unix sockets: none specified

**Templates rendered**:

- None; render count: `0`

**Configuration transformations**:

- `/etc/redis/6379.conf` is modified by removing five categories of directives.
- No Memcached or Redis configuration template is supplied in the reachable file set.

## Pre-flight checks

### Memcached instance: `memcached`

```bash
# Verify the package
dpkg-query -W memcached 2>/dev/null || rpm -q memcached

# Verify the service
systemctl status memcached
systemctl is-enabled memcached

# Verify the process
pgrep -a memcached

# Verify configured directories
ls -ld /var/log/memcached
ls -ld /var/run/memcached

# Verify TCP port 11211
ss -ltnp | grep ':11211'

# Basic Memcached text-protocol check
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Verify UDP port 11211
ss -lunp | grep ':11211'
```

The TCP check should return a response beginning with `VERSION`. The UDP check should confirm that a UDP listener exists on port `11211`; no application-level UDP test is specified by the Chef source.

### Redis instance: `redis-6379`

```bash
# Substitute the package-provided Redis service unit name.
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>

# Verify the Redis process
pgrep -a redis

# Verify TCP port 6379
ss -ltnp | grep ':6379'

# Verify Redis configuration
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
```

Use the vaulted credential through an interactive or protected secret mechanism; do not place its value in shell history or documentation:

```bash
redis-cli --askpass -p 6379 PING
redis-cli --askpass -p 6379 INFO server
```

Expected results:

- `PING` returns `PONG`.
- `INFO server` returns Redis server information.

### Redis directories and logs

```bash
# Verify Redis runtime directory
ls -ld /run/redis

# Verify Redis log directory
ls -ld /var/log/redis

# Check logs with the package-provided service unit
journalctl -u <redis-service-unit> --no-pager -n 100
```

### Redis cleanup validation

```bash
# These directive families should not be present after cleanup
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
```

The command should produce no matching output if the cleanup behavior was applied successfully.