Trilium Next
============

Reusable role to post automated reports to a Trilium Next instance via ETAPI,
with the API token retrieved from Vault-compatible secret storage (e.g. OpenBao).

Requirements
------------

Python packages (`hvac` + `pyhcl`) and a Vault/OpenBao CLI or reachable API.

Role Variables
--------------

| Variable | Purpose |
|----------|---------|
| `trilium_url` | Base URL of Trilium (no trailing path) |
| `trilium_secret_path` | hashi_vault lookup path for the ETAPI token |
| `trilium_homelab_parent_note_id` | Parent note id for created notes |
| `trilium_homelab_title` | Note title |
| `trilium_note_content` | Note body (required at runtime) |

Dependencies
------------

- Ansible Galaxy collection `community.hashi_vault`
- Environment suitable for the hashi_vault lookup, for example:

```sh
### Vault / OpenBao (example) ###
export BAO_ADDR="https://secrets.example.com"
export VAULT_ADDR="$BAO_ADDR"
export ANSIBLE_HASHI_VAULT_TOKEN_PATH="$HOME"
export ANSIBLE_HASHI_VAULT_TOKEN_FILE=".vault-token"
```

Example Playbook
----------------

```yaml
- name: Publish note to TriliumNext
  hosts: localhost
  connection: local
  gather_facts: false

  roles:
    - role: trilium_next
      vars:
        trilium_url: "https://trilium.example.com"
        trilium_secret_path: "kv/data/TriliumNext-ETAPI:Ansible"
        trilium_homelab_parent_note_id: "REPLACE_WITH_PARENT_NOTE_ID"
        trilium_homelab_title: "Automated report"
        trilium_note_content: |
          Status: SUCCESS
```

License
-------

BSD

Author Information
------------------

Portfolio / example role — configure secrets and endpoints locally; nothing
sensitive belongs in git.
