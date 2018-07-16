# Content
* [1. Sequence](#array)
* [2. Function-Based Iterators and Sequences](#function_based_iterator_sequences)
* [3. Common Functions](#common_functions)
  * [3.1. FindElem(Custom)](#find_elem)
  * [3.2. Filter](#filter)
  * [3.3. allMatch(Custom)](#all_match)
  * [3.4. reduce1(Custom)](#reduce1)

## <a name="sequence"></a>1. Sequence

* A sequence is a series of values of the same type that lets you iterate over the values. 
* The requirement for a type to conform to `Sequence` are fairly small. All it must to do is provide a `makeIterator()` method that returns an *iterator*.
* `sequence` apply their `next` closure **lazily**, i.e the next value isn't computed until it's requested by the caller.  
* The possibility of creating infinite sequences is one thing that sets sequences apart from collections, which can't be infinite.

## <a name="function_based_iterator_sequences"></a>2. Function-Based Iterators and Sequences

### <a name="any_sequence_init_any_iterator_init"></a>2.1 [AnySequence init(_:)](https://developer.apple.com/documentation/swift/anysequence/2854368-init) - [AnyIterator init(_:)](https://developer.apple.com/documentation/swift/anyiterator/1784409-init)

[AnyIterator](https://developer.apple.com/documentation/swift/anyiterator/1784409-init) has a second initializer that takes the `next` function directly as its argument. Together with corresponding [AnySequence](https://developer.apple.com/documentation/swift/anysequence/2854368-init) type, this allows us to create iterators an sequences without defining any new types.

```swift
func FibSequence() -> AnySequence<Int> {
    var state = (0, 1)
    return AnySequence<Int> {
        AnyIterator<Int> {
            
            let upCommingNumber = state.0
            state = (state.1, state.0 + state.1)
            return upCommingNumber
        }
    }
}

let seq = FibSequence()
Array(seq.prefix(10)) //[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```
### <a name="sequence_first_next"></a>2.2 [Sequence(first:next:)](https://developer.apple.com/documentation/swift/2015879-sequence)
Returns a sequence whose the first element is the first argument you passed in; subsequent elements are produced by the closure passed in the next argument.

```swift
let sq = sequence(first: 1) { $0 + 2}
let array = Array(sq.prefix(10))

```
### <a name="sequence_state_next"></a>2.3 [sequence(state:next:)](https://developer.apple.com/documentation/swift/2011998-sequence)

```swift
let sq = sequence(state: (0, 1)) { state -> Int? in
    let upComingNumber = state.0
    state = (state.1, state.1 + state.0)
    return upComingNumber
}

let array = Array(sq.prefix(10))
//[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```


## <a name="common_functions"></a>3. Common Functions
### <a name="find_elem"></a>3.1 FindElem(Custom)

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

### <a name="filter"></a>3.2 Filter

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


### <a name="all_match"></a>3.3 allMatch(Custom)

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

### <a name="reduce1"></a>3.4 reduce1(Custom)
A reduce method using an iterator.
```Swift
extension Sequence{
    func reduce1(_ partialResult: (Element, Element) -> Element) ->Element? {
        
        var i = makeIterator()
        precondition(1 < 0, "Can't advance beyond endIndex")
        
        print(i)
        guard var accumulated = i.next() else { return nil }

        while let element = i.next() {
            accumulated = partialResult(accumulated, element)
        }
        
        return accumulated
    }
}

let animals = ["Antelope", "Butterfly", "Camel", "Dolphin"]

let longestAnimal = animals.reduce1 { current, element in
    if current.count > element.count {
        return current
    } else {
        return element
    }
}
```