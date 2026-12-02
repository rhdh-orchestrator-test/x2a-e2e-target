# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef repository with three local cookbooks and a Vagrant/libvirt Fedora test environment. The migration is moderate in security sensitivity rather than scale: the Chef resources are mostly direct package, file, template, service, database, and command operations, but the repository includes embedded credentials, encrypted data-bag handling, TLS generation, firewall/SSH hardening, and application bootstrapping. A focused implementation should take approximately 2–4 weeks for one engineer, including validation and security remediation; parallel review by application and security owners can reduce elapsed time.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and whose primary recipe/metadata were reviewed are listed below. External cookbooks are dependencies, not local module inventory entries.

- **nginx-multisite**:
  - Description: Installs and enables Nginx, applies global and per-site security configuration, creates three HTTPS static sites, generates development self-signed certificates, and manages site-specific document roots and logs.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef cookbook
  - Key Features: `nginx`, `fail2ban`, UFW default-deny firewall, SSH hardening, sysctl settings, TLS 1.2/1.3, security headers, rate limiting, encrypted data-bag token installation, and data-bag-driven virtual hosts for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.

- **cache**:
  - Description: Installs and enables Memcached and Redis as local caching services, including Redis authentication and a Redis runtime-directory compatibility adjustment.
  - Path: `cookbooks/cache`
  - Technology: Chef cookbook
  - Key Features: Memcached inclusion, Redis server on port 6379, password-protected Redis configuration, `/run/redis` PID directory, Redis log directory, a post-generation configuration rewrite, and Redis enablement.

