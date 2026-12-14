---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two cache instances: Memcached named `memcached` on TCP and UDP port `11211`, and one Redis server on port `6379`. Memcached is installed and started/enabled through the `memcached` dependency. Redis uses authentication, `/run/redis` as its PID directory base, `/var/log/redis` for logs, and removes five replication-related directives from `/etc/redis/6379.conf`. The `redisio` implementation files are unavailable, so the migration must preserve the visible wrapper behavior while validating the target Redis package and service details separately.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Memcached cache service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`; listen address `0.0.0.0`
  - Key Config:
    - Package: `memcached`
    - Memory: `64` MB
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Threads: Dependency attribute is passed through, but no explicit numeric default is defined in the supplied attribute file
    - Experimental options: Empty list
    - Additional CLI options: Empty list
    - Ulimit: `1024`
    - Service account and group: Dependency-defined `service_user` and `service_group`; literal names are unresolved in the supplied files
    - Log directory: `/var/log/memcached`
    - Runtime directory: `/var/run/memcached`
    - Actions: Start and enable

- **Redis server on port `6379`**: Redis cache service
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory base `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`; no Unix socket configured or referenced
  - Key Config:
    - One configured item in `node['redisio']['servers']`
    - Authentication enabled through Redis `requirepass`; the hardcoded value is intentionally omitted
    - Removed directives:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - Bind address, hostname, and database number are not specified in the reachable files
    - Enabled by the unavailable `redisio::enable` recipe

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Providers:**
```text
```

No provider file was supplied for `memcached_instance[memcached]`. The execution tree identifies it as a custom resource, but its provider implementation is not present in the supplied reachable file list.

**Templates:**
```text
```

No templates are rendered by the reachable recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the reachable execution flow. Repository-level entries such as `nginx_secrets/site` and `nginx_sites/*` are unrelated to this cookbook and must not be migrated as `cache` inputs.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`.
   - Assigns one Redis server entry to `node.default['redisio']['servers']`.
   - Configures Redis port `6379`, authentication, and `replicaservestaledata` as `nil`.
   - Sets `node.default['redisio']['base_piddir']` to `/run/redis`.
   - Includes `redisio`.
   - Creates `/var/log/redis` recursively with owner `redis`, group `redis`, and mode `0755`.
   - Executes `ruby_block[fix_redis_config]`.
   - Includes `redisio::enable`.
   - The `redisio` and `redisio::enable` recipe files are unavailable; their package, service, configuration, and restart resources must not be invented.

   **`ruby_block[fix_redis_config]`:**
   - Checks whether `/etc/redis/6379.conf` exists.
   - If present, rewrites the file after removing complete lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - The Ansible migration must use an idempotent mechanism such as `ansible.builtin.replace` or `ansible.builtin.lineinfile`.
   - The task must tolerate an absent file or execute after Redis configuration creation.
   - The Redis service should be notified only when the file changes. The original Chef block has no explicit service notification, so the required Redis reload or restart must be confirmed against the installed Redis implementation.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates one custom resource: `memcached_instance[memcached]`.
   - Passes the following values:
     - `memory`: `node['memcached']['memory']` → `64`
     - `port`: `node['memcached']['port']` → `11211`
     - `udp_port`: `node['memcached']['udp_port']` → `11211`
     - `listen`: `node['memcached']['listen']` → `0.0.0.0`
     - `maxconn`: `node['memcached']['maxconn']` → `1024`
     - `user`: dependency-defined `service_user`
     - `max_object_size`: `node['memcached']['max_object_size']` → `1m`
     - `threads`: `node['memcached']['threads']` → no literal default shown
     - `experimental_options`: `node['memcached']['experimental_options']` → empty list
     - `extra_cli_options`: `node['memcached']['extra_cli_options']` → empty list
     - `ulimit`: `node['memcached']['ulimit']` → `1024`
     - `action`: start and enable
   - The provider and templates are unavailable. The Ansible implementation must reproduce the resulting package, account, directory, configuration, and service behavior without guessing unavailable provider mechanics.

3. **Memcached package and filesystem setup** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Installs package `memcached` using `node['memcached']['version']`.
   - The analyzed attribute file sets the default package version to `nil`; no explicit version pin is supplied.
   - Creates the dependency-defined `service_group`, unless the `service_user` already exists.
   - Creates and locks the dependency-defined `service_user` as a system account with:
     - Home management disabled
     - Group `service_group`
     - Home `/nonexistent`
     - Comment `Memcached`
     - Shell `/bin/false`
   - Creates `/var/log/memcached` with owner `service_user`, group `service_group`, and mode `0755`.
   - Creates `/var/run/memcached` with owner `service_user`, group `service_group`, and mode `0755`.
   - The literal service user and group names are unresolved in the supplied files and must be obtained from the dependency implementation rather than guessed.

## Dependencies

**External cookbook dependencies**:
- `memcached`, version constraint `~> 6.0`
- `redisio`, with no version constraint shown

**System package dependencies**:
- `memcached`
- Redis package name unresolved because the `redisio` implementation is missing; inspect the target platform and actual Redis implementation before finalizing the Ansible dependency list

**Service dependencies**:
- `memcached_instance[memcached]` starts and enables Memcached
- The unavailable `redisio::enable` recipe enables Redis
- Redis systemd unit name is unresolved from the supplied files

## Credentials

**Detection Summary**: One credential detected in one source file. No data bags, Chef Vault items, CyberArk lookups, Conjur variables, or environment-variable secret references are used by the reachable cookbook flow.

**Source**:
  - **Provider**: Hardcoded in Chef recipe
  - **URL**: None detected
  - **Path**: None detected
  - **Source file**: `cookbooks/cache/recipes/default.rb`

### Redis authentication password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - `node.default['redisio']['servers']`
  - Redis server port `6379`
  - `requirepass` assigned directly in `cookbooks/cache/recipes/default.rb`
  - Redis configuration file `/etc/redis/6379.conf`
- **Source file(s)**:
  - Defined in `cookbooks/cache/recipes/default.rb`
  - Consumed by the unavailable `redisio` recipe/provider
  - Resulting configuration is edited by `ruby_block[fix_redis_config]` in `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded Chef attribute value
- **Usage context**: Redis client authentication through the Redis `requirepass` setting
- **Secret origin**: Originally embedded in the Chef recipe; migrate it to Ansible Vault or an AAP credential-backed variable
- **Migration handling**: Do not commit the password in plaintext to `group_vars`, role defaults, templates, or task files

No other credentials were detected.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/6379.conf`
- `/run/redis`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`

**Service endpoints to check**:
- Memcached TCP: `0.0.0.0:11211`
- Memcached UDP: `0.0.0.0:11211`
- Redis TCP: port `6379`
- Unix sockets: none configured or referenced
- Redis bind behavior: unspecified in the reachable files

**Templates rendered**:
- None; no templates are present or rendered

**Configuration edits**:
- `/etc/redis/6379.conf`
- One idempotent editing operation
- Removes five classes of replication-related directives
- Runs only when the file exists or after Redis configuration creation

## Pre-flight checks

```bash
# Confirm the Memcached package is installed
rpm -q memcached 2>/dev/null || dpkg-query -W -f='${Status} ${Version}\n' memcached

# Confirm the Memcached service is active and enabled
systemctl is-active memcached
systemctl is-enabled memcached

# Confirm the Memcached process
ps aux | grep '[m]emcached'

# Confirm Memcached directories and permissions
stat -c '%A %U:%G %n' /var/log/memcached
stat -c '%A %U:%G %n' /var/run/memcached

# Confirm Memcached TCP and UDP listeners for instance memcached
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'

# Query Memcached statistics
printf 'stats\r\nquit\r\n' | nc -w 2 127.0.0.1 11211

# Query Memcached settings
printf 'stats settings\r\nquit\r\n' | nc -w 2 127.0.0.1 11211

# Identify the Redis service unit for the Redis instance on port 6379
systemctl list-unit-files --type=service | grep -i redis
systemctl list-units --type=service --all | grep -i redis

# Replace <resolved-redis-unit> with the unit identified above
systemctl status <resolved-redis-unit>
systemctl is-active <resolved-redis-unit>
systemctl is-enabled <resolved-redis-unit>
ps aux | grep '[r]edis'

# Validate Redis configuration for instance 6379
test -f /etc/redis/6379.conf
grep -nE '^(port|requirepass|replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf

# Confirm removed directives are absent as active configuration lines
if grep -nE '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected removed Redis directives remain"
  exit 1
else
  echo "Redis replication directives removed as expected"
fi

# Confirm Redis is listening on port 6379
ss -ltnp | grep ':6379'

# Supply the Redis authentication value interactively or through a protected
# credential mechanism; do not place it directly in shell history.
read -rsp 'Redis password: ' REDIS_PASSWORD
printf '\n'
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 PING
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 INFO server | grep -E 'redis_version|tcp_port'
unset REDIS_PASSWORD

# Confirm Redis PID and log directories
test -d /run/redis
stat -c '%A %U:%G %n' /run/redis
stat -d /var/log/redis

# Review service logs
journalctl -u <resolved-redis-unit> -n 100 --no-pager
journalctl -u memcached -n 100 --no-pager

# Review log files for both configured instances
find /var/log/redis -maxdepth 1 -type f -printf '%f\n'
find /var/log/memcached -maxdepth 1 -type f -printf '%f\n'
```

Migration is complete only when:

- Memcached instance `memcached` is active and enabled.
- Memcached accepts statistics requests on TCP port `11211`.
- Memcached is bound to TCP and UDP port `11211`.
- Redis instance `6379` is active and enabled under the unit resolved from the installed implementation.
- Redis accepts authenticated `PING` requests on port `6379`.
- `/etc/redis/6379.conf` exists and no longer contains the five removed directive classes.
- `/var/log/redis`, `/var/log/memcached`, `/run/redis`, and `/var/run/memcached` have the expected ownership and permissions.