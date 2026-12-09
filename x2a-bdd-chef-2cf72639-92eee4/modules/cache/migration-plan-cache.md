---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook is intended to configure two cache services: the Memcached instance `memcached` on TCP and UDP port `11211`, and one Redis instance on port `6379`. The reachable execution flow includes the Memcached dependency recipe and the `cache::default` recipe, while the RedisIO recipe implementations are unavailable. The migration should reproduce the observable Redis behavior—authentication, PID directory `/run/redis`, log directory `/var/log/redis`, removal of five obsolete directives, and service enablement—while treating Redis configuration details and dependency-derived Memcached settings as requiring source verification before implementation.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached service managed by the `memcached_instance` custom resource
  - Resource: `memcached_instance['memcached']`
  - Package: `memcached`
  - TCP port: `11211`
  - UDP port: `11211`
  - Listen address: `0.0.0.0`
  - Memory allocation: `64` MB
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Threads: `node['memcached']['threads']`; no explicit default was found in the analyzed attributes and effective value requires provider/source verification
  - User/group: dependency-defined `service_user` and `service_group`; values were not present in the supplied attributes analysis
  - Ulimit: `1024`
  - Experimental options: empty list
  - Extra CLI options: empty list
  - Actions: start and enable

- **redis**: Redis server configured through `node['redisio']['servers']`
  - Configured server entries: one reported Redis instance
  - Port: `6379`
  - Password authentication: reported as enabled through `node.default['redisio']['servers'][0]['requirepass']`; the assignment requires verification in `cookbooks/cache/recipes/default.rb`
  - PID directory: `/run/redis`
  - Configuration file: `/etc/redis/6379.conf`
  - Log directory: `/var/log/redis`
  - Service activation: intended through `redisio::enable`; the RedisIO implementation is unavailable
  - Bind address: not explicitly provided in the reachable execution tree

No collection loops are present in the analyzed recipes. The reported Redis server collection contains one explicit item on port `6379`.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

The following files are in the reachable migration scope or define values consumed by the reachable resources.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

The `memcached_instance` provider implementation was not included in the supplied execution tree or directory listing. Inspect the installed `memcached` dependency separately if the Ansible implementation must reproduce provider-specific behavior.

**Templates:**
```text
```

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

**Data bags:**
```text
```

The repository contains `nginx_secrets` and `nginx_sites` data bags, but none are referenced by the reachable `cache` execution flow. They must not be migrated as cache credentials or configuration.

The supplied summary reports 11 analyzed files, but does not provide a complete inventory. This plan is scoped to the reachable execution tree and the files listed above.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`, resolving to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Sets the reported Redis configuration:
     - One Redis server entry on port `6379`.
     - Password authentication enabled.
     - `replicaservestaledata` unset.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the recipe file was not present in the supplied execution tree.
   - Creates `directory[/var/log/redis]` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Runs `ruby_block[fix_redis_config]`:
     - Reads `/etc/redis/6379.conf` when the file exists.
     - Removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
     - Writes the modified file to `/etc/redis/6379.conf`.
     - The Ansible implementation must preserve the no-change behavior when the file does not exist.
   - Includes `redisio::enable`; its recipe file was not present in the supplied execution tree.
   - The Redis configuration values and password assignment must be verified against the actual `cache::default` source before implementation.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Defines one custom resource, `memcached_instance['memcached']`.
   - Configures instance `memcached` with:
     - Memory: `64` MB.
     - TCP port: `11211`.
     - UDP port: `11211`.
     - Listen address: `0.0.0.0`.
     - Maximum connections: `1024`.
     - Maximum object size: `1m`.
     - User: `service_user`.
     - Threads: `node['memcached']['threads']`; effective value is unverified.
     - Experimental options: `node['memcached']['experimental_options']`, default empty list.
     - Extra CLI options: `node['memcached']['extra_cli_options']`, default empty list.
     - Ulimit: `1024`.
     - Actions: `start`, `enable`.
   - The analyzed attributes define:
     - Package version: `nil`, so no fixed package version.
     - Log path: `/var/log/memcached`.
     - Experimental options: empty list.
     - Extra CLI options: empty list.
   - The provider and support recipe are not included in the supplied execution tree. Verify the effective user, group, thread, runtime-directory, and service-argument behavior before finalizing the Ansible implementation.

3. **`redisio`** (recipe path unavailable):
   - The execution flow reports `redisio Recipe file not found`.
   - Do not assume undocumented RedisIO templates, providers, package names, or service unit names.
   - Implement only the reported observable behavior:
     - Redis on port `6379`.
     - Authentication enabled, subject to source verification.
     - PID directory `/run/redis`.
     - `/var/log/redis` owned by `redis:redis` with mode `0755`.
     - Removal of the five obsolete configuration directives.
     - Redis enabled and started.

4. **`redisio::enable`** (recipe path unavailable):
   - The execution flow reports `redisio::enable Recipe file not found`.
   - The Ansible role must enable and start the distribution’s Redis service after configuration and cleanup.
   - Resolve the actual service name on the target platform rather than assuming both `redis` and `redis-server`.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:
- `memcached`
- Redis package: not visible because the RedisIO recipe is unavailable; resolve and verify the platform-specific package before migration

**Service dependencies**:
- Memcached service, started and enabled by `memcached_instance['memcached']`
- Redis service, enabled and started as the equivalent of `redisio::enable`

**Supported platforms**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 reported credential in 1 source file. The reported Redis credential assignment was not independently evidenced by the supplied structured validation results and must be confirmed in the source recipe. No data bags, Chef Vault items, CyberArk lookups, Conjur variables, or environment-variable secrets are referenced by the reachable execution flow.

**Source**:
  - **Provider**: Reported as hardcoded in the Chef recipe; source assignment requires verification
  - **URL**: None detected
  - **Path**: None detected

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `node.default['redisio']['servers'][0]['port']`, reported value `6379`
  - Authentication setting: `node.default['redisio']['servers'][0]['requirepass']`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — reported source of the Redis server configuration and password; verify the assignment in the actual recipe
  - `/etc/redis/6379.conf` — expected Redis configuration file modified by `ruby_block[fix_redis_config]`
- **Current storage**: Reported hardcoded recipe value; do not reproduce or expose it
- **Usage context**: Redis client authentication for the reported Redis instance listening on port `6379`
- **Secret origin**: Supplied by the Chef recipe if the reported assignment is confirmed; the migrated value must be supplied through Ansible Vault or an AAP credential
- **Ansible migration**: Store the password in Ansible Vault or an AAP credential. Do not place the literal value in playbooks, defaults, task output, shell history, or documentation.

No SSL/TLS certificates or private-key references were detected.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/run/redis`
- Distribution-specific Memcached runtime and service configuration
- Distribution-specific Redis service configuration

