# MIGRATION FROM CHEF TO ANSIBLE

This repository is a Chef Solo/local-mode environment with exactly three local cookbooks, a Vagrant/libvirt Fedora test VM, Chef data bags, and external cookbook dependencies. The migration is moderate in operational risk rather than repository size: the core resources have direct Ansible equivalents, but nginx virtual hosts, encrypted data bags, TLS material, host firewall/SSH hardening, Redis authentication, PostgreSQL credentials, and application service ordering require deliberate redesign. A focused implementation should take approximately 2–4 weeks for one engineer, or 1–2 weeks for two engineers familiar with Ansible, followed by 1–2 weeks of validation and hardening.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning.

### MODULE INVENTORY

The following inventory is complete for the supplied repository tree. Each entry is a separate directory containing the required Chef primary entrypoint `recipes/default.rb`; no Puppet `manifests/init.pp` or PowerShell `.psd1` manifests are present.

- **cache**:
    - Description: Installs/configures Memcached and Redis through external Chef cookbooks, enables Redis, creates its log directory, and applies a post-generation Redis configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Primary entrypoint: `cookbooks/cache/recipes/default.rb`
    - Key Features: Memcached, Redis on port 6379, Redis authentication, `/run/redis` PID directory, Redis log directory, and a Ruby block that removes selected replication-related directives.
    - Ansible shape: A cache role using distribution packages or supported Ansible modules, explicit Redis configuration templates, service management, and a documented replacement for the current configuration hack.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, initializes PostgreSQL on Fedora/RHEL-family systems, clones a FastAPI tutorial application, creates a virtual environment, installs requirements, writes an environment file, and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Primary entrypoint: `cookbooks/fastapi-tutorial/recipes/default.rb`
    - Key Features: Cross-family package branching for Fedora/RHEL versus other platforms, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, `/opt/fastapi-tutorial`, PostgreSQL database/user creation, systemd service, and restart-on-failure behavior.
    - Ansible shape: Application role using package, git, Python virtualenv, PostgreSQL community modules, a systemd unit template, and ordered handlers/dependencies.

- **nginx-multisite**:
    - Description: Installs and enables nginx, configures global and security nginx settings, provisions three data-bag-driven sites, publishes static index pages, creates enabled-site links, and generates development self-signed certificates for HTTPS sites.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Primary entrypoint: `cookbooks/nginx-multisite/recipes/default.rb`
    - Key Features: `nginx.conf` and security templates, three virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), per-site document roots, TLS certificate/key paths, fail2ban, UFW, sysctl hardening, root-login and password-authentication restrictions, and an encrypted nginx site token.
    - Ansible shape: A role with OS-specific nginx installation, templated configuration, site data in group/host variables, handlers for nginx/fail2ban/sshd, firewall tasks, and externally managed certificate variables or files.

**CRITICAL PATH VERIFICATION:**

All three required Chef cookbook paths and entrypoints are explicitly confirmed by the supplied repository tree and reviewed source files:

| Cookbook directory | Required entrypoint | Exists in supplied tree |
|---|---|---|
| `cookbooks/cache` | `cookbooks/cache/recipes/default.rb` | Yes |
| `cookbooks/fastapi-tutorial` | `cookbooks/fastapi-tutorial/recipes/default.rb` | Yes |
| `cookbooks/nginx-multisite` | `cookbooks/nginx-multisite/recipes/default.rb` | Yes |

These are three separate MODULE INVENTORY entries, not a grouped `cookbooks/` entry. No other `recipes/default.rb`, Puppet `manifests/init.pp`, or PowerShell module manifest appears in the supplied tree.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook paths, and external constraints for nginx, memcached, and redisio. Replace with Ansible role/collection requirements and pinned package strategy.
- `Policyfile.rb`: Chef policy defining the three local cookbooks and their run list. Replace with an Ansible inventory, playbook, and role dependency structure.
- `Policyfile.lock.json`: Locks the local cookbook versions and external versions: memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4. Preserve for migration traceability while validating equivalent Ansible collection/package versions.
- `solo.rb`: Chef Solo paths, data-bag location, encrypted data-bag secret path, cache, and logging. Replace with inventory/group variables, Ansible Vault, and controller-side configuration.
- `solo.json`: Run list and global nginx/security attributes. Convert to inventory/group variables and playbook role variables; do not carry plaintext security defaults blindly.
- `Vagrantfile`: Fedora 42 base box, libvirt provider, 2 GiB RAM/2 CPUs, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, and repository rsync. Retain or adapt for Ansible testing and use an Ansible provisioner instead of Chef.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf, vendors dependencies, and runs Chef local mode. Replace with Ansible installation or an Ansible provisioner.
- `data_bags/nginx_sites/*.json`: Desired site names, document roots, and SSL-enabled flags. Convert to structured Ansible variables.
- `data_bags/nginx_secrets/site.json`, `test/fixtures/encrypted_data_bag_secret`: Chef encrypted data-bag material. Rotate and migrate the token through Ansible Vault or an enterprise secret manager; do not commit decrypted content.
- `cookbooks/nginx-multisite/templates/` and `files/`: Configuration templates and static site content to port to Jinja2/templates or managed files.

### Target Details

- **Operating System**: Fedora 42 is explicit in the Vagrant box. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, but the tested path is Fedora and contains Fedora-specific nginx and PostgreSQL handling. Define supported targets explicitly; use Fedora 42 and a supported RHEL-compatible image for validation.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB memory. No production hypervisor is specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration was identified.

## Migration Approach

### Key Dependencies to Address

