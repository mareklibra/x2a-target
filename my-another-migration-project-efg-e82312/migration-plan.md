# MIGRATION FROM CHEF TO ANSIBLE

The repository is a small Chef Solo/local-mode environment containing three first-party cookbooks: an Nginx multi-site security/web tier, a cache tier, and a FastAPI/PostgreSQL application tier. The migration is moderate in breadth but has several security-sensitive behaviors and cross-platform assumptions. A focused team should be able to produce and validate an initial Ansible implementation in approximately 2–4 weeks, with an additional 1–2 weeks for hardening, parity testing, and operational handover. The estimate assumes the application repository and certificate policy are available to the migration team.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web hosting for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including static content, certificates, security headers, rate limits, firewalling, SSH hardening, sysctl hardening, and Fail2Ban.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx configuration templates, per-site document roots and links, self-signed RSA certificates, UFW rules, Fail2Ban jails, TLS 1.2/1.3, HSTS, security headers, and embedded HTML fixtures.

- **cache**:
    - Description: Memcached and Redis caching services, with Redis authentication, a custom runtime directory, log directory creation, and a post-configuration cleanup workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: `memcached` and `redisio` dependencies, Redis password configuration, Redis service enablement, SELinux-aware `/run/redis` path, and Ruby-based config rewriting.

- **fastapi-tutorial**:
    - Description: FastAPI tutorial application deployment with Python tooling, PostgreSQL initialization, database/user creation, virtualenv dependency installation, environment configuration, and a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv, PostgreSQL, Uvicorn on port 8000, and a root-run systemd unit.

**CRITICAL PATH VERIFICATION:**
The three cookbook paths above were present in the supplied repository tree, and each cookbook's `recipes/default.rb` was reviewed as its primary entrypoint. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Declares the local cookbooks and Supermarket dependencies `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks.
- `Policyfile.lock.json`: Resolved local cookbook versions and external versions, notably `memcached 6.1.0`, `redisio 8.0.0`, and transitive `selinux 6.2.4`.
- `solo.rb`: Chef Solo paths, data bag location, and encrypted data bag secret location.
- `solo.json`: Runtime run list and security/SSL attributes.
- `Vagrantfile`: Fedora 42 base box, libvirt VM, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, and rsync of the repository.
- `vagrant-provision.sh`: Installs build prerequisites, pins Chef 18.8.54, vendors Berkshelf dependencies, and runs Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Defines the three virtual hosts, document roots, and SSL enablement.
- `data_bags/nginx_secrets/site.json`: Encrypted site token consumed by Nginx.
- `test/fixtures/encrypted_data_bag_secret`: Local encrypted-data-bag key material fixture; it must not be reused as a production secret.
- `cookbooks/nginx-multisite/templates/` and `files/`: Source configuration and static HTML that should become Ansible templates/files.

### Target Details

- **Operating System**: Fedora 42 is the explicit test target (`jtarpley/fedora42_base`), using `dnf`, Fedora-style Nginx paths, and SELinux-related Redis handling. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, but behavior is not fully portable: UFW and `/var/log/auth.log` are Debian-oriented while Fedora commonly uses firewalld and `/var/log/secure`. The initial Ansible target should be Fedora 42 unless a supported production OS is confirmed.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB RAM.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Chef 18.8.54 / Berkshelf**: Replace Chef execution and cookbook vendoring with an Ansible control repository, pinned `ansible-core`/collection versions, Molecule or equivalent tests, and CI linting.
- **nginx cookbook ~> 12.0**: Replace with explicit `ansible.builtin.package`, `template`, `file`, `link`, `service`, and `uri`/validation tasks, or a reviewed Nginx role. Preserve the custom templates rather than assuming the Chef cookbook's defaults.
- **memcached 6.1.0**: Implement package, configuration, service, and firewall tasks directly; confirm desired listen address and authentication posture, which are not visible here.
- **redisio 8.0.0 (Berksfile says ~>7.2.4)**: Resolve the version discrepancy and reproduce Redis service, password, `/run/redis`, logging, and SELinux behavior with an Ansible role. Avoid copying the Ruby post-edit workaround until its necessity is understood.
- **selinux 6.2.4**: Use Ansible SELinux modules and policy-aware file contexts where required. Test Redis and Nginx access under enforcing mode.
- **PostgreSQL and Python system packages**: Map Fedora and Ubuntu package names, initialize PostgreSQL idempotently, use `community.postgresql` for roles/databases, and use `ansible.builtin.pip` or a virtualenv module for application dependencies.
- **Vagrant/libvirt**: Retain as a development validation target initially, but decouple provisioning from Vagrant so the same roles can run against inventory-managed hosts.

### Security Considerations

