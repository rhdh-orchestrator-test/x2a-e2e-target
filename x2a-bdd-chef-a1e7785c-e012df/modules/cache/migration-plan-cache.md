---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache instances: one Memcached instance named `memcached` on TCP/UDP port `11211`, and one Redis server on port `6379`. The entry recipe includes `memcached::default` first, then configures Redis, creates `/var/log/redis`, removes selected replication directives from `/etc/redis/6379.conf` when the file exists, and enables Redis. Memcached uses 64 MB of memory, listens on `0.0.0.0`, and allows 1024 connections. The Redis password must be supplied through an approved secret provider rather than stored in plaintext.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache instance
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Listens on `0.0.0.0`; memory `64` MB; maximum connections `1024`; maximum object size `1m`; ulimit `1024`; experimental and additional CLI options are empty lists; service is enabled and started.
  - Threads: Read from `node['memcached']['threads']`; no default value is defined in the supplied attributes.
  - Service account: `service_user`
  - Service group: `service_group`
  - Package: `memcached`
  - Package version: No explicit version selected; `node['memcached']['version']` is `nil`.
  - Provider status: The `memcached_instance` provider is not present in the supplied execution tree. User, group, directory, and service behavior from `_package.rb` requires provider/dependency confirmation.

- **Redis server on port 6379**: Redis cache instance
  - Location/Path: `/etc/redis/6379.conf`, `/run/redis`, `/var/log/redis`
  - Port/Socket: TCP `6379`
  - Key Config: One Redis server is configured with password authentication through `requirepass`; the password value is omitted. The PID directory is `/run/redis`.
  - Service name: Unresolved because the `redisio` implementation is unavailable.
  - Configuration status: Redis package, service unit, template, service account behavior, and provider implementation require confirmation from the missing `redisio` dependency.

## File Structure

```text
Recipes:
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb

Providers:

Templates:

Attributes:
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb

Files:

Data bags:
No data bag is referenced by the cache cookbook execution flow.
```

No provider or template files are supplied. No static files are deployed by `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default` before Redis resources.
   - Defines one Redis server item named **Redis server on port 6379** in `node['redisio']['servers']`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes the unavailable `redisio::default` recipe.
   - Creates `/var/log/redis`.
   - Executes `ruby_block[fix_redis_config]` to remove selected directives from `/etc/redis/6379.conf` when the file exists.
   - Includes the unavailable `redisio::enable` recipe.

2. **default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the custom resource `memcached_instance['memcached']`.
   - Requests the `:start` and `:enable` actions.
   - Configures memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
   - Passes `node['memcached']['threads']`, whose default is unresolved.
   - Passes empty `experimental_options` and `extra_cli_options` lists.
   - The provider implementation is not supplied, so package installation, account creation, directory creation, configuration-file location, and service-resource behavior require confirmation.

3. **_package** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Contains the visible `package[memcached]` resource with version `node['memcached']['version']`, which resolves to `nil`.
   - Contains system group and user resources using the unresolved names `service_group` and `service_user`.
   - Contains directory resources for `/var/log/memcached` and `/var/run/memcached`.
   - This recipe is present in the supplied directory listing, but its reachability through the custom-resource provider is not verified. Treat these package, identity, and filesystem details as requiring provider/dependency confirmation.

4. **Redis configuration and cleanup**:
   - Redis server item: **Redis server on port 6379**.
   - Redis port: `6379`.
   - Redis authentication: `requirepass` is configured; the literal secret is omitted.
   - Redis PID directory: `/run/redis`.
   - Redis configuration file: `/etc/redis/6379.conf`.
   - If the configuration file exists, remove complete lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - The exact ownership, mode, recursive setting, Redis package, service unit, and configuration template require confirmation because the relevant `redisio` recipes are unavailable.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint; implementation unavailable

**System package dependencies**:
- `memcached`
- Redis package: unresolved; determine from the target platform or the missing `redisio` implementation

**Service dependencies**:
- Memcached service: started and enabled by `memcached_instance['memcached']`; exact provider behavior requires confirmation
- Redis service: enabled by `redisio::enable`; exact service name is unresolved

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
  - **Provider**: Chef recipe source assignment
  - **URL**: Not applicable
  - **Path**: `cookbooks/cache/recipes/default.rb`
  - **Source expression**: `node.default['redisio']['servers'][0]['requirepass']`
  - **Current storage**: Hardcoded in a Chef recipe attribute assignment; the literal value is intentionally omitted

