Setup Metrics VM
================

This role installs the following on an Ubuntu VM:

1. Grafana
2. Loki
3. Prometheus
4. Promtail

The goal is to setup binaries of the above onto the host VM, if they're not already installed. Then it will update the configurations based on the changes in the role. This includes data sources, plugins and dashboards for Grafana. The VM Should have a desktop so I can hit Grafana on Localhost.

This will allow me to prototype dashboards, metric and log experiments in Grafana.


Requirements
------------

I am testing Grafana with an Ubuntu Mate VM. Grafana port forwarded to host on 30080. And SSH to 30022.

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
