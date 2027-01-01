Deploy Production Sites
=======================


About
-----

After sufficent testing in Stage, it's time to deploy to production. a Digital Ocean VPS. 

This role deploys all production sites defined in `defaults/main.yml`. If you only want to deploy **one** site, or a specific number sites, you'll need to pass the appropriate JSON parameters to the playbook that starts the role in `playbooks/deploy_production_sites.yml`. See below.

Example Deployment
------------------

Running the playbook without passing any variables will deploy all sites defined in **domains:**. 

```
ansible-playbook -i inventory.yml playbooks/deploy_production_sites.yml
```

If you want to deploy one site at a time, you can specify them separately like so:

```
ansible-playbook -i inventory.yml playbooks/deploy_production_sites.yml --extra-vars '{"domains": {"example.com": {"deployment": "default_deploy.yml"}}}'

ansible-playbook -i inventory.yml playbooks/deploy_production_sites.yml --extra-vars '{"domains": {"docs.example.com": {"deployment": "deploy_sphinx.yml"}}}'

ansible-playbook -i inventory.yml playbooks/deploy_production_sites.yml --extra-vars '{"domains": {"blog.example.com": {"deployment": "deploy_flask_and_gunicorn.yml","gunicorn_port":5001,"app_name":"blog"}}}'
```


Rollbacks
---------

If you need to rollback production sites please see the role named `rollback_production_sites`.


Role Variables
--------------

The variable **domains:** is a nested dictionary of the domain names, plus the task file that will be imported for deployment. A typical NGINX site uses the `default_deploy.yml` playbook. But, for a site like docs.example.com, it's built with Sphinxdoc, so it will generate the HTML files first, then sync them over.



License
-------

BSD

Author Information
------------------

Author name

- Email: author@example.tld
- Website: https://example.com