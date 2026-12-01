# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/local-mode repository containing three local cookbooks and a Vagrant/libvirt development environment. The migration scope is moderate despite the small module count: it includes an Nginx multi-site/security stack, Redis and Memcached, a PostgreSQL-backed FastAPI application, generated TLS material, encrypted Chef data bags, and several shell-driven configuration workarounds. A focused implementation by an infrastructure engineer, application owner, and security reviewer is estimated at **2–4 weeks**, including validation and parallel-run testing; production hardening and certificate/secrets integration may extend this to **4–6 weeks**.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web server configuration for three SSL-enabled static sites, including per-site document roots and bundled index pages for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx package/service management, HTTP-to-HTTPS redirects, TLS 1.2/1.3 configuration, self-signed certificate generation, Nginx security headers and rate limits, UFW firewall rules, Fail2ban, SSH hardening, sysctl hardening, encrypted site token deployment, and data-bag-driven virtual hosts.
    - Ansible shape: A role or role group for Nginx, TLS, firewall/Fail2ban, kernel/SSH hardening, and site definitions. Preserve the distinction between shared Nginx configuration and per-site data.

- **cache**:
    - Description: Redis and Memcached cache services configured for local use, with Redis authentication and a Redis log directory.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Includes `memcached`, installs/configures Redis through `redisio`, sets Redis port 6379 and password, uses `/run/redis`, enables Redis, and removes several generated replication-related directives through a Ruby workaround.
    - Ansible shape: A cache role with separate Redis and Memcached tasks, explicit service/configuration handlers, and a reviewed replacement for the post-generation configuration hack.

- **fastapi-tutorial**:
    - Description: Installs a Python FastAPI tutorial application from Git, prepares PostgreSQL, creates the application database and user, and runs Uvicorn under systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL versus Debian package branching, PostgreSQL initialization and service management, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtual environment, `requirements.txt` installation, `.env` creation, and a root-owned `fastapi-tutorial` systemd service on port 8000.
    - Ansible shape: Application role plus PostgreSQL role/tasks, preferably using `community.postgresql` for database/user management and a templated systemd unit and environment file.

**CRITICAL PATH VERIFICATION:**
All module paths above are present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet modules, Salt states, or PowerShell modules were found.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook paths, and external cookbook constraints for Nginx, Memcached, and Redis. It is replaced by Ansible collection/role requirements and a documented dependency lock strategy.
- `Policyfile.rb`: Chef policy name, local cookbook sources, and the configured run list. Its run list becomes the initial Ansible site playbook/role orchestration.
- `Policyfile.lock.json`: Resolved Chef versions, including `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`; use it as migration evidence, not as an Ansible dependency file.
- `solo.rb`: Chef Solo paths, data-bag path, encrypted data-bag secret location, and logging. Replace with inventory, `group_vars`, Vault integration, and Ansible logging conventions.
- `solo.json`: Run list plus Nginx TLS paths and security defaults. Migrate values to role defaults and environment-specific variables, with sensitive values encrypted.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, libvirt provider, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, forwarded ports 8080/8443, and rsync of the repository. It can remain a test harness while its provisioner is changed to Ansible.
- `vagrant-provision.sh`: Installs build/Ruby prerequisites, pins Chef 18.8.54, vendors Berkshelf cookbooks, and runs Chef local mode. Replace with Ansible installation or use the host's `ansible-playbook` against the Vagrant guest.
- `data_bags/nginx_sites/*.json`: Three site definitions containing document roots and `ssl_enabled: true`; migrate to non-secret YAML variables or inventory host/group variables.
- `data_bags/nginx_secrets/site.json`: Encrypted site token using Chef encrypted data-bag format. Decrypt only during migration and re-encrypt in Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag key fixture. Treat as compromised/test-only material and do not carry it into production.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, site, security, sysctl, and Fail2ban templates plus static site pages. These are the main configuration artifacts to convert to Jinja2/templates and `copy`/`template` tasks.

### Target Details

