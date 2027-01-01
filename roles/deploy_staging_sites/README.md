Deploy Staging Sites
====================


About
-----

After doing enough development work in Docker / Docker Compose, I typically merge the changes to the `stage` branch and deploy them on my Raspberry Pi to see if I still get the same results on an external host. 

This role deploys all staging sites defined in `defaults/main.yml`. If you only want to deploy **one** site, or a specific number sites, you'll need to pass the appropriate JSON parameters to the playbook that starts the role in `playbooks/deploy_staging_sites.yml`. See below.

Example Deployment
------------------

Running the playbook without passing any variables will deploy all sites defined in **domains:**. 

```
ansible-playbook -i inventory.yml playbooks/deploy_staging_sites.yml
```

If you want to deploy one site at a time, you can specify them separately like so:

```
ansible-playbook -i inventory.yml playbooks/deploy_staging_sites.yml --extra-vars '{"domains": {"example.com": {"deployment": "default_deploy.yml"}}}'

ansible-playbook -i inventory.yml playbooks/deploy_staging_sites.yml --extra-vars '{"domains": {"docs.example.com": {"deployment": "deploy_sphinx.yml"}}}'

ansible-playbook -i inventory.yml playbooks/deploy_staging_sites.yml --extra-vars '{"domains": {"blog.example.com": {"deployment": "deploy_flask_and_gunicorn.yml","gunicorn_port":5001,"app_name":"blog"}}}'
```


Rollbacks
---------

If you need to rollback staging sites please see the role named `rollback_staging_sites`.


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