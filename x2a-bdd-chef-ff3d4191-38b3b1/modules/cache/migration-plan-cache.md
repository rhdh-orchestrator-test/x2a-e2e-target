---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the Memcached instance named `memcached` and a Redis server configured on port `6379`. The supplied plan identifies Memcached settings of 64 MB, TCP/UDP port `11211`, listen address `0.0.0.0`, maximum 1024 connections, and maximum object size `1m`; these dependency attributes are reported by the source plan but are not independently represented in the supplied structured validation summary. Redis uses `/etc/redis/6379.conf`, `/run/redis` for PID files, `/var/log/redis` for logs, and password authentication with the source value `redis_secure_password_123`. The Redis implementation recipes are unavailable, so the Ansible migration must explicitly install, configure, enable, and start the Redis service.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Distribution-specific Memcached configuration location; no Chef template or destination is supplied
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Listen address `0.0.0.0`; memory `64` MB; maximum connections `1024`; maximum object size `1m`; service user `service_user`; ulimit `1024`; empty experimental and extra CLI option lists; no explicit version. The `threads` value is sourced from `node['memcached']['threads']`, but no default is present in the supplied attributes file. The Ansible role must define or preserve the target platform’s effective default.

- **redis-6379**: Redis cache server configured on port `6379`
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: Authentication required; source password `redis_secure_password_123`; log directory owner `redis`, group `redis`, mode `0755`; replication-related directives removed from the configuration. The Redis service is intended to be enabled by `redisio::enable`, but that recipe is unavailable.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
Recipes:
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb

Providers:
[none supplied]

Templates:
[none supplied]

Attributes:
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb

Files:
[none supplied]

Referenced but inactive files:
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/disabled.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/enforcing.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/permissive.rb
```

No provider file is supplied for `memcached_instance`; its implementation is external to the supplied execution tree. No templates or static files are deployed by the supplied recipes.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes the external Memcached recipe.
   - Assigns one Redis server configuration for port `6379`.
   - Sets the Redis base PID directory to `/run/redis`.
   - Includes the unavailable `redisio` installation/configuration recipe; Ansible must implement its equivalent explicitly.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Removes complete lines matching `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
   - Includes the unavailable `redisio::enable` recipe; Ansible must enable and start the Redis service for port `6379`.
   - The source plan documents a hardcoded Redis `requirepass` value of `redis_secure_password_123`. The supplied structured validation summary does not independently show the assignment, so the migration should verify the source before implementation and move the value to Ansible Vault.

   **Iterations:** No `.each` loops are present. The Redis collection contains one explicitly configured item: port `6379`.

2. **default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes the external custom resource `memcached_instance[memcached]`.
   - The provider implementation is not present in the supplied files.
   - The source plan reports actions `start` and `enable`.
   - The source plan reports the following properties, but the supplied structured validation summary does not independently expose the custom resource actions or attribute values:
     - Memory `64` MB
     - TCP port `11211`
     - UDP port `11211`
     - Listen address `0.0.0.0`
     - Maximum connections `1024`
     - Service user `service_user`
     - Maximum object size `1m`
     - Threads from `node['memcached']['threads']`
     - Empty `experimental_options`
     - Empty `extra_cli_options`
     - Ulimit `1024`
   - The Ansible implementation must replace the custom resource with explicit package, configuration, service-start, and service-enable tasks.
   - No `.each` loops are present.

3. **Redis implementation reference** (`redisio`, unavailable):
   - The execution tree references `redisio`, but its recipe file was not supplied.
   - The migration must install and configure the distribution-appropriate Redis server.
   - The implementation must preserve the configured Redis port `6379`, PID directory `/run/redis`, log directory `/var/log/redis`, authentication requirement, and configuration cleanup behavior.

4. **Redis enablement reference** (`redisio::enable`, unavailable):
   - The execution tree references `redisio::enable`, but its recipe file was not supplied.
   - The Ansible implementation must enable and start the service corresponding to the Redis configuration on port `6379`.
   - The exact Redis package and systemd unit names must be determined for the target operating system rather than inferred from the unavailable Chef dependency.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint shown

