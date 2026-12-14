---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache services: the `memcached` instance and one Redis instance named `6379`. Memcached is installed, configured, started, and enabled through the `memcached_instance[memcached]` custom resource. Redis is configured through the `redisio` dependency with password authentication, a `/run/redis` PID directory, a `/var/log/redis` log directory, and removal of five replication-related directives from `/etc/redis/6379.conf`. The `redisio` recipes are unavailable in the supplied execution tree, so the Ansible implementation must resolve the Redis package, service unit, configuration, and data-directory details for the target platform.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: Package `memcached`; memory `64` MB; listen address `0.0.0.0`; maximum connections `1024`; maximum object size `1m`; threads from `node['memcached']['threads']`, which is unresolved; file descriptor limit `1024`; empty experimental and additional CLI option lists; started and enabled

- **6379**: Redis cache server
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config: Password authentication enabled through `requirepass`; log directory owned by `redis:redis` with mode `0755`; five replication-related directives removed from the final configuration; Redis package and service unit are unresolved because `redisio` is unavailable

## File Structure

**MANDATORY: Preserve this section from the original plan.**

### Recipes

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

### Providers

No provider file path was supplied in the execution tree or directory listing.

The `memcached_instance[memcached]` custom resource is used, but its provider implementation is not included in the supplied reachable file list.

### Templates

No templates are rendered by the reachable execution flow.

### Attributes

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

### Files

No static files are deployed by `cookbook_file` or `remote_file` resources.

### Data Bags

No data bags are referenced by the reachable execution flow. The repository catalog contains `nginx_secrets` and `nginx_sites` items, but they are unrelated to this cookbook and must not be migrated as part of `cache`.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Sets `node['redisio']['servers']` to exactly one Redis server item, port `6379`, with password authentication enabled and `replicaservestaledata` set to `nil`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `memcached::default`.
   - Includes `redisio`.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes the `fix_redis_config` Ruby block against `/etc/redis/6379.conf`.
   - Includes `redisio::enable`.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource, `memcached_instance[memcached]`.
   - Requests actions `:start` and `:enable`.
   - Configures memory `64` MB, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, and ulimit `1024`.
   - Passes `node['memcached']['threads']`; no default value is defined in the supplied attributes.
   - Passes empty experimental-options and extra-CLI-options lists.
   - Passes `service_user` as the service account.
   - Uses the package implementation in `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`.
   - Iterations: one Memcached item, `memcached`.

3. **`memcached` package setup** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Installs package `memcached`, using `node['memcached']['version']`; its default is `nil`, so the platform package-manager version is used.
   - Creates the system `service_group` unless `service_user` already resolves through `getent passwd`.
   - Creates and locks the system `service_user` with home `/nonexistent`, shell `/bin/false`, comment `Memcached`, no managed home directory, and group `service_group`.
   - Creates the configured log directory, defaulting to `/var/log/memcached`, owned by `service_user:service_group` with mode `0755`.
   - Creates `/var/run/memcached`, owned by `service_user:service_group` with mode `0755`.
   - The custom-resource provider implementation and any provider templates are not present in the supplied file list.

4. **`redisio`** (`redisio/recipes/default.rb`, unavailable):
   - The source invokes `include_recipe 'redisio'`, but the Redis recipe was not found in the execution tree.
   - The intended Redis collection contains exactly one item, port `6379`.
   - Password authentication is enabled through the `requirepass` setting.
   - The PID base directory is `/run/redis`.
   - The missing recipe does not establish the Redis package name, service unit name, exact configuration template, exact data directory, exact log file, or whether the service starts during this include.
   - The Ansible role must resolve these values from the actual `redisio` dependency or the target platform.

