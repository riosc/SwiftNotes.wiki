# Content
* [1. Array](#array)
* [2. Common Functions](#common_functions)
    * [2.1. Map](#map)
    * [2.2. FlatMap](#flat_map)
    * [2.3. Accumulate](#accumulate)
    * [2.4. Reduce](#reduce)

## <a name="array"></a>1 Array

## <a name="common_functions"></a>2 Common Functions

### <a name="map"></a>2.1 Map
Perform a transformation on every value in the array.

```swift
extension Array {
    func map<U>(transform: (Element) -> U) -> [U] {
        var result: [U] = []
        result.reserveCapacity(self.count)
        for x in self { result.append(transform(x)) }
        return result
    }
}
let squares = fibs.map {fib in fib*fib}
```

### <a name="flat_map"></a>2.2 FlatMap
Returns an array containing the concatenated results of calling the given transformation with each element of this sequence.

```swift
let array = [1,2,3,4,5]

let fm = array.flatMap { elem -> String? in
    return "\(elem)"
}
print(fm)
//["1", "2", "3", "4", "5"]

let fm2 = array.flatMap { elem -> [String] in
    return Array(repeating: "\(elem)", count: elem)
}
// ["1", "2", "2", "3", "3", "3", "4", "4", "4", "4", "5", "5", "5", "5", "5"]

print(fm2)

let fm3 = array.flatMap { elem -> Double? in
    return Double(elem)/2
}

print(fm3)
//[0.5, 1.0, 1.5, 2.0, 2.5]
```

### <a name="accumulate"></a>2.3 Accumulate

Combine elements into an array of running values (like `reduce`, but returning an array of each interim eleme)

```Swift
extension Array {        
    func accumulate<U>(initial: U, combine: (U, Element) -> U) -> [U] {
        var running = initial
        return self.map(transform: { next -> U in
            running = combine(running, next)
            return running
        })
    }
}

let accum = array.accumulate(initial: 0, combine: +)
print(accum)
//[1, 3, 6, 10, 15]
```
### <a name="reduce"></a>2.4 Reduce

Returns the result of combining the elements of the sequence using the given closure.

```Swift
extension Array {
    
    func reduce<U>(initial: U, combine: (U, Element) -> U) -> U {
        var result = initial
        for x in self {
            result = combine(result, x)
        }
        return result
    }
}

let reduced = array.reduce(initial: "2") { (str, num) -> String in
    return str+"\(num)"
}
let reduce2 = array.reduce(initial: 0, combine: +)
print(reduced)//212345
print(reduce2)//18
```


