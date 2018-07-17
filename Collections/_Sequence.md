# Content
* [1. Sequence](#array)
* [2. Function-Based Iterators and Sequences](#function_based_iterator_sequences)
* [3. Unstable Sequences](#unstable_sequences)
* [4. Relationship between sequences and iterators](#relationship_sequences_iterators)
* [4. Common Functions](#common_functions)
  * [4.1. FindElem(Custom)](#find_elem)
  * [4.2. Filter](#filter)
  * [4.3. allMatch(Custom)](#all_match)
  * [4.4. reduce1(Custom)](#reduce1)


## <a name="sequence"></a>1. Sequence

* A sequence is a series of values of the same type that lets you iterate over the values. 
* The requirement for a type to conform to `Sequence` are fairly small. All it must to do is provide a `makeIterator()` method that returns an *iterator*.
* [sequence](#sequence_first_next) apply their `next` closure **lazily**, i.e the next value isn't computed until it's requested by the caller.  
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

## <a name="unstable_sequences"></a>3. Unstable Sequences
* [Sequences](https://developer.apple.com/documentation/swift/sequence) aren't limited to classic collection data structures, such as array or list. Network streams, files on disk, streams of UI events, and many other kind of data can be all modeled as sequences. But not all of these behave like an array when you iterate over the elements more than once.

* While the [Fibonacci Sequence](#sequence_state_next) isn't affected by the traversal of its elements (and subsequent traversal starts again at zero), a sequence that represents a stream of network packets is consumed by the traversal. it won't produce the same values again if you do another iteration. Both are valid sequences, though, so the [documentation](https://developer.apple.com/documentation/swift/sequence) is very clear that [Sequence](https://developer.apple.com/documentation/swift/sequence) makes no guarantee about multiple traversals.
* 
	```swift
	var state = (0, 1)
	let unstableFibs = AnySequence {
	    return AnyIterator <Int>{
	            let upComingNumber = state.0
	            state = (state.1, state.1 + state.0)
	            return upComingNumber
	    }
	}
	
	Array(unstableFibs.prefix(10)) 
	//[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
	Array(unstableFibs.prefix(10)) 
	//Returns different elements, so it is unstable/consumed sequence
	//[55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181]
	```
* A conforming sequence that is not a collection is allowed to produce an arbitrary sequence of elements in the second `for-in` loop.
* The [enumarated](https://developer.apple.com/documentation/swift/sequence/1641222-enumerated) method wraps a sequence in a new sequence that produces pair of the original sequences's elements and incrementing numbers at starting at zero. The consumption of the base sequence only happens when you move through the enumerated sequence using its iterator, and not when it's created. [enumarated](https://developer.apple.com/documentation/swift/sequence/1641222-enumerated) not avoid the sequence consumtion.

	```swift
	let enumeratedFibs = unstableFibs.enumerated()
	Array(enumeratedFibs.prefix(3))
	//[(offset 0, element 0), (offset 1, element 1), (offset 2, element 1)]
	Array(enumeratedFibs.prefix(3))
	//[(offset 0, element 2), (offset 1, element 3), (offset 2, element 5)]
	```
* As an author of a [Sequences](https://developer.apple.com/documentation/swift/sequence) extension, you don't need take into account whether or not the sequence is destructively consumed by iteration. But as a caller of a method on a sequence type, you should keep it in mind.
* A certain sign that a sequence is stable is if it also conforms to [Collection](https://developer.apple.com/documentation/swift/collection) because this protocol makes this guarantee. The reverse isn't true.

## <a name="relationship_sequences_iterators"></a>4. Relationship between sequences and iterators.
* Sequences and iterators are so similir that may wonder why these need to be separate types at all. This is due to Stable Sequences, like arrays or [Fibonacci Sequence](#sequence_state_next), must not be mutated by a `for` loop. They require separate traversal state, and that's what's iterator provides (along with traversal logic but that might as well live in the sequence). The porpuse of the [makeIterator](https://developer.apple.com/documentation/swift/sequence/2885155-makeiterator) is to create this traversal state.
* You can turn every iterator in a sequence simply by declaring conformance; [Sequence](https://developer.apple.com/documentation/swift/sequence) comes with a default implementation for [makeIterator](https://developer.apple.com/documentation/swift/sequence/2885155-makeiterator) that returns `Self` if the conforming type is an iterator. However [IteratorProtocol](https://developer.apple.com/documentation/swift/iteratorprotocol) actually would inherit from [Sequence](https://developer.apple.com/documentation/swift/sequence) if weren't for language limitations (lack of support for recursive associated type constraints).

	```swift
	struct ConstantIterator: IteratorProtocol, Sequence{
	    var state = (0, 1)
	    
	    mutating func next() -> Int? {
	        let upComingNumber = state.0
	        state = (state.1, state.1 + state.0)
	        return upComingNumber
	    }
	}
	
	let sq = ConstantIterator()
	Array(sq.prefix(5))	
	 ```


## <a name="common_functions"></a>4. Common Functions
### <a name="find_elem"></a>4.1 FindElem(Custom)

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

### <a name="filter"></a>4.2 Filter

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


### <a name="all_match"></a>4.3 allMatch(Custom)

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

### <a name="reduce1"></a>4.4 reduce1(Custom)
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