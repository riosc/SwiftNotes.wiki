# Content
* [1. Sequence](#array)
* [2. Common Functions](#common_functions)
  * [2.1. FindElem(Custom)](#find_elem)
  * [2.2. Filter](#filter)
  * [2.3. allMatch(Custom)](#all_match)

## <a name="sequence"></a>1. Sequence

## <a name="common_functions"></a>2. Common Functions
### <a name="find_elem"></a>2.1 FindElem(Custom)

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

### <a name="filter"></a>2.2 Filter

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


### <a name="all_match"></a>2.3 allMatch(Custom)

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