---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures one Memcached instance named `memcached` and one Redis server configured on port `6379`. The Memcached wrapper requests installation, startup, and enablement with a 64 MB allocation, TCP/UDP port `11211`, and bind address `0.0.0.0`; the detailed package, account, and directory behavior is based on reachable dependency files but is not confirmed by the supplied structured execution summary. The Redis wrapper sets authentication, the PID directory `/run/redis`, and the log directory `/var/log/redis`, then removes selected replication directives from `/etc/redis/6379.conf`. The `redisio` and `redisio::enable` recipes are missing, so Redis installation, configuration, service naming, and enablement must be implemented and validated separately in Ansible.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Package: `memcached`
  - Package version: `nil` / distribution default; no pinned version is configured
  - Memory: `64` MB
  - TCP port: `11211`
  - UDP port: `11211`
  - Listen address: `0.0.0.0`
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Threads: `node['memcached']['threads']`; no supplied default was identified
  - Experimental options: Empty
  - Additional CLI options: Empty
  - Ulimit: `1024`
  - Log directory: `/var/log/memcached`
  - Runtime directory: `/var/run/memcached`
  - Service account: Passed as `service_user`; the account implementation is present in `_package.rb`, but its runtime resolution is not confirmed by the supplied structured execution summary
  - Actions: `start`, `enable`

- **Redis server on port `6379`**: Redis cache service
  - Port: `6379`
  - Authentication password: `redis_secure_password_123`
  - PID directory: `/run/redis`
  - Configuration file: `/etc/redis/6379.conf`
  - Log directory: `/var/log/redis`
  - Log directory owner: `redis`
  - Log directory group: `redis`
  - Log directory mode: `0755`
  - Enablement: Requested through `redisio::enable`
  - Replication-related setting: `replicaservestaledata` is set to `nil`
  - Post-configuration cleanup removes matching lines for:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`
  - Package name, service unit, and installation provider: Not available; validate against the target platform and selected Ansible Redis implementation

## File Structure

**MANDATORY: Preserve this section from the original plan.**

Only files participating in the supplied cookbook flow or its reachable Memcached dependency are listed below. The Redis dependency recipes are reported as missing and therefore are not listed as executable files.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

The `memcached_instance` custom resource is used, but its provider path is not included in the supplied structured analysis or directory listing.

**Templates:**
```text
```

No templates are rendered by the reachable files.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

No data bags are referenced by the reachable `cache` execution flow.

The supplied validation notes report 11 analyzed files, but the complete inventory of those 11 files was not provided. The listing above is therefore the complete supplied directory listing, not a verified inventory of all analyzed files.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached`.
   - Assigns one Redis server configuration on port `6379`.
   - Sets the Redis password to `redis_secure_password_123`.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the recipe file is reported as missing.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Runs `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Removes lines matching:
     - `^replica-serve-stale-data.*$`
     - `^replica-read-only.*$`
     - `^repl-ping-replica-period.*$`
     - `^client-output-buffer-limit.*$`
     - `^replica-priority.*$`
   - Includes `redisio::enable`; the recipe file is reported as missing.
   - Does not explicitly notify a Redis restart or reload after the cleanup block.
   - Redis installation, configuration, and enablement behavior beyond these wrapper-level operations is unverified because the dependency recipes are unavailable.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance['memcached']`.
   - Requests actions `start` and `enable`.
   - Passes memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, empty experimental options, empty additional CLI options, and ulimit `1024`.
   - Passes `service_user` as the service user.
   - Passes `node['memcached']['threads']`; no default value was supplied.
   - The provider path is not present in the supplied structured analysis or directory listing.

3. **Memcached package and account preparation** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Declares `package[memcached]` with version `node['memcached']['version']`, which resolves to `nil` in the supplied attribute listing.
   - Declares a system group resource named `service_group`.
   - Declares a locked system user resource named `service_user` with:
     - Group: `service_group`
     - Home: `/nonexistent`
     - Home management disabled
     - Comment: `Memcached`
     - Shell: `/bin/false`
     - Actions: `create`, `lock`
   - Creates `/var/log/memcached` with mode `0755`.
   - Creates `/var/run/memcached` with mode `0755`.
   - The supplied validation notes indicate that these `_package.rb` resources are not represented in the structured execution tree; treat them as dependency-file details requiring verification.

4. **`redisio`** (missing recipe; expected path unavailable):
   - The wrapper requests one Redis server on port `6379`.
   - The wrapper supplies the Redis password and `replicaservestaledata: nil`.
   - The wrapper sets the base PID directory to `/run/redis`.
   - The Ansible migration must provide the installation and configuration behavior.
   - The Redis package name, configuration mechanism, service unit, and exact generated configuration cannot be confirmed from the supplied files.

