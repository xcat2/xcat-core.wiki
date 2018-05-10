# Test Design of syncfiles

## Function Verification Test

### Scenario 0 - Basic function on Diskful compute node

* Create a simple `synclists` file with a handful of files listed in it
  + Run `updatenode -F`

### Scenario 1 - Basic function on Diskless compute node

* Create a simple `synclists` file with a handful of files listed in it
  + Run `updatenode -F`

### Scenario 2 - Basic function with xCAT service node involved

* Run Scenario 0 with xCAT service node involved
* Run Scenario 1 with xCAT service node involved
