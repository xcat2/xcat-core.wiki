# Test Design of `gonconserver` redirect logs

**Test Scenario One**

* A standalone test node with `rsyslogd` listen on UDP 514 port.
* Another test node run `goconserver`. Configure `goconserver` log its log to remote `rsyslogd`. 

**Test Scenario Two**

* A standalone test node with `rsyslogd` listen on TCP 514 port.
* Another test node run `goconserver`. Configure `goconserver` log its log to remote `rsyslogd`. 
