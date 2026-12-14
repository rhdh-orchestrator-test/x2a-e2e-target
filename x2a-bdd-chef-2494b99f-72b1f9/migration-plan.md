# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks: an nginx multi-site/security stack, a caching stack, and a FastAPI/PostgreSQL application stack. The migration is moderate in implementation risk despite the small module count because it includes encrypted Chef data bags, generated TLS keys, firewall and SSH hardening, mutable application installation, and several non-idempotent shell commands. A focused team should expect approximately 2–4 weeks for a production-ready Ansible conversion, including role development, secret migration, Fedora validation, and parity testing. A basic functional prototype could be produced in 5–8 working days.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web serving for three configured virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with static content, HTTP-to-HTTPS redirects, per-site certificates, security headers, gzip, and access/error logging.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management, templated global and site configuration, `/etc/nginx/sites-available` and `sites-enabled` links, self-signed RSA certificates for development, encrypted site-token deployment, fail2ban, UFW rules, sysctl hardening, and SSH root/password-login restrictions.
    - Migration shape: An Ansible role with separate tasks or included task files for nginx, security, TLS, and sites; data-driven virtual hosts should become role variables or vaulted host/group data.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configuring Redis on port 6379 with authentication and a Fedora-compatible PID directory.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External `memcached` and `redisio` cookbook usage, Redis password configuration, `/var/log/redis` ownership, and a post-configuration Ruby workaround that removes selected replication directives.
    - Migration shape: An Ansible role using distribution packages where possible, explicit Redis configuration templates, service handlers, and a documented replacement for the current `ruby_block` workaround.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, clones the FastAPI tutorial application, creates a Python virtual environment, installs its requirements, creates a PostgreSQL database/user, writes an application `.env`, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-Fedora package branching, PostgreSQL initialization on Fedora, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, virtualenv provisioning, database bootstrap, and a root-owned `fastapi-tutorial.service`.
    - Migration shape: An application role combining package, PostgreSQL, Git, Python virtualenv, database, environment-file, systemd, and deployment-handler tasks. Application revision and database credentials must become variables/secrets rather than embedded command strings.

**CRITICAL PATH VERIFICATION:**

