---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two explicitly named cache instances: Memcached instance `memcached` and Redis instance `6379`. The reachable execution tree confirms the Memcached custom-resource invocation, Redis log-directory resource, Redis configuration cleanup resource, and Redis enablement inclusion. Memcached listens on TCP and UDP port `11211`; Redis is intended to listen on TCP port `6379`. Redis authentication is reported as a hardcoded recipe value, but the supplied structured validation does not independently expose the recipe contents; migrate the value to Ansible Vault or another approved secret-management system without reproducing it.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Memcached dependency configuration; runtime directories reported at `/var/log/memcached` and `/var/run/memcached`
  - Port/Socket: TCP `11211`; UDP `11211`; listen address `0.0.0.0`
  - Key Config:
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: `node['memcached']['threads']`; no default is exposed in the supplied attribute file
    - Ulimit: `1024`
    - Experimental options: empty list
    - Additional CLI options: empty list
    - Service account: supplied as `service_user`; resolved username is not exposed
    - Actions: start and enable
    - Package, account, and directory behavior: reported by the source plan but not independently verified in the supplied structured analysis

- **6379**: Redis cache service instance
  - Location/Path: `/etc/redis/6379.conf`; PID directory reported as `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`
  - Key Config:
    - Authentication: `requirepass` is reported as configured from a hardcoded recipe value; the literal value is intentionally omitted
    - Log directory ownership and mode reported as `redis:redis`, `0755`, but not independently verified in the structured analysis
    - Enabled through `redisio::enable`
    - Reported configuration cleanup removes:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - The exact Redis settings and cleanup expressions are not exposed in the supplied structured validation

No collection iteration or `.each` loop is present in the reachable execution tree. The Memcached custom resource is invoked once for `memcached`, and Redis is configured once for instance `6379`.

## File Structure

Only files in the reachable execution flow or directly used by the reachable custom resource are identified in the supplied plan. The structured analysis reports 11 analyzed files, but the remaining file paths are not exposed. The listing below therefore preserves all paths supplied in the original plan without inventing missing paths.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

The execution tree identifies `memcached_instance[memcached]` as a custom resource but does not identify a provider file. This means no provider is present in the supplied reachable file list; provider coverage among all 11 analyzed files remains unresolved.

**Templates:**
```text
```

No templates are rendered in the reachable execution flow.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are identified as deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the reachable execution flow. The repository catalog entries `nginx_secrets/site` and the three `nginx_sites` items are unrelated to this cookbook and are out of scope.

## Module Explanation

The cookbook performs operations in the following order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency through `include_recipe 'memcached'`.
   - Establishes Redis server configuration for instance `6379`.
   - Reported Redis values include port `6379`, `requirepass`, and `replicaservestaledata: nil`; these values are not independently exposed in the structured validation.
   - Establishes the reported Redis PID directory `/run/redis`.
   - Includes the Redis dependency through `include_recipe 'redisio'`.
   - Ensures `group[redis]` exists; the exact resource position is not exposed.
   - Creates `directory[/var/log/redis]`.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`.
   - The reachable tree confirms these resources and inclusions but does not expose the missing `redisio` recipe implementations.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance[memcached]` once.
   - Passes the following values:
     - `memory`: `node['memcached']['memory']` → `64`
     - `port`: `node['memcached']['port']` → `11211`
     - `udp_port`: `node['memcached']['udp_port']` → `11211`
     - `listen`: `node['memcached']['listen']` → `0.0.0.0`
     - `maxconn`: `node['memcached']['maxconn']` → `1024`
     - `user`: `service_user`
     - `max_object_size`: `node['memcached']['max_object_size']` → `1m`
     - `threads`: `node['memcached']['threads']` → unresolved in the supplied attribute file
     - `experimental_options`: `node['memcached']['experimental_options']` → empty list
     - `extra_cli_options`: `node['memcached']['extra_cli_options']` → empty list
     - `ulimit`: `node['memcached']['ulimit']` → `1024`
     - `action`: `[:start, :enable]`
   - Uses no identified templates.
   - Uses no provider path supplied by the reachable execution tree.

3. **Memcached dependency attributes** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`):
   - Supplies the Memcached values consumed by `memcached_instance[memcached]`.
   - The structured validation does not expose the dependency’s package, account, or directory resources.
   - Do not assert installation of a package, creation of a service user/group, or creation of runtime directories as validated facts until the missing analyzed dependency files are reconciled.
   - If those dependency resources are confirmed, preserve the reported resulting state: Memcached package `memcached`, restricted service account, `/var/log/memcached`, and `/var/run/memcached`.

4. **Redis log directory** (`cookbooks/cache/recipes/default.rb`):
   - Creates `/var/log/redis`.
   - The original plan reports owner `redis`, group `redis`, mode `0755`, and recursive creation.
   - These properties are not present in the supplied structured validation and must be verified before implementation.
   - Ensure the `redis` group and service account exist before applying ownership.

5. **Redis configuration cleanup** (`cookbooks/cache/recipes/default.rb`):
   - Operates on `/etc/redis/6379.conf` if the file exists.
   - The original plan reports removal of complete lines matching:
     - `^replica-serve-stale-data.*$`
     - `^replica-read-only.*$`
     - `^repl-ping-replica-period.*$`
     - `^client-output-buffer-limit.*$`
     - `^replica-priority.*$`
   - The structured validation confirms `ruby_block[fix_redis_config]` but does not expose its implementation or regular expressions.
   - Implement this with an idempotent multiline replacement only after the exact directives are confirmed.
   - Notify Redis only when configuration changes if the selected Redis implementation requires a restart or reload.

6. **Redis enablement** (`cookbooks/cache/recipes/default.rb`):
   - Includes `redisio::enable` for Redis instance `6379`.
   - The referenced recipe is unavailable in the supplied execution tree.
   - Enable and start the Redis service using the actual unit name provided by the selected Ansible Redis implementation.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0` — reported by the original plan but not present in the supplied structured metadata
