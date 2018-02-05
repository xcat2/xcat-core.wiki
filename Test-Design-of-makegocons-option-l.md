# Test design for `makegocons -l`

**Scenario One**

On a regular xCAT management node with 20+ computer nodes. The user interface should list current state of all the console connections.

**Scenario Two**

List details status of one of the specified console connection

**Scenario Three**

Broken a console connection intentionally, and rerun *Scenario One* and *Scenario Two*

**Scenario Four**

Shutdown `goconserver` and rerun *Scenario One* and *Scenario Two*

**Scenario Five**