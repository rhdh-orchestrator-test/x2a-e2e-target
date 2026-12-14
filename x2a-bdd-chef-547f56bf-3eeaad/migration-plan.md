# MIGRATION FROM CHEF TO ANSIBLE

## Executive Summary

This repository is a Chef Solo/local-mode repository with exactly three local Chef cookbooks, a locked external dependency set, Vagrant/libvirt development infrastructure, Chef data bags, and a required artifact Makefile deliverable. The migration is small in module count but moderate in implementation risk because it contains security hardening, encrypted data, hard-coded service credentials, generated TLS keys, PostgreSQL provisioning, Redis configuration workarounds, and a data-driven Nginx site fleet.

Estimated effort is **2–4 weeks for one experienced Ansible engineer**, including role development, Fedora validation, secret migration, idempotence testing, CI/test integration, documentation, and handoff. Production certificate, secret-management, and firewall decisions may extend the schedule.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning. The module inventory below is based on the supplied tree and the reviewed `recipes/default.rb` entrypoints.

### MODULE INVENTORY

- **cache**
  - **Description:** Installs and configures Memcached and Redis caching services, including Redis authentication, service enablement, logging, and cleanup of incompatible generated Redis directives.
  - **Path:** `cookbooks/cache`
  - **Technology:** Chef cookbook
  - **Primary entrypoint:** `cookbooks/cache/recipes/default.rb`
  - **Key Features:** Includes the external `memcached` recipe; configures Redis through `redisio`; listens on port 6379; sets a Redis password; uses `/run/redis` for the PID directory; creates `/var/log/redis`; enables Redis; and uses an imperative Ruby block to remove replication-related settings.

- **fastapi-tutorial**
  - **Description:** Provisions a FastAPI tutorial application from GitHub, installs Python and PostgreSQL prerequisites, initializes PostgreSQL, creates an application database and user, builds a Python virtual environment, and manages a Uvicorn systemd service.
  - **Path:** `cookbooks/fastapi-tutorial`
  - **Technology:** Chef cookbook
  - **Primary entrypoint:** `cookbooks/fastapi-tutorial/recipes/default.rb`
  - **Key Features:** Fedora/RHEL and non-RHEL package branches; repository checkout at the `main` revision; Python 3 and pip; PostgreSQL server/client packages; `/opt/fastapi-tutorial`; virtual environment; generated `.env`; PostgreSQL database `fastapi_db`; database user `fastapi`; service port 8000; and an always-restarting systemd service.

