# Dynamic Ansible Assignment — Tooling, MySQL and HAProxy

This directory contains the dynamic-assignment implementation. It configures the MySQL server, deploys the Tooling web tier, and configures HAProxy using reusable Ansible roles.

> **Scope:** The authoritative environment configuration is in `group_vars/prod.yml`, `group_vars/uat.yml`, and `group_vars/dbservers.yml`. The duplicate `env-vars.yml` loader and the unused repository-root `env-vars/` files have been removed. Ansible's native `group_vars` loading is the only environment-variable mechanism used by this assignment.

## Architecture

| Host group | Host | Address | Purpose |
|---|---|---|---|
| `prod` | Web2 | `10.0.1.136` | Production Tooling web server |
| `uat` | Web1 | `10.0.1.229` | UAT Tooling web server |
| `dbservers` | db-server | `10.0.1.29` | MySQL |
| `loadbalancer` | LoadBalancer | `10.0.1.64` | HAProxy |

HAProxy listens on port `8081` and forwards HTTP traffic to the web servers on port `80`. Both web servers connect to MySQL on `10.0.1.29:3306`.

## Repository structure

```text
dynamic-assignment/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── group_vars/
│   ├── all.yml
│   ├── all/
│   │   └── vault.yml.example
│   ├── dbservers.yml
│   ├── prod.yml
│   └── uat.yml
├── roles/
│   ├── common/
│   ├── haproxy/
│   └── tooling_web/
│       ├── defaults/main.yml
│       ├── handlers/main.yml
│       ├── tasks/main.yml
│       └── templates/tooling.env.j2
├── new-dynamictask/
│   ├── deploy-haproxy.yml
│   ├── deploy-tooling.yml
│   └── verify-tooling-db.yml
├── requirement.yml
└── site.yml
```

## Requirements and dependency installation

Use the versions declared in `requirement.yml`:

- Galaxy role `geerlingguy.mysql` version `6.5.0`
- Collection `community.mysql` version `4.2.1`

From this directory:

```bash
ansible-galaxy role install -r requirement.yml -p roles/
ansible-galaxy collection install -r requirement.yml
ansible-galaxy role list -p roles/
ansible-galaxy collection list
```

## Inventory and SSH access

The inventory contains host addresses and connection users, but does not contain a machine-specific private-key path. Provide SSH credentials outside the repository using an SSH agent or an external key file:

```bash
export ANSIBLE_PRIVATE_KEY_FILE=/path/to/your/private-key
chmod 600 "$ANSIBLE_PRIVATE_KEY_FILE"
ansible-inventory --graph
ansible all -m ansible.builtin.ping
```

Alternatively, use `--private-key /path/to/your/private-key` on the Ansible command. Do not commit private keys.

## Environment configuration

Ansible automatically loads the group variables for hosts in each inventory group:

| File | Applies to | Purpose |
|---|---|---|
| `group_vars/uat.yml` | `uat` | UAT release SHA and UAT database settings |
| `group_vars/prod.yml` | `prod` | Production release SHA and production database settings |
| `group_vars/dbservers.yml` | `dbservers` | MySQL server, databases and application users |
| `group_vars/all.yml` | All hosts | Shared application repository URL |

Do not add a second `include_vars` mechanism for these same environment files. The deployment playbook relies on native `group_vars` loading.

### Ansible Vault

Database passwords and the MySQL root password are referenced as Vault variables. The example file is a template only; it is not loaded as a secret file.

Create the encrypted file:

```bash
ansible-vault create group_vars/all/vault.yml
```

Add these variables in the Vault editor. Generate three different hexadecimal passwords (for example, run `openssl rand -hex 32` three times) so special characters cannot break the systemd environment-file format:

```yaml
vault_mysql_root_password: "REPLACE_WITH_STRONG_MYSQL_ROOT_PASSWORD"
vault_tooling_prod_password: "REPLACE_WITH_UNIQUE_PRODUCTION_PASSWORD"
vault_tooling_uat_password: "REPLACE_WITH_UNIQUE_UAT_PASSWORD"
```

