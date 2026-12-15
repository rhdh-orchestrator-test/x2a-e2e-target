---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook entry recipe includes the Memcached recipe and references Redis installation, configuration, and enablement recipes that were not supplied for analysis. Verified behavior includes one `memcached_instance[memcached]` resource configured with 64 MB of memory, TCP/UDP port `11211`, listen address `0.0.0.0`, maximum 1,024 connections, maximum object size `1m`, empty experimental and extra option lists, and ulimit `1024`. Redis settings, credentials, package behavior, service behavior, and the Memcached package/account setup remain unverified unless the missing provider and Redis cookbook sources are supplied.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Verified Memcached custom-resource instance
  - Location/Path: `/var/log/memcached` is an analyzed attribute value; creation and ownership are unverified
  - Port/Socket: TCP `0.0.0.0:11211`; UDP `0.0.0.0:11211`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; no default value was present in the analyzed attributes
    - Experimental options: empty list
    - Additional CLI options: empty list
    - Ulimit: `1024`
    - Action: start and enable
    - Service account, group, package setup, runtime directory, and account properties are unverified

- **Redis server represented by `node['redisio']['servers'][0]`**: Intended Redis instance; configuration is unverified because the referenced `redisio` recipes were not supplied
  - Location/Path: Intended configuration path `/etc/redis/6379.conf`; not independently verified
  - Port/Socket: Intended TCP port `6379`; bind address and Unix socket are unspecified
  - Key Config:
    - Intended `requirepass` authentication setting; password value is not reproduced
    - Intended PID directory `/run/redis`
    - Intended log directory `/var/log/redis`
    - Intended enablement through `redisio::enable`
    - Redis package name, service name, server collection, and configuration generation are unverified

## File Structure

The following files are reachable from the selected cookbook's execution flow and are used or referenced by the migration analysis.

**Recipes:**

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**

```text
```

No provider file was included in the supplied execution tree. The `memcached_instance[memcached]` custom resource is present, but its provider path was not supplied and must not be inferred.

**Templates:**

```text
```

No templates are rendered by the reachable execution flow.

**Attributes:**

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**

```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the reachable `cache` execution flow. The repository catalog contains `nginx_secrets` and `nginx_sites` items, but they are unrelated to this cookbook and must not be migrated as `cache` inputs.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached recipe.
   - References the Redis installation/configuration recipe `redisio`; the referenced recipe was not supplied.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive creation enabled; the Redis ownership details are not independently verified.
   - Runs `ruby_block[fix_redis_config]`.
   - References `redisio::enable`; the referenced recipe was not supplied.
   - The analyzed recipe contains `include_recipe 'memcached'`, `include_recipe 'redisio'`, `directory['/var/log/redis']`, `ruby_block['fix_redis_config']`, and `include_recipe 'redisio::enable'`.
   - A `group['redis']` resource is not present in the analyzed execution tree and must not be treated as confirmed.
   - Redis server collection, port, PID directory, authentication setting, service behavior, and resource counts are unverified.

   **Redis configuration correction described by the plan**:
   - If `/etc/redis/6379.conf` exists, the Ruby block removes lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - This behavior is not independently verified because the surrounding Redis implementation was not supplied.
   - The Ansible migration should use an idempotent configuration-editing approach, such as `lineinfile` with removal state or a controlled template.
   - No service notification is declared by the analyzed Chef resource. A restart or reload handler should only be added if explicitly required, and should run only when configuration changes.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance['memcached']`.
   - Configures `memory` from `node['memcached']['memory']` with analyzed value `64`.
   - Configures `port` from `node['memcached']['port']` with analyzed value `11211`.
   - Configures `udp_port` from `node['memcached']['udp_port']` with analyzed value `11211`.
   - Configures `listen` from `node['memcached']['listen']` with analyzed value `0.0.0.0`.
   - Configures `maxconn` from `node['memcached']['maxconn']` with analyzed value `1024`.
   - Passes `user` as `service_user`; account resolution and creation are unverified.
   - Configures `max_object_size` from `node['memcached']['max_object_size']` with analyzed value `1m`.
   - Passes `threads` from `node['memcached']['threads']`; no analyzed default is available.
   - Configures empty `experimental_options` and `extra_cli_options`.
   - Configures `ulimit` with analyzed value `1024`.
   - Requests actions `[:start, :enable]`.
   - The custom-resource provider is absent and must not be inferred.

3. **Memcached package and account setup** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - This file is present in the supplied file listing but is not shown as reachable from the analyzed `memcached::default` execution tree.
   - Package installation, system group and user creation, account locking, `/var/log/memcached`, `/var/run/memcached`, ownership, modes, `/nonexistent`, `/bin/false`, and package version behavior are therefore unverified.
   - Do not implement these resources as confirmed behavior unless provider analysis demonstrates that `_package.rb` is invoked.

