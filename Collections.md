# Content
1. [Characteristics](#characteristics)
2. [Sequence](#sequence)
3. [Array](#array)

# <a name="characteristics"></a>Characteristics

* Swift arrays have value semantics, which means that they are never shared. When creating a new variable and assigning an existing array to it, a copy is made.

```Swift
let array = [1,2,3,4,5]
var y = x // y makes a copy of x
y.append(4)
```

* All collections types in the Swift Standard Library are implemented using a technique called copy-on-write, which makes sure the data is only copied when necessary.


# <a name="sequence"></a>Sequence
1. [FindElem(Custom)](#find_elem)
2. [Filter](#filter)
3. [allMatch(Custom)](#all_match)
### <a name="find_elem"></a>FindElem(Custom)

Return the first element that fits with match function.

```swift
extension Sequence {
    func findElem(match: (Element) -> Bool) -> Element? {
        var result: Element? = nil
        for elem in self where match(elem) { return elem }
        return nil
    }
}

let f = array.findElem {$0 == 5}
print(f!)

```

### <a name="filter"></a>Filter

Returns a new set containing the elements of the set that satisfy the given predicate.

```Swift
extension Sequence {
    func filter(includeElement: (Element) -> Bool) -> [Element] {
        var result: [Element] = []
        for elem in self where includeElement(elem) {
            result.append(elem)
        }
        return result
    }
}

let filtered = array.filter { $0%2 == 0 }
print(filtered)
//[2, 4]

```


### <a name="all_match"></a>allMatch(Custom)

Test if all elements in sequence satisfy the given predicate.

```Swift
extension Sequence {
    func allMatch(predicate: (Element) -> Bool) -> Bool {
        return !self.contains(where: { !predicate($0) })
    }
}

let matchAll = array.allMatch(predicate: { $0 > 0 })
print(matchAll)
```

# <a name="array"></a>Array
1. [Map](#map)
2. [FlatMap](#flat_mapp)
3. [Accumulate](#accumulate)
4. [Reduce](#reduce)

### <a name="map"></a>Map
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

### <a name="flat_map"></a>FlatMap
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

### <a name="accumulate"></a>Accumulate(Custom)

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
### <a name="reduce"></a>Reduce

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