- **fastapi-tutorial**:
  - Description: Installs a Python/PostgreSQL runtime, checks out the FastAPI tutorial application, creates a virtual environment, initializes PostgreSQL where required, creates the application database/user, writes environment configuration, and runs Uvicorn under systemd.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef cookbook
  - Key Features: Fedora/RHEL versus non-RHEL package branching, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python venv and requirements installation, PostgreSQL service, FastAPI systemd unit on the configured port (default 8000), and local database provisioning.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It declares the three local cookbooks plus external `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; the SSL cookbook declaration is commented out.
- `Policyfile.rb`: Chef Policyfile defining the local cookbook run list.
- `Policyfile.lock.json`: Resolved Chef lock data. It records local cookbook version `1.0.0`, Memcached `6.1.0`, Redisio `8.0.0`, and SELinux `6.2.4`, and should be treated as evidence of the currently tested dependency set while the Redis constraint mismatch is resolved.
- `solo.rb`: Chef Solo/local-mode paths, cache location, data-bag location, and encrypted data-bag secret path.
- `solo.json`: Runtime run list and security/TLS attribute overrides.
- `data_bags/nginx_sites/*.json`: Three site definitions containing hostnames, document roots, and SSL enablement.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag record containing the Nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Fixture secret used to decrypt the encrypted data bag; it must not be carried into a production Ansible vault.
- `Vagrantfile`: Fedora 42 base box, hostname, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository into `/chef-repo`.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. It documents the current reproducible test workflow but is not itself a target Ansible playbook.
- `cookbooks/nginx-multisite/templates/`: Nginx, virtual-host, security, Fail2ban, and sysctl configuration sources to convert to Jinja2 templates or managed configuration fragments.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites; these should become Ansible `copy` content or files.
- `x2a-rules/f30b6f0a-3a0b-4e47-9123-4e60895a5d87.md`: An auxiliary rule/documentation file requiring ownership and relevance review before migration; its operational role was not established from the deployment files reviewed.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by the Vagrant box. The cookbooks also support Ubuntu >=18.04 and CentOS >=7 and contain Fedora/RHEL package branching. Ansible should initially target Fedora 42 (or the approved RHEL-compatible standard) and explicitly test package/service names rather than assuming Ubuntu names.
- **Virtual Machine Technology**: libvirt via Vagrant, with rsync-mounted repository content. The target production virtualization platform is not specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP deployment configuration is present.

## Migration Approach

Create an Ansible project with separate roles for `nginx_multisite`, `cache`, and `fastapi_tutorial`, plus a site-level playbook that preserves the current ordering. Put site definitions in group/host vars, static files in role `files/`, templates in role `templates/`, and secrets in Ansible Vault or an approved external secret manager. Retain a Fedora/libvirt integration test first, then add an Ubuntu/RHEL compatibility matrix only if those platforms remain supported.

### Key Dependencies to Address

- **Nginx** (Chef external cookbook `~> 12.0`): Replace with Ansible package/service tasks and the reviewed Nginx configuration templates. Validate Fedora package paths and include behavior.
- **Memcached 6.1.0** (resolved via `memcached ~> 6.0`): Replace with `ansible.builtin.package` and service tasks, with explicit listen/address and firewall policy if required by the application.
- **Redisio 8.0.0 / requested `~> 7.2.4`**: Replace with distribution Redis packages or a controlled Redis role. Resolve the source/lock inconsistency before migration and preserve authentication without exposing it in vars or templates.
- **SELinux 6.2.4**: Replace Chef SELinux dependency behavior with Ansible SELinux policy/state tasks and file-context handling. Confirm required contexts for Redis, Nginx, and application paths on Fedora.
- **PostgreSQL**: Replace package, initialization, service, database, and user shell commands with PostgreSQL packages and `community.postgresql` modules where possible. Use idempotent database/user/password tasks.
- **Python and FastAPI Git repository**: Use package, `ansible.builtin.git`, `python`/`pip` or a controlled dependency installation strategy, and a systemd template. Pin a release/commit instead of tracking `main` for production.
- **Fail2ban and UFW**: Replace package/service and command-based rules with Ansible tasks/modules. Verify UFW availability and semantics on Fedora; firewalld may be the native alternative and must be selected deliberately.
- **OpenSSL/certificates**: Replace shell certificate generation with a controlled certificate role or externally issued certificates. Self-signed certificates should remain limited to development.
- **Chef encrypted data bags and run list**: Convert data-bag values to Vault-encrypted vars or a secret backend and express the run list as role dependencies/play ordering.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source history/working tree as appropriate, rotate it, and store the replacement in Vault or an external secret manager.
- **Hardcoded FastAPI database credential**: The recipe embeds `fastapi_password` in PostgreSQL creation commands and the `.env` file. Rotate it, use an Ansible vaulted variable, set restrictive `.env` permissions (not the current `0644`), and avoid command-line exposure.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` uses Chef AES-256-CBC data-bag metadata and depends on `test/fixtures/encrypted_data_bag_secret`. Decrypt only during controlled conversion, rotate the token, and re-encrypt in Ansible Vault or a production secret manager. Do not migrate the fixture secret.
- **TLS private keys and certificates**: Current paths are `/etc/ssl/certs` and `/etc/ssl/private`; generated keys use root/`ssl-cert` ownership and mode 0640. Preserve restrictive ownership and labels, but replace development self-signed generation with managed certificates and renewal procedures.
- **Network and SSH hardening**: Preserve root-login disablement, password-authentication disablement, default-deny firewall, HTTP/HTTPS/SSH allowances, sysctl hardening, Nginx security headers, TLS protocol restrictions, and Fail2ban. Test lockout and SSH access in a disposable VM before rollout.
- **Nginx configuration risk**: The templates include HSTS, CSP with unsafe inline allowances, rate limits, low request body limits, and broad log patterns. Security owners should approve these settings and confirm they do not break the FastAPI or operational endpoints.
- **Service privilege**: The FastAPI systemd service currently runs as `root`. Create a dedicated least-privilege service account, define writable paths explicitly, and assess SELinux/systemd sandboxing.
- **Supply-chain controls**: The application follows Git `main`, and Python requirements come from the repository. Pin revisions and dependencies, validate checksums where practical, and define a review process for external cookbook/package replacements.

### Technical Challenges

- **Chef data bags to Ansible secrets**: Encrypted data-bag semantics and fixture-based decryption do not map automatically. Perform a controlled secret rotation and establish Vault ownership before changing deployment automation.
- **Idempotency gaps in source recipes**: PostgreSQL creation uses `|| true`, Redis uses a Ruby file rewrite, and several security changes use `sed`/shell commands. Reimplement with Ansible modules and explicit changed-state checks, then test repeat runs.
- **Platform differences**: Fedora 42 uses `dnf`, Fedora paths/logs, and potentially firewalld/SELinux behavior, while the cookbook advertises Ubuntu and CentOS support. Define the supported OS matrix and use OS-specific vars/tasks.
- **Redis dependency ambiguity**: Berksfile requests Redisio `~> 7.2.4`, while the lock resolves `8.0.0`. Freeze the intended version and behavior before acceptance testing.
- **TLS and virtual-host rollout**: Three sites depend on data-bag iteration, certificate filenames, symlinks, and Nginx reload ordering. Model the sites as a list and validate all certificates, hostnames, symlinks, and reload handlers.
- **Application readiness**: The source starts PostgreSQL and FastAPI but does not clearly run migrations, create a non-root user, or define health checks. Application owners must specify readiness, database schema, backup, and upgrade behavior.
- **Testing and parity**: Chef is currently exercised through Vagrant only. Build Molecule or equivalent VM tests covering fresh install, convergence twice, service recovery, firewall/SSH behavior, TLS, and all three virtual hosts.

### Migration Order

1. **Foundation and secrets (Priority 1)**: Freeze supported OS/version, resolve dependency versions, inventory/rotate credentials, create Ansible layout, and reproduce the Fedora/libvirt test VM.
2. **cache (Priority 2)**: Migrate Memcached and Redis package/service configuration first; it is comparatively small but requires credential and SELinux validation.
3. **nginx-multisite (Priority 3)**: Migrate Nginx, static content, data-driven sites, certificates, firewall, Fail2ban, SSH, sysctl, and encrypted token handling. This is the broadest security-sensitive role.
4. **fastapi-tutorial (Priority 4)**: Migrate PostgreSQL and application deployment after the base services and secret conventions are established. Add a dedicated user, pinned application revision, database idempotency, health checks, and backup/rollback decisions.
5. **Cutover and decommissioning (Priority 5)**: Run parallel validation against Chef, compare rendered configuration and service behavior, obtain security/application sign-off, then retire Chef provisioning and Vagrant Chef bootstrap while retaining a documented rollback path.

### Assumptions

- The three directories under `cookbooks/` are the complete local cookbook inventory and all are included in the active run list.
- The intended initial Ansible target is the Fedora 42 Vagrant/libvirt environment; production host inventory, DNS, certificate authority, and cloud details are not provided.
- `nginx_secrets/site.json` is intended to be decrypted with the fixture secret, but the actual production secret lifecycle is unknown.
- The values shown as passwords are examples or active credentials; they must be treated as compromised until rotated.
- The three `nginx_sites` entries are the complete site set for this environment, and their static files are the expected content.
- Self-signed certificates are for development/testing only; production certificates and renewal ownership are unspecified.
- The FastAPI repository, its `requirements.txt`, schema/migrations, and application health contract were not present in this repository and require application-owner confirmation.
- Redis replication-related configuration cleanup is intentional but its operational rationale and desired final Redis topology are unclear.
- The commented `ssl_certificate` cookbook and optional Chef provisioner are not active dependencies.
- The resolved Policyfile lock is authoritative for the tested dependency versions, subject to resolution of the Redisio constraint mismatch.
- No production backup, monitoring, DNS, load-balancer, or secret-manager configuration is included; these must be designed separately rather than inferred.
- `x2a-rules/...md` may contain migration or policy requirements, but its role was not established from the infrastructure sources reviewed and should be reviewed by the repository owner.
