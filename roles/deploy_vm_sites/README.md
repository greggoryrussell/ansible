Deploy VM Sites
===============


About
-----

This role deploys sites to a VM for testing. Mainly to prototype and test deployments to a freshly provisioned Digital Ocean Ubuntu Dropl.

URLs for Testing
----------------

The testing VM has port 7575 forwarding to 80. So you'll need to hit :7575 on `vm.` subdomain. Like the following:

- [vm.example.com:7575](http://vm.example.com:7575)
- [vm.docs.example.com:7575](http://vm.docs.example.com:7575)
- [vm.blog.example.com:7575](http://vm.blog.example.com:7575)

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