## Dependencies

**External cookbook dependencies**: No dependencies were verified from the supplied structured analysis. The original claims of `memcached ~> 6.0` and unrestricted `redisio` are unverified because `metadata.rb` was not included in the analysis.

**System package dependencies**: No package dependency was verified from the supplied structured analysis. The original `memcached` package claim is associated with the unreachable/unverified `_package.rb`; the Redis package name was not supplied.

**Service dependencies**:
- Memcached custom resource `memcached_instance[memcached]`: start and enable actions are verified.
- Redis enablement through `redisio::enable`: referenced but unverified.
- Redis service name: not supplied.
- Supported platforms claimed by the original plan—Ubuntu `>= 18.04` and CentOS `>= 7.0`—are unverified.

## Credentials

**Detection Summary**: 1 potential credential identified in 1 source file; the credential and its value could not be verified from the supplied analysis.

**Source**:
  - **Provider**: Internal cookbook configuration / hardcoded Chef node attribute, unverified
  - **URL**: None detected
  - **Path**: Intended Redis configuration generated by `redisio`; directly modified path is `/etc/redis/6379.conf`, both unverified

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `node.default['redisio']['servers'][0]['port']`
  - Password setting: `node.default['redisio']['servers'][0]['requirepass']`
  - Redis PID directory: `node.default['redisio']['base_piddir']`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — claimed to define the Redis server configuration and password setting; the supplied structured analysis does not verify these values.
  - Included `redisio` recipe — intended consumer of the inputs; implementation was not supplied.
- **Current storage**: Claimed hardcoded Chef node attribute value; unverified
- **Usage context**: Intended Redis authentication through the `requirepass` configuration directive; unverified
- **Secret origin**: Intended to be supplied by the Chef node attribute rather than generated locally
- **Migration storage**: Store the password in Ansible Vault or an approved external secret manager. Keep secret-store authentication credentials separate from the retrieved Redis password, and pass only protected variables to the Redis configuration task or template.
- **Literal secret values**: None included

### Data bag review

No data bag is used by the reachable `cache` execution flow.

The following unrelated catalog entries must be excluded from this migration:

- `nginx_secrets/site`
- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

Although `nginx_secrets/site` is encrypted, it is not a credential input to this cookbook.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/var/log/memcached` — intended path; creation unverified
- `/var/run/memcached` — intended path; creation unverified
- `/var/log/redis` — creation referenced by the entry recipe
- `/etc/redis/6379.conf` — intended Redis configuration path; unverified
- `/run/redis` — intended Redis PID directory; unverified

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: `6379`, intended but unverified
- Redis bind address: unspecified
- Unix sockets: none specified

**Templates rendered**: None; render count `0`.

**Configuration edits**:
- The intended Redis correction removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` from `/etc/redis/6379.conf`.
- This behavior must be confirmed against the missing `redisio` implementation before migration.

## Pre-flight checks:

```bash
# Confirm the target operating system and service-manager behavior.
cat /etc/os-release
command -v systemctl

# Verified Memcached instance: memcached
systemctl status memcached --no-pager
systemctl is-enabled memcached
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
ps aux | grep '[m]emcached'
printf 'version\r\nquit\r\n' | nc -w 2 127.0.0.1 11211

# Memcached configuration values
# Confirm the deployed service uses:
#   listen address: 0.0.0.0
#   TCP port: 11211
#   UDP port: 11211
#   memory: 64 MB
#   maximum connections: 1024
#   maximum object size: 1m
#   ulimit: 1024

# These paths and account checks apply only if the unverified _package.rb
# execution path is confirmed.
test -d /var/log/memcached
test -d /var/run/memcached
getent passwd service_user
getent group service_group
stat -c '%U:%G %a %n' /var/log/memcached /var/run/memcached

# Intended Redis instance: Redis server represented by node['redisio']['servers'][0]
# First confirm the Redis implementation, package, and service name.
systemctl list-unit-files | grep -E '^redis'
systemctl status redis --no-pager
systemctl is-enabled redis
ss -ltnp | grep ':6379'

# Redis paths and configuration are unverified and must be checked only
# after the target Redis implementation is confirmed.
test -f /etc/redis/6379.conf
test -d /run/redis
test -d /var/log/redis
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Supply the Redis credential through a protected environment or secret
# injection mechanism; do not place a literal secret in shell history.
export REDISCLI_AUTH='<injected-at-runtime>'
redis-cli -p 6379 PING
unset REDISCLI_AUTH

# Verify recent service logs using the confirmed unit names.
journalctl -u memcached --since "10 minutes ago" --no-pager
journalctl -u redis --since "10 minutes ago" --no-pager
```