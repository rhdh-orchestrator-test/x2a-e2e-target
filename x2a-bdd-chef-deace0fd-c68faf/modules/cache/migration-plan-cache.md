---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: one Memcached instance named `memcached` and one Redis server on port `6379`. Memcached is included through the external `memcached` cookbook and started and enabled through the `memcached_instance[memcached]` custom resource. Redis is configured through the external `redisio` cookbook, with a base PID directory of `/run/redis`, a log directory at `/var/log/redis`, and selected replication-related directives removed from `/etc/redis/6379.conf` before Redis is enabled. Redis authentication currently uses a hardcoded password in `cookbooks/cache/recipes/default.rb` and must be migrated to Ansible Vault or an AAP-supported secret-management integration. The `redisio` recipes and the Memcached custom-resource provider are not present in the supplied execution tree, so their package, service, and provider behavior must be verified separately.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Location/Path: Service configuration path is provider-dependent; `/var/log/memcached` is defined as the log path
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Listen address `0.0.0.0`; memory `64` MB; maximum connections `1024`; maximum object size `1m`; `ulimit` `1024`; experimental options `[]`; extra CLI options `[]`; service user `service_user`; threads value references `node['memcached']['threads']`, which is not defined in the supplied attributes file
  - Actions: `start`, `enable`

- **Redis server on port `6379`**: Redis cache and authentication service
  - Location/Path: Configuration `/etc/redis/6379.conf`; base PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: One `redisio` server entry; password is configured through `requirepass`; Redis bind address is not specified; the following directives are removed from the configuration when present:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`
  - Service behavior: Included through `redisio` and intended to be enabled through `redisio::enable`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file appears in the supplied execution tree for `memcached_instance`. The provider is supplied by the external Memcached cookbook, but its path is not present in the analyzed files.

**Templates:**
```text
```

No template appears in the supplied execution tree, and no template rendering is shown by the supplied recipes.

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
   - Includes the external `memcached` cookbook.
   - The included Memcached recipe is `/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server entry to `node['redisio']['servers']`:
     - Port: `6379`
     - `requirepass`: `redis_secure_password_123`
     - `replicaservestaledata`: `nil`
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the external `redisio` recipe. The `redisio` recipe file is not present in the supplied execution tree, so its package, repository, configuration-template, service, and provider behavior must be verified separately.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Does not explicitly create the `redis` group in the supplied recipe. The Ansible migration must ensure that the group exists before assigning directory ownership.
   - Runs `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`:
     - If the file exists, removes lines matching `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
     - If the file does not exist, makes no change.
     - Defines no explicit service restart or reload notification.
   - Includes `redisio::enable`. The `redisio::enable` recipe is not present in the supplied execution tree; its intended behavior is to enable Redis at boot, but the exact unit name must be verified on the target system.

2. **`memcached::default`** (`/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource, `memcached_instance[memcached]`.
   - Passes the configured Memcached values:
     - `memory`: `64`
     - `port`: `11211`
     - `udp_port`: `11211`
     - `listen`: `0.0.0.0`
     - `maxconn`: `1024`
     - `user`: `service_user`
     - `max_object_size`: `1m`
     - `threads`: `node['memcached']['threads']`; no default is defined in the supplied attributes file
     - `experimental_options`: `[]`
     - `extra_cli_options`: `[]`
     - `ulimit`: `1024`
   - Executes actions `start` and `enable`.
   - Uses a provider supplied by the external Memcached cookbook; the provider implementation and exact package, unit-file, configuration-file, and service-user behavior are not present in the supplied execution tree.

3. **Redis dependency recipes**:
   - `redisio` is referenced by `cache::default`, but its recipe file is not present in the supplied execution tree.
   - `redisio::enable` is referenced after the Redis configuration-fixing block, but its recipe file is not present in the supplied execution tree.
   - The Ansible implementation must preserve the ordering: Redis installation and configuration, Redis log-directory creation, configuration cleanup, and service enablement.

There are no `.each` loops in the supplied recipes. The Redis server collection contains one explicitly configured server entry on port `6379`.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**: No package resources or package names are available in the supplied execution tree. Exact package names must be obtained by inspecting the external `memcached` and `redisio` cookbook implementations or the target operating-system package manager; no package name should be inferred solely from the service names.