- **Operating System**: The explicit development target is Fedora 42 (`jtarpley/fedora42_base`) and provisioning uses `dnf`; the cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support. The Ansible design must select a supported target, preferably a current Fedora/RHEL-compatible baseline, and test Debian-family behavior separately. Existing paths and package/service names are not fully portable.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs, 2048 MB RAM, private networking, forwarded HTTP/HTTPS ports, and rsync-mounted repository.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Establish a supported Ansible version and lock `ansible.posix` (SELinux, sysctl, firewalld where applicable), `community.general` (UFW or service helpers), and `community.postgresql` (database/user modules). Use `ansible.builtin` modules wherever possible.
- **Nginx cookbook 12.x**: Replace with a maintained Nginx Ansible role or an internal role using package, template, file, link, and service modules. Validate Fedora paths, module includes, and reload handlers.
- **memcached cookbook 6.1.0**: Replace with explicit package, configuration, service, and firewall tasks. Confirm the required bind address and whether Memcached should be exposed at all.
- **redisio cookbook 8.0.0**: Replace with a distribution-supported Redis role or internal tasks. Recreate authentication, service enablement, `/run/redis`, ownership, and configuration without relying on the Chef Ruby mutation workaround.
- **selinux cookbook 6.2.4**: Determine whether SELinux is enforcing on the target and implement required Ansible SELinux/file-context tasks. Do not assume the current Fedora behavior is equivalent to Ubuntu/CentOS.
- **PostgreSQL and Python runtime**: Use package-manager variables, `community.postgresql`, `python3 -m venv`, `pip`/`ansible.builtin.pip`, and a templated systemd unit. Pin the application revision and ideally its Python dependencies rather than tracking `main`.
- **Vagrant/libvirt**: Retain for acceptance tests, but replace the shell Chef bootstrap with an Ansible provisioner or a reproducible control-node invocation.

### Security Considerations

- **Hardcoded credentials**: `cookbooks/cache/recipes/default.rb` contains the Redis password `redis_secure_password_123`; the FastAPI recipe contains the PostgreSQL password `fastapi_password` in both SQL and `.env`. Remove these literals, rotate them, and store them in Ansible Vault or an external secret manager. The database and systemd service should not run as root unless explicitly justified.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted site token, while the key is referenced from `test/fixtures/encrypted_data_bag_secret`. Build a controlled one-time extraction/rotation process and migrate the token to Vault/secret-manager storage. Never commit the fixture key or decrypted token.
- **TLS certificates and keys**: The current recipe generates 2048-bit self-signed certificates for all three sites and writes keys under `/etc/ssl/private` with `root:ssl-cert` and mode `0640`. Treat these as development-only certificates; production should use an approved CA/ACME or externally supplied certificates, with private keys vaulted and permissions verified.
- **Nginx hardening**: Preserve TLS protocol restrictions, HSTS, security headers, hidden-version setting, request limits, dot-file denial, and logging, but review the cipher list and the CSP containing `unsafe-inline`. Run `nginx -t` before reload.
- **Host hardening**: The source disables root SSH login and password authentication, enables UFW default deny with SSH/HTTP/HTTPS exceptions, enables Fail2ban, disables IPv6, and applies sysctl anti-spoofing/redirect/SYN-cookie settings. Confirm operational impact, especially IPv6 and SSH access, before applying atomically through Ansible.
- **Firewall/service exposure**: Port 8000 is bound to `0.0.0.0` by Uvicorn but is not explicitly allowed in the firewall; decide whether it must be reachable directly or only through Nginx. Redis/Memcached should remain local/private.
- **File permissions and content**: Preserve `0600` for the Nginx token and restrictive key permissions. Avoid Ansible task output leaking secrets (`no_log: true` where appropriate).

### Technical Challenges

