# Ansible Lab: SSH Hardening and Firewall Baseline

A self-built home lab for learning Ansible from scratch. It applies a consistent SSH hardening and firewall baseline to Ubuntu servers, safely and idempotently, and detects drift over time.

## Lab setup

| Component | Detail |
|---|---|
| Control node | WSL2 (Ubuntu) on Windows 11, ansible-core 2.20 |
| Target | Ubuntu Server 26.04 LTS VM in Hyper-V, on a bridged network |
| Authentication | Key-based SSH (ED25519 with passphrase, held in ssh-agent/keychain) |

## What the playbook does

`harden.yml` runs against the `lab` inventory group, so one host or twenty is the same command.

- **SSH hardening.** Disables password authentication and root login using a drop-in file, `/etc/ssh/sshd_config.d/10-hardening.conf`.
  - The `10-` prefix makes it load before cloud-init's `50-cloud-init.conf`. sshd uses the *first* value it reads, so editing the main `sshd_config` would silently be overridden.
  - Each change is validated with `sshd -t` before it's put in place, so a bad config can't lock you out.
  - SSH reloads only when the config actually changes, through a handler.
- **Firewall (ufw).** Allows OpenSSH *before* setting default-deny incoming and enabling the firewall. This avoids a lockout window on the first run.

## Usage

```bash
ansible-playbook harden.yml --syntax-check
ansible-playbook harden.yml --check --diff -K   # dry run: shows what would change
ansible-playbook harden.yml -K                  # apply
```

The playbook is idempotent. A second run reports `changed=0`.

**Verify on the target:**

```bash
sudo sshd -T | grep -iE 'passwordauthentication|permitrootlogin'   # effective config
sudo ufw status verbose
ssh -o PubkeyAuthentication=no user@host   # should be refused: Permission denied (publickey)
```

## Drift testing

- **Changed config:** password auth re-enabled by hand → `--check --diff` showed the exact line → the next run restored it. ✅
- **Undeclared rule:** port 8080 opened by hand → **not detected**, because Ansible only enforces what is declared. ⚠️
  - **Next step:** manage the *full* ufw ruleset as a template, so anything not in Git counts as drift. Add scheduled check-mode runs to report it.

## Notes

- **sudo-rs workaround.** Ubuntu's default `sudo-rs` causes an Ansible become timeout. The inventory sets `ansible_become_exe=sudo.ws` for affected hosts, which keeps the fix in code and easy to reverse.
- **Lab only.** Real infrastructure repos should be private.

## Roadmap

- [ ] Static IP for the target (netplan)
- [ ] Templated full firewall ruleset, with per-role variables
- [ ] Scheduled drift reporting
- [ ] Second target host
- [ ] Patching playbook
- [ ] Windows target (WinRM/SSH)
