# General

Use `config-hamn` and `failover-xcatmn` to automate most functions in user case.
 
**config-hamn**: 
We have xcat-automation using ansible to install xCAT now.  In setup and configure HA mn part, add config-hamn script to fill in the gaps,  the config-hamn can run standalone, and xcat-automation can integrate it easily. In the future, we can use xcat-automation to setup and configure HA MN nodes.

**failover-xcatmn**: realize activate|deactivate HA MN.

## User interface:
   1. `config-hamn -p <shared-data directory path> -i <nic> -v <virtual ip> [-m <netmask>]`
  
   2. activate MN:
      `failover-xcatmn -a|--activate -p <shared-data directory path> -i <nic> -v <virtual ip> [-m <netmask>]` 

   3. deactivate MN:
      `failover-xcatmn -d|--deactivate -i <nic> -v <virtual ip>`

## Workflow:
1. `config-hamn` setup and configure HA mn work flow:  
   1.  check virtual ip, make sure virtual ip is not used (ping), or else, exit with error message
   2. add virtual ip into its nic
   3. set hostname for virtual ip
   4. check share data directory : size, pemission
   5. create symbolic link to share data directories
   6. install xCAT  
   7. check if the site table master and nameservers and network tftpserver attribute are the Virtual ip, if not, correct them 
   8. switch DB to target type if needed
   9. add the mn into policy table
   10. failover-xcatmn deactivate this MN node

2. failover-xcatmn -a|--activate
   1. check virtual ip, make sure virtual ip is not used (ping), or else, exit
   2. add virtual ip into its nic
   3. set hostname to virtual ip 
   4. check if current DB type is matched, if not, exit and clean up env
   5. make symbolic link to share data directories, for example:
      ```
      /install -> /HA-data/install
      /etc/xcat ->/HA-data/etc/xcat
      /root/.xcat -> /HA-data/root/.xcat
      /var/lib/pgsql -> /HA-data/var/lib/pgsql
      /tftpboot -> /HA-data/tftpboot
      ```
   6. start/re-configure all related services as followings:
      a. database (mysql/postgresql/sqlite type)
      b. xcatd
      c. named service (makedns -n)
      d. DHCP service (makedhcp -n, makedhcp -a)
      e. Console Server
      f. ... ...

3. failover-xcatmn -d|--deactivate
   1. make sure all related services as followings are down, make sure all related services are configured stop from starting on reboot
      a. console service
      b. DHCP service
      c. named service
      d. xcatd
      e. database (mysql/postgresql/sqlite type)
   2. umount/un-link shared data directories on host1
   3. change hostname if needed
   4. remove virtual IP

## Function modules

**config_vip**:

  1. check if vip is used or not
  2. configure virtual ip as non-persistent alias IP address
  3. add the alias ip address into the /etc/resolv.conf as the nameserver


**change_hostname**: 
  1. change the hostname resolution order to be using /etc/hosts before using name server
  2. change hostname to the hostname that resolves to the specific ip address
  3. add the specific ip address and its hostname into /etc/hosts

**unconfig_vip**: remove virtual ip, call change_hostname to original hostname

**check_xcat_attribute**: check attribute value is the virtual ip (master and nameservers in site table, tftpserver in networks table)

**run_service**: start|stop service, if success, return [Passed], or else , retry,  after retry 5 times and get failed , return [Failed] 

**config_shared_data**: 
  1. check if xcat data is in shared data directory or not,
     if not:
        1. check shared data directory permission
        2. check shared data size
        3. create xcat data structure in shared data directory                                      
  2. create symbolic link to share data directories
                                                     
**unconfig_shared_data**: unlink shared data directories

**clean_up_env**: if some service is failed, call unconfig_vip, call change_hostname, to restore original hostname


                           
                           