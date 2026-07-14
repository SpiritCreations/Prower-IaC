# Prower-IaC

Infrastructure-as-code for **Prower** - Using [Ansible](https://docs.ansible.com/) playbooks for securing, provisioning, and monitoring my homelab hosts. Each playbook has a single function and `site.yml` chains them together into a full baseline configuration for fresh Ubuntu/Debian VM/CT.

## Contents

| File | Function |
|---|---|
| [`site.yml`](site.yml) | Master playbook; Imports every other playbook in order to configure a host with a single run. |
| [`update.yml`](update.yml) | Runs `apt update` and a full `dist-upgrade` to bring the systems packages up to date |
| [`user_management.yml`](user_management.yml) | installs `sudo` & creates an admin user (`radmin`) in the `sudo` group, pushes an SSH public key for that user, and grants it passwordless sudo with a validated `/etc/sudoers.d/radmin` entry. |
| [`hardening.yml`](hardening.yml) | Basic SSH hardening: disables root login and password authentication in `sshd_config` then restarts `sshd`. |
| [`ufw.yml`](ufw.yml) | installs and configures UFW. Default deny inbound / allow outbound. Allows port 22 (SSH) and port 9100 (node exporter), then enables the firewall. |
| [`fail2ban.yml`](fail2ban.yml) | installs Fail2ban and drops in a `jail.local` (24h ban, 3 retries in 10 min window) protecting SSH, then starts and enables the service. |
| [`unattended_upgrades.yml`](unattended_upgrades.yml) | installs and enables `unattended-upgrades` so security patches get applied automatically. |
| [`common_packages.yml`](common_packages.yml) | installs a baseline toolkit on every host: `curl`, `wget`, `htop`, `git`, `vim`, `net-tools`, `unzip`, `ca-certificates`. |
| [`node_exporter.yml`](node_exporter.yml) | Installs and enables Prometheus `node_exporter` on every host, then (on the `monitoring` host) generates a Prometheus file-based service-discovery target for every other host in inventory. |
| [`inventory.example.ini`](inventory.example.ini) | Example ansible inventory showing expected host groups (`VM`, `Host`, `monitoring`) and variables (`ansible_host`, `ansible_user`, `hostname`). Copy this to `inventory.ini` and fill in with real values. |

## Playbook run order (via site.yml)

```
update.yml
  → user_management.yml
  → ufw.yml
  → unattended_upgrades.yml
  → fail2ban.yml
  → hardening.yml
  → common_packages.yml
  → node_exporter.yml
```

> **!!!** `hardening.yml` disables password authentication and root login for SSH. Ensure `user_management.yml` has successfully deployed your SSH key for `radmin` *before* this runs, or you can lock yourself out!

## How to use

1. Copy the example inventory and fill in your hosts:
   ```bash
    cp inventory.example.ini inventory.ini
   ```
2. Update the `ansible_host`, `ansible_user`, and `hostname` values for each host. One host *should* be in the `monitoring` group for Prometheus targets to generate.
3. Run the full baseline against all hosts:
   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```
4. or run an individual playbook, e.g. just the common_packages.yml:
   ```bash
   ansible-playbook -i inventory.ini common_packages.yml
   ```

### Requirements

- Ansible installed on your control machine
- SSH access to target hosts (initially via password or an existing key, before `hardening.yml` locks it down)
- An SSH keypair at `~/.ssh/id_ed25519` on the control machine (used by `user_management.yml` to authorize the `radmin` user) - adjust the path in that playbook if yours is different
- Target hosts running a Debian/ubuntu-based distro (all tasks use the `apt` module)

## Important Notes

- `radmin` is granted **passwordless sudo** - this user is primarily used for SSH based automation, but keep in mind SSH key security is doing all access-control work, so protect and rotate your keys!
- Node Exporter listens on port `9100` which `ufw.yml` explicitly allows.
-  `node_exporter.yml`'s target-generation task depends on inventory host variables (`ansible_host`, `hostname`) and a `monitoring` group being defined.
