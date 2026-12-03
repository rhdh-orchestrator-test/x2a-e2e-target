---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures two cache services: the Memcached instance `memcached` on TCP and UDP port `11211`, and the Redis instance `6379` on TCP port `6379`. Memcached is managed through the `memcached_instance[memcached]` custom resource and is started and enabled. Redis is configured with password authentication, `/run/redis` as its PID directory, `/var/log/redis` as its log directory, and cleanup of five replication-related directives from `/etc/redis/6379.conf`. The `redisio` implementation and the Memcached custom-resource provider are missing from the supplied execution tree, so their package names, templates, service unit names, and provider behavior require verification before migration completion.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached cache service
  - Location/Path: Configuration path is not exposed because the `memcached_instance` provider is unavailable
  - Port/Socket: TCP `11211`; UDP `11211`
  - Key Config: Listen address `0.0.0.0`; memory `64` MB; maximum connections `1024`; maximum object size `1m`; user `service_user`; ulimit `1024`; worker threads sourced from `node['memcached']['threads']` with no default value available in the supplied analysis; experimental and extra CLI options are empty lists
  - Actions: `start`, `enable`

- **6379**: Redis cache service
  - Location/Path: `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket configured
  - Key Config: Password authentication enabled with `requirepass`; password value is currently hardcoded as `redis_secure_password_123`; removes `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` from the configuration

No Redis replication peers or additional Redis instances are configured in the supplied files.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file was supplied in the execution tree. The `memcached_instance[memcached]` custom resource is used, but its provider implementation is not included in the analyzed files.

**Templates:**
```text
```

No templates are shown as rendered by the execution tree.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

The supplied structured analysis does not include the contents of this attributes file. The Memcached values documented in this plan therefore require confirmation against the file.

**Files:**
```text
```

No static files are deployed by the analyzed recipes.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Assigns one Redis server configuration item with port `6379`, password `redis_secure_password_123`, and `replicaservestaledata` set to `nil`.
   - Sets `node['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`; the recipe file is not present in the supplied execution tree.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`; the recipe file is not present in the supplied execution tree.
   - The Redis collection contains exactly one item: port `6379`.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Invokes `memcached_instance[memcached]`.
   - Applies the configured instance name `memcached`.
   - Requests actions `start` and `enable`.
   - Uses the following declared properties, subject to confirmation from the unavailable provider and attributes analysis:
     - Memory: `64`
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - User: `service_user`
     - Maximum object size: `1m`
     - Worker threads: `node['memcached']['threads']`, with no supplied default value
     - Experimental options: `[]`
     - Extra CLI options: `[]`
     - Ulimit: `1024`
   - The provider implementation is unavailable, so the package name, configuration path, service unit name, and rendered configuration format must be verified.

3. **`redisio`** (`redisio/recipes/default.rb`, unavailable):
   - The recipe file is not present in the supplied execution tree.
   - Installation and configuration behavior cannot be confirmed from the analyzed files.
   - The migration must verify the Redis package name, Redis account and group requirements, configuration file creation, service unit name, password handling, and use of `/run/redis`.
   - These are migration requirements or assumptions, not analyzed Chef resources.

4. **`ruby_block[fix_redis_config]`** (`cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the complete file when it exists.
   - Removes every line beginning with `replica-serve-stale-data`.
   - Removes every line beginning with `replica-read-only`.
   - Removes every line beginning with `repl-ping-replica-period`.
   - Removes every line beginning with `client-output-buffer-limit`.
   - Removes every line beginning with `replica-priority`.
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - Does nothing when the file does not exist.
   - The Ansible implementation should use conditional `ansible.builtin.replace` tasks and notify the verified Redis service only when a change occurs.

5. **`redisio::enable`** (`redisio/recipes/enable.rb`, unavailable):
   - The recipe file is not present in the supplied execution tree.
   - Its intended migration behavior is to enable the Redis instance configured on port `6379` at boot.
   - The exact service unit name and enablement mechanism must be verified before implementation.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint supplied

**System package dependencies**:

- Memcached package name: not exposed by the supplied provider or execution analysis
- Redis package name: not exposed because the `redisio` recipe is missing

No package name can be verified from the supplied files. Package names must be obtained from the missing implementations or confirmed against the target distributions before migration.

**Service dependencies**:

- Memcached service unit name: not exposed by the missing `memcached_instance` provider
- Redis service unit name for instance `6379`: not exposed because `redisio` and `redisio::enable` are missing
- The `redis` group is required for ownership of `/var/log/redis`, but creation of `group[redis]` was not identified as an analyzed Chef resource and must be implemented only after verifying the target Redis packaging requirements

**Supported platforms from metadata**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None detected
  - **Path**: None detected

### Redis password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded plaintext Chef attribute assignment
- **Value**: `redis_secure_password_123`
- **Usage context**: Redis `requirepass` authentication for the Redis instance on port `6379`

The Ansible migration must store the password in Ansible Vault or an AAP credential/secret integration rather than a normal plaintext variable file. A protected reference may be structured as:

```yaml
redis_6379_password: "{{ vault_redis_6379_password }}"
```

Tasks handling the password must use `no_log: true`. The protected value must be used when rendering Redis configuration and running authenticated validation commands.

No Chef data bags, encrypted data bags, Chef Vault calls, CyberArk or Conjur integrations, environment-variable secrets, TLS certificate references, database connection strings, API keys, or token attributes were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- The Memcached configuration path, after inspecting the missing provider
- The Redis log file path, after inspecting the missing `redisio` implementation

**Service endpoints to check**:

- Memcached instance `memcached`, TCP `0.0.0.0:11211`
- Memcached instance `memcached`, UDP `0.0.0.0:11211`
- Redis instance `6379`, TCP `127.0.0.1:6379`
- Redis instance `6379`, PID directory `/run/redis`
- No Redis Unix socket is configured

**Templates rendered**:

- None detected
- No `.erb` files are listed or referenced in the supplied execution tree
- Render count: `0` confirmed templates

## Pre-flight checks

```bash
# Inspect available service units before substituting verified unit names.
systemctl list-unit-files | grep -Ei 'memcached|redis'

# Inspect supported package mappings before installing dependencies.
# Package names are not available from the supplied execution tree.

# Verify the target platform.
. /etc/os-release
printf '%s %s\n' "$ID" "$VERSION_ID"
```

### Memcached instance: `memcached`

```bash
# Substitute the verified unit name discovered on the target host.
systemctl status <memcached-unit>
systemctl is-enabled <memcached-unit>
systemctl is-active <memcached-unit>

# Verify TCP port 11211.
ss -ltnp | grep ':11211'
nc -zv 127.0.0.1 11211

# Verify UDP port 11211.
ss -lunp | grep ':11211'

# Query Memcached statistics.
printf "stats\r\n" | nc 127.0.0.1 11211

# Substitute the verified configuration path.
grep -E '(^|\s)(-p|port|11211)' <memcached-config-path>
grep -E '(^|\s)(-U|udp|11211)' <memcached-config-path>
grep -E '(^|\s)(-m|memory|64)' <memcached-config-path>
grep -E '(^|\s)(-c|maxconn|1024)' <memcached-config-path>
grep -E '(^|\s)(-l|listen|0.0.0.0)' <memcached-config-path>
```

Expected results:

- The `memcached` service is active and enabled.
- TCP port `11211` is listening.
- UDP port `11211` is configured.
- Memcached responds to a `stats` request.
- The verified configuration contains the declared memory, connection, and listen-address settings.

### Redis instance: `6379`

```bash
# Substitute the verified Redis unit name.
systemctl status <redis-6379-unit>
systemctl is-enabled <redis-6379-unit>
systemctl is-active <redis-6379-unit>

# Verify Redis TCP port 6379.
ss -ltnp | grep ':6379'
nc -zv 127.0.0.1 6379

# Confirm the PID directory.
ls -ld /run/redis

# Confirm the Redis configuration exists.
test -f /etc/redis/6379.conf
grep -E '^(port|requirepass|pidfile)' /etc/redis/6379.conf

# Confirm the five unwanted directives were removed.
! grep -E '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Use a protected environment variable for the password.
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_6379_PASSWORD" PING
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_6379_PASSWORD" INFO server

# Verify the Redis log directory.
ls -ld /var/log/redis
```

Expected results:

- The Redis instance `6379` is active and enabled.
- TCP port `6379` is listening.
- `/run/redis` exists and is used for PID management.
- `/etc/redis/6379.conf` exists.
- Redis requires authentication.
- The authenticated `PING` command returns `PONG`.
- All five replication-related configuration patterns are absent.
- `/var/log/redis` exists with owner `redis`, group `redis`, and mode `0755`.

### Configuration-change behavior

```bash
# Substitute the verified Redis service unit name.
systemctl show <redis-6379-unit> --property=ActiveState,SubState
journalctl -u <redis-6379-unit> --since "10 minutes ago"

# Confirm Redis remains healthy after configuration changes.
redis-cli -h 127.0.0.1 -p 6379 -a "$REDIS_6379_PASSWORD" PING
```

Configuration changes to `/etc/redis/6379.conf` must notify the verified Redis service and must not leave the Redis instance running with stale settings.