The real `group_vars/all/vault.yml` is ignored by Git. Never commit plaintext credentials or a Vault password file.

Run playbooks that need these secrets with `--ask-vault-pass`, or use an approved external Vault password client:

```bash
ansible-playbook site.yml --ask-vault-pass --syntax-check
```

## Database configuration and least privilege

The MySQL role creates two databases:

- `tooling_uat`
- `tooling_prod`

It also creates separate application accounts:

| Account | Allowed source host | Database | Grants |
|---|---|---|---|
| `tooling_uat_app` | `10.0.1.229` | `tooling_uat.*` | SELECT, INSERT, UPDATE, DELETE |
| `tooling_prod_app` | `10.0.1.136` | `tooling_prod.*` | SELECT, INSERT, UPDATE, DELETE |

The application accounts are not MySQL administrators. The database server bind address is configured for the private database interface.

## Controlled application releases

Both environment files currently pin `tooling_version` to `62fa149828e852cb2a49b0b228e5bd2739a44fd5`. This full commit SHA was verified to exist in `tabby123-dev/tooling-solution`. Keep production deployment gated on successful UAT validation and approval of that exact commit.

Release procedure:

1. Set UAT to the candidate commit SHA.
2. Deploy and validate UAT.
3. After approval, copy the exact same SHA into production.
4. Deploy production using that approved SHA.

Do not use a moving branch such as `main` for production deployments.

## Deployment and validation

Run commands from `dynamic-assignment/`:

```bash
# Confirm inventory and SSH connectivity
ansible-inventory --graph
ansible all -m ansible.builtin.ping

# Check playbook syntax and selected hosts
ansible-playbook site.yml --syntax-check
ansible-playbook new-dynamictask/deploy-tooling.yml --syntax-check
ansible-playbook new-dynamictask/deploy-haproxy.yml --syntax-check
ansible-playbook new-dynamictask/verify-tooling-db.yml --syntax-check

# Configure MySQL, then deploy the web tier
ansible-playbook site.yml --ask-vault-pass

# Configure HAProxy
ansible-playbook new-dynamictask/deploy-haproxy.yml

# Verify the environment-specific database account from each web host
ansible-playbook new-dynamictask/verify-tooling-db.yml --ask-vault-pass
```

The database verification playbook runs a read-only `SELECT 1` query from each web host using that environment's application account. This validates network reachability, authentication, and basic query permission from the web tier. It does not, by itself, prove that the PHP application is using these environment variables.

## Application integration boundary

The Ansible role writes a protected environment file at `/etc/tooling/tooling.env` and configures the Apache systemd service to load it. This repository does not contain the PHP application's database connection source code. Therefore, Ansible can provision the credentials and verify the database account from the web hosts, but cannot guarantee the PHP application reads `TOOLING_DB_*` variables until the application code is configured to consume them.

Do not describe the PHP-to-MySQL application flow as fully validated until an application-level health check or real application request confirms it.

## HAProxy validation

The HAProxy role validates its rendered configuration with `haproxy -c` before replacing the active configuration and reloads HAProxy through a handler when the template changes.

After deployment, check:

```bash
ansible LoadBalancer -b -m ansible.builtin.command -a 'haproxy -c -f /etc/haproxy/haproxy.cfg'
ansible LoadBalancer -b -m ansible.builtin.command -a 'systemctl is-active haproxy'
curl -i http://10.0.1.64:8081/login.php
```

## Operational notes

- Review the inventory addresses, database bind address, and MySQL account source hosts before using this repository in another network.
- Run syntax checks and inventory checks before applying changes.
- Use `--check` as a preview where supported; it does not guarantee that every task can be simulated.
- The web deployment is configured with `serial: 1` to avoid updating both web hosts simultaneously.
- The PHP application must be updated separately to consume the environment variables for true application-level database integration. This repository intentionally does not change that separate source repository.
