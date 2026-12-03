---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures one Memcached instance named `memcached` on TCP and UDP port `11211` and one Redis instance on port `6379`. Memcached is started and enabled through the `memcached_instance[memcached]` custom resource. Redis is configured with authentication, a PID directory of `/run/redis`, a log directory of `/var/log/redis`, and removal of five replication-related directives from `/etc/redis/6379.conf`, then enabled. The Redis recipe and the Memcached provider implementation are unavailable, so the Ansible migration must preserve the observed configuration and ordering while making unavailable package and service details configurable and verifying them on the target platform.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Memory allocation: `64` MB
  - TCP port: `11211`
  - UDP port: `11211`
  - Listen address: `0.0.0.0`
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Worker threads: Referenced through `node['memcached']['threads']`; the supplied attribute analysis does not verify a default value
  - User: `service_user`
  - Ulimit: `1024`
  - Experimental options: Empty list
  - Extra CLI options: Empty list
  - Actions: Start and enable
  - Version: `nil`; no explicit Memcached version is configured

- **Redis instance on port `6379`**: Redis cache service
  - Port: `6379`
  - Authentication: Required
  - Password: `redis_secure_password_123` in the source Chef recipe; migrate to Ansible Vault or an approved secret backend
  - PID directory: `/run/redis`
  - Log directory: `/var/log/redis`
  - Configuration file: `/etc/redis/6379.conf`
  - Service enablement: Intended through `redisio::enable`
  - Replication-related directives removed:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`

There is one configured Redis server entry. No additional Redis instances are inferred because the `redisio` recipe and implementation are unavailable.

## File Structure

The following is the complete file listing provided in the original migration plan. Paths are relative to the source workspace or cookbook root.

**Executed recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is present. The `memcached_instance` custom resource is used, but its provider implementation is unavailable.

**Templates:**
```text
```

No templates are rendered by the listed recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by the listed recipes.

**Files present in the directory listing but not part of the executed recipe flow:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/disabled.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/enforcing.rb
migration-dependencies/cookbook_artifacts/selinux-c414582aa5688ac843992facf3b65811abf43d2f/recipes/permissive.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Assigns one Redis server entry on port `6379`.
   - Assigns the Redis authentication password `redis_secure_password_123`.
   - Assigns `replicaservestaledata` as `nil`.
   - Assigns the Redis PID directory `/run/redis`.
   - Includes `redisio`; the referenced recipe is unavailable in the supplied execution tree.
   - Creates `/var/log/redis`.
   - The source details identify the directory owner and group as `redis`, mode `0755`, and recursive creation enabled; these properties require verification against the original resource analysis before implementation.
   - The source details associate a `group[redis]` requirement with the directory ownership. No Chef `group[redis]` resource is confirmed in the structured execution tree. The Ansible role must ensure the `redis` group exists before applying directory ownership.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`; the referenced recipe is unavailable in the supplied execution tree.
   - Resource summary:
     - `include_recipe` for `memcached`: 1
     - `include_recipe` for `redisio`: 1
     - `directory[/var/log/redis]`: 1
     - `ruby_block[fix_redis_config]`: 1
     - `include_recipe` for `redisio::enable`: 1

   **`ruby_block[fix_redis_config]` processing:**
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the complete file when present.
   - Removes lines beginning with `replica-serve-stale-data`.
   - Removes lines beginning with `replica-read-only`.
   - Removes lines beginning with `repl-ping-replica-period`.
   - Removes lines beginning with `client-output-buffer-limit`.
   - Removes lines beginning with `replica-priority`.
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - Ansible should implement this with guarded `ansible.builtin.lineinfile` tasks using `state: absent`.
   - A Redis restart or reload should occur only when configuration changes and only when required by the target service manager; the Chef recipe does not declare an explicit service notification.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Runs the custom resource `memcached_instance[memcached]` once for the instance named `memcached`.
   - The provider implementation is not included in the supplied execution tree.
   - Configures memory to `64` MB.
   - Configures TCP port `11211`.
   - Configures UDP port `11211`.
   - Configures listen address `0.0.0.0`.
   - Configures maximum connections to `1024`.
   - Configures user `service_user`.
   - Configures maximum object size to `1m`.
   - References `node['memcached']['threads']` for worker threads; the supplied attributes analysis does not verify a default value.
   - Uses empty experimental and extra CLI option lists.
   - Configures ulimit `1024`.
   - Starts Memcached.
   - Enables Memcached at boot.
   - Does not render a Chef template.
   - The Ansible implementation must install the platform-appropriate Memcached package and create the required configuration using a supported inline configuration or newly created Ansible template.

3. **`redisio`** (included by `cookbooks/cache/recipes/default.rb`):
   - The recipe file is unavailable.
   - Implement only the observed Redis instance on port `6379`.
   - Do not infer additional Redis instances, templates, packages, or service names from the missing recipe.

4. **`redisio::enable`** (included by `cookbooks/cache/recipes/default.rb`):
   - The recipe file is unavailable.
   - Enable the Redis service corresponding to port `6379`.
   - Make the service unit name configurable and verify it on the target operating system.

