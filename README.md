# ansible-home-server

Ansible configuration for a Fedora Server 44 home server at `10.0.4.3`.

## Prerequisites

### 1. Install required Ansible collections (one-time, on your local machine)

```bash
ansible-galaxy collection install ansible.posix community.general
```

### 2. Copy your SSH public key to each managed host

Ansible connects over SSH without a password prompt. Run this once per host from your local machine:

```bash
ssh-copy-id dkl@10.0.4.3
```

If you don't have an SSH key pair yet, generate one first:

```bash
ssh-keygen -t ed25519 -C "ansible"
```

Verify the connection works before continuing:

```bash
ssh dkl@10.0.4.3 "echo OK"
```

### 3. Configure passwordless sudo on each managed host

Ansible uses `become: true` to run tasks as root. Without passwordless sudo it will stall waiting for a password. SSH into the host and run:

```bash
ssh dkl@10.0.4.3
sudo visudo -f /etc/sudoers.d/dkl-nopasswd
```

Add this line, then save and exit:

```
dkl ALL=(ALL) NOPASSWD: ALL
```

Verify it works (you should see `root` with no password prompt):

```bash
sudo whoami
```

## Applying Changes

### Full configuration run (recommended after any change)

```bash
ansible-playbook playbooks/site.yml
```

This applies all four roles in order: `common` → `packages` → `users` → `services`.

### Dry-run first (see what will change without touching anything)

```bash
ansible-playbook playbooks/site.yml --check
```

### Targeted runs (faster when you know what changed)

| What changed | Command |
|---|---|
| Packages or base config | `ansible-playbook playbooks/site.yml --tags common` |
| User accounts / SSH keys | `ansible-playbook playbooks/users.yml` |
| Systemd services | `ansible-playbook playbooks/services.yml` |
| OS package upgrades | `ansible-playbook playbooks/update.yml` |
| OS upgrade + reboot if kernel changed | `ansible-playbook playbooks/update.yml -e reboot_if_needed=true` |

### Verify connectivity before running

```bash
ansible homeserver -m ping
```

## Typical Workflow for a Config Change

1. Edit the relevant file (see table below).
2. Validate syntax: `ansible-playbook playbooks/site.yml --syntax-check`
3. Dry-run: `ansible-playbook playbooks/site.yml --check`
4. Apply: `ansible-playbook playbooks/site.yml`

## Where to Make Changes

| What you want to change | File |
|---|---|
| Hostname, timezone, base packages, auto-updates | `roles/common/defaults/main.yml` |
| Extra packages to install or remove | `roles/packages/defaults/main.yml` |
| User accounts, groups, SSH keys | `roles/users/defaults/main.yml` |
| Systemd services to enable/disable | `roles/services/defaults/main.yml` |
| Override any default for this specific host | `inventory/group_vars/homeserver.yml` |

Variables in `group_vars/homeserver.yml` take precedence over role defaults. You can also pass one-off overrides on the CLI with `-e key=value`.

## Repository Structure

```
.
├── ansible.cfg                  # Ansible settings (inventory path, SSH options, etc.)
├── inventory/
│   ├── hosts.yml                # Host definitions (IP: 10.0.4.3)
│   └── group_vars/
│       └── homeserver.yml       # Host-level variable overrides
├── playbooks/
│   ├── site.yml                 # Master playbook — runs all roles
│   ├── update.yml               # dnf upgrade only
│   ├── users.yml                # Users role only
│   └── services.yml             # Services role only
└── roles/
    ├── common/                  # Hostname, timezone, base packages, dnf-automatic, firewalld
    ├── packages/                # Extra software beyond the baseline
    ├── users/                   # User accounts, wheel/sudo, SSH authorized keys
    └── services/                # Enable/disable systemd units
```

## Adding a New Role

1. Create `roles/<name>/{tasks,defaults}/main.yml` (add `handlers/` if needed).
2. Default all tunable values in `defaults/main.yml` — never hardcode them in tasks.
3. Add the role to `playbooks/site.yml`.
4. Optionally create `playbooks/<name>.yml` for standalone runs.