- `redisio` — reported by the original plan but not present in the supplied structured metadata

**System package dependencies**:

- `memcached` — reported by the original plan but package-resource support is not exposed in the supplied structured analysis
- Redis package name: not specified in the supplied reachable files; determine it from the selected Redis Ansible role and target distribution

**Service dependencies**:

- Memcached instance `memcached`: intended to be started and enabled
- Redis instance `6379`: intended to be configured, started, and enabled

**Supported platforms**:

- Ubuntu `>= 18.04` — reported but not verified in the supplied metadata
- CentOS `>= 7.0` — reported but not verified in the supplied metadata

## Credentials

**Detection Summary**: 1 credential is reported in 1 source file. The supplied structured validation does not independently expose the credential-detection result or recipe contents. No referenced data bags, Chef Vault items, Conjur variables, CyberArk integrations, or environment-variable secrets were identified in the reachable cookbook flow.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe, as reported; exact source requires confirmation
  - **URL**: None detected
  - **Path**: None detected
  - **Recommended storage**: Ansible Vault, AAP credential injection, or another approved secret-management integration

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']` — reported, pending source confirmation
- **Inputs**:
  - Redis server collection index: first configured server
  - Redis port: `'6379'`
  - Redis authentication field: `requirepass`
  - Redis PID directory: `node.default['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — reported as defining the Redis server configuration and password; recipe contents were not exposed by structured validation
  - `/etc/redis/6379.conf` — runtime configuration file associated with Redis setup and cleanup
- **Current storage**: Reported as a hardcoded recipe value; exact storage requires confirmation
- **Usage context**: Redis authentication for instance `6379` through the `requirepass` setting
- **Migration requirement**: Replace any Chef literal with a protected Ansible Vault or external-secret variable. Never commit, print, log, or place the secret in plaintext task output, defaults, YAML, or templates.

The encrypted data bag `nginx_secrets/site` and the three `nginx_sites` data bags are unrelated to this cookbook and must not be used as credential inputs for this migration.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`
- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`

**Service endpoints to check**:

- Memcached instance `memcached`: TCP `0.0.0.0:11211`
- Memcached instance `memcached`: UDP `0.0.0.0:11211`
- Redis instance `6379`: TCP port `6379`
- Unix sockets: none configured or identified

**Configuration values to verify**:

- Memcached memory: `64` MB
- Memcached TCP port: `11211`
- Memcached UDP port: `11211`
- Memcached listen address: `0.0.0.0`
- Memcached maximum connections: `1024`
- Memcached maximum object size: `1m`
- Memcached ulimit: `1024`
- Redis port: `6379`
- Redis PID directory: `/run/redis`
- Redis authentication is enabled without exposing its value
- Reported Redis replication-related directives are absent from `/etc/redis/6379.conf`

**Templates rendered**:

- None; render count: `0`

## Pre-flight checks

```bash
# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ps aux | grep '[m]emcached'
ss -tlnp | grep ':11211'
ss -ulnp | grep ':11211'
printf 'version\r\n' | nc -w 2 127.0.0.1 11211
systemctl show memcached --property=User,ExecStart
ls -ld /var/log/memcached
ls -ld /var/run/memcached

# Redis instance: 6379
systemctl status redis
systemctl is-enabled redis
systemctl is-active redis
systemctl status redis@6379
systemctl is-enabled redis@6379
systemctl is-active redis@6379
ps aux | grep '[r]edis-server'
ss -tlnp | grep ':6379'

# Use the unit name that exists on the target system. Redis authentication
# must be supplied through a protected prompt or secret-management mechanism.
redis-cli -p 6379 --askpass PING
redis-cli -p 6379 PING
redis-cli -p 6379 --askpass INFO server | grep '^redis_version:'
redis-cli -p 6379 --askpass CONFIG GET port

# Redis configuration and directories
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
grep -E '^(dir|pidfile|logfile)' /etc/redis/6379.conf
ls -ld /run/redis
ls -ld /var/log/redis

# Service logs
journalctl -u redis --since "-15 minutes" --no-pager
journalctl -u redis@6379 --since "-15 minutes" --no-pager

# Combined endpoint summary
ss -tlnp | grep -E ':(11211|6379)\b'
ss -ulnp | grep ':11211'
```

Expected results:

- Instance `memcached` is enabled and active.
- Memcached listens on TCP and UDP port `11211` when UDP support is enabled.
- Memcached responds to the version request.
- Memcached uses the intended service account and has the expected runtime directories.
- Instance `6379` is enabled and active under the selected Redis service unit.
- Redis listens on TCP port `6379`.
- Unauthenticated Redis commands are rejected when authentication is configured.
- Authenticated Redis commands succeed without exposing the credential.
- The configured Redis port is `6379`.
- No reported replication-related directives remain in `/etc/redis/6379.conf`.
- `/run/redis` exists as the PID directory.
- `/var/log/redis` exists with the verified ownership and mode once those source properties are confirmed.
- Redis logs contain no configuration, authentication initialization, or permission errors.