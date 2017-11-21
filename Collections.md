# Collections
* Swift arrays have value semantics, which means that they are never shared. When creating a new variable and assigning an existing array to it, a copy is made.

```Swift
var x = [1,2,3]
var y = x // y makes a copy of x
y.append(4)
```

* All collections types in the Swift Standard Library are implemented using a technique called copy-on-write, which makes sure the data is only copied when necessary.
