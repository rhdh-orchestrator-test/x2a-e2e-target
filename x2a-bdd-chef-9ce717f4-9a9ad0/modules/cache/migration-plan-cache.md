---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures and enables two cache services: the Memcached instance `memcached` on TCP and UDP port `11211`, and Redis on TCP port `6379`. Memcached is created through the `memcached_instance['memcached']` custom resource. Redis uses `/run/redis` for PID files, creates `/var/log/redis`, removes five replication-related directives from `/etc/redis/6379.conf`, requires authentication, and is enabled through `redisio::enable`. The Redis authentication password is currently hardcoded in Chef and must be migrated to Ansible Vault, an AAP credential, or an external secret manager.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Platform-specific Memcached configuration; configured log path `/var/log/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Ulimit: `1024`
    - Listen address: `0.0.0.0`
    - User: Custom resource `service_user`
    - Threads: `memcached['threads']`; no default is defined in the supplied attributes
    - Experimental options: empty list
    - Extra CLI options: empty list
    - Actions: start and enable
    - Log path: `/var/log/memcached`

- **Redis**: Redis server instance
  - Location/Path: `/etc/redis/6379.conf`
  - Port/Socket: TCP `6379`; no Unix socket configured
  - Key Config:
    - Authentication enabled through the `requirepass` setting
    - PID directory: `/run/redis`
    - Log directory: `/var/log/redis`
    - Log directory owner/group: `redis:redis`
    - Log directory mode: `0755`
    - Removes the following directives from the configuration:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Enabled and started through the intended `redisio::enable` behavior

There are no collection iterations or `.each` loops in the reachable execution flow. The Memcached and Redis services are explicitly configured.

## File Structure

Only files used or referenced by the selected cookbook's reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

The execution tree also references the following recipes, but their source files were not found:

```text
redisio/recipes/default.rb
redisio/recipes/enable.rb
```

**Providers:**
```text
```

The `memcached_instance` custom resource is used, but its provider implementation is not present in the supplied reachable-file listing. Its behavior must be implemented directly with Ansible tasks or the provider must be located separately.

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

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Defines one Redis server configuration on port `6379`.
   - Sets Redis authentication through the Chef `requirepass` attribute. The secret value is not reproduced.
   - Sets `redisio['base_piddir']` to `/run/redis`.
   - Includes `redisio::default`; the referenced recipe is unavailable, so its Redis installation and configuration responsibilities must be implemented in Ansible without assuming undocumented package names, service names, or templates.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Runs `ruby_block['fix_redis_config']`.
   - Includes `redisio::enable`; the referenced recipe is unavailable, but its intended responsibility is to enable and start the configured Redis service.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the `memcached_instance['memcached']` custom resource once.
   - Passes `memory: 64`.
   - Passes `port: 11211`.
   - Passes `udp_port: 11211`.
   - Passes `listen: 0.0.0.0`.
   - Passes `maxconn: 1024`.
   - Passes `user: service_user`.
   - Passes `max_object_size: 1m`.
   - Passes `threads: node['memcached']['threads']`; no default value is defined in the supplied attribute file.
   - Passes empty `experimental_options`.
   - Passes empty `extra_cli_options`.
   - Passes `ulimit: 1024`.
   - Applies actions `start` and `enable`.
   - The Ansible implementation must install the platform-appropriate Memcached package, create or use the `service_user` account, render the platform-specific configuration, start and enable the service, and restart it only when configuration changes.

3. **`redisio::default`** (`redisio/recipes/default.rb`, unavailable):
   - Must provide the observable Redis installation and configuration behavior required by the `cache::default` recipe.
   - Must configure Redis on port `6379`.
   - Must configure Redis authentication.
   - Must use `/run/redis` as the base PID directory.
   - Must support `/etc/redis/6379.conf`.

4. **`fix_redis_config` operation** (`cookbooks/cache/recipes/default.rb`):
   - Reads `/etc/redis/6379.conf` only if the file exists.
   - Removes complete lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - The Ansible implementation should use scoped `lineinfile` or `replace` tasks and must not fail when the file is absent.
   - A Redis restart or reload should occur only when the configuration changes, where required by the target implementation.

5. **`redisio::enable`** (`redisio/recipes/enable.rb`, unavailable):
   - Must enable Redis at boot.
   - Must start Redis after installation and configuration.
   - The exact Redis service unit name is unresolved from the supplied source.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- `memcached` package, managed through the Memcached dependency cookbook behavior
- Redis package, managed by `redisio`; the exact package name cannot be verified because the referenced Redis recipe is unavailable

**Service dependencies**:
- Memcached service, started and enabled by `memcached_instance['memcached']`
- Redis service, intended to be started and enabled by `redisio::enable`; exact service unit name is unresolved

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None detected
  - **Path**: None detected
  - **Source file**: `cookbooks/cache/recipes/default.rb`

### Redis Authentication Password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `6379`
  - Authentication property: `requirepass`
  - Redis PID directory: `node.default['redisio']['base_piddir'] = '/run/redis'`
- **Source file(s)**:
  - Defined in `cookbooks/cache/recipes/default.rb`
  - Consumed by the unavailable `redisio` recipe/provider referenced through `include_recipe 'redisio'`
- **Current storage**: Hardcoded Chef attribute value
- **Usage context**: Redis client authentication; the value is written to the Redis `requirepass` configuration setting
- **Secret origin**: Supplied as a hardcoded value in the current Chef implementation; it must be retrieved from Ansible Vault, an AAP credential, or an external secret manager during migration
- **Migration handling**: Do not place the secret in playbooks, role defaults, committed rendered configuration, migration documentation, or command-line arguments

The following detected data bags are not referenced by `cookbooks/cache` and are not dependencies of this module:

- `nginx_secrets/site`
- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- `/var/run/memcached`
- The platform-specific Memcached configuration file
- Redis log files created by the target package/service
- The Memcached log path configured from `memcached.logfilepath = /var/log/memcached`

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `6379`
- Unix sockets: none configured

**Templates rendered**:
- None; render count: `0`

## Pre-flight checks

### Memcached instance `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached

