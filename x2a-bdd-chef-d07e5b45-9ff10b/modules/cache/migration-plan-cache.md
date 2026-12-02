---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: a Memcached instance named `memcached` and one Redis server on port `6379`. Memcached is started and enabled through the `memcached_instance` custom resource. Redis uses password authentication, `/run/redis` as its PID directory, `/var/log/redis` as its log directory, and `/etc/redis/6379.conf` for configuration. The Redis recipe and the Memcached custom-resource provider are unavailable in the supplied execution tree, so their package names, service unit names, and provider-specific paths must be validated on the target systems. The Redis password must be migrated to Ansible Vault.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Location/Path: Configuration path is not exposed by the unavailable custom-resource provider; log path is `/var/log/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config: Memory `64` MB; maximum connections `1024`; maximum object size `1m`; user `service_user`; ulimit `1024`; experimental options `[]`; extra CLI options `[]`; threads are not defined in the supplied defaults; version is unspecified because `memcached['version']` is `nil`
  - Actions: Start and enable

- **Redis server on port `6379`**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`; bind address is not explicitly configured
  - Key Config: Password authentication enabled; password must be stored in Ansible Vault; log directory owner `redis`, group `redis`, mode `0755`, recursively created; replication-related directives removed from the configuration when present
  - Actions: Enable through `redisio::enable`; service start behavior must be validated against the selected Redis implementation

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

The execution tree references `redisio` and `redisio::enable`, but their recipe files were reported as not found. They are not listed as available recipe files.

**Providers:**
```text
```

The `memcached_instance[memcached]` custom resource is used, but no provider file was supplied.

**Templates:**
```text
```

No templates are rendered by the supplied recipes or execution tree.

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
   - Includes the Memcached dependency using `include_recipe 'memcached'`.
   - Executes `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Assigns one Redis server configuration to `node['redisio']['servers']`:
     - Redis server on port `6379`
     - `requirepass`: `redis_secure_password_123`
     - `replicaservestaledata`: `nil`
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the Redis dependency using `include_recipe 'redisio'`. The dependency recipe is unavailable, so its package, configuration template, and service resources cannot be determined.
   - Creates `/var/log/redis` with `owner: redis`, `group: redis`, `mode: '0755'`, and recursive creation using one `directory` resource.
   - Uses one `ruby_block` resource named `fix_redis_config` to modify `/etc/redis/6379.conf` only when the file exists.
   - Removes complete lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Includes `redisio::enable` to request Redis service enablement. The recipe is unavailable, so the exact service name cannot be established.
   - No `.each` loops are present. The Redis collection contains one configured item: port `6379`.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one `memcached_instance` custom resource named `memcached`.
   - Configures memory `64` MB.
   - Configures TCP port `11211` and UDP port `11211`.
   - Binds to `0.0.0.0`.
   - Configures maximum connections `1024`.
   - Configures user `service_user`.
   - Configures maximum object size `1m`.
   - Passes the undefined `threads` attribute without a supplied default.
   - Configures empty experimental and extra CLI option lists.
   - Configures ulimit `1024`.
   - Requests actions `start` and `enable`.
   - The custom-resource provider is unavailable, so the package name, generated configuration path, and exact service unit name must be validated on the target operating system.
   - No `.each` loops are present.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:

- No package resources are present in the supplied execution tree.
- The Memcached package name cannot be verified because the `memcached_instance` provider is unavailable.
- The Redis package name cannot be verified because the `redisio` recipe is unavailable.
- Package names must be validated against the target Ubuntu or CentOS systems before migration; none are inferred solely from cookbook names.

**Service dependencies**:

- Memcached service `memcached`: started and enabled by `memcached_instance['memcached']`; exact target service unit name requires validation.
- Redis server on port `6379`: service enablement requested through `redisio::enable`; the recipe and exact service unit name are unavailable.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
  - **Provider**: Hardcoded Chef node attribute
  - **URL**: None detected
  - **Path**: None detected

### Redis Password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded as `redis_secure_password_123`
- **Usage context**: Password authentication for the Redis server on port `6379`
- **Migration storage**: Store in Ansible Vault, preferably as `redis_password`, and render it into the Redis configuration without committing plaintext to the repository.

No data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, database connection strings, or API keys were detected.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- Memcached configuration path: target-dependent and unavailable from the supplied provider
- `/var/log/memcached`: configured Memcached log path

**Directories to verify**:

- `/var/log/redis`
  - Owner: `redis`
  - Group: `redis`
  - Mode: `0755`
- `/run/redis`
  - Configured Redis PID directory

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis server on port `6379`: TCP `6379`
- Redis bind address: not explicitly configured

**Unix sockets**:

- None configured or referenced.

**Templates rendered**:

- None; render count `0`.

**Configuration edits**:

- `/etc/redis/6379.conf` is edited in place when it exists.
- The following directive lines are removed when present:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`

