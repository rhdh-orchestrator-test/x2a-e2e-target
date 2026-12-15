---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` and one Redis server entry on port `6379`. Memcached listens on `0.0.0.0` for TCP and UDP, uses 64 MB of memory, permits 1024 connections, and is started and enabled. Redis creates its runtime and log directories, uses `/etc/redis/6379.conf`, and removes selected replication directives after configuration. The Redis package, service name, provider implementation, bind address, and credential assignment require confirmation because the referenced `redisio` recipes are unavailable.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: 64 MB memory, 1024 maximum connections, 1 MB maximum object size, `ulimit` 1024, `service_user` account, empty experimental and extra CLI option lists, and an unresolved `threads` value from `node['memcached']['threads']`
  - Package: `memcached`
  - Actions: Start and enable

- **Redis server entry on port 6379**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`; bind address and Unix socket are not specified
  - Key Config: Authentication is referenced through `node.default['redisio']['servers'][0]['requirepass']`. Post-configuration cleanup removes selected replication-related directives. The Redis package, service name, provider implementation, and enablement behavior are unresolved because `redisio` and `redisio::enable` are unavailable.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

The following paths are the files used or directly referenced by the reachable execution flow. Paths are relative to the source root.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is listed in the supplied execution tree or directory listing. The `memcached_instance` resource is therefore documented as a custom resource, but its provider implementation is not available in the supplied source set.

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

The following listed files are not included because they are not part of the reachable execution flow:

- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- The three SELinux recipes
- The data bag files, because no reachable recipe references them

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached default recipe.
   - Assigns one Redis server entry on port `6379`.
   - Configures Redis authentication through the source-referenced `requirepass` attribute.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes the unavailable `redisio` recipe.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Runs `ruby_block[fix_redis_config]`.
   - Includes the unavailable `redisio::enable` recipe.
   - A `group[redis]` resource is reported in the detailed recipe analysis, but it is not visible in the abbreviated execution tree and remains unverified.
   - The `redisio` and `redisio::enable` implementations, including Redis package installation, configuration rendering, service resources, and provider behavior, are unavailable.

   The `ruby_block[fix_redis_config]` resource:
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the file when present.
   - Removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
   - Writes the modified configuration back to `/etc/redis/6379.conf`.
   - Should be implemented after Redis configuration generation and before Redis enablement or restart.

2. **default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the `memcached_instance['memcached']` custom resource.
   - Passes memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, `ulimit` `1024`, empty experimental options, and empty extra CLI options.
   - Passes `service_user` and the unresolved `node['memcached']['threads']` value.
   - Requests `:start` and `:enable` actions.
   - The custom resource provider and provider templates are not present in the supplied source.
   - The Ansible implementation must install `memcached`, create the required service account and group, create `/var/log/memcached` and `/var/run/memcached` with mode `0755`, render the service configuration, and start and enable the service.
   - The exact values of `service_user`, `service_group`, and the configuration format cannot be confirmed without the missing provider.

3. **Memcached package and runtime prerequisites** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`, referenced but not part of the reachable execution flow):
   - Declares package `memcached` with version `node['memcached']['version']`, whose default is `nil`.
   - Creates the system `service_group` group.
   - Creates the locked system `service_user` account with home `/nonexistent`, shell `/bin/false`, comment `Memcached`, and no managed home.
   - Creates `/var/log/memcached` and `/var/run/memcached` with owner `service_user`, group `service_group`, and mode `0755`.
   - This recipe is listed for reference but is not shown as a reachable execution-tree node.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint; referenced recipes are unavailable

**System package dependencies**:
- `memcached`
- Redis package: unresolved because the `redisio` recipe is unavailable

**Service dependencies**:
- Memcached is started and enabled by `memcached_instance['memcached']`.
- Redis enablement is requested through the unavailable `redisio::enable` recipe.
- The Redis service unit name is unresolved.

## Credentials

**Detection Summary**: 1 source-referenced credential detected in 1 source file; the assignment is not independently confirmed by the supplied attribute analysis.

**Source**:
  - **Provider**: `redisio` provider unavailable; referenced by `cookbooks/cache/recipes/default.rb`, but the provider and consuming recipe were not analyzed
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`; the `redisio` consumer and rendered configuration path are unavailable

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Server port: `node.default['redisio']['servers'][0]['port']`, configured as `6379`
  - Authentication field: `node.default['redisio']['servers'][0]['requirepass']`
  - Redis PID directory: `node.default['redisio']['base_piddir']`, configured as `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb`: source-referenced Redis server configuration and authentication field
  - `redisio` recipe: referenced but unavailable; exact consumer and rendered Redis configuration path cannot be verified
