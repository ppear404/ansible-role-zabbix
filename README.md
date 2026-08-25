# Ansible Zabbix Deployment | Online or Offline

This repository provisions a single-host Zabbix stack on Oracle Linux/RHEL 8 with:
- PostgreSQL 16
- Zabbix Server 7.4
- Zabbix Frontend (Apache + PHP-FPM)
- Self-signed TLS for the web UI
- Online and Offline modes
- (OPTIONAL) Onboard endpoints during provisioning
- (OPTIONAL) Deploy Agents to Linux | Windows systems

The main playbook is `site.yml`, which applies roles in this order:
1. `offline_repo` (when `offline_mode: true` | default false)
2. `postgresql`
3. `zabbix_server`
4. `zabbix_web`
5. `tls`
6. `onboarding` (when `onboarding: true` | default false)
7. `agent` (when `agent_mode: true` | default false)

## Repository Layout

- `site.yml`: top-level playbook.
- `inventory`: default host inventory (`[zabbix]` group).
- `group_vars/all/endpoints.yml`: define onboarding client parameters. when `onboarding: true`. 
- `group_vars/zabbix_server`: define Zabbix variables. Recommend ansible-vault encrypted vault.yml `REQUIRED`
- `roles/offline_repo`: adds a local Yum repo and removes vendor repos when `offline_mode: true` is enabled.
- `roles/postgresql`: installs PostgreSQL 16 and creates Zabbix DB/user.
- `roles/zabbix_server`: installs and configures Zabbix server packages.
- `roles/zabbix_web`: configures frontend and opens required firewall ports.
- `roles/tls`: generates a self-signed cert and configures Apache SSL vhost.
- `roles/agent`: deploys zabbix agents to inventory. when `agent_mode: true`

## Prerequisites

- Ansible installed on the control node.
- Target host is Oracle Linux/RHEL 8 compatible.
- SSH access as user `ansible` (see `ansible.cfg`) with sudo privileges.
- Ansible collections:
  - `community.postgresql` (>= 3.4.0)
  - `ansible.posix` (>= 1.5.0)
  - `ansible.windows` () Required for agent role to deploy agents to windows systems.

*** Managing windows systems may require additional python modules, like pywinrm. Consult the latest documentation. ***

- If running in offline mode, a locally hosted Yum repository that contains the required custom Zabbix/PostgreSQL packages.

Install collections:

```bash
ansible-galaxy collection install community.postgresql ansible.posix ansible.windows
```

## Required Variables

Ensure the variables in group_vars are defined correctly. Default variable files for roles found under `roles/*/defaults/main.yml`.

Use this structure:

### group_vars/zabbix_server/vault.yml
```yaml
zabbix_db:
  type: postgresql
  server: localhost
  port: 5432
  name: zabbix
  user: zabbix
  password: "<plain DB password used by zabbix_server and zabbix_web>"
  pwdhash: "<SCRAM hash for postgresql_user task>"
  schema: ""

zabbix_db_tls:
  encryption: false
  key_file: ""
  cert_file: ""
  ca_file: ""
  verify_host: false
  cipher_list: ""

zabbix_server:
  name: "zabbix.example.local"

zabbix_web:
  conf_path: "/etc/zabbix/web/zabbix.conf.php"
  owner: "apache"
  group: "apache"
  mode: "0640"

zabbix_web_tls:
  key_dir: "/etc/zabbix/ssl"
  keypath: "/etc/zabbix/ssl/zabbix.key"
  certpath: "/etc/zabbix/ssl/zabbix.crt"
  common_name: "zabbix.example.local"
```

Notes:
- `zabbix_db.password` and `zabbix_db.pwdhash` must represent the same password.
- `zabbix_server.name` is used in both frontend config and Apache SSL `ServerName`.
- TLS role currently generates a self-signed certificate if `certpath` does not exist.

## Inventory

Current inventory format:

```ini
[zabbix]
zabbix-dev1.local ansible_host=192.168.2.10

[zabbix:vars]
ansible_python_interpreter=/usr/libexec/platform-python
```

Update hostnames/IPs to match your environment.

## Online vs Offline Mode (`offline_repo` role)

The playbook supports an `offline_mode` boolean to handle hosts with no internet access.

- `offline_mode: false` (or unset): upstream repository install tasks run (for example, PostgreSQL and Zabbix repo RPMs from the internet).
- `offline_mode: true`: the `offline_repo` role runs first, adds a local Yum repository, removes vendor Oracle Linux repos, and skips tasks guarded with `when: not offline_mode`.

This affects repository/bootstrap tasks in multiple roles (for example `postgresql` and `zabbix_server`), so package installation will rely on your local hosted repository when offline mode is enabled.

Current `offline_repo` role configuration expects `offline_repo_url` (for example in `group_vars/all/env_hosts.yml`):

```yaml
baseurl: "http://<your-repo/repos/zabbix_repo/"
```

Update that URL (or refactor it into a variable) so it points to your internal repository server, and make sure the repository contains the required packages used by this playbook (Zabbix, PostgreSQL 16, and dependencies).

Example inventory/group var setting:

```yaml
offline_mode: true
```

## Run the Playbook

```bash
ansible-playbook -i inventory site.yml --ask-vault-pass
```

If you use a vault password file:

```bash
ansible-playbook -i inventory site.yml --vault-password-file ~/.ansible/.vault_pass
```

Full deployment, server and agents, example:
```bash
ansible-playbook site.yml -e "offline_mode=true onboarding=true agent_mode=true"
```

## What the Playbook Configures

- PostgreSQL module/repository setup and PostgreSQL 14 installation.
- Optional local repository bootstrap via `offline_repo` when `offline_mode` is enabled.
- Zabbix database and user creation with SCRAM authentication.
- Zabbix repository + server/frontend/agent packages.
- Initial import of Zabbix PostgreSQL schema from `server.sql.gz`.
- `/etc/zabbix/zabbix_server.conf` DB settings (`DBName`, `DBUser`, `DBPassword`).
- Apache and PHP-FPM startup.
- Firewalld ports:
  - `80/tcp`
  - `443/tcp`
  - `10051/tcp`
  - `10052/tcp`
  - `10053/tcp`
- Apache SSL virtual host at `/etc/httpd/conf.d/zabbix-ssl.conf`.

## Important Operational Notes

- The schema import task in `roles/zabbix_server/tasks/main.yml` is not idempotent; reruns can fail after initial import unless guarded.
- Several package tasks use `disable_gpg_check: yes`; review this for production hardening.
