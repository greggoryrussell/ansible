Rollback Sites
==============

Tears down vhosts, docroots, and Gunicorn units created by `deploy_sites`
for a given `tier`.

```bash
ansible-playbook -i inventory/bootstrap-example.yaml \
  playbooks/bootstrap/rollback_sites.yml -e tier=stage
```

Use the same `domains` map (and `tier`) you deployed with.

License
-------

BSD
