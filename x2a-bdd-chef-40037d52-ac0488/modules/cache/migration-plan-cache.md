---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two cache services: the Memcached instance `memcached` and a Redis instance listening on port `6379`. Memcached is managed through the `memcached_instance` custom resource with a 64 MB allocation, TCP and UDP port `11211`, listener `0.0.0.0`, and maximum 1,024 connections. Redis uses the hardcoded password `redis_secure_password_123`, `/run/redis` for PID files, `/var/log/redis` for logs, and removes five replication-related directives from `/etc/redis/6379.conf` before enabling the service. The Redis recipes and the Memcached custom-resource implementation are unavailable in the supplied execution tree, so package names and exact service-unit names must be confirmed separately.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Memcached configuration is managed by the unavailable `memcached_instance` provider; log path is `/var/log/memcached`
  - Port/Socket: TCP `11211`; UDP `11211`; listen address `0.0.0.0`
  - Key Config: 64 MB memory, maximum 1,024 connections, maximum object size `1m`, ulimit `1024`, experimental options `[]`, extra CLI options `[]`, service action `start` and `enable`
  - Threads: Read from `node['memcached']['threads']`; no default is present in the supplied attributes
  - Service user: Chef variable `service_user`; concrete username is not defined in the supplied files
  - Version: `nil`; no explicit version is configured

- **redis-6379**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket configured
  - Key Config: Password `redis_secure_password_123`; log directory owner `redis`, group `redis`, mode `0755`, recursive creation enabled
  - Removed Directives:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`
  - Redis collection: `node['redisio']['servers']`
  - Redis configuration value: `replicaservestaledata` is explicitly set to null
  - Service action: Enabled by `redisio::enable`; exact systemd unit name is unavailable

There is no Redis replication item or second Redis instance in the supplied configuration.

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

No provider file path was supplied in the execution tree. The `memcached_instance` custom-resource provider is not listed or inferred.

**Templates:**
```text
```

No templates are rendered by the recipes shown in the execution tree.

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
   - Configures one Redis server in `node['redisio']['servers']` with port `6379`, password `redis_secure_password_123`, and `replicaservestaledata` set to null.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio::default`; the referenced Redis recipe is unavailable, so its package names, configuration templates, service resources, and handlers must not be inferred.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]`, which checks for `/etc/redis/6379.conf` and removes complete lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Includes `redisio::enable`; the exact Redis service unit is unavailable and must be identified in the target environment.
   - Resources declared by the supplied execution tree: one `directory` resource and one `ruby_block` resource.
   - Iterations: None.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance[memcached]` exactly once.
   - Configures memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ulimit `1024`, empty experimental options, and empty extra CLI options.
   - Reads `threads` from `node['memcached']['threads']`; no default value is defined in the supplied attributes.
   - Passes the Chef variable `service_user` as the service user.
   - Applies actions `start` and `enable`.
   - The custom-resource provider, package resource, templates, and service implementation are not present in the supplied execution tree; package names and exact implementation details must be confirmed before migration.
   - Iterations: None. The only custom-resource item is the explicitly named instance `memcached`.

## Dependencies

**External cookbook dependencies**:

- `memcached`, used through `memcached::default`
- `redisio`, referenced through `redisio::default` and `redisio::enable`

The Redis recipe files are unavailable. No metadata file was found under `cookbooks/cache`, so additional cookbook dependencies cannot be confirmed.

**System package dependencies**:

- Memcached package name: not available from the supplied custom-resource implementation
- Redis package name: delegated to the unavailable `redisio` recipe
- No package names should be hardcoded until the target operating system and dependency implementations are verified

**Service dependencies**:

- Memcached instance `memcached`, started and enabled by `memcached_instance`
- Redis instance `redis-6379`, enabled by `redisio::enable`; exact systemd unit name is unavailable

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in Chef recipe
- **URL**: None detected
- **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded literal in a Chef node attribute
- **Sensitive value**: `redis_secure_password_123`
- **Usage context**: Redis authentication for the instance listening on port `6379`

The migrated value must be stored in Ansible Vault or an external secret-management system rather than a normal plaintext variables file.

No `data_bag_item`, `encrypted_data_bag_item`, `chef_vault_item`, `ChefVault::Item`, `conjur_variable`, CyberArk data bag, HashiCorp Vault reference, AWS Secrets Manager reference, or secret-related environment variable was detected.

No TLS certificate, private key, PEM, CRT, or database connection string was detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/run/redis`

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance `redis-6379`: TCP port `6379`
- Redis instance `redis-6379`: no Unix socket configured

**Templates rendered**:

- None identified in the supplied execution tree
- Redis configuration is modified in place by `ruby_block[fix_redis_config]`
- Templates rendered internally by the unavailable `redisio` implementation cannot be listed or counted

## Pre-flight checks

```bash
# Verify the named Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
pgrep -a memcached
ps -ef | grep '[m]emcached'

# Verify Memcached TCP and UDP listeners
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'

# Verify Memcached responds over TCP
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Expected response includes:
# VERSION <version>

# Verify the Memcached log path
ls -ld /var/log/memcached
journalctl -u memcached --no-pager -n 50

# Identify the Redis service unit for the named instance: redis-6379
systemctl list-units --type=service | grep -i redis
systemctl list-unit-files | grep -i redis

# Replace <redis-service-unit> with the unit owning /etc/redis/6379.conf
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>

# Verify the Redis process and listener
pgrep -a redis
ss -ltnp | grep ':6379'

# Verify Redis configuration and directories
test -f /etc/redis/6379.conf
ls -l /etc/redis/6379.conf
ls -ld /run/redis
ls -ld /var/log/redis
stat -c '%U %G %a %n' /var/log/redis

# Verify Redis log files and recent service messages
find /var/log/redis -maxdepth 1 -type f -print
journalctl -u <redis-service-unit> --no-pager -n 50

# Verify the five directives removed by fix_redis_config are absent
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# The preceding command should produce no output.

# Verify Redis authentication using the migrated Ansible Vault secret
redis-cli -p 6379 -a '<redis-password-from-ansible-vault>' PING

# Expected output:
# PONG

# Verify Redis server information
redis-cli -p 6379 -a '<redis-password-from-ansible-vault>' INFO server

# Verify both named instances are reachable
nc -zv 127.0.0.1 11211
redis-cli -p 6379 -a '<redis-password-from-ansible-vault>' PING

# Confirm both cache processes are present
pgrep -a memcached
pgrep -a redis
```

Expected final state:

- Memcached instance `memcached` is started and enabled.
- Memcached instance `memcached` listens on TCP and UDP port `11211`.
- Redis instance `redis-6379` listens on TCP port `6379`.
- Redis requires the vaulted authentication password.
- `/var/log/redis` exists with owner `redis`, group `redis`, and mode `0755`.
- `/etc/redis/6379.conf` exists and does not contain the five removed directives.
- Redis uses `/run/redis` as its PID directory.