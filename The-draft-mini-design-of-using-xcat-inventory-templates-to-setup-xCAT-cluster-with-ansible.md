# User case:
As a xCAT user, I want to setup a xCAT cluster rapidly. 

## The summary of the user case:
As a xCAT user, I have host1 and host2. I want to use ansible on host1 to setup host2 as xCAT MN cluster rapidly. My steps:
   1. Make sure ssh password-less between host1 and host2. 
   2. download xCAT ansible playbooks named `xcat-automation` on host1, manually add host2 in `xcat-automation/hosts` file. Customize other playbooks variables if needed, such as OS image ISO NFS server, software URL etc.
   3. run `ansible-playbook` command using main playbook under xcat-automation diretory to setup xCAT cluster, after the command is finished, xCAT cluster is ready on host2.

# Playbook workflow to setup a xCAT cluster:

   1. download xCAT from xcat.org, and install xCAT on target MN ------(Done)

   2. configure xCAT MN using xcat-inventory templates ------(#task55)
      * configure site object
      * configure passwd object
      * configure networks object
      * configure route object
      * configure policy object
      * import node object
      * import osimage object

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

   1. `xcat-automation` is the playbooks top directory name. It contains `hosts`, 7 yaml files and 3 directories (`group_vars`, `host_vars` and `roles`).
   2. `hosts` is inventory file for production servers.
   3. `fast_cluster.yaml` is the main playbook, it runs the whole cluster setup process:
      ```
      ansible-playbook -i hosts fast_cluster.yaml
      ```
      `fast_cluster.yaml` calls `install_xcat.yaml`, `configure_xcat.yaml`, `osimage.yaml` and `provision.yaml`. All the `install_xcat.yaml`, `configure_xcat.yaml`, `osimage.yaml` and `provison.yaml` can also run separately like:
      ```
      ansible-playbook -i hosts osimage.yaml
      ```
      * `install_xcat.yaml` is to install xCAT on MN
      * `configure_xcat.yaml` is to configure xCAT MN, using `xcat-inventory`
      * `osimage.yaml` is to generate osimage
      * `provison.yaml` is to configure DNS/DHCP, rinstall the nodes 
      * `xcat_inventory_template.yaml` is customized xcat-inventory template yaml file, it contains site,network,route,passwd and node object.
      * `switch_db.yaml` is to switch database to mysql or postgresql
   4. `group_vars` directory stores variables for particular groups
   5. `host_vars` directory stores variables for particular systems
   6. `roles` directory contains common and xcat directories. 
      * the common directory contains non-xcat function playbook.
      * the xcat directory contains xcat function playbook. 
         * `install.xcat` is to install xCAT using go-xcat.
         * `configure.xcat` is to configure xCAT MN using xcat-inventory templates
         * `nodes` is to manage node object:
           * `node.list|update|delete` is list|update|delete node definition using xcat-inventory
         * `osimage` is to manage osimage object
         * `database` is to switch db ( mysql, postgresql)
         * `provision` is to use `rinstall` or `nodeset,rsetboot,rpower` to invoke OS provision 
```
xcat-automation
├── hosts
├── fast_cluster.yaml
├── install_xcat.yaml
├── configure_xcat.yaml
├── osimage.yaml
├── provision.yaml
├── switch_db.yaml
│
├── xcat_data
│    └── xcat_inventory_template.yaml
│ 
├── group_vars
│    ├── group1
│    └── group2
│ 
├── host_vars
│   ├── hostname1
│   └── hostname2
│ 
└── roles
    ├── common   
    └── xcat
        ├── install.xcat
        ├── configure.xcat   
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