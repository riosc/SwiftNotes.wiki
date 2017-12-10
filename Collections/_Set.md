# Content
* [1. Set](#set)
* [2. Common Functions](#common_functions)
  * [Unique](#unique)
* [3. Set Types](#set_types)
  * [3.1 OptionSet](#optionset)
  * [3.2 IndexSet](#indexset)
  * [3.3 CharacterSet](#characterset)


## <a name="set"></a>1. Set
* Like `Dictionary`, `Set` is implemented with a has table and has similar performance characteristics and requirements. Testing a value for membership in the set is a constant-time operation, and set elements must be `Hashable`, just like `Dictionary` keys.
* Use a set instead of array when you need to test efficiently for membership and the order of the element isn't important, or when you need to ensure that a collection contains no duplicates. 
* Set conforms `SetAlgebra` that contains all common set operations of mathematical set.

## <a name="common_functions"></a>2. Common Functions
### <a name="unique"></a>2.1 Unique
```swift
extension Sequence where Element: Hashable {
    
    func unique() -> [Element] {
        var seenSet = Set<Element>()
        
        return self.filter { elem -> Bool in
            if seenSet.contains(elem) {
                return false
            } else {
                seenSet.insert(elem)
                return true
            }
        }
    }
}

print([1,2,3,4,1,4,5,6,7,5,6,7,8,9,10].unique()) // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```


## <a name="set_types"></a>3. Set Types

### <a name="optionset"></a>3.2 OptionSet

You use the OptionSet protocol to represent bitset types, where individual bits represent members of a set.

```swift
struct FilterOptions: OptionSet {
    let rawValue: Int
    
    static let date         = FilterOptions(rawValue: 1 << 0)
    static let genre        = FilterOptions(rawValue: 1 << 1)
    static let alphabetical = FilterOptions(rawValue: 1 << 2)
    static let relevance    = FilterOptions(rawValue: 1 << 3)
    static let price        = FilterOptions(rawValue: 1 << 4)
    
    static let `default`:FilterOptions = [.date, .alphabetical]
    
    static let all: FilterOptions = [.default, .genre, .relevance, price]
}


let currentFilter: FilterOptions = [.default]

if currentFilter.contains(.default) {
    print("Default filter")
} else {
    print("custom")
}
```

### <a name="indexset"></a>3.2 IndexSet
Represent a set of positives integer values using a list of ranges internally.

```swift
var selections = IndexSet()

selections.insert(integersIn: 1..<5)
selections.insert(integersIn: 50..<60)

let indices = selections.filter { $0 % 2 == 0 }
print(indices) // [2, 4, 50, 52, 54, 56, 58]
``` 

### <a name="characterset"></a>3.3 CharacterSet
CharacterSet represents a set of Unicode-compliant characters. See [Unicode](https://developer.apple.com/documentation/foundation/characterset), [Unicode.Scalar](https://developer.apple.com/documentation/swift/unicode.scalar), [String](https://developer.apple.com/documentation/swift/string)


```swift
CharacterSet.alphanumerics.contains(Unicode.Scalar(",")) // False
CharacterSet.alphanumerics.contains(Unicode.Scalar("3")) // True

let unicodeName: [Unicode.Scalar] = ["C","a", "r", "l", "o", "s"]
print(unicodeName)
``` 