5. **`fix_redis_config` Ruby block** (`cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the complete file and removes lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - The Ansible implementation should use a deterministic template or carefully scoped replacements and ensure all five directives are absent.

6. **`redisio::enable`** (`redisio/recipes/enable.rb`, unavailable):
   - The source invokes `include_recipe 'redisio::enable'`.
   - The intended behavior is to enable Redis, but the service unit name and implementation are unavailable.
   - The Ansible role must identify and enable the correct Redis service for the target platform.

### Attributes

#### Memcached attributes

Source:

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

| Attribute | Default |
|---|---:|
| `node['memcached']['version']` | `nil` |
| `node['memcached']['memory']` | `64` |
| `node['memcached']['port']` | `11211` |
| `node['memcached']['udp_port']` | `11211` |
| `node['memcached']['listen']` | `0.0.0.0` |
| `node['memcached']['maxconn']` | `1024` |
| `node['memcached']['max_object_size']` | `1m` |
| `node['memcached']['experimental_options']` | `[]` |
| `node['memcached']['extra_cli_options']` | `[]` |
| `node['memcached']['ulimit']` | `1024` |
| `node['memcached']['logfilepath']` | `/var/log/memcached` |

`node['memcached']['threads']` is referenced by the custom resource but is not defined in the supplied default attributes. It must remain an unresolved input unless the target configuration supplies it.

#### Redis attributes

Defined directly in `cookbooks/cache/recipes/default.rb`:

- `node['redisio']['servers']`: one item named by port `6379`
- `node['redisio']['servers'][0]['port']`: `6379`
- `node['redisio']['servers'][0]['requirepass']`: supplied sensitive value, omitted
- `node['redisio']['servers'][0]['replicaservestaledata']`: `nil`
- `node['redisio']['base_piddir']`: `/run/redis`

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint specified

**System package dependencies**:

- `memcached`
- Redis package name unresolved because the `redisio` recipe is unavailable

**Service dependencies**:

- Memcached service managed through `memcached_instance[memcached]`
- Redis service intended to be enabled through `redisio::enable`; service unit name unresolved

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Internal Chef attribute assignment; no external secret provider detected
  - **URL**: None detected
  - **Path**: No vault, data bag, CyberArk, Conjur, or external secret-manager path detected

### Redis Password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node['redisio']['servers']`
  - Server port: `node['redisio']['servers'][0]['port']` → `6379`
  - Authentication setting: `node['redisio']['servers'][0]['requirepass']`
  - Configuration file later modified by the Ruby block: `/etc/redis/6379.conf`
- **Source file(s)**:
  - Defined in `cookbooks/cache/recipes/default.rb`
  - Consumed by the Redis configuration generated by the unavailable `redisio` dependency
- **Current storage**: Supplied directly through a hardcoded Chef attribute assignment; the secret value is omitted
- **Usage context**: Redis authentication through the `requirepass` configuration directive
- **Secret origin**: Supplied by the source recipe; it is not retrieved from an external provider and is not generated locally
- **Migration handling**: Store the value in Ansible Vault or an AAP credential-backed variable. Do not commit it to plaintext variable files or templates.

No references were detected to `data_bag_item`, `Chef::EncryptedDataBagItem.load`, `chef_vault_item`, `ChefVault::Item`, `conjur_variable`, CyberArk data bags, `node['vault']`, `node['secrets']`, environment-variable secrets in templates, TLS certificates, private keys, or credential-bearing database connection strings. The encrypted `nginx_secrets/site` data bag is unrelated repository catalog data and is not used by the reachable `cache` execution flow.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/var/log/memcached`
- `/var/run/memcached`
- `/var/log/redis`
- `/etc/redis/6379.conf`
- `/run/redis`

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `0.0.0.0:6379` or the target platform’s configured bind address
- Unix sockets: none specified
- Redis PID directory: `/run/redis`

**Templates rendered**:

- No templates rendered by the supplied reachable execution flow
- Redis template rendering cannot be confirmed because `redisio` is unavailable

## Pre-flight checks:

```bash
# Memcached package and service
dpkg -s memcached 2>/dev/null || rpm -q memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

# Memcached process, ports, and directories
ps aux | grep '[m]emcached'
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
ls -ld /var/log/memcached
ls -ld /var/run/memcached

# Memcached connectivity
printf "stats\r\nquit\r\n" | nc 127.0.0.1 11211

# Redis configuration and required paths
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|pidfile|logfile)' /etc/redis/6379.conf
ls -ld /run/redis
ls -ld /var/log/redis

# Verify the five removed directives are absent
if grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf; then
  echo "Unexpected replication directives found"
  exit 1
fi

# Redis endpoint
ss -ltnp | grep ':6379'

# Discover the target platform's Redis service unit before running these checks.
# Replace the placeholder service name with the verified unit name.
systemctl status <verified-redis-service>
systemctl is-enabled <verified-redis-service>
systemctl is-active <verified-redis-service>

# Redis authentication and connectivity without exposing the secret in shell history.
# Configure the protected credential through the operator's secure environment or prompt.
redis-cli --askpass -p 6379 PING
redis-cli --askpass -p 6379 INFO server | grep -E 'redis_version|tcp_port'

# Logs
journalctl -u memcached --no-pager -n 100
journalctl -u <verified-redis-service> --no-pager -n 100
grep -E '^logfile' /etc/redis/6379.conf
```