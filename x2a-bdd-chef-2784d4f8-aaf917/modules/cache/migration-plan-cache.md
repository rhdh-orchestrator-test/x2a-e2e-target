---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the Memcached instance `memcached` and one Redis server on port `6379`. Memcached is started and enabled through the `memcached_instance` custom resource with 64 MB memory, TCP/UDP port `11211`, listen address `0.0.0.0`, and other defined limits. Redis is configured with authentication, PID directory `/run/redis`, log directory `/var/log/redis`, and configuration cleanup for selected replication directives. Redis installation and service implementation are supplied by the external `redisio` cookbook, whose recipe files are unavailable in the supplied execution tree.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Location/Path: `/var/log/memcached`; runtime path `/var/run/memcached`
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Package: `memcached`
    - Version: Unpinned; `node['memcached']['version']` defaults to `nil`
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Ulimit: `1024`
    - Threads: Receives `node['memcached']['threads']`; no value is defined in the supplied attributes file
    - Experimental options: Empty list
    - Extra CLI options: Empty list
    - Service account: Receives the cookbook-defined `service_user`; the resolved value is not present in the supplied files
    - Actions: `start`, `enable`

- **Redis server on port `6379`**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP port `6379`; no Unix socket configured
  - Key Config:
    - One entry in `node['redisio']['servers']`
    - Authentication enabled through the recipe’s `requirepass` setting; the secret value is omitted
    - Service account: `redis`
    - Redis configuration directives removed:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Intended service action: enable at boot through `redisio::enable`
    - Exact Redis package and systemd service name are unresolved because the `redisio` recipes are unavailable

There is no explicit loop in the reachable source for the Redis server collection. The cookbook assigns one server configuration entry with port `6379`; the `redisio` dependency is expected to consume that configuration.

## File Structure

The following files are the only files from the supplied source listing used or referenced by the reachable execution flow.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

The `memcached_instance` custom resource is used, but no provider file was listed in the supplied execution tree or directory listing. The `redisio` recipes are also unavailable.

**Templates:**
```text
```

No templates are rendered by the reachable cookbook flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**
```text
```

No data bag is referenced by the reachable execution flow. The detected `nginx_secrets/site` and `nginx_sites/*` entries are repository-level catalog entries unrelated to this cookbook.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the external `memcached` recipe.
   - Declares one Redis server configuration entry on port `6379`.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes the external `redisio` recipe.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation.
   - Removes selected directives from `/etc/redis/6379.conf` when the file exists.
   - Includes `redisio::enable` to enable Redis at boot.
   - Resources used:
     - `directory[/var/log/redis]`
     - `ruby_block[fix_redis_config]`
   - Files/templates deployed: None.
   - Iterations: None.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Declares the custom resource `memcached_instance 'memcached'`.
   - Configures 64 MB memory, TCP and UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
   - Passes through the unresolved `node['memcached']['threads']` and cookbook-defined `service_user` values.
   - Uses empty experimental-options and extra-CLI-options lists.
   - Starts and enables the `memcached` instance.
   - Resources used: `memcached_instance[memcached]`.
   - Files/templates deployed: Provider-specific paths cannot be identified because no provider file is present.
   - Iterations: None.

3. **External `redisio` recipe** (recipe unavailable):
   - Expected to install and configure Redis using the server entry defined by `cache::default`.
   - Exact package name, templates, resources, and service name cannot be determined from the supplied execution tree.
   - Files/templates deployed: Unavailable from the supplied source.
   - Iterations: None.

4. **External `redisio::enable` recipe** (recipe unavailable):
   - Intended to enable the Redis service at boot.
   - Exact service unit name cannot be determined from the supplied execution tree.
   - Iterations: None.

### Redis configuration cleanup

`ruby_block[fix_redis_config]` operates on `/etc/redis/6379.conf`. If the file exists, it reads the complete file, removes lines beginning with the following directives, and writes the result back:

- `replica-serve-stale-data`
- `replica-read-only`
- `repl-ping-replica-period`
- `client-output-buffer-limit`
- `replica-priority`

The Ansible equivalent should use a `replace` task or managed configuration template. The Chef source does not declare an explicit service notification, so a restart or reload should only be added if required by the selected Redis implementation.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- `memcached`, package version unpinned
- Redis package name unresolved because the `redisio` recipe is unavailable

