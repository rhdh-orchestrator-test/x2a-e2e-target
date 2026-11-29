---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the Memcached instance `memcached` on TCP/UDP port `11211` and one Redis server identified by port `6379`. Memcached is invoked through the `memcached_instance['memcached']` custom resource, while Redis is delegated to the unavailable external `redisio` and `redisio::enable` recipes. The cookbook creates `/var/log/redis` and removes selected replication directives from `/etc/redis/6379.conf`. A hardcoded Redis password must be migrated to Ansible Vault or another approved secret store. The Memcached provider and the Redis dependency implementation are not present in the supplied execution tree, so provider-dependent behavior must be validated before migration.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Package `memcached`; memory `64` MB; listen address `0.0.0.0`; maximum connections `1024`; maximum object size `1m`; ulimit `1024`; experimental options `[]`; extra CLI options `[]`; start and enable actions. Threads are sourced from `node['memcached']['threads']`, which is not defined in the supplied attributes file. The service user and group come from external `service_user` and `service_group` helper variables whose literal values are unavailable.

- **redis-6379**: Redis server identified by port `6379`
  - Location/Path: `/etc/redis/6379.conf`; log directory `/var/log/redis`; base PID directory `/run/redis`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: Password is assigned through `node['redisio']['servers'][0]['requirepass']`; the configured value is hardcoded in the Chef source and must be replaced with a secret variable. The configuration cleanup removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` directives when present. The exact Redis package, service name, user behavior, and provider behavior require validation against the external `redisio` cookbook.

## File Structure

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**

No provider file is present in the supplied directory listing. The `memcached_instance` custom resource is used, but its provider implementation is not included in the reachable file list.

**Templates:**

No templates are present or rendered.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**

No static files are deployed by the reachable recipes.

**Data bags:**

No data bag is referenced by the selected cookbook's reachable execution flow. The detected `nginx_secrets` and `nginx_sites` data bags are unrelated repository catalog entries and must not be migrated as cache credentials or configuration.

## Module Explanation

The cookbook performs operations in this order:

1. **Cache entry recipe** (`cookbooks/cache/recipes/default.rb`):
   - Includes the external `memcached::default` recipe before Redis configuration.
   - Invokes the `memcached_instance['memcached']` custom resource through the included dependency.
   - Assigns one Redis server configuration, identified by port `6379`, with `requirepass` set to the hardcoded value `redis_secure_password_123`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the external `redisio` recipe. The recipe implementation is unavailable, so Redis package installation, configuration generation, account creation, service naming, and startup behavior are unconfirmed.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled.
   - Executes the `ruby_block['fix_redis_config']` resource:
     - Checks whether `/etc/redis/6379.conf` exists.
     - Removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
     - Writes the modified content back to `/etc/redis/6379.conf`.
     - The Ansible implementation should use targeted configuration-line removal or a controlled template while preserving idempotence.
   - Includes `redisio::enable`. The recipe implementation is unavailable; its intended behavior is to enable the Redis service at boot.
   - No `group['redis']` resource is confirmed in the supplied execution tree. Do not add one unless it is confirmed in the external `redisio` implementation.

2. **Memcached dependency recipe** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the custom resource `memcached_instance['memcached']`.
   - Passes the following values:
     - `memory`: `64`
     - `port`: `11211`
     - `udp_port`: `11211`
     - `listen`: `0.0.0.0`
     - `maxconn`: `1024`
     - `user`: external `service_user`
     - `max_object_size`: `1m`
     - `threads`: `node['memcached']['threads']`, with no supplied default
     - `experimental_options`: `[]`
     - `extra_cli_options`: `[]`
     - `ulimit`: `1024`
   - Requests start and enable actions.
   - The provider implementation is not present, so package installation, account creation, directory creation, and service management remain provider-dependent and unconfirmed.

3. **Memcached package-support recipe** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - This file was analyzed as package-support code, but its execution is dependent on the unavailable `memcached_instance` provider and is not independently shown as reachable in the supplied execution tree.
   - Defines package installation for `memcached` with no forced version because `node['memcached']['version']` is `nil`.
   - Defines provider-dependent system group and user creation using external `service_group` and `service_user` values.
   - Defines `/var/log/memcached` with owner and group set to the external service account values and mode `0755`.
   - Defines `/var/run/memcached` with owner and group set to the external service account values and mode `0755`.
   - The user configuration, if used by the provider, specifies system-user behavior, no managed home directory, home `/nonexistent`, comment `Memcached`, shell `/bin/false`, and create/lock actions.

4. **Memcached default attributes** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`):
   - Defines `memcached.version` as `nil`.
   - Defines `memcached.memory` as `64`.
   - Defines `memcached.port` as `11211`.
   - Defines `memcached.udp_port` as `11211`.
   - Defines `memcached.listen` as `0.0.0.0`.
   - Defines `memcached.maxconn` as `1024`.
   - Defines `memcached.max_object_size` as `1m`.
   - Defines empty `memcached.experimental_options`.
   - Defines empty `memcached.extra_cli_options`.
   - Defines `memcached.ulimit` as `1024`.
   - Defines `memcached.logfilepath` as `/var/log/memcached`.
   - Does not define `memcached.threads`; the Ansible role must make an explicit decision for this setting.