## Dependencies

**External cookbook dependencies**:

- `memcached`, constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- Memcached package: distribution-specific package name; no verified package name is available in the supplied execution tree
- Redis server package: distribution-specific package name; no verified package name is available in the supplied execution tree

The Ansible role must define package variables and verify the names against the target distribution before deployment. `sysctl`, `service`, and `redisio` must not be treated as package names.

**Service dependencies**:

- Memcached service for instance `memcached`
- Redis service for the instance listening on port `6379`
- Exact Redis service unit name must be discovered or supplied as an Ansible variable

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None detected
- **Path**: None detected

### Redis authentication password

- **Variable**: `node['redisio']['servers'][0]['requirepass']`
- **Literal value in source**: `redis_secure_password_123`
- **Source file**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef node attribute
- **Usage context**: Redis authentication for the instance listening on port `6379`
- **Migration storage**: Ansible Vault, AAP credential, or another approved secret backend
- **Migration handling**: Render with restrictive permissions and use `no_log: true` for tasks that handle the password

No data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, database credentials, API keys, or token references were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/memcached.conf` or the platform-specific Memcached configuration file
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- Redis log files under `/var/log/redis`
- The Ansible-created Memcached configuration file
- The Ansible variables or secret source containing the Redis password

**Service endpoints to check**:

- Memcached instance `memcached`, TCP `0.0.0.0:11211`
- Memcached instance `memcached`, UDP `0.0.0.0:11211`
- Redis instance on port `6379`, TCP `0.0.0.0:6379` or the configured bind address
- Unix sockets: None configured or referenced

**Templates rendered**:

- Chef templates: 0
- Ansible templates: 0 confirmed in the source; any newly created Ansible template must be recorded and verified
- The unavailable Memcached provider may generate configuration internally
- The unavailable Redis recipe may generate configuration internally

## Pre-flight checks

```bash
# Confirm the target distribution and package names before installation
cat /etc/os-release

# Confirm required commands are available
command -v systemctl
command -v ss
command -v nc
command -v redis-cli
```

### Memcached instance `memcached`

```bash
# Service status and enablement
systemctl status memcached
systemctl is-enabled memcached

# Process check
ps aux | grep '[m]emcached'

# TCP endpoint
ss -tlnp | grep ':11211'
lsof -iTCP:11211 -sTCP:LISTEN

# UDP endpoint
ss -ulnp | grep ':11211'

# Basic protocol check
printf "version\r\n" | nc -w 2 127.0.0.1 11211

# Verify platform-specific configuration values
grep -E '(^|-m )64|(^|-p )11211|(^|-U )11211|(^|-l )0\.0\.0\.0|(^|-c )1024' /etc/memcached.conf
```

Expected results:

- The `memcached` service is active and enabled.
- TCP port `11211` is listening.
- UDP port `11211` is bound.
- The protocol check returns a `VERSION` response.
- The service listens on `0.0.0.0`.
- Memory is `64` MB.
- Maximum connections are `1024`.

### Redis instance on port `6379`

```bash
# Identify the target Redis service unit
systemctl list-units --type=service | grep -E 'redis|6379'

# Check the configured Redis service after identifying its unit name
systemctl status <redis-service-unit>
systemctl is-enabled <redis-service-unit>

# Process check
ps aux | grep '[r]edis-server'

# TCP endpoint
ss -tlnp | grep ':6379'
lsof -iTCP:6379 -sTCP:LISTEN

# Configuration path and key settings
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|dir|pidfile)' /etc/redis/6379.conf

# Confirm removed directives are absent
grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
```

The final grep must produce no output.

### Redis authentication for port `6379`

```bash
export REDIS_PASSWORD='REPLACE_WITH_AAP_OR_ANSIBLE_VAULT_VALUE'

redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" PING
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" INFO server
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_PASSWORD" CONFIG GET port

unset REDIS_PASSWORD
```

Expected results:

- `PING` returns `PONG`.
- Redis returns server information.
- The configured port is `6379`.

### Redis log and PID directories

```bash
# Verify log directory
stat -c '%A %U %G %n' /var/log/redis
find /var/log/redis -maxdepth 1 -type f -print

# Expected source configuration, subject to verification:
# permissions: drwxr-xr-x
# owner: redis
# group: redis

# Verify PID directory
stat -c '%A %U %G %n' /run/redis
find /run/redis -maxdepth 1 -type f -print
```

### Service logs and combined endpoint validation

```bash
journalctl -u memcached --since "10 minutes ago" --no-pager
journalctl -u <redis-service-unit> --since "10 minutes ago" --no-pager

journalctl -u <redis-service-unit> --since "10 minutes ago" --no-pager \
  | grep -Ei 'error|fatal|warning'

ss -tlnp | grep -E ':(6379|11211)\b'
```

The migration is complete when the `memcached` instance is active on TCP and UDP port `11211`, the Redis instance on port `6379` is active and enabled, authenticated Redis access succeeds, `/var/log/redis` has the verified required ownership and mode, and all five unwanted Redis directive patterns are absent from `/etc/redis/6379.conf`.