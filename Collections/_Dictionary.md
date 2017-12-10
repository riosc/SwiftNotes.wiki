# Content
* [1. Dictionary](#dictionary)
* [2. Common Functions](#common_functions)

## <a name="dictionary"></a>1. Dictionary
* **Hashable requirement**
  * If you want to use your custom types as dictionary keys, you must add `Hashable` conformance manually. This requires an implementation of `hasValue` property and, because `Hashable` extends `Equatable`, an overload of the `==` operator function for your type. Your implementation must hold an important invariant: Two intances that are equal must have the same `hasValue`. The reverse isn't true. Two instances with the same `hasValue` don't necessary compare equally.
  * The potencial for duplicate has values means that `Dictionary` must be able to handle collisions. Nevertheless, a good has function should strive for minimal number of collisions in order to preserve the collection's performance characteristics.
  *   Other characteristics of a good has function it's fast. Keep in mind that that the hash function is computed everytime a key is inserted, removed or looked up. If your `hasValue` takes too much time, it might eat up any gains you got from O(1) complexity.
  *   Be extra careful when you use types that don't have value semantics (e.g mutable objects) as dictionary keys. If your mutate an object after you use it as a dictionary key in a way that changes its has value and/or equality, you'll not able to find it again in the dictionary. The dictionary now stores and object in wrong slot, effectively corrupting its internal state.

## <a name="common_functions"></a>2. Common Functions

### <a name="merge"></a>2.1 Merge

```Swift
//Dictionary merge
var setting: [String: Bool] = ["active": true]
let overridenSettings: [String: Bool] = ["active": false]
setting.merge(overridenSettings, uniquingKeysWith: { $1} )

print(setting) //["active": false]

// Example, frequency function
extension Sequence where Element: Hashable {
    var frequencies: [Element: Int] {
        let frequencyPairs = self.map { ($0, 1) }
        return Dictionary(frequencyPairs, uniquingKeysWith: +)
    }
}

let example = ["key1", "key2", "key1"]
print(example.frequencies) // ["key2": 1, "key1": 2]
```
