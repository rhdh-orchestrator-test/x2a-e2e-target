# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment containing three local cookbooks: an nginx multi-site/security stack, a Redis and memcached cache stack, and a FastAPI/PostgreSQL application stack. The target Ansible implementation is expected to provision a Fedora-based development VM, but the repository also declares Ubuntu and CentOS support in cookbook metadata. The migration is moderate in operational risk rather than size: approximately 2–4 weeks for one engineer familiar with Ansible, including implementation, secret migration, Fedora testing, and service-level validation. The nginx/security and application credential handling should be treated as the critical path.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and manages nginx for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), creates site content roots and index pages, generates development self-signed certificates, and applies nginx, SSH, firewall, fail2ban, sysctl, and HTTP security settings.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Four-part default run (`security`, nginx installation/configuration, SSL, and sites); data-bag-driven virtual hosts; nginx templates; UFW rules; fail2ban; TLS 1.2/1.3; HSTS and security headers; encrypted data-bag token written to `/etc/nginx/secrets/site_token`.

- **cache**:
    - Description: Installs and enables memcached and Redis, configures a Redis server on port 6379 with authentication, creates Redis logging directories, and applies a compatibility cleanup to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: External `memcached` and `redisio` cookbook integration; Redis password; `/run/redis` PID directory for Fedora; Redis service enablement; post-generation configuration rewrite.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL system packages, checks out the FastAPI tutorial application, creates a Python virtual environment, installs application requirements, creates a PostgreSQL database/user, writes an application `.env`, and runs the app through systemd/Uvicorn on the configured port.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Git checkout from `https://github.com/dibanez/fastapi_tutorial.git` at `main`; Python 3/pip/venv; PostgreSQL initialization on Fedora/RHEL; database `fastapi_db`; systemd service `fastapi-tutorial`; default port 8000.

