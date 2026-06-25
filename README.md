# ansible-linux-hardening

Ansible role and playbook for baseline security hardening of **RHEL / CentOS / Rocky / Alma 8 & 9** hosts. Applies a sensible, idempotent set of CIS-aligned controls — SSH lockdown, SELinux enforcement, `auditd` rules, password policy, kernel `sysctl` settings, and removal of legacy services.

> **Lab / demo project.** A clean-room, open-source distillation of the kind of fleet hardening I do day to day. Tested against fresh RHEL 8/9 VMs. Review the defaults before running anything against hosts you care about.

---

## What it does

| Area | Controls |
|------|----------|
| **SSH** | Disable root login & password auth, disable empty passwords, set `LoginGraceTime`, `MaxAuthTries`, idle timeout, strong ciphers/MACs/KEX |
| **SELinux** | Ensure installed and set to `enforcing` (targeted) |
| **auditd** | Install, enable, and load a baseline rule set (identity, logins, privilege escalation, time changes) |
| **Password policy** | `pwquality` minimum length/complexity, password aging via `login.defs` |
| **Kernel / sysctl** | Disable IP forwarding & source routing, enable reverse-path filtering, `kptr_restrict`, ASLR, ignore ICMP redirects |
| **Packages/services** | Remove `telnet`, `rsh`, `ypbind`; mask unused legacy services |

Everything is driven by variables in `roles/hardening/defaults/main.yml`, so each control can be toggled or tuned per environment.

---

## Requirements

- Ansible 2.14+ on the control node
- Target hosts: RHEL/CentOS/Rocky/Alma 8 or 9
- A privilege-escalation path (`become: true`; the playbook uses sudo)

## Usage

```bash
# 1. Add your hosts
cp inventory/hosts.example.ini inventory/hosts.ini
$EDITOR inventory/hosts.ini

# 2. Dry-run first — ALWAYS check before enforcing
ansible-playbook -i inventory/hosts.ini site.yml --check --diff

# 3. Apply
ansible-playbook -i inventory/hosts.ini site.yml
```

### Toggling controls

Disable any section from inventory or `--extra-vars`, e.g. skip the SSH changes while you test the rest:

```bash
ansible-playbook -i inventory/hosts.ini site.yml -e harden_ssh=false
```

---

## ⚠️ A word of caution

This role **locks down SSH** (no root login, no password auth). Before you run it against a remote host, make sure you have **key-based access for a sudo-capable user** — otherwise you can lock yourself out. Run with `--check --diff` first, every time.

## Layout

```
site.yml                          # entrypoint playbook
ansible.cfg                       # sane defaults (no host key prompts, etc.)
inventory/hosts.example.ini       # sample inventory
roles/hardening/
  defaults/main.yml               # every toggle and tunable lives here
  tasks/main.yml                  # includes the per-area task files
  tasks/ssh.yml
  tasks/selinux.yml
  tasks/auditd.yml
  tasks/pwpolicy.yml
  tasks/sysctl.yml
  tasks/packages.yml
  handlers/main.yml
```

## License

MIT — see [LICENSE](LICENSE).