- **nginx-multisite**
  - **Description:** Installs and runs Nginx as a multi-site HTTPS server, creates three data-driven virtual hosts, publishes static content, deploys an encrypted site token, and applies host security hardening.
  - **Path:** `cookbooks/nginx-multisite`
  - **Technology:** Chef cookbook
  - **Primary entrypoint:** `cookbooks/nginx-multisite/recipes/default.rb`
  - **Key Features:** Composes the `security`, `nginx`, `ssl`, and `sites` recipes; Nginx configuration templates; sites for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`; generated self-signed certificates; Fail2ban; UFW default-deny rules; SSH root-login and password-auth restrictions; sysctl settings; site document roots and static index files; and encrypted-data-bag token deployment.

**CRITICAL PATH VERIFICATION:**

- `cookbooks/cache` exists in the supplied tree and contains `recipes/default.rb`.
- `cookbooks/fastapi-tutorial` exists in the supplied tree and contains `recipes/default.rb`.
- `cookbooks/nginx-multisite` exists in the supplied tree and contains `recipes/default.rb`.
- These are three separate MODULE INVENTORY entries; they are not grouped into one `cookbooks` entry.
- No Puppet `manifests/init.pp`, PowerShell `.psd1`, or Salt `.sls` module was present in the supplied tree. External cookbooks in the lock file are dependencies, not local modules, and are not included as local inventory entries.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks and external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4` sources. Replace these with Ansible roles/collections or explicit internal roles and pin tested versions.
- `Policyfile.rb`: Defines policy `chef-examples`, the three local cookbook sources, and the run list for all three cookbooks.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and resolves `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Note that the lock resolves RedisIO 8.0.0 despite the Berksfile constraint, and does not show a locked Nginx cookbook entry.
- `solo.rb`: Defines Chef cache, cookbook search paths, data-bag path, encrypted data-bag secret path, and logging. These become Ansible inventory, variable, Vault, and logging decisions.
- `solo.json`: Defines the run list, Nginx certificate/key directories, and security defaults for Fail2ban, UFW, SSH root login, and SSH password authentication.
- `Vagrantfile`: Defines Fedora 42, hostname `chef-nginx`, libvirt, 2 CPUs, 2048 MB RAM, private IP `192.168.121.10`, ports 80/443 forwarded to 8080/8443, and an rsync mount at `/chef-repo`.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. Replace with an Ansible bootstrap/provisioning path.
- `data_bags/nginx_sites/ci.cluster.local.json`, `status.cluster.local.json`, and `test.cluster.local.json`: Define the three site IDs, document roots, and enabled SSL state. Convert to structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Contains an encrypted token used to create `/etc/nginx/secrets/site_token`. Migrate to Ansible Vault or an enterprise secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef test encryption fixture; do not reuse as a production secret.
- `x2a-rules/525733a2-13e9-4bff-b248-1dd8d840d2bd.md`: Requires `ansible/Makefile` targets `generate_artifacts` and `push_artifacts`; the former must create `123as.txt`, `c.txt`, and `b.txt`, and the latter must upload `c.txt` with `curl` to a configured artifact URL.

### Target Details

- **Operating System:** Fedora 42 is explicit in the Vagrant box and is the primary validation target. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, but this compatibility is not proven by the repository. Establish an explicit Fedora/RHEL/Ubuntu support matrix before broadening the target.
- **Virtual Machine Technology:** Vagrant with the libvirt provider. The development VM has 2 CPUs, 2 GB RAM, a private network, forwarded HTTP/HTTPS ports, and an rsync-mounted repository.
- **Cloud Platform:** Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with an inventory, site playbook, Vault-backed variables, and three roles named for the verified cookbook directories: `cache`, `fastapi_tutorial`, and `nginx_multisite`. Use handlers for service reloads and systemd daemon reloads. Use package, service, template, file, user, mount, firewall, and systemd modules instead of shell commands wherever possible. Preserve the Fedora test VM initially, then validate on the intended production OS. Use Molecule or equivalent disposable-VM tests, Ansible Lint, check mode where practical, and HTTP/TLS/service acceptance tests.

### Key Dependencies to Address

- **Memcached 6.1.0 / Chef memcached ~> 6.0:** Replace with a pinned Ansible role or package/service tasks. Explicitly define bind address, memory, service state, and firewall exposure.
- **RedisIO 8.0.0:** Replace with a maintained Redis role or internal tasks. Manage the complete Redis configuration declaratively, preserving port 6379, authentication, `/run/redis`, logging, and service enablement.
- **SELinux 6.2.4:** Preserve labels and required booleans with `ansible.posix` SELinux modules. Test Redis, Nginx, certificates, and application paths with enforcing mode.
- **Nginx:** Replace the external Chef Nginx cookbook with an internal Ansible role. Preserve the Fedora-specific manually created `sites-available` and `sites-enabled` layout or standardize it deliberately.
- **PostgreSQL:** Install Fedora packages, initialize only when required, enable/start the service, and create the database/user idempotently with PostgreSQL modules rather than `psql ... || true` shell commands.
- **Python/Git/pip/application requirements:** Install prerequisites, pin the FastAPI repository to a reviewed commit rather than mutable `main`, create the virtual environment, and install dependencies reproducibly.
- **Fail2ban, UFW, OpenSSL, CA certificates, systemd:** Replace Chef resources with Ansible modules and templates. Confirm whether Fedora should use UFW or native firewalld.
- **Artifact Makefile:** Create `ansible/Makefile` with the required targets and inject the artifact URL and any authentication through protected CI variables.

### Security Considerations

- **Redis credential:** `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Rotate it and store the replacement in Ansible Vault or an approved secret manager. Mark secret-bearing tasks `no_log: true`.
- **PostgreSQL credential:** `cookbooks/fastapi-tutorial/recipes/default.rb` embeds `fastapi_password` in SQL and in a generated `.env` with mode 0644. Replace it with a vaulted credential, use a least-privileged user, restrict `.env` permissions, and rotate the existing value.
- **Chef encrypted data bag:** `data_bags/nginx_secrets/site.json` contains an encrypted site token, while `solo.rb` points to a test fixture key. Re-encrypt/import the real value into Ansible Vault or a secret manager; never copy the fixture key into production.
- **TLS:** The SSL recipe generates 365-day self-signed certificates and private keys under `/etc/ssl/certs` and `/etc/ssl/private`. Keep this only for development; use approved certificates or ACME in production and preserve restrictive key ownership/modes.
- **SSH:** Root login and password authentication are disabled. Apply this only after verifying key-based administrative access and preferably use an SSH drop-in with validation before restarting sshd.
- **Firewall and bind addresses:** The source permits SSH, HTTP, and HTTPS but runs Uvicorn on `0.0.0.0:8000`. Prefer localhost binding behind Nginx unless direct exposure is required; restrict Redis and PostgreSQL to trusted clients.
- **Supply chain:** Review the mutable Git `main` revision, pip requirements, external cookbook versions, and artifact upload destination. Add immutable revisions, checksums, dependency review, and CI scanning.