The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were read. No Puppet modules, Chef cookbooks outside `cookbooks/`, PowerShell modules, or Salt states were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It references `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`, while the local cookbooks are loaded by path. Replace this dependency mechanism with Ansible collections/roles and system package repositories.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook paths, and the run list for all three cookbooks. Its run list becomes an Ansible inventory/group-variable design and an ordered playbook, rather than a single Chef policy.
- `Policyfile.lock.json`: Resolved Chef dependency record. It pins local cookbook versions at 1.0.0, Memcached 6.1.0, Redisio 8.0.0, and SELinux 6.2.4. Preserve this as migration evidence, but independently pin Ansible collection versions and OS package versions. The Redisio lock version does not align cleanly with the Berksfile `~> 7.2.4` constraint and should be resolved before parity testing.
- `solo.rb`: Chef Solo/local-mode paths and the encrypted data bag secret location. Its data-bag and cookbook path behavior must be replaced by Ansible inventory, `group_vars`, `host_vars`, and Vault file locations.
- `solo.json`: Chef run list plus nginx certificate paths and security defaults. Convert these values to Ansible variables; do not copy secrets into plain YAML.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private address `192.168.121.10`, forwarded ports 8080/8443, 2 GB RAM, 2 CPUs, and libvirt provider. It is the primary local validation harness and should be retained or replaced with an equivalent Ansible-compatible test VM.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. Replace with Ansible installation/bootstrap and `ansible-playbook` invocation; retain the VM package/bootstrap assumptions in test documentation.
- `data_bags/nginx_sites/*.json`: Site inventory and document roots for the three virtual hosts. Convert to structured Ansible site variables.
- `data_bags/nginx_secrets/site.json` and `test/fixtures/encrypted_data_bag_secret`: Chef encrypted data-bag material for the nginx site token. Treat as sensitive migration input; do not expose or reuse the fixture as an Ansible Vault password without confirming it is not a test placeholder.
- `x2a-rules/dd3a95f9-20e9-4ed4-936e-fa733af0d281.md`: Requires an `ansible/Makefile` with `generate_artifacts` and `push_artifacts` targets. `generate_artifacts` must create `123as.txt`, `c.txt`, and `b.txt`; `push_artifacts` must upload `c.txt` using `curl` to a configured artifact submission URL. Implement this as a separately reviewed migration-support artifact, with the URL supplied through environment/configuration rather than committed credentials.
- `cookbooks/nginx-multisite/templates/` and static files: Source material for Jinja2 templates and site content. Review the ERB-to-Jinja conversion carefully, especially conditional server blocks, quoting, and generated paths.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`; the cookbook also claims Ubuntu >=18.04 and CentOS >=7 support. The first Ansible target should be Fedora 42, with a later compatibility decision for RHEL-family and Ubuntu. Fedora uses `dnf`, `/run/redis`, and SELinux-related behavior. UFW is requested by the cookbook even though Fedora deployments commonly use firewalld, so firewall implementation must be deliberately chosen and tested.
- **Virtual Machine Technology**: libvirt via Vagrant, with a 2-CPU/2-GB test VM and rsync-mounted repository.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration was identified.

## Migration Approach

Create an Ansible project with a version-pinned `collections/requirements.yml`, inventory for the Fedora Vagrant VM, a site playbook, and roles such as `nginx_multisite`, `cache`, and `fastapi_tutorial`. Use handlers for nginx/Redis/systemd reloads and validate rendered configuration before service changes. Keep environment-specific values in inventory variables; keep credentials and private keys in Ansible Vault or an approved external secret manager.

### Key Dependencies to Address

- **Nginx Chef cookbook ~> 12.0**: Replace with Fedora `nginx` package installation, native Ansible package/service modules, and a maintained Jinja2 configuration role. Confirm package paths and SELinux labels on Fedora 42.
- **Memcached cookbook 6.1.0**: Replace with `ansible.builtin.dnf`, service, configuration, and firewall tasks; decide whether Memcached should bind only to localhost or a restricted interface.
- **Redisio cookbook (Berks constraint ~> 7.2.4; lock 8.0.0)**: Replace with an explicit Redis package/configuration role. Preserve port, authentication, PID path, service enablement, and intended replication settings, but eliminate the brittle text-removal workaround by managing a complete configuration template.
- **SELinux cookbook 6.2.4**: Retain SELinux enforcing behavior and use Ansible SELinux modules, file contexts, and booleans where required. Test nginx, Redis, certificate, and application paths rather than disabling SELinux.
- **PostgreSQL packages and client tools**: Use Fedora package names and Ansible PostgreSQL modules. Initialize the cluster only when needed and make database/user creation idempotent.
- **Python 3, pip, venv, Git, Uvicorn/application requirements**: Use package/command modules or a dedicated Python deployment pattern; pin the Git revision and application dependency versions for reproducible deployments.
- **OpenSSL/CA certificates and TLS**: Replace generated development certificates with an explicit development-only certificate task and a production certificate delivery/renewal strategy.
- **Fail2ban and firewall**: Use Ansible packages, services, templates, and either `ansible.posix.firewalld` for Fedora or a consciously supported UFW implementation. Do not assume UFW semantics are portable.
- **Artifact upload requirement**: Implement the required Makefile targets and protect the configured submission URL/token through environment variables or Vault.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Rotate it and move it to Ansible Vault/external secret storage. Ensure Redis is not exposed beyond the intended interface.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe embeds username `fastapi`, password `fastapi_password`, database `fastapi_db`, and the same password in the plaintext `.env`. Rotate the password, vault it, set restrictive `.env` permissions, and avoid shell command interpolation where possible.
- **Chef encrypted data bag**: The nginx site token is stored as encrypted data-bag ciphertext, with the decryption secret path configured in `solo.rb`. Extract only the required value through a controlled process and re-encrypt it with Ansible Vault or an enterprise secret manager. The repository fixture is visibly a named example secret and must be treated as compromised/test-only until proven otherwise.
- **TLS private keys and certificates**: The cookbook generates self-signed keys under `/etc/ssl/private` with group `ssl-cert`, mode 0640 after generation. Production should use managed certificates, controlled private-key permissions, renewal, and explicit SELinux contexts. Self-signed certificates are suitable only for the Vagrant test environment.
- **SSH hardening**: Root login and password authentication are disabled through `sed` edits to `sshd_config`. Reimplement with validated Ansible configuration, preserve an emergency access path, run `sshd -t` before restart, and test the intended administrative key access.
- **Firewall and exposure**: UFW defaults to deny and opens SSH/HTTP/HTTPS. The application listens on all interfaces at port 8000 but no corresponding firewall policy is defined; decide whether it should be internal-only or proxied through nginx.
- **Nginx security settings**: Preserve TLS 1.2/1.3, HSTS, security headers, hidden metadata-file locations, and restrictive secret-file permissions. Review the legacy `X-XSS-Protection` header, CSP use of `unsafe-inline`, cipher compatibility, and whether HSTS is safe for all target domains.
- **Execution safety**: Current `execute` blocks use `sudo`, shell pipelines, `|| true`, `sed`, and interpolated credentials. Replace with idempotent Ansible modules and explicit change detection. Restrict artifact-upload URLs and any upload token.

### Technical Challenges

- **Chef data bags to Ansible secrets**: Encrypted data-bag semantics do not map automatically to Vault. Establish ownership, rotation, secret naming, and a one-time secure conversion process.
- **Recipe ordering and convergence behavior**: The cache recipe relies on Redisio creating a service account before a log directory is created, while nginx recipes rely on generated certificates before reloads. Model dependencies explicitly with task order and handlers.
- **Cross-distribution behavior**: The source mixes Fedora-specific paths and commands with Ubuntu/CentOS support claims. Start with Fedora 42 and add OS-family conditionals only after requirements are known.
- **Redis configuration workaround**: The Ruby block deletes several generated directives. Determine why those directives conflict with the target Redis version; replace the workaround with a complete supported configuration and regression tests.
- **Nginx template conversion**: The ERB contains conditional server blocks and site-specific paths. Validate every rendered host with `nginx -t`, and verify redirect behavior, symlinks, content roots, and certificate paths.
- **Application repeatability**: Cloning `main` and installing unpinned `requirements.txt` creates drift. Select a commit/tag and lock dependency versions before production migration.
- **Database idempotency and initialization**: Chef uses SQL commands with `|| true`, which can hide failures. Use PostgreSQL modules, explicit ownership, privileges, and migration checks.
- **Validation coverage**: Build Molecule or equivalent tests for role convergence, nginx syntax, TLS listeners, SSH lockout protections, Redis authentication, PostgreSQL connectivity, and application health. Use the existing Vagrant/libvirt VM for integration testing.
- **Coordination and ownership**: Assign separate owners for platform/security, nginx/TLS, data services, and application deployment. Establish a shared variable contract and review rendered configuration and secrets before merging.

### Migration Order

1. **Baseline and security design**: Freeze the Chef lock/policy behavior, rotate exposed credentials, decide Fedora-only versus multi-OS scope, and create the Ansible inventory, Vault convention, and CI checks.
2. **cache**: Migrate Memcached and Redis first because it is relatively isolated and establishes package/service, SELinux, secret, and idempotency patterns.
3. **nginx-multisite**: Migrate global nginx configuration, security controls, TLS, site data, static content, and firewall integration. Validate all three hostnames and certificate behavior in Vagrant.
4. **fastapi-tutorial**: Migrate PostgreSQL, application checkout/venv, secret environment configuration, and systemd. Validate database connectivity and decide whether nginx should proxy port 8000.
5. **Integration and cutover**: Run full convergence twice, compare service state and rendered configuration with Chef, exercise rollback, implement the required artifact Makefile, and retire Chef only after operational sign-off.

### Assumptions

- The intended initial target is the Fedora 42 Vagrant/libvirt VM, not an already-defined cloud estate.
- The three directories with `metadata.rb` and `recipes/default.rb` are the complete local cookbook inventory.
- The application repository and its `requirements.txt` remain available during migration; its production release process is otherwise unspecified.
- The three nginx data-bag site definitions are the complete desired site set.
- The encrypted site token has a real operational purpose, but its plaintext value and consuming application are not visible in the reviewed files.
- The test encrypted-data-bag secret is a fixture/example and is not safe for production use.
- Certificates are intentionally self-signed for development; production certificate issuance, DNS, and renewal are not specified.
- The desired firewall implementation on Fedora is unresolved because the source explicitly installs UFW while Fedora commonly uses firewalld.
- Redis replication-related directives are removed for an undocumented compatibility reason; this requires owner clarification before implementation.
- No load balancer, DNS automation, external secret manager, monitoring, backup, PostgreSQL replication, or cloud provider integration is defined.
- The FastAPI service currently runs as root; migration should preserve behavior only temporarily and should obtain approval for a dedicated least-privilege service account.
- Port 8000 exposure and nginx reverse-proxy requirements are ambiguous; the migration team must decide whether the application is directly reachable.
- Chef’s resolved dependency versions are migration references, not guarantees that the corresponding OS package versions or cookbook behavior should be reproduced exactly.
- The artifact submission URL and any authentication required by `push_artifacts` are not present; they must be supplied through deployment configuration.
- A change window, rollback host, certificate trust model, and production acceptance criteria must be agreed before cutover.