**Service dependencies**:

- Memcached service: started and enabled by `memcached_instance[memcached]`
- Redis service: intended to be enabled by `redisio::enable`
- Redis unit name: not available in the supplied files and must be verified on the target distribution

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in Chef recipe
- **URL**: None detected
- **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Literal value in source**: `redis_secure_password_123`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef node attribute assignment
- **Usage context**: Redis authentication for the server on port `6379`
- **Migration requirement**: Store the password in Ansible Vault or an AAP-supported secret-management integration. Do not place the literal value in role defaults, unencrypted playbooks, committed group variables, rendered logs, or validation scripts.

No data bags, encrypted data bags, Chef Vault calls, CyberArk/Conjur calls, HashiCorp Vault calls, AWS Secrets Manager references, or environment-variable secrets were detected. No TLS certificate, private key, PEM, CRT, or database connection string was detected.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/run/redis`

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis server on port `6379`: TCP port `6379`
- Redis Unix sockets: none specified
- Redis bind address: not specified

**Templates rendered**:

- None; zero templates are rendered by the supplied recipes.

**Configuration edits performed**:

- `/etc/redis/6379.conf`: remove `replica-serve-stale-data`
- `/etc/redis/6379.conf`: remove `replica-read-only`
- `/etc/redis/6379.conf`: remove `repl-ping-replica-period`
- `/etc/redis/6379.conf`: remove `client-output-buffer-limit`
- `/etc/redis/6379.conf`: remove `replica-priority`

## Pre-flight checks

```bash
# Verify the Redis log directory
stat -c '%A %U %G %n' /var/log/redis
# Expected: mode 0755, owner redis, group redis

# Verify the Redis PID directory
stat -c '%A %U %G %n' /run/redis

# Verify the Redis configuration exists
test -f /etc/redis/6379.conf
echo $?
# Expected: 0

# Verify removed Redis directives are absent
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
# Expected: no matching output

# Redis instance on port 6379
# Replace redis with the verified distribution-specific unit name if necessary
systemctl status redis --no-pager
systemctl is-enabled redis
systemctl is-active redis
# Expected: enabled and active

ss -tlnp | grep ':6379'
# Expected: Redis is listening on TCP port 6379

# Unauthenticated Redis access should fail when authentication is enabled
redis-cli -p 6379 PING
# Expected: an authentication-required response or equivalent failure

# Authenticated Redis connectivity
# Supply REDISCLI_AUTH securely from Ansible Vault or the AAP credential mechanism
REDISCLI_AUTH="${REDIS_PASSWORD}" redis-cli -p 6379 PING
# Expected: PONG

REDISCLI_AUTH="${REDIS_PASSWORD}" redis-cli -p 6379 INFO server | grep -E 'redis_version|tcp_port'
# Expected: Redis version and tcp_port=6379

# Memcached instance named memcached
systemctl status memcached --no-pager
systemctl is-enabled memcached
systemctl is-active memcached
# Expected: enabled and active

ss -tlnp | grep ':11211'
# Expected: Memcached is listening on TCP port 11211

ss -ulnp | grep ':11211'
# Expected: Memcached is listening on UDP port 11211

# Memcached TCP protocol check
printf 'version\r\nquit\r\n' | nc -w 2 127.0.0.1 11211
# Expected: a VERSION response followed by connection close

# Memcached statistics check
printf 'stats\r\nquit\r\n' | nc -w 2 127.0.0.1 11211
# Expected: STAT responses and END

# Verify exposed Memcached settings
printf 'stats settings\r\nquit\r\n' | nc -w 2 127.0.0.1 11211 | grep -E 'maxconns|maxbytes'
# Expected: values corresponding to maximum connections 1024 and memory 64 MB

# Verify both cache processes
ps aux | grep '[r]edis'
ps aux | grep '[m]emcached'

# Review Redis logs
# Replace redis with the verified unit name if necessary
journalctl -u redis --no-pager -n 50

# Review Memcached logs
journalctl -u memcached --no-pager -n 50
```