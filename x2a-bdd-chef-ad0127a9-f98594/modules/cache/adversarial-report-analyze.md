

## Adversarial Review Findings

**Agent:** qe-checklist-auditor

**Summary:** The migration plan is not safe to deploy unchanged. It exposes a plaintext Redis credential, permits broad cache-service exposure without explicit network controls, and contains four additional correctness or completeness issues involving Redis service naming, Memcached account resolution, SELinux behavior, and Redis PID paths.

### [CRITICAL] migration-plan-cache.md, lines 7, 33, 92, and 166–167

The migration plan repeats the plaintext Redis password `redis_secure_password_123` in generated artifacts, contrary to its requirement to store credentials in Ansible Vault or an approved secret store. Remove the plaintext value and represent it only through a secret variable such as `redis_requirepass`; ensure task output and rendered configuration handling do not disclose it.

**Evidence:**
```
The plan states: `Authentication: requirepass set from the hardcoded source value redis_secure_password_123`; `Sets the Redis password to redis_secure_password_123`; and `Source value: redis_secure_password_123`.
```

### [CRITICAL] migration-plan-cache.md, lines 19, 112–113, 185–189, and 231–235; source redisio template lines 41–52

Redis and Memcached are configured with broad interface exposure without an explicit firewall or trusted-network requirement. Memcached listens on `0.0.0.0:11211` without authentication, and Redis lacks a source bind restriction and is represented as reachable on port 6379. Require binding to approved private addresses or host/network firewall controls for ports 11211 and 6379, and document that Memcached must not be internet-accessible.

**Evidence:**
```
The plan specifies `TCP 0.0.0.0:11211; UDP 0.0.0.0:11211`, says it configures listen address `0.0.0.0`, and lists Redis TCP port `6379`. The Redis template has no `bind` directive when the source address is unset, resulting in broad default listening behavior.
```

### [WARNING] migration-plan-cache.md, lines 35, 106, 148–149, 257–266, and 298–299; redisio helpers.rb lines 52–54 and resources/server.rb lines 338–362

Redis verification and service management target the generic `redis` unit even though the dependency implementation derives the instance-specific unit `redis@6379.service`. Generic checks may report failure for a correctly running instance or validate the wrong service. Use `redis@6379` in Ansible service tasks and verification commands, retaining platform validation only if the implementation is intentionally replaced.

**Evidence:**
```
The plan uses `systemctl status redis`, `systemctl is-enabled redis`, and `journalctl -u redis`, while the source helper defines `redis_service_name(instance_name)` as `redis@#{instance_name}`; for instance 6379, the expected unit is `redis@6379.service`.
```

### [WARNING] migration-plan-cache.md, lines 20 and 115; memcached helpers.rb lines 3–8

The plan incorrectly treats `service_user` as the literal deployed username. It is a platform-dependent helper, so hardcoding that literal can cause startup or ownership failures. Preserve platform-specific account resolution or define validated Ansible defaults: `memcached` on RHEL/Fedora/Amazon, `memcache` on Debian, and an approved fallback where applicable.

**Evidence:**
```
The plan says `service user service_user` and `Configures service user service_user`, but the source helper returns `memcached` for SUSE/Fedora/RHEL/Amazon, `memcache` for Debian, and `nobody` by default.
```

### [WARNING] migration-plan-cache.md, lines 131–144; Policyfile.lock.json lines 95–104 and 160–164; redisio/resources/server.rb lines 176–195

The dependency checklist omits the locked `selinux` dependency and its related filesystem-labeling behavior. Under enforcing SELinux, Redis may fail to start or use incorrectly labeled paths. Add SELinux as a migration dependency/behavior and apply equivalent file contexts, or explicitly document and validate an approved alternative.

**Evidence:**
```
The checklist lists `memcached`, `redisio`, and `redisio::enable` but not `selinux`. The lockfile contains `selinux` version 6.2.4 and declares it as a redisio dependency; the Redis resource applies SELinux file contexts to configuration, data, PID, and log paths when enabled.
```

### [WARNING] migration-plan-cache.md, lines 29, 94, 178–180, and 277–280; redisio/resources/server.rb lines 58–60; redis.conf.erb line 26

The plan oversimplifies Redis PID-path handling by modeling only `/run/redis`. The source resolves the instance directory as `/run/redis/6379` and places the PID file beneath it. Model and verify `/run/redis/6379`, ownership and mode, and the resulting PID file path; document any intentional layout deviation and update service configuration accordingly.

**Evidence:**
```
The plan states `PID directory: /run/redis` and verifies only `test -d /run/redis`. The source computes the PID directory as `File.join(base_piddir, resolved_instance_name)` and renders `pidfile <piddir>/redis_<name>.pid`, yielding an instance-specific path under `/run/redis/6379`.
```

---