### Technical Challenges

- **Data-driven site conversion:** Chef enumerates data bags dynamically. Convert the three site records into a list/map and loop over document roots, static files, vhosts, links, and certificates while using one reload handler.
- **OS differences:** Fedora is explicit, while metadata advertises Ubuntu and CentOS. Package names, PostgreSQL initialization, firewall implementation, service names, and Nginx layout need OS-specific variables and tests.
- **Redis workaround:** The Chef Ruby block edits generated configuration after installation. Determine the intended final settings and manage the entire config declaratively to avoid fragile text manipulation.
- **Database idempotence:** Shell SQL with `|| true` hides real failures. Use idempotent role/database/privilege operations and define migration behavior for an existing PostgreSQL instance.
- **Application lifecycle:** The current service runs as root, tracks `main`, installs from a live requirements file, and has no health check. Use a non-root account, pinned release, controlled dependency installation, and readiness checks.
- **TLS and hostname testing:** Tests need the three cluster-local names and correct SNI/Host headers. Add host mappings or DNS in the test harness and validate `nginx -t` before reload.
- **Chef parity:** External cookbook defaults are not fully visible in this repository. Capture package versions, generated configs, service states, firewall rules, and SELinux behavior before cutover.
- **Artifact contract:** The required artifact submission URL and authentication are not defined in the reviewed files. Confirm these with the CI/artifact owner before implementing `push_artifacts`.

### Migration Order

1. Build the Ansible project, Fedora/Vagrant execution path, inventory, Vault conventions, CI linting, tests, and required artifact Makefile.
2. Migrate **cache**, including Redis/Memcached, secret rotation, SELinux validation, and service tests.
3. Migrate **fastapi-tutorial**, including PostgreSQL, credentials, pinned source, virtualenv, systemd, and application health checks.
4. Migrate **nginx-multisite security controls** in a staged mode: SSH, firewall, Fail2ban, sysctl, certificate directories, and secret delivery.
5. Migrate **nginx-multisite sites**, templates, static files, certificates, and Nginx service cutover. Validate all three hostnames and HTTP/HTTPS behavior.
6. Retire Chef only after Ansible parity, security acceptance, rollback readiness, and team runbook review.

### Assumptions

- The three directories listed in MODULE INVENTORY are the complete local cookbook scope because each contains `recipes/default.rb` in the supplied tree.
- External cookbooks are dependencies and are not local modules requiring separate local path entries.
- Fedora 42 is the primary target because it is explicitly selected by `Vagrantfile`; Ubuntu/CentOS support requires additional validation.
- The encrypted data-bag token and its production key are not available in the reviewed repository; the fixture is not assumed to be a production secret.
- Self-signed certificates are development-only, as indicated by the recipe comments.
- The FastAPI GitHub repository is an external trusted input, but its mutable `main` revision must be replaced with a reviewed commit.
- DNS/hosts records for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` are outside the repository and must be supplied by the test/deployment environment.
- The Fedora firewall choice, production certificate issuer, secret manager, inventory, backup policy, and PostgreSQL data migration requirements require owner decisions.
- The artifact URL and upload credentials are external inputs and must come from protected CI configuration.
- Chef remains available as a rollback baseline until Ansible passes functional, security, and secret-handling acceptance tests.
- Coordination should assign owners for Ansible foundations/CI, secrets/security, cache/database services, application delivery, and Nginx/TLS, with a shared acceptance checklist and a scheduled cutover window.