ps aux | grep '[m]emcached'
ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'

printf 'version\r\n' | nc -w 2 127.0.0.1 11211

systemctl cat memcached
grep -E '(^|-)(m|p|U|l|c|u)' /etc/memcached.conf 2>/dev/null || true

ls -ld /var/log/memcached
```

Expected results:

- Memcached is active and enabled.
- TCP port `11211` is listening on `0.0.0.0`.
- UDP port `11211` is bound on `0.0.0.0`.
- The version request returns a Memcached version response.
- The memory limit is `64` MB.
- The maximum connection limit is `1024`.
- The configured log path exists where supported by the target package.

### Redis instance on port `6379`

```bash
systemctl status redis
systemctl status redis-server
systemctl is-enabled redis
systemctl is-enabled redis-server

ps aux | grep '[r]edis-server'
ss -tlnp | grep ':6379'

test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

ls -ld /run/redis
ls -ld /var/log/redis

redis-cli -h 127.0.0.1 -p 6379 --askpass PING
redis-cli -h 127.0.0.1 -p 6379 --askpass INFO server
```

Expected results:

- The target Redis service is active and enabled.
- Redis listens on TCP port `6379`.
- An authenticated `redis-cli PING` returns `PONG`.
- `/run/redis` exists and is used for Redis PID files.
- `/var/log/redis` exists with owner `redis`, group `redis`, and mode `0755`.
- The five unwanted replication-related directive lines are absent from `/etc/redis/6379.conf`, unless the target Redis package rewrites them during startup.

### Configuration-change behavior

```bash
journalctl -u memcached --since "10 minutes ago"
journalctl -u redis --since "10 minutes ago"
journalctl -u redis-server --since "10 minutes ago"

systemctl is-enabled memcached
systemctl is-enabled redis
systemctl is-enabled redis-server
```

The Ansible implementation should use handlers so that Memcached and Redis restart only when their respective configuration changes.