# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo estate containing three local cookbooks and a Vagrant/libvirt test environment. The migration scope is moderate rather than large: the cookbook count is low, but the implementation combines reverse-proxy hosting, generated TLS material, host firewall/SSH hardening, Redis and Memcached, PostgreSQL, and a FastAPI application. A realistic first implementation is approximately 1–2 weeks for one engineer, including role conversion and functional testing; production hardening, secret rotation, and parallel validation may extend this to 2–4 weeks. The main migration risk is not volume but preserving ordering, idempotency, platform behavior, and secret handling.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web hosting cookbook for three data-driven sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with per-site document roots, enabled virtual hosts, development certificates, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management, generated site configurations, SSL certificate/key paths, encrypted data-bag token deployment, Fail2ban, UFW rules, sysctl hardening, root-login/password-auth SSH hardening, and static site content.
    - Ansible target: A role such as `nginx_multisite`, with separate tasks/templates for packages, security baseline, certificates, virtual hosts, static content, and handlers.

- **cache**:
    - Description: Caching-services cookbook that installs/configures Memcached and Redis, enables both through the external Chef cookbooks, and applies a Redis configuration workaround for Fedora runtime paths and replication-related settings.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached inclusion, RedisIO inclusion, Redis on port 6379, password authentication, `/run/redis` PID directory, Redis log directory creation, and a post-install configuration rewrite.
    - Ansible target: A `cache` role using distribution packages or explicitly pinned Redis/Memcached installation tasks, managed configuration templates, service handlers, and Ansible Vault for authentication.

