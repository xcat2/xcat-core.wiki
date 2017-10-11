The main purpose of these test cases is verify the changes made by pull request #4037 [1].

[1] https://github.com/xcat2/xcat-core/pull/4037

A handful of bogus xCAT node definitions will be created, and xCAT command `nodeset` will be run against these bogus node definitions. After the command was run, check the outputs and exit codes to see if the error handling worked fine.

Scenario 1
----
One node has no MAC address available in its node definition.

Scenario 2
----
One node has no `arch` attribute set in its node definition.

Scenario 3
----
One node has `serialport` set in its node definition but `serialspeed` is not set.

Scenario 4
----