**CRITICAL PATH VERIFICATION:**
The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, PowerShell, or DSC modules were identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and version constraints. It declares the three local cookbooks plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the commented `ssl_certificate` dependency is not active.
- `Policyfile.rb`: Defines the `chef-examples` policy, local cookbooks, and the run list of all three cookbooks.
- `Policyfile.lock.json`: Locks local cookbook versions and resolves `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. This lock is authoritative for the observed policy but is inconsistent with the Berksfile Redis constraint and does not lock the declared nginx cookbook.
- `solo.rb`: Chef Solo/local-mode paths, data-bag location, cache path, logging, and encrypted data-bag secret path.
- `solo.json`: Run list and security/SSL attributes, including UFW, fail2ban, SSH hardening, and certificate directories.
- `data_bags/nginx_sites/*.json`: Desired site names, document roots, and SSL enablement for the three virtual hosts.
- `data_bags/nginx_secrets/site.json`: Encrypted token data bag consumed by nginx configuration. The plaintext value is not present in the repository.
- `test/fixtures/encrypted_data_bag_secret`: Development/test key material used by Chef to decrypt the nginx secret; it must not be carried into a production Ansible repository.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, libvirt provider, 2 GB RAM/2 CPUs, private IP `192.168.121.10`, forwarded ports 8080/8443, and rsync of the repository to `/chef-repo`.
- `vagrant-provision.sh`: Installs build prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode. Its behavior should be replaced by an Ansible-compatible bootstrap or execution workflow.
- `cookbooks/nginx-multisite/files/default/*`: Static index pages for the three sites, which should become Ansible role files/templates or deployment artifacts.
- `cookbooks/*/attributes/default.rb`: Default paths, repository revision, service port, SSL paths, and security switches that should become role defaults and/or inventory/group variables.

### Target Details

- **Operating System**: The active development target is Fedora 42 (`jtarpley/fedora42_base`) using `dnf`, Fedora nginx paths, SELinux-related dependencies, `/run/redis`, and `postgresql-setup --initdb`. The cookbook metadata additionally claims Ubuntu >=18.04 and CentOS >=7 support, but the recipes contain platform-specific behavior and should initially target Fedora 42. A later portability pass can add Fedora/RHEL and Debian-family variable maps.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2048 MB memory. No production virtualization target is specified.
- **Cloud Platform**: Not specified. No AWS, Azure, GCP, metadata-service, or cloud-init configuration was found.

## Migration Approach

### Key Dependencies to Address

- **Chef local mode / Berkshelf / Policyfile**: Replace cookbook dependency resolution with an Ansible collection/role requirements file and a versioned `ansible-galaxy` dependency workflow. Preserve the Policyfile lock as migration evidence, but do not assume the Berksfile and lock agree.
- **nginx cookbook 12.x (Berksfile declaration)**: Replace with first-party Ansible tasks/templates for package, service, nginx configuration, virtual hosts, links, and validation. The local cookbook does most nginx configuration itself, so an external Ansible role is optional.
- **memcached 6.1.0**: Replace with Ansible package/service tasks and explicit configuration variables, or a reviewed community role. Validate Fedora package/service names.
- **redisio 8.0.0 and selinux 6.2.4**: Replace with Ansible Redis installation/configuration and SELinux-aware tasks. Preserve the Fedora PID path and determine whether the target Redis package uses the same configuration layout. Do not reproduce the Ruby `ruby_block` hack until its necessity is confirmed against the selected Redis version.
- **PostgreSQL server/client packages**: Use Ansible package/service modules, `community.postgresql` for database/user/grants, and an idempotent initialization strategy. Account for Fedora versus Debian package names and service names.
- **FastAPI Git repository and Python dependencies**: Use `ansible.builtin.git`, `ansible.builtin.pip` or a controlled virtualenv install, and pin the application revision and dependency set. The current revision is mutable (`main`), so establish a release commit before production use.
- **Systemd, UFW, fail2ban, OpenSSL, and sysctl**: Use Ansible modules and templates with handlers. Validate that UFW is appropriate on Fedora; firewalld may be the platform-native alternative and should be a deliberate compatibility decision.
- **Vagrant/libvirt**: Keep Vagrant for acceptance testing if desired, but replace shell-driven Chef provisioning with `ansible_local` or host-run Ansible and document inventory/connection setup.

### Security Considerations

- **Hardcoded credentials**: `cache/recipes/default.rb` contains a Redis password (`redis_secure_password_123`), and `fastapi-tutorial/recipes/default.rb` contains the PostgreSQL password `fastapi_password` in SQL and the application `.env`. Move both to Ansible Vault or an external secret manager, rotate them, and avoid displaying them in task output.
- **Encrypted data bag migration**: The nginx site token is stored as an encrypted Chef data-bag value and decrypted using `test/fixtures/encrypted_data_bag_secret`. Extract/rotate the secret through an approved process, store it in Ansible Vault or an external secret backend, and remove test key material from production automation. Do not assume the fixture key is safe.
- **TLS certificates and private keys**: The current implementation generates self-signed RSA certificates for one year under `/etc/ssl/certs` and private keys under `/etc/ssl/private`, with group `ssl-cert`. This is development-only behavior. Define whether production certificates come from a CA, ACME, or an existing certificate-management system; protect keys with restrictive permissions and avoid regenerating them unexpectedly.
- **TLS and headers**: Preserve TLS 1.2/1.3, HSTS, CSP, X-Frame-Options, MIME sniffing protection, referrer policy, and nginx rate limits, but review cipher policy and the use of `script-src 'unsafe-inline'` before treating the result as production hardened.
- **Host hardening**: The source disables root SSH login and password authentication, enables UFW default deny with SSH/HTTP/HTTPS exceptions, configures fail2ban, disables IPv6, and changes several sysctls. These changes can lock out operators or break networks; apply through staged rollout with console access and explicit IPv6 requirements.
- **File and process permissions**: The FastAPI systemd unit currently runs Uvicorn as `root`, and its `.env` is mode 0644. Create a dedicated non-root service account, restrict environment-file permissions, and define ownership for the application tree. Redis and nginx secret files should remain least-privilege.
- **Supply chain**: The application is cloned from GitHub and installs unconstrained `requirements.txt` content at runtime. Pin a commit and dependency hashes or use an internally built artifact. Record checksums and validate external Ansible collections/roles.

### Technical Challenges

- **Chef data-bag semantics to Ansible variables**: Site discovery currently enumerates all `nginx_sites` data-bag items dynamically. Convert the three observed sites into structured vaulted/inventory data and ensure adding/removing a site remains idempotent, including stale configuration cleanup.
- **Platform mismatch**: UFW and `/var/log/auth.log` are Debian-oriented while the active VM is Fedora, where firewalld and `/var/log/secure` are more typical. Test fail2ban filters, firewall behavior, package names, SELinux labels, and service names on the actual target.
- **Nginx template correctness**: The site template conditionally emits server blocks and redirects. Validate generated configuration with `nginx -t`, check HTTP-to-HTTPS behavior, certificate paths, HSTS policy, and all three hostnames before reload.
- **Redis configuration hack and idempotency**: The Chef recipe removes several replication directives after redisio generates its file. Determine the intended Redis topology and express supported settings through a native template rather than a text mutation. Confirm authentication behavior and client compatibility.
- **Database initialization**: Current SQL uses `|| true`, masking pre-existing or genuine errors. Replace with idempotent PostgreSQL modules and explicit migration checks; ensure database ownership, password rotation, and authentication rules are correct.
- **Application lifecycle**: `pip install` runs on every Chef execution and the service runs as root. Introduce a dedicated user, dependency change detection, systemd handlers, health checks, and a defined deployment/rollback process.
- **Testing and cutover**: Build Molecule or equivalent role tests plus Vagrant acceptance tests. Test clean provisioning, second-run idempotency, service restarts, secret rotation, certificate renewal/replacement, and failure recovery.
- **Dependency inconsistency**: Berksfile requests `redisio ~> 7.2.4`, while the lock resolves 8.0.0; `nginx` is declared in Berksfile but absent from the displayed policy lock. Resolve the intended Chef baseline before using it as behavioral truth.

### Migration Order

1. **Inventory, secrets, and test harness**: Freeze the desired Fedora target, reconcile Berksfile/Policyfile versions, define Ansible inventory and Vault structure, and replace the Chef/Vagrant provisioning entrypoint with a repeatable Ansible test path.
2. **Base OS and security baseline**: Implement package repositories, service facts, sysctl, SSH hardening, firewall policy, fail2ban, SELinux handling, and validation/rollback safeguards. This establishes the shared platform but should be tested carefully due to lockout risk.
3. **cache**: Migrate memcached and Redis independently, with vaulted credentials, explicit service configuration, and tests for authentication, persistence/ports, logging, and second-run idempotency.
4. **fastapi-tutorial**: Migrate PostgreSQL and application deployment after the base platform is stable. Use a dedicated service account and a pinned application/dependency version; validate database connectivity and port 8000 health.
5. **nginx-multisite**: Migrate site data, static files, TLS handling, nginx templates, and secret file deployment. Integrate reverse-proxy/site validation with the application if that future routing is intended; otherwise preserve the current static-site behavior.
6. **Parallel cutover and decommissioning**: Run Chef and Ansible against isolated VMs for comparison, verify rendered configs and externally visible behavior, then retire Chef/Berkshelf artifacts only after acceptance and rollback documentation are approved.

### Assumptions

- The supplied tree is complete and contains exactly three local Chef cookbooks; no hidden roles, environments, encrypted keys, or production certificate sources were reviewed.
- Chef is the source technology based on Ruby cookbook structure, `metadata.rb`, Berkshelf, Policyfile, Chef Solo configuration, recipes, and data bags.
- Fedora 42/libvirt is the primary migration test target; Ubuntu/CentOS metadata support is not assumed to be fully functional without additional testing.
- The three `nginx_sites` data bags are the complete desired site inventory, and all currently have SSL enabled.
- The checked-in encrypted data-bag secret is test/development material, not an approved production secret.
- The self-signed certificates are intended only for development, as stated by the provisioning script; production certificate ownership and renewal are unspecified.
- The FastAPI repository, `main` revision, application API behavior, and `requirements.txt` contents were not inspected; application-level migration requirements may therefore expand.
- The intended Redis topology is a single authenticated instance; replication-related directives in the cleanup hack do not establish a production replication design.
- The desired firewall implementation is not settled: UFW behavior must be validated on Fedora or replaced with firewalld while preserving the intended allowed ports.
- No cloud provider, production inventory, DNS management, load balancer, monitoring, backup, or CI/CD integration is specified.
- No explicit Ansible version, supported target matrix, secret manager, certificate authority, or rollback SLA is provided; these must be agreed by the infrastructure and application teams before implementation.
- Timeline estimate assumes one primary engineer, access to a disposable Fedora VM, application-owner review, and no major redesign of the FastAPI application or security baseline.
- Team coordination should assign owners for platform/security, database/application deployment, nginx/TLS, and test/cutover approval; each owner should sign off on rendered configuration, secrets handling, and acceptance tests before production use.