- **Current storage**: Reported as a hardcoded Chef attribute assignment in the source recipe, but the assignment is unverified because the supplied attribute analysis does not contain the Redis password definition
- **Usage context**: Redis client authentication for the server entry listening on port `6379`
- **Secret origin**: Supplied by the source-referenced Chef attribute; no external retrieval or local generation is documented
- **Ansible migration**: Store the value in Ansible Vault or an AAP credential. Do not place it in role defaults, vars, task files, shell history, or migration documentation.

The data bag catalog contains `nginx_secrets/site`, `nginx_sites/ci.cluster.local`, `nginx_sites/status.cluster.local`, and `nginx_sites/test.cluster.local`, but none is referenced by the reachable `cache` execution flow.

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

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis bind address: not specified
- Redis Unix socket: none specified

**Templates rendered**:
- None identified; render count: `0`

**Configuration modifications**:
- `/etc/redis/6379.conf` is conditionally modified by removing five classes of replication-related directives.

## Pre-flight checks

These checks are migration acceptance criteria. Redis enablement, service status, and listening behavior are intended target behavior and are not fully verified from the supplied source because `redisio` and `redisio::enable` are unavailable.

### Memcached instance `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
```

Expected result: the Memcached service is enabled and active.

```bash
printf "stats\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
```

Expected result:
- Memcached responds with statistics ending in `END`.
- TCP port `11211` is listening.
- UDP port `11211` is listening.
- The bind address corresponds to `0.0.0.0`.

```bash
ps aux | grep '[m]emcached'
ls -ld /var/log/memcached
ls -ld /var/run/memcached
```

Expected result:
- A running Memcached process exists.
- Both runtime directories exist with mode `0755`.
- Ownership matches the service account created by the migrated role.

### Redis server entry on port `6379`

```bash
systemctl list-unit-files | grep -i redis
systemctl list-units --type=service | grep -i redis
```

After resolving the Redis unit name:

```bash
systemctl status <resolved-redis-service>
systemctl is-enabled <resolved-redis-service>
systemctl is-active <resolved-redis-service>
```

Expected result: the resolved Redis service is enabled and active and uses the configuration associated with port `6379`.

```bash
ss -ltnp | grep ':6379'
redis-cli -p 6379 --askpass PING
```

Expected result:
- Redis is listening on TCP port `6379`.
- Authentication succeeds and returns:

```text
PONG
```

Provide the credential through Ansible Vault or the AAP credential mechanism; do not place the secret directly in command history or documentation.

```bash
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
```

Expected result: no matching directives are returned when the cleanup task has completed.

```bash
ls -ld /run/redis
ls -ld /var/log/redis
test -f /etc/redis/6379.conf && echo "Redis configuration exists"
```

Expected result:
- `/run/redis` exists.
- `/var/log/redis` exists with mode `0755`.
- `/etc/redis/6379.conf` exists.

### Combined cache network verification

```bash
ss -ltnp | grep -E ':11211|:6379'
ss -lunp | grep ':11211'
```

Expected result:
- Memcached TCP port `11211` is listening.
- Memcached UDP port `11211` is listening.
- Redis TCP port `6379` is listening.
- No unexpected cache service ports are introduced.