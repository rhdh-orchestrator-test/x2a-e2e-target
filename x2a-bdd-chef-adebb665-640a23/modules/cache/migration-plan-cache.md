---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook provisions one Memcached instance named `memcached` and one Redis server configured on port `6379`. Memcached is requested to start and enable with 64 MB of memory, TCP/UDP port `11211`, wildcard binding, and a maximum of 1,024 connections. Redis is configured through the `redisio` dependency with PID directory `/run/redis`, a log directory at `/var/log/redis`, and authentication enabled through `requirepass`; the password value is omitted and requires confirmation from the source recipe. The Redis recipes and the Memcached custom-resource provider are unavailable in the supplied execution tree, so exact package names, service units, generated configuration paths, and provider behavior require target-side or dependency-source inspection.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache instance
  - Location/Path: Provider-generated configuration path is unavailable; configured log path attribute is `/var/log/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config:
    - Bind address: `0.0.0.0`
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Worker threads: sourced from `node['memcached']['threads']`; not defined in the supplied attributes file
    - User input: `service_user` is an unverified custom-resource input
    - Ulimit: `1024`
    - Experimental options: `[]`
    - Extra CLI options: `[]`
    - Actions: `start`, `enable`

- **Redis server on port 6379**: Redis cache server
  - Location/Path: Configuration file `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket specified
  - Key Config:
    - Authentication enabled through the Redis `requirepass` directive; the secret value is omitted
    - Log directory owner: `redis`
    - Log directory group: `redis`
    - Log directory mode: `0755`
    - The configuration cleanup removes:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Redis bind address is not specified in the supplied cookbook
    - These Redis details are source-level values requiring confirmation in `cookbooks/cache/recipes/default.rb`; they are not independently confirmed by the supplied structured execution analysis

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
Recipes:
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb

Providers:
No provider files are available.

Templates:
No template files are available.

Attributes:
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb

Files:
No static files are available.