### Redis Password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`; migrated Ansible variable `redis_requirepass`
- **Inputs**:
  - `node.default['redisio']['servers']`
  - Redis port: `6379`
  - `requirepass`: secret value supplied by the approved secret mechanism
  - `node.default['redisio']['base_piddir']`: `/run/redis`
- **Source file(s)**:
  - Definition and password assignment: `cookbooks/cache/recipes/default.rb`
  - PID directory and Redis recipe inclusion: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef recipe value
- **Usage context**: Redis authentication; the value becomes the Redis `requirepass` setting.
- **Migration handling**: Populate `redis_requirepass` from Ansible Automation Platform credentials, Ansible Vault, or another approved secret backend. Do not reproduce the Chef literal in plaintext. The generated Redis configuration does not require an operator-supplied credential beyond the value retrieved from the selected secret provider.

No data bag, Chef Vault, CyberArk, Conjur, environment-variable secret, TLS certificate, private key, or database credential reference was found in the reachable cache cookbook flow.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`, if generated
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- The Memcached service configuration file, after its path is confirmed
- The Redis service unit or init configuration, after its name is confirmed

**Service endpoints to check**:
- Memcached TCP `11211`
- Memcached UDP `11211`
- Redis TCP `6379`

**Templates rendered**:
- None in the supplied reachable execution flow; render count `0`

**Configuration values to verify**:
- Memcached instance `memcached`: TCP/UDP `11211`, listen address `0.0.0.0`, memory `64` MB, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`
- Redis instance **Redis server on port 6379**: port `6379`, password authentication enabled, PID directory `/run/redis`
- `/etc/redis/6379.conf` contains no active lines beginning with the five specified replication-related directives after cleanup

## Pre-flight checks:

```bash
# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
pgrep -a memcached
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
printf "version\r\n" | nc -w 2 127.0.0.1 11211
printf "stats\r\n" | nc -w 2 127.0.0.1 11211 | grep -E 'STAT version|STAT curr_connections|STAT limit_maxbytes'
stat -c '%A %U %G' /var/log/memcached
stat -c '%A %U %G' /var/run/memcached
getent passwd service_user
getent group service_group

# Redis instance: Redis server on port 6379
# Replace the placeholder with the service name resolved from redisio.
systemctl status <resolved-redis-service-name>
systemctl is-enabled <resolved-redis-service-name>
systemctl is-active <resolved-redis-service-name>
pgrep -a redis
ss -ltnp | grep ':6379'
test -f /etc/redis/6379.conf
grep -q '^port[[:space:]]\+6379' /etc/redis/6379.conf
grep -q '^requirepass[[:space:]]' /etc/redis/6379.conf
grep -q '^pidfile[[:space:]]' /etc/redis/6379.conf
! grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
stat -c '%A %U %G' /var/log/redis
ls -ld /run/redis

# Supply the Redis password through the approved secret mechanism.
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" PING
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO server | grep -E 'redis_version|tcp_port'
redis-cli -h 127.0.0.1 -p 6379 PING

# Service logs after resolving the Redis service name and log location.
journalctl -u <resolved-redis-service-name> --no-pager -n 100

# Network and filesystem checks
ss -ltnp | grep -E ':6379|:11211'
ss -lunp | grep ':11211'
df -h /var/log/redis
df -h /var/log/memcached
```

Expected results:

- Instance `memcached` is enabled, active, listening on TCP and UDP port `11211`, and configured with the specified memory and connection settings.
- Instance `memcached` uses the resolved system account and group, with `/var/log/memcached` and `/var/run/memcached` present if the provider confirms those resources.
- Instance **Redis server on port 6379** is enabled and active under the service name resolved from `redisio`.
- Redis listens on TCP port `6379`, requires authentication, and uses `/run/redis` for PID files.
- The Redis configuration contains none of the five removed directive families.
- The Redis password is supplied only through the approved secret mechanism and is not printed in command output or stored in shell history.