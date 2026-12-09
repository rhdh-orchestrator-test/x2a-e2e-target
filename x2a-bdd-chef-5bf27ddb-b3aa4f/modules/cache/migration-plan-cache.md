---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures one Memcached instance named `memcached` and one Redis instance configured for port `6379`. Memcached is started and enabled through the external `memcached_instance` custom resource. Redis is intended to use password authentication, `/run/redis` for runtime state, `/var/log/redis` for logs, and `/etc/redis/6379.conf` for configuration cleanup, with enablement delegated to the unavailable `redisio::enable` recipe. Redis recipe assignments and the reported hardcoded password source require confirmation against the complete recipe analysis before migration.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached caching service
  - Resource: `memcached_instance[memcached]`
  - Memory: `64` MB
  - TCP port: `11211`
  - UDP port: `11211`
  - Listen address: `0.0.0.0`
  - Maximum connections: `1024`
  - Maximum object size: `1m`
  - Threads: `node['memcached']['threads']`; unresolved because it is not defined in the reachable attributes file
  - Experimental options: Empty list
  - Extra CLI options: Empty list
  - Ulimit: `1024`
  - User: Provider-defined `service_user`; exact value unresolved
  - Actions: Start and enable

- **redis:6379**: Redis caching service
  - Configured server port: `6379`; recipe-level assignment requires confirmation from the complete recipe analysis
  - Authentication: `requirepass` is reported as enabled; the source assignment and literal value require confirmation
  - PID/runtime directory: `/run/redis`; reported by the recipe and requires confirmation
  - Configuration file: `/etc/redis/6379.conf`
  - Log directory: `/var/log/redis`
  - Log directory owner: `redis`
  - Log directory group: `redis`
  - Log directory mode: `0755`
  - Log directory creation: Recursive
  - Service enablement: Delegated to the unavailable `redisio::enable` recipe
  - Reported configuration cleanup:
    - `replica-serve-stale-data`
    - `replica-read-only`
    - `repl-ping-replica-period`
    - `client-output-buffer-limit`
    - `replica-priority`

The Redis instance is represented as one item in `node.default['redisio']['servers']`, with the configured port reported as `6379`. The Redis assignments and resource properties are not exposed by the supplied structured analysis and must be verified before implementation.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**

```text
```

The `memcached_instance` custom resource provider is not present in the supplied reachable file list. Its implementation is supplied by the external `memcached` cookbook dependency. Do not invent a provider path.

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

The repository data bags are not included because the reachable execution flow contains no data bag lookup.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the external `memcached` recipe.
   - Assigns the Redis server collection and reported Redis settings.
   - Assigns the Redis runtime directory.
   - Includes the external `redisio` recipe.
   - Creates `/var/log/redis`.
   - Removes selected directives from `/etc/redis/6379.conf`.
   - Includes the external `redisio::enable` recipe.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Creates `memcached_instance[memcached]`.
   - Configures 64 MB memory, TCP and UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ulimit `1024`, empty experimental options, and empty extra CLI options.
   - Passes `node['memcached']['threads']`, which is unresolved in the reachable attributes file.
   - Passes the provider-defined `service_user`, whose exact value is unresolved.
   - Starts and enables the Memcached instance.
   - Package installation, configuration path, and service unit name are implemented by the external custom resource and are not exposed in the reachable files.

3. **Redis server assignment** (`cookbooks/cache/recipes/default.rb`):
   - Defines one Redis server item with reported port `6379`.
   - Reports password authentication through `requirepass`; the source assignment and value are not verifiable from the supplied structured analysis.
   - Reports `replicaservestaledata` as explicitly assigned `nil`.
   - In Ansible, represent this as one Redis instance and store the password in Ansible Vault, AAP Credentials, or an approved external secret manager.

4. **Redis runtime directory assignment** (`cookbooks/cache/recipes/default.rb`):
   - Reports `node.default['redisio']['base_piddir'] = '/run/redis'`.
   - Use `/run/redis` as the Redis runtime/PID directory after confirming the assignment in the complete recipe analysis.

5. **`redisio::default`** (external cookbook; recipe unavailable):
   - The reachable execution tree identifies the recipe as unavailable.
   - Install the target distribution's Redis package.
   - Ensure the Redis service account exists.
   - Create or preserve `/run/redis` with distribution-appropriate ownership and permissions.
   - Configure Redis for port `6379` and password authentication after confirming the source recipe requirements.
   - Do not infer a package name or service unit name from this cookbook alone.

6. **`directory[/var/log/redis]`** (`cookbooks/cache/recipes/default.rb`):
   - Creates `/var/log/redis` recursively.
   - Sets owner `redis`, group `redis`, and mode `0755`.
   - Create the directory after the Redis service account exists.