Data bags:
No data bags are referenced by the selected cookbook's reachable execution flow.
```

The repository catalog entries `nginx_secrets/site` and `nginx_sites/*` are unrelated and are excluded from this migration.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency with `include_recipe 'memcached'`.
   - The included recipe resolves to `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`.
   - Sets `node.default['redisio']['servers']` to one Redis server item:
     - Port: `6379`
     - Authentication field: `requirepass`; literal value omitted
     - `replicaservestaledata`: `nil`
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`. The `redisio` recipe is unavailable in the supplied execution tree.
   - Creates `/var/log/redis` as a directory with:
     - Owner: `redis`
     - Group: `redis`
     - Mode: `0755`
     - Recursive creation enabled
   - Executes `ruby_block[fix_redis_config]`:
     - Checks whether `/etc/redis/6379.conf` exists.
     - Reads the file when present.
     - Removes complete lines beginning with the five replication-related directives listed in the Service Type and Instances section.
     - Writes the modified content back to the same file.
     - Does not declare an explicit service restart or reload notification.
   - Includes `redisio::enable`; this recipe is unavailable in the supplied execution tree.
   - The missing Redis recipes prevent confirmation of the Redis package name, service unit, generated configuration behavior, and enablement implementation.
   - The source contains one Redis server item on port `6379`; no additional Redis instances or `.each` iterations are present.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource: `memcached_instance[memcached]`.
   - Configures the exact instance name `memcached`.
   - Passes the following inputs:
     - Memory: `node['memcached']['memory']` → `64`
     - TCP port: `node['memcached']['port']` → `11211`
     - UDP port: `node['memcached']['udp_port']` → `11211`
     - Listen address: `node['memcached']['listen']` → `0.0.0.0`
     - Maximum connections: `node['memcached']['maxconn']` → `1024`
     - User: `service_user`; unverified because the provider is unavailable
     - Maximum object size: `node['memcached']['max_object_size']` → `1m`
     - Threads: `node['memcached']['threads']`; not defined in the supplied attributes file
     - Experimental options: `node['memcached']['experimental_options']` → `[]`
     - Extra CLI options: `node['memcached']['extra_cli_options']` → `[]`
     - Ulimit: `node['memcached']['ulimit']` → `1024`
     - Actions: `[:start, :enable]`
   - The custom-resource provider is unavailable, so the exact Memcached package name, service unit, configuration path, user/group behavior, and restart behavior cannot be confirmed.
   - The Ansible implementation must install the platform-appropriate Memcached package, configure the single `memcached` instance, expose TCP and UDP port `11211`, apply the supplied resource values, and start and enable the service.
   - Expose a `memcached_threads` variable and require an explicit value if the target implementation needs one.

## Dependencies

**External cookbook dependencies**:

- `memcached`
- `redisio`
- `redisio::enable`

The `redisio` and `redisio::enable` recipe files are unavailable in the supplied repository snapshot. The `memcached_instance` provider is also unavailable.

**System package dependencies**:

- Memcached package: exact package name is not exposed by the unavailable provider and must be verified for the target operating system.
- Redis package: exact package name cannot be determined because the `redisio` recipe is unavailable.

**Service dependencies**:

- The `memcached` instance is explicitly requested to start and enable.
- Redis is configured through `redisio` and intended to be enabled through `redisio::enable`.
- The exact Redis service unit name is unresolved.
- No explicit Redis restart or reload notification is declared for `fix_redis_config`.
- The Redis `redis` group is required for directory ownership, but no `group[redis]` resource is confirmed by the supplied structured analysis.

## Credentials

**Detection Summary**: 1 source-level credential finding requiring confirmation in 1 source file.

**Source**:
  - **Provider**: Reported as hardcoded in the Chef recipe; no Vault, CyberArk, AWS Secrets Manager, Conjur, data bag, or other external lookup was detected in the reachable flow
  - **URL**: None detected
  - **Path**: None detected
  - **Current source storage**: Reported inline Chef attribute assignment; confirm by inspecting the source recipe

### Redis Authentication Password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - Redis server collection: `node.default['redisio']['servers']`
  - Redis port: `node.default['redisio']['servers'][0]['port']` → `6379`
  - Authentication field: `node.default['redisio']['servers'][0]['requirepass']`
  - Redis PID directory: `node.default['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — reported to define the Redis server configuration and authentication value; source inspection is required to confirm the credential finding
  - The value is consumed by the unavailable `redisio` recipe/provider through the `redisio['servers']` attribute
- **Current storage**: Reported hardcoded Chef attribute value; literal value intentionally omitted
- **Usage context**: Redis client authentication for the Redis server listening on port `6379`
- **Secret origin**: Supplied in the Chef source as a hardcoded value; it is not retrieved from an external secret provider and is not generated locally
- **Migration storage**: Store the password in Ansible Vault or an AAP-managed credential/secret integration. Do not commit it to role defaults, playbooks, examples, shell commands, or configuration templates.
- **Secret-store authentication**: Any credential used by Ansible or AAP to authenticate to the external secret store is separate from the Redis password and must be configured independently.

No TLS certificate, private key, API key, SSH key, database connection string, environment-variable secret, Chef Vault lookup, or encrypted data bag lookup was detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- Memcached configuration path generated by the unavailable custom-resource provider

**Service endpoints to check**:

- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Redis Unix socket: none specified
- Redis bind address: not specified
- Memcached bind address: `0.0.0.0`

**Templates rendered**:

- None detected; render count: `0`

**Resource and restart behavior**:

- Memcached custom resource: one instance, `memcached`
- Redis log directory: one directory resource
- Redis configuration cleanup: one `ruby_block`, `ruby_block[fix_redis_config]`
- Redis enable recipe: included but unavailable
- No explicit service restart or reload notification is present in the supplied `cache` recipe

## Pre-flight checks

```bash
# Memcached instance: memcached
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached

printf "stats\r\nquit\r\n" | nc -w 2 127.0.0.1 11211
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
ps aux | grep '[m]emcached'

# Confirm Memcached reflects:
# - 64 MB memory
# - TCP and UDP port 11211
# - Listen address 0.0.0.0
# - Maximum connections 1024
# - Maximum object size 1m
# - Ulimit 1024

# Redis instance: port 6379
systemctl list-unit-files | grep -E 'redis|redis-server'
systemctl list-units --type=service | grep -E 'redis|redis-server'

# Replace the discovered unit name after target inspection.
systemctl status <redis-6379-service-unit>
systemctl is-enabled <redis-6379-service-unit>
systemctl is-active <redis-6379-service-unit>

# Retrieve authentication through the approved Ansible Vault or AAP secret mechanism.
# Do not place the Redis password in shell history or command arguments.
redis-cli -p 6379 --askpass PING
redis-cli -p 6379 --askpass INFO server

# Verify unauthenticated access is rejected without exposing the secret.
env -u REDISCLI_AUTH redis-cli -p 6379 PING

# Redis configuration and cleanup
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|dir|pidfile|logfile)' /etc/redis/6379.conf
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Expected result for the cleanup check: no matching replication-related lines.

# Redis PID and log directories
test -d /run/redis
ls -ld /run/redis

test -d /var/log/redis
ls -ld /var/log/redis

# Expected /var/log/redis ownership and mode:
# owner redis, group redis, mode 0755

# Redis listener and logs
ss -ltnp | grep ':6379'
grep -E '^logfile ' /etc/redis/6379.conf
journalctl -u <redis-6379-service-unit> --no-pager -n 100

# Idempotence after running the Ansible role twice
sha256sum /etc/redis/6379.conf
systemctl is-active <redis-6379-service-unit>
systemctl is-active memcached
```

The second Ansible run should not add duplicate Redis directives, should preserve the cleaned Redis configuration, and should leave both `memcached` and the Redis server on port `6379` active.