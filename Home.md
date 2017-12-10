# About Swift
* Swift allows to write fast code that compiles directly to native binaries with performance similar to code written in c.
* Mapping a closure expression over an array compiles to same assembly code as looping over a continuos block of memory. However there things you need to know. For example, differences between dynamic and static method dispatch.
*  In swift you should build your software using a top-down design as well as a bottom-up design- changin the language to suit the problem.
*  Swift reference counter executes a class's `deinit` deterministically.
*  Swift tries to be as safe as practical, until you tell it not to be. There are number of unsafe options available for when you need them. But a great power comes a great undefined behaviour.
*  Swift is an optioned language.

## Terminololy
### Value Types
***

* **Value** is inmutable and forever - it never changes. For example: `1, true`. Those are example of literal, but values can also be generated at runtime.

* **Constant** is a constant variable. Once it has been assigned a value, it can be never assigned a new value.

* **struct** and **enum** are *value types*. When you assign one struct variable to another, the two variables will then contain the same value. You can think the content is being copied, but it's more accurate to say 	that one variable was changed to contain the same value as the other.

### Reference Types
***
* **Reference** is a special kind of value: a value that points to a variable. Because two references can refer to the same variable, this introduces the posibility of that variable getting mutated by two differents parts of the  program. 
* **Classes** are *reference types*
* **Reference types** has identity. You can check if two variables are referring to the exact same object, using `===`. You can check if they are equal, assuming `==` is implemented for the relevant type. Two objects with different identity can still be equal. *Value Types* don't hace identity. In programming language literature, `==` is called structural equality and `===` is called *pointer equality* or *reference equality*.
* **Shallow Copy** It will copy the reference, and not the value the reference points to.
* **Value Semantincs** are value type that performs a deep copy. Example: a swift array with *structs*.
* **Inmutable classes** they provide no methods for changing their internal state after they are created.
* **Final classes** are guaranteed not to be subclassed with added mutable state.

### Functions
***
* **Functions** are value types. Functions that take another functions as arguments (such as map) or return functions are referred to as higher-order functions.
* Closures can capture and store references to any constants and variables from the context in which they are defined. This is known as **closing over** those constants and variables. Functions are held by reference. This means assigning a function that has a state via close over variables to another variable does not copy that state, it shares it, similar to object references. What's more is that when two clousure close over the same local variable, they both share that variable, so they share state.
* **Curried functions** instead of taking multiple arguments, take some arguments and return another functions representing the partial application of the arguments.
* **Free Functions** that are not methods. Free functions and methods called on *structs* are ***statically dispached***. This means the function that will be called is known at compile time. This also means that the compiler might able to **inline** the function. i.e. not call the function at all, but instead replace it with code the function would execute. It can also discard or simplify code that it can prove at compile time wont'n actually run.
* Methods on classes or protocols are**dynamically dispached**. This means the compiler doesn't necessary know at compile time which function will run. This dynamic behaviour is done suing **vtable**(Similar to how Java and C++ dynamic dispatch works), or in the case of Objective C by using selectors and *objc_msgSend*.
* Subtyping and method **overriding** is one way of getting **polymorfic** behavior. A second way is function **overloading**, where the function is written multiple times for different types. A third way is via **generics**, where the function or method is written once to take any type that provides certains functions or methods, but the implementation of those functions can vary. Unlike method overriding, the results of function overloading and generics are known statically at compile time.
