# tooling_web role

Deploys the Tooling web application to Oracle Linux 8 hosts.

## Responsibilities

- Validates required deployment and database variables.
- Installs Apache, Git, and the PyMySQL driver used by the Ansible database verification playbook.
- Checks out the application repository at an explicitly supplied 40-character commit SHA.
- Copies the checked-out `html/` content into the configured document root.
- Writes database connection settings to a root-owned, Apache-readable environment file.
- Configures the Apache systemd service to load that environment file.

## Required variables

The role expects the following values from the target host's environment group variables:

- `tooling_version`: full 40-character Git commit SHA.
- `tooling_db_host`, `tooling_db_port`, `tooling_db_name`.
- `tooling_db_username`, `tooling_db_password`.

Passwords should be provided through Ansible Vault. Do not put credentials in role defaults or source control.

## Important integration boundary

This role provisions the environment variables for the application process. The PHP source must read the `TOOLING_DB_*` environment variables for them to affect its database connection. This repository does not modify the separate PHP application source. Use `new-dynamictask/verify-tooling-db.yml` to validate database authentication and read-only query access from each web host; this is not a substitute for an application-level health check.
