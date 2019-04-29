# Scale up based on xCAT in OpenShift cluster

This document based on all-in-one OpenShift cluster is ready.

## Background

Provide solution about how to run xCAT in OpenShift container to deploy other nodes and then add these nodes to OpenShift cluster.

## Run xCAT in OpenShift container

### Expose xCAT ports on host

xCAT need to use ``69``, ``3001``, ``3002`` and ``http`` port when deploying nodes, so need to expose them by configure ``iptables`` rules.
```
-A OS_FIREWALL_ALLOW -p udp -m state --state NEW -m udp --dport 69 -j ACCEPT
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 3001:3002 -j ACCEPT
```

For http port, the original is ``80`` and the ``80`` port is used by OpenShift. So need to plan a new one and expose it, for example ``8898``:
```
-A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 8898 -j ACCEPT
```

Restart ``NetworkManager`` to valid ``iptables`` configuration. (This will trigger all pods restarted)

### Pull xCAT docker image from docker Hub

* Change working project to planned by ``oc project <project_name>``

* Create service account to privilege for example: ``xcatadmin``

```
# oc create serviceaccount xcatadmin -n <project_name>
# oc adm policy add-scc-to-user privileged system:serviceaccount:<project_name>:xcatadmin
```

* Pull ``xcat/xcat2`` docker image by ``oc new-app xcat/xcat2``

* Modify xcat2 deploy configuration by ``oc edit dc/xcat2``

  * Add privileged, hostNetwork info
```
......
  spec:
    containers:
      securityContext:
        privileged: true
    hostNetwork: true
```

  * Add service account created just now
```
......
  spec:
    serviceAccount: xcatadmin
    serviceAccountName: xcatadmin
```