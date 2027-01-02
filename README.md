# zabbix-server

This Ansible role installs Zabbix Server, PostgreSQL 16, the PHP 8.3 frontend,
Apache, and Zabbix Agent 2 on one host. It serves the UI at
`https://<server-name>/zabbix/` and can register monitored hosts through the
Zabbix API.

## Requirements

- Use Oracle Linux 9 on x86_64 with systemd, OpenSSL, running firewalld and its
  Python bindings, and access to the OS, Zabbix, and PostgreSQL (PGDG) repositories.
  Only Oracle Linux 9 runs the [repository setup](tasks/ol9_repos.yml). It installs
  the Zabbix 8.0 repository if `zabbix-release` is absent and excludes `zabbix*`
  from EPEL when `epel.repo` exists.
- Use an SSH account with sudo access. The role runs tasks as root, `postgres`,
  and the database user. If you change `zabbix_db.user`, provide a matching
  Linux user and group with local PostgreSQL access.
- Install the collections on the control node. The repository tasks use
  `community.general.ini_file` in addition to the collections listed in
  [requirements.yml](requirements.yml). There are no dependent roles.

```sh
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection install community.general
```

## First deployment

Run the commands from the role directory, with the checkout named
`zabbix-server`. The included [site.yml](site.yml) gathers facts and uses
privilege escalation for the `zabbix_server` inventory group.

Create an inventory such as `inventory.ini` and substitute your server and SSH user.

```ini
[zabbix_server]
monitor.example.org ansible_user=deploy
```

Create `group_vars/zabbix_server/main.yml` alongside the inventory. Supply the
complete `zabbix_db` mapping because Ansible replaces it when you override it.
Set **`zabbix_onboarding_hosts: []`** for the first run. The role defaults
include two example hosts and API credentials, so omitting the list triggers
onboarding.

```yaml
zabbix_server:
  name: monitor.example.org

zabbix_db:
  type: POSTGRESQL
  server: localhost
  port: "0"
  name: zabbixdb
  user: zabbix
  password: "{{ vault_zabbix_db_password }}"
  pwdhash: "{{ vault_zabbix_db_pwdhash }}"
  schema: ""

zabbix_onboarding_hosts: []
```

Create the encrypted variables file and define both variables from the example.
Set `vault_zabbix_db_password` to the password used by the server and frontend.
Set `vault_zabbix_db_pwdhash` to the PostgreSQL SCRAM-SHA-256 verifier for
that same password. The role passes the verifier directly to PostgreSQL.

```sh
ansible-vault create group_vars/zabbix_server/vault.yml
```

The local [ansible.cfg](ansible.cfg) sets a machine-specific roles path and
SSH key and disables SSH host key checking. The following commands use the
parent directory for role discovery. Supply your own SSH key with
`--private-key` if needed.

```sh
export ANSIBLE_ROLES_PATH=..
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

Open `https://monitor.example.org/zabbix/` using the name you configured.
The role starts and enables `postgresql-16`, `zabbix-server`, `zabbix-agent2`,
`httpd`, and `php-fpm`. It opens TCP ports **80, 443, 10051, 10052, and 10053**
in firewalld immediately and permanently.

## Configuration and reruns

See [defaults/main.yml](defaults/main.yml) for the full mappings.

- **Database.** The role provisions local PostgreSQL 16 and sets `DBName`,
  `DBUser`, and `DBPassword` in `/etc/zabbix/zabbix_server.conf`. The frontend
  also reads `zabbix_db.type`, `server`, `port`, and `schema`. Changing these
  frontend fields still runs local database provisioning.
- **Schema import.** The role imports the packaged SQL in one transaction
  when the active schema has no tables. It skips import when `dbversion`,
  `users`, and `hosts` all exist. For any other nonempty schema it stops so
  you can inspect the database before rerunning.
- **Frontend.** `zabbix_server.name` defaults to `zabbix8.localdomain` and sets
  the UI name, Apache ServerName, and default certificate common name.
  `zabbix_web` controls the PHP configuration path, owner, group, and mode
  (defaults to `/etc/zabbix/web/zabbix.conf.php`, `apache:apache`, `0640`).
- **Frontend to PostgreSQL.** `zabbix_db_tls` enables encryption by default
  with `verify_host: false`. Its `key_file`, `cert_file`, `ca_file`, and
  `cipher_list` default to empty strings. The PHP template reads these
  settings directly and ignores `zabbix_db.tls`.
- **HTTPS.** `zabbix_web_tls` defines `key_dir`, `keypath`, `certpath`, and
  `common_name`. The role generates a missing key and a 365-day self-signed
  certificate under `/etc/zabbix/web/tls/` as `web.key` and `web.crt`.
  It generates the certificate when missing or when it creates a new key.
  To use an existing pair, place both files at the configured paths before
  running the role. The role removes the stock localhost SSL virtual host,
  checks Apache with `httpd -t`, and applies pending restarts before onboarding.

## Onboard monitored hosts

Replace the empty list in your group variables with the endpoints to register.
Set `vault_zabbix_api_password` in the encrypted file to the current password
of a Zabbix account with permission to manage hosts, groups, and template links.

```yaml
zabbix_onboarding_api_username: Admin
zabbix_onboarding_api_password: "{{ vault_zabbix_api_password }}"
zabbix_onboarding_host_group: "Onboarded Hosts"
zabbix_onboarding_hosts:
  - host:
      fqdn: app01.example.org
    ip: "192.0.2.10"
    port: "10050"
    templates: "Linux by Zabbix agent, ICMP Ping"
```

Rerun the same playbook. API requests originate on the managed server and
default to `https://127.0.0.1/zabbix/api_jsonrpc.php` with
`zabbix_onboarding_validate_certs: false`. For certificate validation, set
`zabbix_onboarding_api_url` to a URL covered by a certificate trusted on
that server and set `zabbix_onboarding_validate_certs: true`.

Each entry requires a unique `host.fqdn` and an `ip` or `IP`. The agent port
defaults to `10050` and must be between 1 and 65535. Optional `templates` is a
comma-separated string of existing template names. An unknown name fails
onboarding for that host.

The role creates the group if needed and assigns new hosts to it. For existing
hosts it adds or updates the primary agent interface to connect by IP and
links missing templates. It preserves existing group memberships, other
interfaces, and template links. Removing a list entry leaves the host in
Zabbix. An empty list or check mode skips API calls.
