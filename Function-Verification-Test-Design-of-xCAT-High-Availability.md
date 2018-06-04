# Introduction

A new facility of implement xCAT high availability is introduced.

## The Existing Problem of xCAT high availability solution

* Complicated configuration procedure
* Documented poorly

# Test Strategy

## Function Verification Test

### Scenario One
*Build two xCAT management nodes to high availability from scratch*
```
              .____.
      __++----      `)
     (                )) _
    (                   ) `)
  :(   Backbone network   ))
   ((                     )))
    `.                   ))
     '--+              .:'----+    +----------+
        |`------.____.:'      |    | compute  |
      +-+        |            +----|node `baz'|
      |          +----+            |          |
      |               |            +----------+
+-----------+   +-----------+
|   xCAT    |   |   xCAT    |
|management |   |management |
|node `foo' |   |node `bar' |
+-----------+   +-----------+
      |               |
      |   .-------.   |
      |  (         )  |
      |  |`-------'|  |
      +--| Shared  |--+
         : storage :
          `-------'
```

### Scenario Two
*Switch an existing xCAT management node to high availability*