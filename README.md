# Homelab Ansible (Jenkins-oriented)

Public, sanitized portfolio copy of inventory and roles for managing Proxmox
LXCs/VMs from a **Jenkins agent** (`jenkins_agent`).

> **Sanitization note:** Real LAN addresses, personal domains, usernames, SSH
> key layouts, and secret paths have been replaced with RFC 5737 documentation
> IPs (`192.0.2.0/24`, `198.51.100.0/24`) and generic placeholders. Swap them
> for your environment before running anything.

## Layout

```text
ansible.cfg
inventory/hosts.yaml          # LXCs/VMs + proxbox (example values)
group_vars/all.yml
roles/
  common/                     # identity / facts blurb
  apt_updates/                # apt update / optional dist-upgrade
  app_status/                 # systemd / compose / HTTP health
  app_update/                 # docker compose pull/up or systemd restart
  proxmox_backup/             # pct/qm snapshot or vzdump (on proxbox)
  jenkins_agent_prep/         # NOPASSWD sudo for jenkins_agent
  trilium_next/               # publish notes via Trilium ETAPI + Vault/OpenBao
  setup_prometheus/           # install Prometheus binary + unit
  setup_loki/                 # install Loki
  setup_metrics_vm/           # Grafana + related metrics host setup
  deploy_exporters/           # node_exporter + promtail
  provision_grafana/          # Grafana datasource provisioning
  deploy_forgejo/             # Forgejo binary install
  deploy_sites/               # multi-tier nginx sites (static/flask/sphinx)
  rollback_sites/             # teardown companion for deploy_sites
playbooks/
  ping.yml
  apt-update.yml
  apt-upgrade.yml
  app-status.yml
  app-update.yml
  backup-lxc.yml
  prepare-jenkins-sudo.yml
  test-trilium-role.yml
  trilium-next-smoketest.yml
  bootstrap/                  # provisioning playbooks (see bootstrap/README.md)
inventory/
  hosts.yaml                  # day-2 LXC/VM example inventory
  bootstrap-example.yaml      # example hosts for bootstrap roles
```

Legacy files (`inv.ini`, example SSH config, …) remain as reference; **prefer `inventory/hosts.yaml`**.

## Prerequisites on Jenkins agent

1. Private key at `~/.ssh/id_ed25519` (pubkey already distributed to guests).
2. Guests have user `jenkins_agent` + that pubkey.
3. Passwordless sudo on guests (once per host):

```bash
# bootstrap as root (example)
ansible-playbook playbooks/prepare-jenkins-sudo.yml \
  --limit dashy,ntfy \
  -e ansible_user=root \
  -e ansible_ssh_private_key_file=~/.ssh/YOUR_ROOT_KEY \
  -e ansible_become=false
```

Or install `/etc/sudoers.d/jenkins_agent` via your hypervisor bootstrap / manually.

4. Root key for **proxbox** backups: path configured in inventory (example: `~/.ssh/proxbox`).

## Common commands

```bash
cd /path/to/Ansible

ansible-playbook playbooks/ping.yml
ansible-playbook playbooks/apt-update.yml
ansible-playbook playbooks/apt-update.yml --limit monitoring
ansible-playbook playbooks/apt-upgrade.yml --limit dashy,ntfy

ansible-playbook playbooks/app-status.yml --limit monitoring
ansible-playbook playbooks/app-update.yml --limit grafana,prometheus

# snapshots on proxbox
ansible-playbook playbooks/backup-lxc.yml \
  -e '{"backup_hosts":["forgejo","grafana"]}'

# vzdump archives
ansible-playbook playbooks/backup-lxc.yml \
  -e '{"backup_hosts":["forgejo"],"proxmox_backup_method":"vzdump"}'
```

## Inventory groups

| Group | Purpose |
|-------|---------|
| `lxc` | All Jenkins-managed containers |
| `infrastructure` / `monitoring` / `media` / `apps` | Logical slices |
| `docker_apps` / `systemd_apps` | Update strategy |
| `backupable` | Guests with `proxmox_vmid` |
| `proxmox` / `proxbox` | Hypervisor (backups) |

### Per-host app metadata

Set on each host in `inventory/hosts.yaml`:

| Var | Meaning |
|-----|---------|
| `app_name` | Label |
| `app_kind` | `docker` \| `systemd` \| `binary_or_deb` \| `custom` |
| `app_compose_dir` | For docker compose projects |
| `app_service` | systemd unit name |
| `app_packages` | Optional apt packages to `latest` |
| `app_health_url` | Local HTTP check after update |
| `app_update_commands` | List of shell cmds when `app_kind=custom` |
| `proxmox_vmid` | For backups |

**Adjust `app_compose_dir` / `app_service` to match real paths on each LXC** — defaults are conventional `/opt/<app>` guesses.

## Jenkins pipeline sketch

```groovy
stage('Ansible apt report') {
  steps {
    dir('/path/to/Ansible') {
      sh 'ansible-playbook playbooks/apt-update.yml --limit lxc'
    }
  }
}
stage('Backup then update grafana') {
  steps {
    dir('/path/to/Ansible') {
      sh '''
        ansible-playbook playbooks/backup-lxc.yml -e '{"backup_hosts":["grafana"]}'
        ansible-playbook playbooks/app-update.yml --limit grafana
      '''
    }
  }
}
```

Use an agent node that has the `jenkins_agent` key and L3 reachability to your management network.

## Safety notes

- Prefer `backup-lxc.yml` before `app-update.yml` / `apt-upgrade.yml` on important hosts.
- `apt-upgrade.yml` runs `dist-upgrade` — limit hosts deliberately.
- Do not point `app-update` at `jenkins_agent_vm` in a loop that breaks the agent mid-job without a second executor.
- Secrets (Vault/OpenBao tokens, ETAPI keys) stay out of git — inject via env / CI credentials.
