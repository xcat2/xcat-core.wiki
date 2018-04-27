# User case:
As a xCAT user, I can setup xCAT testing/production cluster rapidly with ansible, I can testing things in a testing environment, then rapidly setup production cluster.

## The summary of the user case:

As a xCAT user, I have ansible node host1, xCAT automation playbook and xcat-inventory data. I want to use ansible to setup host2 as xCAT MN cluster rapidly. My steps:
   1. Make sure ssh password-less between host1 and host2. 
   2. download xCAT ansible playbook `xcat-automation` on host1, run `ansible-playbook` command using main playbook under xcat-automation diretory to setup and configure xCAT cluster on host2. After the command is finished, xCAT cluster is ready on host2.

# Playbook workflow to setup a xCAT cluster:

   1. download xCAT from xcat.org, and install xCAT on target MN ------(Done)

   2. configure xCAT MN using xcat-inventory templates ------(#task55)
      * configure site object
      * configure passwd object
      * configure networks object
      * configure route object
      * configure policy object
      * import node object
      * import osimage object (pending)

   3. switch Database (Mysql or Postgresql) ------(Not Done) 

   4. OS image management ------(partially Done, osimage template is not ready in xcat-inventory )
   
   5. xCAT nodes management ------(Not Done)
      * node.list
      * node.delete
      * node.update

   6. xCAT network service management ------(Not Done)
      * DNS
      * DHCP

   7. invoke OS provision ------(Not Done)
      * rinstall/nodeset/rsetboot/rpower to invoke OS provision

# The structure of the playbooks design

   The playbook is named `xcat-automation`, its structure is at the end of this part. Here is the explanation of the structure.

   1. `xcat-automation` is the playbooks top directory name. It contains playbook entry files and 3 directories (`xcat-data`, `inventory` and `roles`).
   2. `inventory` stores inventory files for ansible
       * `production`: inventory file for production servers
       * `testing`: inventory file for testing environment
       * `hosts` is default inventory file for production servers.
       * `group_vars` directory stores variables for particular groups
       * `host_vars` directory stores variables for particular systems
   3. entry yaml files:
      * `fast_cluster.yaml` is the main playbook, it runs the whole cluster setup process as:
        ```
        ansible-playbook -i hosts fast_cluster.yaml
        ```
        `fast_cluster.yaml` calls other entry playbook files. All the other playbook files can also run separately like:
        ```
        ansible-playbook -i hosts osimage.yaml
        ```
      * `install_xcat.yaml` is to install xCAT and xcat-inventory on MN
      * `configure_xcat.yaml` is to configure xCAT MN, using `xcat-inventory`
      * `osimage.yaml` is to generate osimage
      * `provison.yaml` is to configure DNS/DHCP, rinstall the nodes 
      * `switch_db.yaml` is to switch database to mysql or postgresql
   6. `xcat-data` directory contains xcat-inventory data yaml/json which contains site,network,route,passwd and node object etc.
   7. `roles` directory contains common and xcat directories. 
      * the common directory contains non-xcat function playbook.
      * the xcat directory contains xcat function playbook. 
         * `install.xcat` is to install xCAT using go-xcat.
         * `configure.xcat` is to configure xCAT MN using xcat-inventory templates
         * `nodes` is to manage node object
         * `osimage` is to manage osimage object
         * `database` is to switch db ( mysql, postgresql)
         * `provision` is to use `rinstall` or `nodeset,rsetboot,rpower` to invoke OS provision 
```
xcat-automation
├── fast_cluster.yaml
├── install_xcat.yaml
├── configure_xcat.yaml
├── osimage.yaml
├── provision.yaml
├── switch_db.yaml
│ 
├── inventory
│   ├──production
│   │   ├── xcat_inventory_production_data.yaml
│   │   ├── hosts
│   │   ├── group_vars
│   │   │   ├── group1
│   │   │   └── group2
│   │   └── host_vars
│   │       ├── hostname1
│   │       └── hostname2
│   └──testing
│       ├── xcat_inventory_testing_data.yaml
│       ├── hosts
│       ├── group_vars
│       │   ├── group1
│       │   └── group2
│       └── host_vars
│          ├── hostname1
│          └── hostname2
│ 
└── roles
    ├── common   
    └── xcat
        ├── install.xcat
        │ 
        ├── configure.xcat 
        │   └── tasks
        │        ├── main.yaml
        │        ├── networks.yaml
        │        ├── passwd.yaml
        │        ├── site.yaml
        │        ├── node.yaml
        │        └── ... ...
        │    
        ├── network.service
        │   ├── DHCP
        │   └── DNS
        ├── nodes
        │   ├── node.list
        │   ├── node.update       
        │   └── node.delete
        ├── osimage
        │ 
        ├── database
        │       ├── mysql
        │       └── postgresql
        └── provision
```