5. **`redisio::enable`** (missing recipe; expected path unavailable):
   - The wrapper requests Redis enablement.
   - The Ansible migration must enable and start the Redis service after configuration.
   - The service unit name must be determined on the target platform.

## Dependencies

**External cookbook dependencies**:
- `memcached`, constraint `~> 6.0`
- `redisio`, no version constraint

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:
- `memcached`
- Redis package: not specified in the supplied reachable files; select and validate it for the target platform and Ansible implementation

**Service dependencies**:
- Memcached: `memcached`, requested to start and enable
- Redis: installation requested through `redisio`; enablement requested through `redisio::enable`, both unavailable

## Credentials

**Detection Summary**: 1 credential detected in 1 file based on the supplied migration-plan content. The supplied structured summary does not independently verify the complete credential scan.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None detected
  - **Path**: None; assigned directly to the Redis server configuration
  - **Referenced data bags**: None

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Value**: `redis_secure_password_123`
- **Current storage**: Hardcoded recipe value
- **Usage context**: Redis password authentication for the server listening on port `6379`
- **Migration storage**: Move to Ansible Vault under a variable such as `redis_password`
- **Logging requirement**: Do not expose the password in task output, command history, or unprotected logs

No TLS certificate, private key, database connection string, API key, or token reference was identified in the supplied reachable cookbook content. These negative findings are subject to the credential-scan completeness limitation noted above.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis Unix socket: none configured in the supplied files

**Templates rendered**:
- None; render count `0`

**Expected service state**:
- Instance `memcached` is running and enabled at boot.
- The Redis server on port `6379` is authenticated and enabled at boot.
- `/etc/redis/6379.conf` does not contain the five removed directive families after cleanup.
- A changed Redis configuration causes the actual Redis service to restart or reload through an Ansible handler.

## Pre-flight checks

### Instance `memcached`

```bash
# Confirm the package is installed
dpkg -l memcached 2>/dev/null || rpm -q memcached

# Confirm service state and enablement
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Confirm the process
ps aux | grep '[m]emcached'

# Confirm TCP port 11211
ss -tlnp | grep ':11211'
printf "version\r\n" | nc -w 2 localhost 11211

# Verify a TCP set/get round trip
printf "set migration_check 0 60 5\r\ncheck\r\nget migration_check\r\nquit\r\n" |
  nc -w 2 localhost 11211

# Confirm UDP port 11211 where exposed by the platform
ss -ulnp | grep ':11211'
netstat -ulnp 2>/dev/null | grep ':11211'

# Verify directories
stat -c '%A %U:%G %n' /var/log/memcached
stat -c '%A %U:%G %n' /var/run/memcached

# Confirm configured process limits where available
systemctl show memcached | grep -E 'LimitNOFILE|LimitNPROC'
```

### Redis server on port `6379`

```bash
# Identify the service unit selected by the target platform
systemctl list-unit-files | grep -E '^redis'
systemctl status redis redis-server 2>/dev/null

# Confirm the configuration file exists
test -f /etc/redis/6379.conf

# Inspect relevant configuration values
grep -E '^(port|requirepass|pidfile|dir|logfile)' /etc/redis/6379.conf

# Verify the cleanup directives are absent
if grep -Eq '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected removed Redis directives are still present"
  exit 1
else
  echo "Redis cleanup directives are absent"
fi

# Use the Ansible Vault value without placing the password in command history
export REDISCLI_AUTH='<retrieve-from-Ansible-Vault>'

redis-cli -p 6379 PING
redis-cli -p 6379 INFO server | grep -E 'redis_version|tcp_port'
redis-cli -p 6379 SET migration_check 'ok' EX 60
redis-cli -p 6379 GET migration_check

unset REDISCLI_AUTH

# Confirm the TCP listener
ss -tlnp | grep ':6379'
netstat -tlnp 2>/dev/null | grep ':6379'

# Verify Redis directories
stat -c '%A %U:%G %n' /run/redis
stat -c '%A %U:%G %n' /var/log/redis

# Inspect recent logs using the discovered service unit
journalctl -u redis --no-pager -n 50 2>/dev/null
journalctl -u redis-server --no-pager -n 50 2>/dev/null

# Confirm final service state using the discovered service unit
systemctl is-enabled redis 2>/dev/null || systemctl is-enabled redis-server
systemctl is-active redis 2>/dev/null || systemctl is-active redis-server
```

Expected Redis results include `PONG`, a successful `SET`, a returned value of `ok`, and an active listener on port `6379`.