- **nginx cookbook (~> 12.0)**: Replace with Ansible nginx role/tasks and Jinja2 templates. Confirm package names, config include paths, service name, and Fedora versus Debian layout.
- **memcached cookbook (~> 6.0; locked 6.1.0)**: Replace with distribution package/service tasks and an explicit configuration policy. Confirm bind restrictions and listener requirements.
- **redisio (locked 8.0.0)**: Replace with a supported Redis package/service role and controlled `redis.conf` template. Preserve authentication and `/run/redis` behavior without shell-based edits.
- **selinux (locked 6.2.4)**: This is a transitive Redis dependency. Validate SELinux contexts and booleans on Fedora/RHEL and use `ansible.posix` SELinux modules where required.
- **Chef data bags and encrypted data-bag secret**: Replace with `ansible-vault` encrypted variables or a secret manager. Separate site metadata from secrets and establish rotation/ownership.
- **Git repository and Python requirements**: Pin the application revision rather than tracking `main`; review the upstream `requirements.txt` and use controlled dependency installation.
- **PostgreSQL**: Replace shell `psql` commands with `community.postgresql` modules, idempotent database/user tasks, and a vaulted password. Verify Fedora initialization and authentication policy.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source, rotate it, store the replacement in Vault/secret management, and restrict Redis binding/firewall exposure.
- **Hardcoded FastAPI database credential**: The cookbook creates user `fastapi` with password `fastapi_password` and writes it to a world-readable `.env` file (`0644`). Rotate it, use Vault, set restrictive permissions, and use a dedicated non-root application account.
- **Encrypted nginx token**: The nginx site token is stored in an encrypted data bag and materialized as `/etc/nginx/secrets/site_token` with `0600`. Preserve least privilege and rotate if the fixture secret is not test-only.
- **TLS certificates**: The cookbook generates self-signed 365-day RSA certificates for all three sites. These are development-only; production needs approved CA/ACME/internal-CA automation, private-key protection, renewal, and reload validation.
- **Firewall and SSH hardening**: UFW defaults to deny and allows SSH/HTTP/HTTPS; root login and SSH password authentication are disabled. Use `ansible.posix.firewalld` on Fedora/RHEL or UFW on Ubuntu, testing recovery access before enforcement.
- **System hardening**: Port the sysctl template only after reviewing its settings and validate through compliance tooling. Avoid unbounded `sed` edits to `sshd_config`.
- **Execution privileges**: Chef runs as root. Use narrow Ansible privilege escalation, do not run the application as root, and document SSH trust and controller access.

### Technical Challenges

- **Cross-platform behavior**: Metadata advertises Ubuntu and CentOS, while Vagrant uses Fedora 42 and recipes mix UFW, Fedora paths, and Debian-style nginx directories. Establish an OS support matrix and OS-family variables.
- **Nginx fidelity**: Preserve template semantics, include ordering, site links, static files, SSL paths, and reload handlers. Run `nginx -t` before reloads and test all three hostnames.
- **Data-bag iteration**: Replace dynamic Chef data-bag enumeration with explicit, reviewable Ansible site definitions.
- **Certificate lifecycle**: Decide whether certificates are pre-provisioned, ACME-managed, or issued by an internal CA before production implementation.
- **Redis workaround**: Determine why replication directives are removed and encode the intended final configuration in a template.
- **Application idempotency**: Existing `psql` commands use `|| true`, hiding errors. Use database modules, readiness checks, a non-root service account, and an update strategy.
- **Dependency drift**: Berksfile constraints and lock data differ in places. Capture effective Chef behavior in a baseline VM and pin Ansible collections/packages.
- **Testing and rollback**: Build Molecule or equivalent tests for convergence, services, ports, TLS, firewall, SSH, database connectivity, and application health. Retain rollback or VM snapshot procedures.

### Migration Order

1. Baseline current Fedora behavior, rotate credentials, classify the encrypted token, pin the application revision, and define OS/certificate ownership.
2. Migrate **fastapi-tutorial**, including PostgreSQL, virtualenv, systemd, and health checks.
3. Migrate **cache**, including explicit Redis/Memcached configuration, authentication, service ordering, and SELinux validation.
4. Migrate the **nginx-multisite** base installation, global configuration, static files, and handlers.
5. Migrate nginx site definitions, document roots, secret files, certificates, and enabled-site links.
6. Apply nginx security controls—fail2ban, firewall, sysctl, and SSH hardening—in a controlled window with recovery access.
7. Replace the Chef Vagrant provisioner with Ansible, run repeated convergence/integration tests, perform a canary cutover, and retire Chef.

### Assumptions

- The supplied tree is complete and contains exactly the three local Chef cookbooks listed in MODULE INVENTORY; no hidden roles, environments, tests, or CI pipeline were assessed.
- The target is Ansible-managed Linux, not a Chef compatibility layer.
- Fedora 42 is the primary test target; production OS, architecture, and package repository policy are unspecified.
- The application repository is trusted and available to target hosts, but its dependency contents were not reviewed.
- The three nginx data-bag records are the complete intended site inventory.
- The encrypted token is not available in plaintext to this analysis; authorized migration personnel must rotate or recreate it.
- Certificate files are generated locally by Chef and are not present in the repository; production certificate ownership and renewal remain undefined.
- Template contents require a focused implementation review even though the module inventory is established.
- No cloud platform, DNS automation, load balancer, monitoring, backup, or external database/cache topology is represented.
- Ansible collections, Python interpreter requirements, SSH users, inventory grouping, CI/CD platform, and team ownership are not specified.
- Application, database, TLS/PKI, host security, and operations owners must coordinate acceptance and cutover.