**System package dependencies**:
- A distribution-appropriate Memcached package
- A distribution-appropriate Redis server package

The supplied cookbook does not establish exact package names. The Ansible role must verify package names for the supported target platforms: Ubuntu `>= 18.04` and CentOS `>= 7.0`.

**Service dependencies**:
- Memcached service for instance `memcached`
- Redis service for the server configured on port `6379`
- Exact Redis systemd unit name is not established by the supplied execution tree.

## Credentials

**Detection Summary**: 1 credential reported in 1 file; the supplied structured validation summary does not independently expose the credential assignment.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None detected
  - **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute value
- **Value**: `redis_secure_password_123`
- **Usage context**: Redis `requirepass` authentication for the Redis server configured on port `6379`
- **Migration handling**: Store the migrated value in Ansible Vault under a variable such as `redis_password`. Do not commit the literal value to defaults or ordinary vars files. Render it with restrictive permissions or use the supported authentication mechanism for the target Redis version.

No `data_bag_item`, `encrypted_data_bag_item`, `chef_vault_item`, `ChefVault::Item`, CyberArk, Conjur, AWS Secrets Manager, or environment-variable secret references were detected.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- Distribution-specific Memcached configuration file

**Service endpoints to check**:
- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance `redis-6379`: TCP `0.0.0.0:6379`, unless the verified Redis implementation specifies another bind address
- Unix sockets: none specified

**Templates rendered**:
- None; `0` templates are rendered by the supplied Chef recipes.

**Configuration transformations**:
- Remove active lines beginning with:
  - `replica-serve-stale-data`
  - `replica-read-only`
  - `repl-ping-replica-period`
  - `client-output-buffer-limit`
  - `replica-priority`
- The transformation must be idempotent.

## Pre-flight checks:

```bash
# Confirm supported operating system and package availability
cat /etc/os-release
command -v apt-cache >/dev/null 2>&1 && apt-cache policy memcached redis-server
command -v yum >/dev/null 2>&1 && yum info memcached redis

# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'
printf "version\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
printf "stats\r\nquit\r\n" | nc -w 2 127.0.0.1 11211

# Verify Memcached instance settings where exposed by the installed version
# Confirm approximately 64 MB memory and maximum connections of 1024.
# Confirm the configured service user and listen address 0.0.0.0.

# Redis instance: redis-6379
test -f /etc/redis/6379.conf
test -d /run/redis
test -d /var/log/redis
stat -c '%A %U %G %n' /var/log/redis
ls -ld /run/redis

# Verify Redis configuration and removed directives
grep -E '^(requirepass|port|pidfile)' /etc/redis/6379.conf
if grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
    echo "Removed Redis directives are still present"
    exit 1
fi

# Replace this placeholder with the exact verified unit name deployed for redis-6379.
systemctl is-active <redis-6379-service-unit>
systemctl is-enabled <redis-6379-service-unit>
ps aux | grep '[r]edis-server'
ss -tlnp | grep ':6379'

# Redis authentication checks
redis-cli -p 6379 PING
# Expected: authentication error, not PONG.

redis-cli -p 6379 -a '<redis_password_from_ansible_vault>' PING
# Expected: PONG.

redis-cli -p 6379 -a '<redis_password_from_ansible_vault>' INFO server
redis-cli -p 6379 -a '<redis_password_from_ansible_vault>' INFO replication

# Redis logs
journalctl -u <redis-6379-service-unit> --no-pager -n 100

# Check for configuration parse errors, authentication errors, and permission
# errors involving /run/redis or /var/log/redis.

# Idempotence
# Run the Ansible playbook twice and confirm:
# - The second run produces no unexpected configuration changes.
# - The five removed directives do not reappear.
# - Memcached instance memcached remains enabled and running.
# - Redis instance redis-6379 remains enabled and running.
# - /var/log/redis remains owned by redis:redis with mode 0755.
# - The Redis password remains sourced from Ansible Vault.
```