## Dependencies

**External cookbook dependencies**: `memcached`, `redisio`, `redisio::enable`. The cookbook metadata file was not present, so metadata-declared dependencies cannot be independently verified beyond these recipe references.

**System package dependencies**: `memcached` is confirmed by the analyzed package-support file. The Redis package name is not confirmed because the `redisio` implementation is unavailable.

**Service dependencies**:
- Memcached instance `memcached`: intended to be started and enabled by `memcached_instance['memcached']`; exact provider behavior is unconfirmed.
- Redis instance `redis-6379`: intended to be configured by `redisio` and enabled by `redisio::enable`; exact service name and implementation are unavailable.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
  - **Provider**: Hardcoded in Chef source
  - **URL**: None detected
  - **Path**: None detected
  - **Data bags**: None referenced by this cookbook

### Redis authentication password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute assignment; current value is `redis_secure_password_123`
- **Usage context**: Redis `requirepass` authentication for instance `redis-6379` on port `6379`
- **Migration requirement**: Store the password in Ansible Vault, an AAP credential, or an approved external secret manager. Do not commit it to a plaintext vars file.

No encrypted data bag, Chef Vault, CyberArk/Conjur integration, environment-variable secret, TLS certificate, private key, database connection string, or additional token was detected in the selected cookbook's supplied execution flow.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`

**Service endpoints to check**:
- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance `redis-6379`: TCP port `6379`
- Redis instance `redis-6379`: no Unix socket specified

**Templates rendered**: None; render count `0`

**Configuration mutations**:
- `/etc/redis/6379.conf` is modified by removing five classes of replication-related directives.

## Pre-flight checks:
```bash
# Memcached instance: memcached
rpm -q memcached 2>/dev/null || dpkg-query -W memcached
systemctl status memcached
systemctl is-enabled memcached
pgrep -a memcached
ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'
stat -c '%A %U:%G %n' /var/log/memcached
stat -c '%A %U:%G %n' /var/run/memcached
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Redis instance: redis-6379
# Confirm the exact service name from the redisio dependency before running these commands.
systemctl status <redis-service-name>
systemctl is-enabled <redis-service-name>
pgrep -a redis
ss -tlnp | grep ':6379'
test -f /etc/redis/6379.conf

# Confirm the password directive exists without printing its value.
grep -n '^requirepass' /etc/redis/6379.conf

# Confirm unwanted replication directives were removed.
if grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected replication directives remain"
  exit 1
else
  echo "Unwanted replication directives are absent"
fi

# Authenticate without placing the password directly in shell history.
read -r -s REDIS_PASSWORD
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 PING
unset REDIS_PASSWORD

# Redis log directory for instance redis-6379
stat -c '%A %U:%G %n' /var/log/redis
journalctl -u <redis-service-name> --no-pager -n 50
```

Expected results:

- The `memcached` package is installed.
- The `memcached` service is active and enabled if the unavailable provider maps the custom resource to that service.
- Memcached TCP and UDP port `11211` are listening on `0.0.0.0`.
- The Memcached protocol check returns a `VERSION` response.
- The Redis service for instance `redis-6379` is active and enabled after its exact service name is confirmed.
- Redis port `6379` is listening.
- `/etc/redis/6379.conf` exists.
- Redis authentication succeeds and `redis-cli PING` returns `PONG`.
- The five unwanted replication directive types are absent.
- `/var/log/redis` is owned by `redis:redis` with mode `0755`, subject to confirmation that the external `redisio` dependency creates the account before the directory resource runs.