# Bootstrap / provisioning playbooks

Example playbooks that install and configure services (Prometheus, Loki,
exporters, Grafana provisioning, Forgejo, multi-tier site deploys).

Day-2 operations (apt, app-update, backups) live in `playbooks/` at the repo root.

## Inventory

Use the example fragment:

```bash
ansible-playbook -i inventory/bootstrap-example.yaml playbooks/bootstrap/deploy_prometheus.yml
```

Or merge hosts/groups into your own inventory. Addresses are RFC 5737 placeholders.

## Secrets

Passwords and tokens are not stored in git. Prefer SSH keys, and OpenBao/Vault
lookups where roles document `*_path` variables (see role defaults).

```sh
export BAO_ADDR="https://secrets.example.com"
export VAULT_ADDR="$BAO_ADDR"
export ANSIBLE_HASHI_VAULT_TOKEN_FILE=".vault-token"
```

## Site deploys

Use the unified `deploy_sites` role (and `rollback_sites`) with `tier=prod|stage|vm`.
Example domains: `example.com`, `blog.example.com`, `docs.example.com`.
Point `website_git_host` at your Gitea / Forgejo / GitHub / GitLab / etc.

```bash
ansible-playbook -i inventory/bootstrap-example.yaml \
  playbooks/bootstrap/deploy_sites.yml -e tier=stage
```