- **fastapi-tutorial**:
    - Description: FastAPI tutorial application deployment with Python 3, PostgreSQL server initialization, a checked-out application repository, Python virtual environment, database/user creation, environment-file generation, and a systemd service running Uvicorn on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, `pip install -r requirements.txt`, local database provisioning, and systemd service management.
    - Ansible target: A `fastapi_tutorial` role, preferably split into database, application, and service tasks with `community.postgresql`, `ansible.builtin.git`, `pip`, `template`, and `systemd` modules.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were found. The Chef Policyfile run list confirms all three local cookbooks are active.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency sources. It declares local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`.
- `Policyfile.rb`: Chef policy definition and run list for the three local recipes. It is the closest source-of-truth for intended orchestration.
- `Policyfile.lock.json`: Resolved dependency set. It records local cookbook versions at `1.0.0`, Memcached `6.1.0`, RedisIO `8.0.0`, and SELinux `6.2.4`; it also shows RedisIO depends on SELinux.
- `solo.rb`: Chef Solo paths, including cookbook/data-bag locations and the encrypted data-bag secret path.
- `solo.json`: Chef Solo run list and Nginx/security attributes. These values must become Ansible variables, group variables, or vaulted variables.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private address `192.168.121.10`, forwarded HTTP/HTTPS ports, 2 GB RAM, 2 CPUs, libvirt provider, rsync of the repository, and shell provisioning.
- `vagrant-provision.sh`: Existing VM bootstrap/provisioning entrypoint; it must be reviewed during implementation to decide whether it remains a bootstrap wrapper or is replaced by `ansible_local`/remote Ansible provisioning.
- `data_bags/nginx_sites/*.json`: Site inventory and document roots for the three cluster-local names; these should become structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag item containing the Nginx site token. The data-bag secret at `test/fixtures/encrypted_data_bag_secret` is part of the test layout and must not be copied into production Ansible.
- `cookbooks/nginx-multisite/templates/`: Nginx, security, site, Fail2ban, and sysctl templates to port to Jinja2 after reviewing their exact directives.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites, which can move to role files or a separately deployed application artifact.

## Target Details

- **Operating System**: Fedora 42 is explicitly selected by Vagrant. Cookbook metadata broadly supports Ubuntu >=18.04 and CentOS >=7, and recipes branch between Fedora/RHEL and Debian package names. The initial Ansible target should be Fedora 42 (or the approved RHEL-compatible baseline), with a deliberate secondary platform decision rather than assuming Ubuntu.
- **Virtual Machine Technology**: libvirt via Vagrant, with a 2-vCPU/2-GB development VM and rsync-based source synchronization.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

### Key Dependencies to Address

- **Nginx** (`nginx` Chef cookbook constraint `~> 12.0` in Berksfile): Replace with Ansible package installation and managed Nginx templates. The lock file does not resolve this cookbook in the shown policy, so confirm whether it is actually required or unused.
- **Memcached** (`6.1.0` resolved; local `cache` depends on `~> 6.0`): Replace with distribution package/service tasks and an explicit configuration policy. Validate the desired listen address and memory limits, which are not specified in the reviewed recipe.
- **RedisIO** (`8.0.0` resolved; Berksfile requests `~> 7.2.4`): Replace with a supported Ansible Redis implementation or distribution packages. Preserve port 6379 and authentication, but eliminate the shell-based configuration hack in favor of a complete managed config. Resolve the version discrepancy before migration.
- **SELinux** (`6.2.4` transitive dependency): Preserve SELinux enforcing behavior and labels using Ansible SELinux/file modules where needed. Test Nginx certificate, document-root, Redis, and service contexts on Fedora.
- **PostgreSQL**: Replace package installation, `postgresql-setup --initdb`, service management, and SQL shell commands with distribution-aware Ansible tasks and `community.postgresql` modules. Make database/user creation idempotent and avoid `|| true`.
- **Python/Git/application dependencies**: Use `ansible.builtin.package`, `git`, `pip`, and `venv`/command tasks as appropriate. Pin the application revision and preferably dependency versions rather than following `main` indefinitely.
- **systemd/Uvicorn**: Replace the generated Chef service file with a Jinja2 systemd unit, daemon-reload handler, and explicit service enable/start. Consider a non-root application user.
- **Chef encrypted data bags**: Decrypt/export only through a controlled transition and store the site token in Ansible Vault or an approved external secret manager. Do not place plaintext secrets in Git.
- **Vagrant provisioning**: Either retain Vagrant/libvirt for acceptance tests and invoke Ansible, or replace the shell provisioner with a documented Ansible workflow.

### Security Considerations

- **Hardcoded credentials**: The reviewed `cache` recipe contains a Redis password (`redis_secure_password_123`). The FastAPI recipe embeds PostgreSQL user `fastapi`, password `fastapi_password`, and the same password in the generated database URL. Rotate these values and migrate them to Vault/external secret management before production use.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted `token` using AES-256-CBC. Preserve confidentiality during conversion, rotate the token if its plaintext has been exposed through the test secret, and use Ansible Vault or a secret backend with restricted file permissions.
- **TLS certificates and private keys**: The SSL recipe generates self-signed RSA 2048 certificates valid for 365 days under `/etc/ssl/certs` and keys under `/etc/ssl/private`. These are explicitly development certificates, not a production trust solution. Define certificate issuance/renewal, SANs, ownership, permissions, and key rotation separately.
- **SSH hardening**: Root login is disabled and password authentication is disabled through `sshd_config` edits. Convert this to an Ansible-managed drop-in or validated template, ensure operator keys and sudo access exist first, and use `sshd -t` before restart to avoid lockout.
- **Firewall**: UFW is installed, default deny is enabled, and SSH/HTTP/HTTPS are allowed. UFW may be a poor fit or unavailable on Fedora; use `ansible.posix.firewalld` or an approved host-firewall standard while preserving the intended policy. Confirm access for PostgreSQL, Redis, Memcached, and application traffic; the current recipes do not expose these services explicitly.
- **Fail2ban/sysctl**: Port the Fail2ban jail and sysctl template, validate Fedora service names and kernel settings, and test that the hardening does not interfere with Nginx, SSH, or container/VM networking.
- **File permissions and service identity**: Retain 0700/0600 protection for Nginx secrets and private keys. The FastAPI service currently runs as `root`; create a dedicated account, constrain write access, and ensure document roots are not writable by untrusted processes.

### Technical Challenges

- **Platform mismatch and package behavior**: Fedora 42 is the test target while cookbook metadata also claims Ubuntu/CentOS support. Package names, Nginx users, PostgreSQL initialization, firewall tooling, SELinux labels, and service names must be tested per OS family.
- **Ordering and idempotency**: Chef includes recipes in sequence and uses imperative `execute` blocks. Ansible should model dependencies explicitly: packages before configuration, PostgreSQL initialization before database objects, application checkout before virtualenv installation, and certificates before Nginx reload. Use module state checks instead of shell commands wherever possible.
- **Data-driven site rendering**: Three JSON data bags drive both content and virtual hosts. Convert them to a single validated variable structure and ensure template/link changes trigger one safe Nginx reload. Confirm whether all sites need HTTP-to-HTTPS redirects and the expected upstream behavior; the reviewed data only states document roots and `ssl_enabled`.
- **Certificate lifecycle**: The current implementation only creates self-signed certificates if files are absent. Production migration needs an ACME/PKI decision, renewal handlers, and a clear distinction between test and production certificates.
- **Redis workaround semantics**: The Ruby block deletes several generated Redis directives. Its intent and compatibility with Redis 8 must be confirmed before rewriting; a clean Ansible-managed configuration is safer than reproducing the text manipulation.
- **Application deployment reliability**: Tracking Git `main`, installing unconstrained requirements, and running Uvicorn as root make repeatability and rollback difficult. Pin a commit and dependencies, add health checks, and define release/rollback behavior.
- **Testing gaps**: No automated InSpec/Test Kitchen or Ansible test suite is evident. Build Molecule or equivalent acceptance tests for services, ports, SSL paths, firewall policy, SSH configuration, database connectivity, and all three hostnames.

### Migration Order

1. **Foundation and test harness**: Establish Ansible inventory, Fedora/libvirt connectivity, Vault policy, linting, Molecule/VM acceptance tests, and common variables. Preserve the existing Vagrant network and forwarded ports initially.
2. **`cache`**: Convert Memcached and Redis installation/service management, credentials, directories, and configuration. It is relatively isolated but must settle SELinux and version behavior early.
3. **`fastapi-tutorial` database/application**: Provision PostgreSQL idempotently, create a dedicated database user, deploy the pinned application and virtualenv, and manage the systemd service. Validate port 8000 and database connectivity.
4. **`nginx-multisite` baseline**: Port packages, Nginx service, site data, static files, and templates. Validate all three names and HTTP/HTTPS behavior against the Fedora VM.
5. **`nginx-multisite` security and TLS**: Port Fail2ban, firewall, sysctl, SSH hardening, encrypted token delivery, and certificate lifecycle after access/recovery tests are in place. This is the highest operational-risk phase.
6. **Cutover and decommissioning**: Run Chef and Ansible in a controlled comparison period where possible, rotate exposed credentials, document rollback, then remove Chef provisioning and update team runbooks.

### Assumptions

- Chef is the source technology because the repository uses Ruby cookbooks, recipes, Berksfile, Policyfile, Chef metadata, Chef Solo configuration, and encrypted data bags.
- The three local cookbooks in the Policyfile run list are the complete migration scope; external cookbooks are dependencies rather than additional local modules.
- Fedora 42 is the authoritative development target because it is the explicit Vagrant box; the supported Ubuntu/CentOS metadata does not establish a production OS.
- `vagrant-provision.sh` may contain important bootstrap behavior not reviewed here; its exact responsibilities must be captured before replacement.
- Nginx templates may contain directives, upstreams, or security settings not visible from the reviewed recipes; template-by-template validation is required during implementation.
- The three site data bags are the complete site inventory at present, and `ssl_enabled` is true for each listed site.
- The encrypted data-bag secret is available only for the test environment; production secret ownership and plaintext value are not established.
- The self-signed certificates are intended for development because the recipe labels them as development certificates; production certificate requirements are unspecified.
- The repository does not specify whether PostgreSQL is local-only or must be externally reachable, nor whether the FastAPI service should be publicly proxied through Nginx.
- The application repository, its `requirements.txt`, and its runtime behavior were not audited; compatibility, migrations, health endpoints, and release strategy remain to be confirmed.
- The exact Nginx template behavior, Fail2ban jails, sysctl values, and Redis generated configuration need targeted review before final role acceptance.
- No cloud platform, production inventory, DNS management, monitoring, backup, or disaster-recovery configuration is present; these are outside the observable source scope and must be supplied by the operations team.
- Timeline estimates assume one experienced Ansible engineer, access to the Fedora test VM, and prompt decisions about secrets, certificates, firewall technology, and production OS.
