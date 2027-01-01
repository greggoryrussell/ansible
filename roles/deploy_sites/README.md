Deploy Sites
============

Single role for multi-tier website deploys behind nginx.

Supports three content shapes per domain:

| `deployment` value | What it does |
|--------------------|--------------|
| `default_deploy.yml` | Static HTML + `_static` assets |
| `deploy_flask_and_gunicorn.yml` | Flask app + Gunicorn unit + reverse proxy |
| `deploy_sphinx.yml` | Build Sphinx docs and publish HTML |

## Tier

Set `tier` to choose path/vhost prefix (`prod`, `stage`, `vm`, or anything you like):

```yaml
- hosts: edge-vps
  roles:
    - role: deploy_sites
      vars:
        tier: prod
        website_git_version: main
```

Vhost pattern: `{{ tier }}.{{ domain }}` → e.g. `stage.blog.example.com`  
Docroot: `/var/www/{{ tier }}.{{ domain }}`

## Domains map

```yaml
domains:
  example.com:
    deployment: default_deploy.yml
  blog.example.com:
    deployment: deploy_flask_and_gunicorn.yml
    database: sqlite
    app_name: blog
    gunicorn_port: 5001
  docs.example.com:
    deployment: deploy_sphinx.yml
```

## Content fetch

| `site_fetch_mode` | Behavior |
|-------------------|----------|
| `git_on_target` (default) | `git clone` on the managed host from `website_repo` |
| `zip_from_controller` | Archive on controller, copy, extract (useful when target cannot reach the forge) |

Forge remote (Gitea / Forgejo / GitHub / GitLab / etc.):

```yaml
website_git_host: git.example.com
website_git_ns: websites
website_repo: "git@{{ website_git_host }}:{{ website_git_ns }}/{{ domain_name.key }}.git"
```

## Secrets

Do not commit deploy keys or app secrets. Optional OpenBao/Vault:

```yaml
# website_deploy_key_path: "kv/data/ansible/website_deploy_key:private_key"
```

```sh
export BAO_ADDR="https://secrets.example.com"
export VAULT_ADDR="$BAO_ADDR"
```

## Example playbooks

```bash
ansible-playbook -i inventory/bootstrap-example.yaml \
  playbooks/bootstrap/deploy_sites.yml -e tier=stage

ansible-playbook -i inventory/bootstrap-example.yaml \
  playbooks/bootstrap/deploy_sites.yml -e tier=prod -e website_git_version=main

ansible-playbook -i inventory/bootstrap-example.yaml \
  playbooks/bootstrap/deploy_sites.yml -e tier=vm -e site_fetch_mode=zip_from_controller
```

## Rollback

See role `rollback_sites` (same `tier` / `domains` contract).

License
-------

BSD