- **Credential exposure**: `cache/recipes/default.rb` contains the Redis password `redis_secure_password_123`; the FastAPI recipe embeds the PostgreSQL password `fastapi_password` in both SQL and `.env`. Rotate both immediately and move them to Ansible Vault or an external secret manager. Do not commit decrypted values.
- **Chef encrypted data bag**: The Nginx site token is stored in `data_bags/nginx_secrets/site.json` and is decrypted using the secret configured in `solo.rb`. Convert it to an Ansible Vault variable or external secret, restrict the deployed file to root/0600, and rotate it if the fixture key has been shared.
- **TLS certificates**: Certificates and keys are generated as self-signed 2048-bit RSA files for development, with private keys under `/etc/ssl/private` and group `ssl-cert`. Decide whether production will use an enterprise CA, ACME, or retained self-signed certificates; distribute private keys through Vault and validate ownership/context.
- **Transport security**: Preserve TLS 1.2/1.3, HSTS, certificate/key permissions, HTTP-to-HTTPS redirects, and Nginx security headers. Review the legacy `X-XSS-Protection` header and the CSP's `unsafe-inline` before treating the current configuration as a security baseline.
- **Host hardening**: The source disables root SSH login and password authentication, enables UFW default deny with SSH/HTTP/HTTPS exceptions, applies sysctl network hardening, and enables Fail2Ban. Implement these with OS-specific Ansible tasks and test console access before applying SSH changes.
- **Application privileges**: The FastAPI systemd service runs as `root` and listens on all interfaces. Migrate to a dedicated least-privilege user, bind to loopback where appropriate, and place a reverse proxy in front if external access is required.
- **Database and cache network exposure**: Confirm Redis, Memcached, and PostgreSQL listen only on required interfaces and are protected by firewall rules; the current files do not establish a complete network policy.

### Technical Challenges

- **Cross-distribution behavior**: Metadata claims Ubuntu/CentOS support, while the Vagrant implementation is Fedora and Fail2Ban references `/var/log/auth.log`. Create OS-family variables and separate firewall/log-path logic; test Fedora and the selected production OS.
- **Chef data bag semantics**: `data_bag('nginx_sites').each` dynamically discovers sites. Replace with a typed `nginx_sites` inventory/group variable and ensure adding a site creates its directory, content, certificate, vhost, and symlink consistently.
- **Certificate lifecycle**: Chef only generates a certificate when files are absent. Define renewal, replacement, SANs, key permissions, and idempotent certificate checks rather than preserving a one-time shell command.
- **Redis configuration workaround**: The Ruby block removes several generated directives. Determine why `redisio` emits them and replace the workaround with supported Redis configuration or a controlled template, with regression tests for replication and client behavior.
- **Database idempotence**: The shell commands use `|| true`, which masks errors. Use database modules with explicit state, password handling, and migration/ownership checks.
- **Application reproducibility**: The Git revision is `main` and pip installs are not pinned in this repository. Pin a commit/release and use a lock file or controlled requirements artifact before production migration.
- **Ordering and service validation**: Nginx depends on certificates and site roots; the application depends on PostgreSQL and its virtualenv; firewall changes can interrupt testing. Use handlers, explicit dependencies, `nginx -t`, systemd checks, and staged rollout.
- **Incomplete source visibility**: The primary files do not expose all behavior of external cookbooks or the actual deployed certificate/token values. Inventory those at discovery time and compare Chef convergence with Ansible convergence.

### Migration Order

1. **Priority 1 – fastapi-tutorial**: Build package, Git, virtualenv, PostgreSQL, database, environment, and systemd tasks with secrets removed. Validate application health and service ownership first.
2. **Priority 2 – cache**: Implement Memcached and Redis using pinned versions and secure credentials; validate persistence/configuration expectations and SELinux contexts.
3. **Priority 3 – nginx-multisite**: Migrate static files, site variables, Nginx templates, certificates, and handlers, then apply hardening and firewall/Fail2Ban only after console and recovery procedures are tested.
4. **Priority 4 – platform integration**: Convert Vagrant smoke tests into Ansible/Molecule or CI tests, document inventory/environment separation, and perform a parallel Chef-versus-Ansible acceptance run.

### Assumptions

- The stated Vagrant Fedora 42 VM is the immediate migration validation environment; the production OS is not identified.
- The three local cookbooks in the Policyfile run list represent the complete intended deployment scope.
- The external cookbook implementations are not included in this repository; their effective package names, defaults, and service behavior require confirmation.
- The Nginx sites are static demonstration content, not the real CI, status, or test applications; actual upstream/proxy requirements may be missing.
- Self-signed certificates are development-only, as the provisioning output explicitly warns about SSL warnings.
- The encrypted data bag fixture is not a production secret and must be replaced/rotated.
- The Redis password and PostgreSQL password found in source are compromised by repository exposure and require rotation.
- PostgreSQL initialization command differences, service names, firewall implementation, SELinux state, and Fail2Ban log paths must be verified on the target OS.
- The FastAPI repository's `main` branch and unpinned requirements are currently accepted by Chef but are not a reproducible production release.
- No cloud provider, external secret manager, load balancer, DNS automation, monitoring platform, backup policy, or CI pipeline is specified.
- The migration team will preserve functional behavior first, then deliberately review insecure or legacy behaviors rather than silently reproducing them.
- Team coordination should assign separate owners for application/database, cache, web/security, and platform/CI work; require peer review for Vault and SSH/firewall changes; and record acceptance tests for every cookbook before decommissioning Chef.
