# Collection Protocols
## 1. Sequence
* A sequence is a series of values of the same type that lets you iterate over the values. 
* The requirement for a type to conform to `Sequence` are fairly small. All it must to do is provide a `makeIterator()` method that returns an *iterator*.

#### Example adding method to sequence
```swift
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

### 1.1 Iterators
* ***Sequences*** create access to their elements by creating an iterator.
* The iterator produces values of the sequence one at a time and keeps track of its iterator state as it traverses through the sequence. 
* The only method declared in the `IteratorProtocol` is `next()`.

	``` swift
	public protocol IteratorProtocol {
	    associatedtype Element
	    public mutating func next() -> Self.Element?
	}
	```
* The associated `Element` type specifies the type of the values the iterator produces.
* The Iterator also defines its sequence's element type.
* 
	```swift
	public protocol Sequence {
	    associatedtype Element where Self.Element == Self.Iterator.Element
	}
	```
* You only have to care about iterators when you implement one for a custom sequence type. Other than use a `for` loop.
* What compiler does under hood for `for` loop is to creates a fresh iterator for the sequence and calls *next* on that iterator repeadtedly, until `nil` is returned.   
*   
	```swift
	let str = "Hola"
	var it = result.makeIterator()
	while let elem = it.next() {
	    print(elem)
	}
//H
//o
//l
//a
	```
* **Example 1:** Constant Iterator

	```swift
	struct ConstantIterator: IteratorProtocol {
	    typealias Element = Int
	    mutating func next() -> Int? {
	        return 1
	    }
	}
	```
* **Example 2:** FibsIterator

	```swift
	struct FibsIterator: IteratorProtocol {
	    var state = (0, 1)
	    mutating func next() -> Int? {
	        var result = state.0
	        state = (state.1, state.0 + state.1)
	        return result
	    }
	}
	
	var iterator = FibsIterator()
	while let num = iterator.next() {
	    print(num)
	}
	```
	
### 1.1 Values and Reference Iterators.
Most iterators in the standard library have values semantics.

* **Value: StrideToIterator**

	```swift
	var i1 = stride(from:0, to: 45, by: 2).makeIterator()
	
	print(i1.next()) //Optional(0)
	print(i1.next()) //Optional(2)
	
	var i2 = i1
	
	print(i1.next()) //Optional(4)
	print(i1.next()) //Optional(6)
	
	print(i2.next()) //Optional(4)
	print(i2.next()) //Optional(6)
	```
* **Reference: AnyIterator**
	`AnyIterator` is an iterator that wraps another iterator. It might be useful if you want to hide the concrete type of a complex iterator that would expose implementation details to a public API. 
	
	Iterators are usually not something you pass around in your code. You're much more likely to create one locally - sometimes explicit, but mostly implicitly through a `for` loop.
	
	```swift
	var i3 = AnyIterator(i1)
	var i4 = i3
	
	print(i3.next()) //Optional(8)
	print(i4.next()) //Optional(10)
	print(i3.next()) //Optional(12)
	print(i3.next()) //Optional(14)
	```

### 1.2 Function based iterators and sequences.

