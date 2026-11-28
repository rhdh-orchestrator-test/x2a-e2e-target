---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the Memcached instance `memcached` on TCP and UDP port `11211`, and one Redis server on TCP port `6379`. Memcached is started and enabled through the `memcached_instance` custom resource using dependency cookbook defaults. Redis requires authentication, uses `/run/redis` for its PID directory, creates `/var/log/redis` with ownership `redis:redis` and mode `0755`, and removes five replication-related directives from `/etc/redis/6379.conf`. The Redis dependency recipes are unavailable in the supplied execution tree, so the Ansible implementation must provide Redis installation, configuration, cleanup, validation, and service enablement. The Memcached thread value is not defined in the supplied attributes and must be resolved before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Package: `memcached` on Ubuntu/Debian; the corresponding platform package must be verified on CentOS/RHEL
  - Location/Path: Platform-specific Memcached configuration path
  - Port/Socket: TCP `11211`, UDP `11211`; no Unix socket configured
  - Listen address: `0.0.0.0`
  - Memory: `64` MB
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Threads: `node['memcached']['threads']`; no value is defined in the supplied attributes and must be resolved
  - User: `service_user`
  - Ulimit: `1024`
  - Experimental options: Empty list
  - Extra CLI options: Empty list
  - Actions: `start`, `enable`