**Service endpoints to check**:
- Memcached instance `memcached`, TCP `0.0.0.0:11211`
- Memcached instance `memcached`, UDP `0.0.0.0:11211`
- Redis instance `redis`, TCP `*:6379` or the verified configured bind address

**Directories and ownership to verify**:
- `/var/log/redis`: `redis:redis`, mode `0755`
- `/run/redis`: Redis PID directory
- `/var/run/memcached`: expected dependency runtime directory; reported owner/group `service_user:service_group` and mode `0755`, subject to dependency verification

**Templates rendered**:
- None detected; render count: `0`

## Pre-flight checks

### Memcached instance `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
printf 'version\r\n' | nc -w 2 127.0.0.1 11211
ps aux | grep '[m]emcached'
grep -R -E '11211|64|1024|1m|0.0.0.0' /etc/memcached.conf /etc/sysconfig/memcached 2>/dev/null
ls -ld /var/log/memcached
ls -ld /var/run/memcached
```

Expected results:

- The `memcached` service is enabled and active.
- TCP port `11211` is listening.
- UDP port `11211` is bound when supported by the target distribution.
- The Memcached request returns a response beginning with `VERSION`.
- Port, memory, connection, object-size, and listen-address settings match the migration variables.
- Runtime and log directories have the verified expected ownership and permissions.

### Redis instance `redis`

```bash
systemctl status redis
systemctl status redis-server
systemctl is-enabled redis
systemctl is-enabled redis-server
ss -ltnp | grep ':6379'
```

Use the service name that exists on the target distribution; do not enable both services unless both are intentionally installed.

Expected results:

- The Redis service is enabled and active.
- TCP port `6379` is listening.
- `/run/redis` exists and is used for the Redis PID file.
- `/var/log/redis` exists as `redis:redis` with mode `0755`.

### Redis authentication

Supply the authentication credential securely through Ansible Vault or an AAP credential. Do not expose it in shell history, process arguments, logs, or task output.

```bash
redis-cli -p 6379 PING
redis-cli -p 6379 --askpass PING
```

Expected results:

- The unauthenticated command is rejected when authentication is enabled.
- The securely authenticated command returns `PONG`.

### Redis configuration

```bash
grep -E '^(port|requirepass|pidfile)' /etc/redis/6379.conf
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
ls -ld /var/log/redis
stat -c '%U:%G %a %n' /var/log/redis
ls -ld /run/redis
journalctl -u redis --no-pager -n 50
journalctl -u redis-server --no-pager -n 50
```

Expected results:

- Port `6379` is configured.
- The authentication directive exists without exposing its value.
- The five obsolete directives removed by `fix_redis_config` are absent, unless the target Redis distribution rewrites them using equivalent supported syntax.
- Redis logs show successful startup without configuration parse errors.
- The Redis PID directory and log directory exist with the expected state.

### Combined endpoint summary

```bash
ss -ltnp | grep -E ':(6379|11211)\b'
ss -lunp | grep ':11211'
```

Expected results:

- Redis instance `redis` is listening on TCP port `6379`.
- Memcached instance `memcached` is listening on TCP port `11211`.
- Memcached instance `memcached` is listening on UDP port `11211` when UDP support is enabled by the target distribution.