**Service dependencies**:

- Memcached is started and enabled by `memcached_instance[memcached]`
- Redis is intended to be enabled by `redisio::enable`
- The exact Redis systemd service name is unresolved
- The `redis` service account and group are required for `/var/log/redis`; this is an Ansible prerequisite inferred from directory ownership, not a confirmed Chef `group` resource

**Supported platforms from metadata**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe; migrate to Ansible Vault
  - **URL**: None detected
  - **Path**: None detected

No data bag, Chef Vault, CyberArk, Conjur, or external secret-manager lookup is used by the reachable cookbook flow.

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Server port: `node.default['redisio']['servers'][0]['port']` → `6379`
  - Password field: `node.default['redisio']['servers'][0]['requirepass']`
  - PID directory: `node.default['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — defines the Redis server configuration and password
  - `cookbooks/cache/recipes/default.rb` — consumes the configuration through `redisio` and `redisio::enable`
- **Current storage**: Hardcoded Chef attribute value
- **Recommended Ansible storage**: Ansible Vault variable, such as `redis_requirepass`
- **Usage context**: Redis client authentication on TCP port `6379`
- **Secret origin**: Supplied directly by the Chef recipe; the migrated value must be supplied through Ansible Vault
- **Literal value**: Omitted

No TLS certificate, private key, database connection string, API token, environment-variable secret, data bag lookup, Chef Vault lookup, or CyberArk integration was detected.

## Checks for the Migration

**Files to verify**:

- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`
- `/etc/redis/6379.conf`

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `127.0.0.1:6379` or the configured bind address
- Unix sockets: None configured

**Templates rendered**:

- None identified; render count `0`

**Resource verification**:

- `memcached_instance[memcached]`: 1 custom resource
- `directory[/var/log/redis]`: 1 resource
- `ruby_block[fix_redis_config]`: 1 resource
- Included recipes: `memcached`, `redisio`, and `redisio::enable`

## Pre-flight checks:

```bash
# Memcached instance: identify and verify the service
systemctl list-unit-files | grep -E '^memcached'
systemctl status memcached
systemctl is-enabled memcached

# Memcached instance: verify TCP connectivity
printf "version\r\n" | nc -w 2 127.0.0.1 11211

# Memcached instance: verify statistics
printf "stats\r\n" | nc -w 2 127.0.0.1 11211

# Memcached instance: verify TCP and UDP listeners
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'

# Memcached instance: verify runtime and log directories
ls -ld /var/log/memcached
ls -ld /var/run/memcached

# Redis instance: verify configuration file and non-secret settings
test -f /etc/redis/6379.conf
grep -E '^(port|pidfile)' /etc/redis/6379.conf

# Redis instance: verify removed directives are absent
if grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected Redis directives remain"
  exit 1
fi

# Redis instance: identify and verify the resolved service unit
systemctl list-unit-files | grep -E 'redis'
systemctl list-units --type=service | grep -E 'redis'
systemctl status <resolved-redis-service-unit>
systemctl is-enabled <resolved-redis-service-unit>

# Redis instance: verify TCP listener
ss -ltnp | grep ':6379'

# Redis instance: authenticate without exposing the password
read -r -s REDISCLI_AUTH
export REDISCLI_AUTH
redis-cli -h 127.0.0.1 -p 6379 PING
unset REDISCLI_AUTH

# Redis instance: verify directories and ownership
ls -ld /var/log/redis
ls -ld /run/redis
stat -c '%U:%G %a %n' /var/log/redis

# Redis instance: inspect recent logs without printing credentials
journalctl -u <resolved-redis-service-unit> --no-pager -n 50
```

Expected results:

- Memcached is active and enabled.
- Memcached accepts TCP connections and exposes statistics.
- Memcached listens on TCP and UDP port `11211`.
- Redis is active and enabled under the service unit selected by the target implementation.
- Redis listens on TCP port `6379`.
- Redis authentication succeeds without exposing the password.
- `/var/log/redis` exists with mode `0755` and ownership `redis:redis`.
- `/run/redis` exists and is used as the Redis PID directory.
- None of the five removed Redis directive families remain in `/etc/redis/6379.conf`.