- **redis on port 6379**: Authenticated Redis cache service
  - Package: `redis-server` on Ubuntu/Debian; `redis` on CentOS/RHEL, subject to target-platform verification
  - Location/Path: `/etc/redis/6379.conf`
  - Port/Socket: TCP `6379`; no Unix socket configured
  - Listen address: `0.0.0.0` unless the unavailable Redis dependency applies a different bind setting
  - Authentication: Required
  - Password: Must be supplied from Ansible Vault or an external AAP credential; the Chef source contains `redis_secure_password_123`
  - PID directory: `/run/redis`
  - Log directory: `/var/log/redis`
  - Log directory owner/group: `redis:redis`
  - Log directory mode: `0755`
  - Replication directives removed:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`
  - Actions: `start`, `enable`

## File Structure

Only files used or referenced by the selected cookbook’s reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is listed because the execution tree identifies `memcached_instance[memcached]` as a custom resource but does not provide a reachable provider path.

**Templates:**
```text
```

No templates are rendered by the reachable recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the reachable `cache` execution flow. The repository catalog contains `nginx_secrets/site` and `nginx_sites/*`, but those belong to unrelated cookbook logic and must not be migrated as part of this module.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Creates and configures the `memcached_instance[memcached]` custom resource.
   - Assigns Redis server configuration for exactly one server on port `6379`.
   - Assigns Redis base PID directory `/run/redis`.
   - Includes `redisio`.
   - Creates `/var/log/redis`.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`.
   - The Ansible role must implement the unavailable Redis dependency behavior explicitly.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Provides the dependency recipe included by `cache::default`.
   - Creates the `memcached_instance[memcached]` custom resource.
   - Passes memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, user `service_user`, ulimit `1024`, empty experimental options, and empty extra CLI options.
   - Passes the unresolved `node['memcached']['threads']` value.
   - Starts and enables the Memcached service.
   - The custom-resource provider and provider templates are unavailable in the supplied execution tree; do not assume a provider-specific unit-file or template path.

3. **`redisio`** (referenced by `cookbooks/cache/recipes/default.rb`; dependency recipe unavailable):
   - Intended to install and configure Redis.
   - Configures one Redis server on port `6379`.
   - Sets `requirepass` from the Chef value `redis_secure_password_123`; the migration must replace this with an Ansible Vault-managed secret.
   - Uses `/run/redis` as the base PID directory.
   - The Ansible implementation must provide the equivalent installation, Redis user creation when needed, configuration, and service management.

4. **`directory[/var/log/redis]`** (`cookbooks/cache/recipes/default.rb`):
   - Creates `/var/log/redis` recursively.
   - Sets owner `redis`, group `redis`, and mode `0755`.
   - Must run after the Redis service account exists.

5. **`ruby_block[fix_redis_config]`** (`cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
   - Rewrites the file only when it exists.
   - The Ansible implementation should manage these directives declaratively with `ansible.builtin.lineinfile` and `state: absent`, or render the complete configuration without them.
   - Redis configuration must be validated before a conditional restart or reload.

6. **`redisio::enable`** (referenced by `cookbooks/cache/recipes/default.rb`; dependency recipe unavailable):
   - Intended to enable Redis at boot.
   - The Ansible implementation must enable and start the platform-specific Redis service after installation and configuration.
   - Determine the actual service unit name from the target operating system rather than assuming one.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**Supported platforms declared by metadata**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:

- Ubuntu/Debian Memcached package: `memcached`
- Ubuntu/Debian Redis package: `redis-server`
- CentOS/RHEL Redis package: `redis`
- CentOS/RHEL Memcached package name and all target package versions must be verified on the target platform before deployment.

**Service dependencies**:

- Memcached must be installed before the `memcached` service is started and enabled.
- Redis must be installed and configured before its platform-specific service is started and enabled.
- The Redis service account must exist before `/var/log/redis` is created.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in Chef recipe; no Vault, CyberArk, AWS Secrets Manager, Conjur, or data bag lookup detected
- **URL**: None detected
- **Path**: None detected
- **Data bag usage**: None for the reachable `cache` execution flow

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Literal value in source**: `redis_secure_password_123`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded recipe value
- **Usage context**: Redis client authentication for the Redis server listening on port `6379`
- **Migration storage**: Ansible Vault or an external AAP credential
- **Migration requirement**: Do not commit the literal password to role defaults, task files, or plaintext rendered configuration

No TLS certificate, private key, database connection string, environment-variable secret, Chef Vault lookup, encrypted data bag lookup, or CyberArk integration was detected.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- The platform-specific Memcached configuration file
- The platform-specific Redis service unit and configuration paths

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance on port `6379`: TCP `0.0.0.0:6379`, unless the target package applies another bind setting
- Unix sockets: None configured by the reachable recipes

**Templates rendered**:

- None; no reachable recipe renders an ERB template

## Pre-flight checks

### Memcached instance `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached

ps aux | grep '[m]emcached'

ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'

printf "stats\r\nquit\r\n" | nc 127.0.0.1 11211

grep -E '(^-m |memory|(^-p |port|(^-U |udp|(^-l |listen|(^-c |maxconn|(^-t |threads)' \
  /etc/sysconfig/memcached /etc/default/memcached 2>/dev/null

ls -ld /var/log/memcached 2>/dev/null || true
```

Expected results:

- Memcached is active and enabled.
- TCP and UDP port `11211` are listening.
- Memcached statistics return successfully.
- The configuration reflects 64 MB memory, maximum connections `1024`, bind address `0.0.0.0`, and port `11211`.
- The missing `threads` value has been resolved and verified explicitly.

### Redis instance on port `6379`

```bash
systemctl list-unit-files | grep -E '^redis'

# Replace <redis-service-unit> with the verified platform service unit.
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>

ps aux | grep '[r]edis-server'

ss -tlnp | grep ':6379'

test -f /etc/redis/6379.conf
ls -ld /run/redis
stat -c '%A %U:%G %n' /var/log/redis
```

Use a protected credential mechanism for authentication checks rather than placing the password directly in shell history:

```bash
export REDISCLI_AUTH='<Ansible Vault supplied password>'
redis-cli -p 6379 PING
redis-cli -p 6379 INFO server
redis-cli -p 6379 CONFIG GET requirepass
unset REDISCLI_AUTH
```

Expected results:

- Redis is active and enabled.
- Redis listens on TCP port `6379`.
- Authenticated `PING` returns `PONG`.
- `INFO server` returns Redis server information.
- `CONFIG GET requirepass` confirms that authentication is configured.
- `/run/redis` exists.
- `/var/log/redis` has mode `0755` and owner/group `redis:redis`.

### Redis configuration cleanup for port `6379`

```bash
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf
```

The command must produce no matching lines. Validate the Redis configuration before restarting or reloading the service after any configuration change.

### Service logs

```bash
journalctl -u <redis-service-unit> --no-pager -n 100
journalctl -u memcached --no-pager -n 100
find /var/log/redis -maxdepth 1 -type f -print
```

Determine the actual Redis service unit and log files on the target platform before running operational checks.