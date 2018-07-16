# Content
* [1. Iterators](#iterators)
* [2. Examples](#examples)
  * [2.1 Constant Iterator](#constant_iterator)
  * [2.2 Fibonacci Iterator](#fibs_iterator)
* [3. Values and Reference Iterators](#values_reference_iterator)
* [4. Function based iterators and sequences](#function_based_iterators)

## <a name="iterators"></a>1 Iterators
* [Sequence](./_Sequence) create access to their elements by creating an iterator.
* The iterator produces values of the sequence one at a time and keeps track of its iterator state as it traverses through the sequence. 
* The only method declared in the [IteratorProtocol](https://developer.apple.com/documentation/swift/iteratorprotocol) is [next()](https://developer.apple.com/documentation/swift/iteratorprotocol/1641682-next).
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

## <a name="examples"></a>2. Examples
### <a name="constant_iterator"></a>2.1 Constant Iterator

```swift
struct ConstantIterator: IteratorProtocol {
    typealias Element = Int
    mutating func next() -> Int? {
        return 1
    }
}
```
### <a name="fibs_iterator"></a>2.2 Fibonacci Iterator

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
### <a name="spiral_iterator"></a>2.3 Spiral Iterator
[See Example](./_SpiralIteratorExample)


## <a name="values_reference_iterator"></a>3. Values and Reference Iterators
	
Most iterators in the standard library have values semantics.

### <a name="stride_to_iterator"></a>3.1 Value: [StrideToIterator](https://developer.apple.com/documentation/swift/stridetoiterator)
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

### <a name="any_iterator"></a>3.2 Reference: AnyIterator

* [AnyIterator](https://developer.apple.com/documentation/swift/anyiterator) is an iterator that wraps another iterator. It might be useful if you want to hide the concrete type of a complex iterator that would expose implementation details to a public API. 
	
* Iterators are usually not something you pass around in your code. You're much more likely to create one locally - sometimes explicit, but mostly implicitly through a `for` loop.
	
```swift
var i3 = AnyIterator(i1)
var i4 = i3

print(i3.next()) //Optional(8)
print(i4.next()) //Optional(10)
print(i3.next()) //Optional(12)
print(i3.next()) //Optional(14)
```

## <a name="function_based_iterators"></a>4. Function based iterators and sequences.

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
