# The Design of Label Mechanism of Test Case

The Label of test case is used to filter case conveniently. 

## The Usage

The labels can be added into test case by below way:

```
start:test_case_name
description: The description of current case 
os:Linux
hcp:openbmc
label:label1,label2,label3,.....
.....
end
```

Suppose in future developer/FVT can filter expected case list by below way:

```
# xcattst -s (label1 and label2) or (label3 and label4) or (! label5)
```

## Label Mechanism

There are two primary dimensions of label, one is 

