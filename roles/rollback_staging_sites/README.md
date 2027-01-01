Rollback Staging Sites
====================

Rollback all staging sites. Or, can rollback just 1 site, as long as you pass the JSON appropriately, see below.

Role Variables
--------------

The variable **domains:** is a nested dictionary of the domain names, plus the task file that will be imported for rollback. By default, there's default_rollback.yml. But, for a site like docs.example.com, it's built with Sphinxdoc, so it will generate the HTML files first, then sync them over.


Example
-------

Running the playbook without passing any variables will rollback all sites defined in **domains:**. 

```
ansible-playbook -i inventory.yml playbooks/rollback_staging_sites.yml
```

If you want to rollback one site at a time, you can specify them separately like so:

```
ansible-playbook -i inventory.yml playbooks/rollback_staging_sites.yml --extra-vars '{"domains": {"example.com": {"rollback": "default_rollback.yml"}}}'

ansible-playbook -i inventory.yml playbooks/rollback_staging_sites.yml --extra-vars '{"domains": {"docs.example.com": {"rollback": "rollback_sphinx.yml"}}}'

ansible-playbook -i inventory.yml playbooks/rollback_staging_sites.yml --extra-vars '{"domains": {"blog.example.com": {"deployment": "deploy_flask_and_gunicorn.yml"}}}'
```

License
-------

BSD

Author Information
------------------

Author name

- Email: author@example.tld
- Website: https://example.com