7. **`ruby_block[fix_redis_config]`** (`cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the file and removes lines beginning with:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - Does not explicitly notify a restart or reload. Ansible should notify a Redis restart or reload only when the configuration changes.
   - The reported behavior requires confirmation from the complete recipe analysis.

8. **`redisio::enable`** (external cookbook; recipe unavailable):
   - Enables Redis at boot.
   - The exact service resource and service unit name are unavailable.
   - Resolve the target distribution's service name during implementation.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- Memcached package: required, but the exact package name is not exposed by the reachable custom resource implementation.
- Redis package: required, but the exact package name is not exposed because the `redisio` recipe is unavailable.
- No package name is verified by the supplied execution tree; determine names from the target distribution's package metadata rather than guessing.

**Service dependencies**:

- Memcached service, started and enabled by `memcached_instance[memcached]`
- Redis service, enabled by `redisio::enable`
- Redis restart or reload after `/etc/redis/6379.conf` changes

## Credentials

**Detection Summary**: 1 reported credential in 1 reachable source file; the credential assignment is not verifiable from the supplied structured analysis.

**Source**:
  - **Provider**: Hardcoded Chef attribute value, as reported by the migration analysis
  - **URL**: None detected
  - **Path**: None detected
  - **Recommended storage**: Ansible Vault, AAP Credentials, or an approved external secret manager

No data bag, Chef Vault, CyberArk, Conjur, or environment-variable secret lookup is present in the reachable execution flow. The `nginx_secrets/site` and `nginx_sites` data bags are unrelated and must not be included.

### Redis authentication password

- **Variable**: `node.default['redisio']['servers'][0]['requirepass']`
- **Inputs**:
  - `node.default['redisio']['servers']`
  - First collection item
  - `port`: `6379`
  - `requirepass`: sensitive value; not reproduced
  - `replicaservestaledata`: `nil`
- **Original access expressions**:
  - `node.default['redisio']['servers']`
  - `node.default['redisio']['servers'][0]['requirepass']`
- **Source file(s)**:
  - Defined or reported in `cookbooks/cache/recipes/default.rb`
  - Consumed by the Redis configuration generated by the external `redisio` cookbook
- **Current storage**: Reported as hardcoded in the Chef recipe; this claim requires confirmation from the complete recipe analysis
- **Usage context**: Redis client authentication for the Redis instance listening on port `6379`
- **Migration requirement**: Store the password in Ansible Vault, AAP Credentials, or an approved external secret manager. Do not place it in plaintext variables, templates, command lines, or migration documentation.
- **Secret origin**: Existing value is reported as operator-independent recipe content; the migrated value must be retrieved from the approved secret store at execution time.

## Checks for the Migration

**Files to verify**:

- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`
- The external Memcached configuration path, once exposed by the custom resource implementation

**Service endpoints to check**:

- Memcached TCP port `11211`
- Memcached UDP port `11211`
- Memcached bind address `0.0.0.0`
- Redis TCP port `6379`
- Redis Unix socket: None specified
- Redis runtime directory: `/run/redis`

**Templates rendered**:

- None; render count: `0`

**Configuration transformations to verify**:

- Redis password authentication is configured without exposing the secret.
- Redis listens on port `6379`.
- The five reported replication-related directive families are absent from `/etc/redis/6379.conf`.
- Memcached uses 64 MB, TCP/UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, object size `1m`, and ulimit `1024`.
- The unresolved Memcached thread value is resolved before deployment.
- The Redis assignments and cleanup behavior are confirmed against the complete recipe analysis before being treated as verified.

## Pre-flight checks

### Memcached instance: `memcached`

```bash
# Service status; replace the unit name if the provider defines a distribution-specific name
systemctl status memcached

# Process verification
pgrep -a memcached

# TCP listening check
ss -tlnp | grep ':11211'

# UDP listening check
ss -ulnp | grep ':11211'

# Local protocol check
printf 'version\r\n' | nc -w 2 127.0.0.1 11211

# Expected response:
# VERSION

# Verify key statistics
printf 'stats\r\n' | nc -w 2 127.0.0.1 11211 |
  grep -E 'STAT (limit_maxbytes|max_connections|threads)'
```

Expected values:

- `limit_maxbytes`: approximately `67108864` bytes for 64 MB
- `max_connections`: `1024`
- `threads`: the resolved value for `node['memcached']['threads']`

### Redis instance: `redis:6379`

```bash
# Service status; replace the unit name if the target distribution differs
systemctl status redis

# Process verification
pgrep -a redis

# TCP listening check
ss -tlnp | grep ':6379'

# Runtime directory
ls -ld /run/redis

# Redis configuration file
test -f /etc/redis/6379.conf

# Verify the configured port
grep -E '^[[:space:]]*port[[:space:]]+6379([[:space:]]|$)' /etc/redis/6379.conf

# Verify authentication is configured without printing the secret
grep -E '^[[:space:]]*requirepass[[:space:]]+' /etc/redis/6379.conf

# Verify the reported cleanup directives are absent
! grep -E '^[[:space:]]*(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' \
  /etc/redis/6379.conf

# Supply REDISCLI_AUTH through a protected secret store or injected environment
redis-cli -p 6379 PING

# Expected response:
# PONG

# Authenticated Redis information check
redis-cli -p 6379 INFO server |
  grep -E 'redis_version|tcp_port|process_id'

# Redis log directory
ls -ld /var/log/redis
```

Do not place the Redis password in shell history, command-line arguments, plaintext files, or committed documentation. Inject it through the approved secret store.

### Redis service behavior

```bash
# Verify Redis is enabled at boot
systemctl is-enabled redis

# Verify Redis is active
systemctl is-active redis

# Review recent Redis logs
journalctl -u redis --no-pager -n 50

# Check for configuration errors
journalctl -u redis --no-pager -n 100 |
  grep -iE 'error|fatal|warning'
```

If the target distribution uses a different Redis unit name, substitute that name consistently in the checks and Ansible handlers.