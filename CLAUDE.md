# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Target

Fedora Server 44 at `10.0.4.3` (static IP), managed as user `dkl` with passwordless sudo via the `wheel` group. Ansible connects over SSH with key-based auth — no password prompts expected.

## Common Commands

```bash
# Validate playbook syntax without connecting to the host
ansible-playbook playbooks/site.yml --syntax-check

# Dry-run (check mode) — shows what would change, makes no changes
ansible-playbook playbooks/site.yml --check

# Run the full configuration
ansible-playbook playbooks/site.yml

# Targeted playbooks
ansible-playbook playbooks/update.yml                          # dnf upgrade all
ansible-playbook playbooks/update.yml -e reboot_if_needed=true # upgrade + reboot if kernel changed
ansible-playbook playbooks/users.yml                           # users only
ansible-playbook playbooks/services.yml                        # services only

# Run a single role ad-hoc (useful during development)
ansible-playbook playbooks/site.yml --tags common

# Ping the host to confirm connectivity
ansible homeserver -m ping

# Run an ad-hoc command
ansible homeserver -a "dnf list installed"
```

## Architecture

All playbooks live in `playbooks/` and reference roles from the project-root `roles/` directory. The `roles_path = roles` setting in `ansible.cfg` makes this work regardless of playbook location.

**Role responsibilities:**

| Role | Purpose | Key variables |
|------|---------|---------------|
| `common` | Hostname, timezone, base packages, `dnf-automatic`, firewalld | `common_packages`, `dnf_automatic_apply_updates` |
| `packages` | Extra software beyond the baseline | `extra_packages`, `packages_absent` |
| `users` | User accounts, wheel/sudo, SSH authorized keys | `server_users` |
| `services` | Enable/disable systemd units | `services_enabled`, `services_disabled` |

**Variable precedence:** Host-level vars → `inventory/group_vars/homeserver.yml` → role `defaults/main.yml`. Override anything in `group_vars/homeserver.yml` or pass `-e key=value` on the CLI.

## Adding a New Role

1. Create `roles/<name>/{tasks,defaults}/main.yml` (add `handlers/` if the role needs notify/restart).
2. Add the role to `playbooks/site.yml` and optionally create a standalone `playbooks/<name>.yml`.
3. Default all tunable values in `defaults/main.yml` — never hardcode them in tasks.

## Collections Required

The playbooks use modules from two collections not shipped with `ansible-core`:

```bash
ansible-galaxy collection install ansible.posix community.general
```

- `ansible.posix` — `firewalld`, `authorized_key`
- `community.general` — `timezone`