- **Cross-platform behavior**: The source claims Ubuntu/CentOS support but the actual Vagrant path is Fedora and uses Fedora-specific package/service assumptions. Define a supported OS matrix and test package names, PostgreSQL initialization, Nginx layout, Fail2ban log paths, and firewall implementation.
- **Chef data-bag iteration**: Chef dynamically enumerates all site data bags. Model sites as a validated list/map in inventory or `group_vars`, and use loops to create roots, content, certificates, server blocks, and links.
- **Generated certificates versus idempotence**: Reproduce the current “generate if absent” behavior only for development; production certificate lifecycle requires renewal, deployment, validation, and safe Nginx reloads.
- **Redis configuration hack**: The Ruby block edits generated Redis configuration by deleting replication directives. Identify why `redisio` emits them, set supported Redis variables directly, and add a configuration test rather than carrying forward a fragile text mutation.
- **Database initialization and idempotence**: Current SQL uses `|| true`, masking failures and repeated-create behavior. Use idempotent PostgreSQL modules, explicit privileges, password rotation, and readiness checks.
- **Application reproducibility**: The repository branch is `main`, pip installs are unconstrained, and the service runs as root. Pin a commit and dependency lock, create a dedicated service account, define environment handling, and add health checks.
- **Configuration validation**: Nginx, SSH, sysctl, firewall, and systemd changes can cause loss of access. Use check mode, syntax tests, staged handlers, Vagrant acceptance tests, and rollback procedures.
- **Incomplete source context**: The `nginx-multisite` default recipe includes `security`, `nginx`, `ssl`, and `sites`; the reviewed templates expose the behavior, but external cookbook implementations and full runtime output are not included in this repository. Capture a baseline from a Chef-provisioned VM before cutover.

### Migration Order

1. **Priority 1 – Inventory and test harness**: Freeze the Chef lock versions, build a Fedora Vagrant baseline, capture services/configuration/listening ports, and define the Ansible inventory, Vault policy, and CI checks.
2. **Priority 2 – `fastapi-tutorial`**: Migrate package setup, PostgreSQL, application checkout/venv, environment file, and systemd service. This provides a clear idempotence test but requires immediate credential cleanup.
3. **Priority 3 – `cache`**: Implement Redis and Memcached independently, validate authentication and local binding, and replace the Redis configuration hack.
4. **Priority 4 – `nginx-multisite` foundations**: Implement Nginx package/service, common configuration, static content, site loops, TLS inputs, and safe reload handlers.
5. **Priority 5 – security controls and integrated cutover**: Add SSH, firewall, Fail2ban, sysctl, TLS validation, and secret-manager integration; test the complete stack and execute a staged production migration.

Expected delivery is approximately 3–5 engineering days for inventory/design, 4–7 days for the application and cache roles, 5–8 days for Nginx/security/TLS, and 3–7 days for integration, documentation, and acceptance testing.

### Assumptions

- Chef is the source technology because the repository uses Ruby cookbooks, recipes, Berksfile, Policyfile, Chef Solo configuration, and Chef data bags.
- The three directories under `cookbooks/` are the complete local cookbook inventory; external cookbook source code is not present.
- Fedora 42 is the authoritative development target, but production OS and version are not specified.
- The three data-bag site records represent all required sites and all currently require SSL.
- The checked-in self-signed certificates are generated at convergence and are not intended for production trust.
- The encrypted data-bag fixture is test material; its security status and whether the token is used outside development must be confirmed.
- No load balancer, DNS automation, cloud certificate service, external database, monitoring, backup, or deployment pipeline is represented in the repository.
- The FastAPI repository, its application contract, required Python version, and dependency lock are external to this source and must be validated with the application team.
- Port 8000 may be intended for internal use behind Nginx; this must be confirmed before firewall and reverse-proxy design.
- Redis and PostgreSQL passwords shown in source are assumed compromised and must be rotated before any shared or production deployment.
- The migration team will preserve functional behavior first, then deliberately improve root execution, secret handling, certificate lifecycle, dependency pinning, and platform support.
- Team coordination should assign separate owners for platform/OS, Nginx and TLS, application/PostgreSQL, secrets/security, and acceptance testing; maintain a Chef-to-Ansible behavior matrix and require security review before cutover.