## Pre-flight checks

```bash
# Validate the target operating system before installing packages.
cat /etc/os-release
```

### Memcached instance `memcached`

Replace `<memcached-service>` with the service unit name validated on the target system.

```bash
# Service status
systemctl status <memcached-service>

# Confirm the service is enabled
systemctl is-enabled <memcached-service>

# Confirm the process is running
pgrep -a memcached

# Confirm the TCP listener
ss -tlnp | grep ':11211'

# Confirm the UDP listener
ss -ulnp | grep ':11211'

# Memcached protocol check
printf "version\r\n" | nc -w 2 127.0.0.1 11211

# Expected response:
# VERSION <version>

# Statistics check
printf "stats\r\n" | nc -w 2 127.0.0.1 11211 | head -30

# Verify memory, connection, TCP-port, and UDP-port settings
printf "stats settings\r\n" | nc -w 2 127.0.0.1 11211 | \
  grep -E 'limit_maxbytes|maxconns|tcpport|udpport'

# Expected settings:
# Memory: approximately 64 MB
# Maximum connections: 1024
# TCP port: 11211
# UDP port: 11211
```

### Redis server on port `6379`

Replace `<redis-service>` with the service unit name validated on the target system. Set `REDIS_PASSWORD` from the Ansible Vault value before running authenticated checks.

```bash
# Service status
systemctl status <redis-service>

# Confirm the service is enabled
systemctl is-enabled <redis-service>

# Confirm the Redis process is running
pgrep -a redis-server

# Confirm the Redis TCP listener
ss -tlnp | grep ':6379'

# Verify the Redis configuration file exists
test -f /etc/redis/6379.conf && echo "Redis configuration exists"

# Verify the configured PID directory
test -d /run/redis && stat -c '%U:%G %a %n' /run/redis

# Verify the log directory
test -d /var/log/redis && stat -c '%U:%G %a %n' /var/log/redis

# Authenticate and test Redis
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 PING

# Expected result:
# PONG

# Verify Redis server information
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 INFO server | \
  grep -E 'redis_version|tcp_port|process_id'

# Verify authentication is required without a password
redis-cli -p 6379 PING

# Expected result: an authentication-required error, not PONG.

# Verify the removed directives are absent
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Expected result: no matching active directive lines.
```

### Redis configuration and logs for port `6379`

```bash
# Inspect Redis configuration ownership and permissions
stat /etc/redis/6379.conf

# Inspect the Redis log directory
ls -ld /var/log/redis

# Check recent Redis service logs
journalctl -u <redis-service> --since "15 minutes ago" --no-pager

# Check for Redis errors
journalctl -u <redis-service> --since "15 minutes ago" --no-pager | \
  grep -iE 'error|fatal|fail'
```

### Network verification for both configured instances

```bash
# Confirm Redis and Memcached TCP listeners
ss -tlnp | grep -E ':(6379|11211)\b'

# Confirm Memcached UDP listener
ss -ulnp | grep ':11211'
```

Expected listeners:

- Memcached instance `memcached`: TCP `11211`
- Memcached instance `memcached`: UDP `11211`
- Redis server on port `6379`: TCP `6379`