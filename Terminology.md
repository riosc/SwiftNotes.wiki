### Values
Values are inmutable forever, it never changes. For example `1, true` are literal values, however values can be generate at runtime. Values don't have identity. A value that has references types in its properties makes shallow copies of them. 

### Variables
Variables are mutable.For example `var x = [1,2,3]`, where `x` holds a value.

### Constants Variables
Once a constant has been assigned a value, it can never be assign a new value. For example `let h = 3` where `h` is a constant.

### Struct and Enums
Are value types, so each time you assign a variable to another, you can think it is copying. Actually it might not copying, just is taking the same value than the another.

### Reference
Is a special kind of value. It is a value that points to a variable

### Reference Types
Classes are reference types, you can not hold the value of a class in a variable. Instead the variable holds a reference to that instance and you can access it via reference. Also has identity it means you can check if two variables are referring to same object using `===` and for equality using `==`. Two object with different identity can be equal 

**Structural equality:**  `==`
**Pointer Equality:** `===`

### Value Semantics
Types can be copies using deep copy. Example

1. Structs array
2. Final classes

### Functions
Functions are values held by reference, you can assign a function to a variable and call the function held in a variable. Functions that takes another functions as parameters or return function are referred to as **higher order functions**. 

**Function overriding:** A function is redefined

**Function overloading:** A function is redefined for specific type. Also via generics

**Free function:** Functions statically dispatched. It means we know at compile time which method is gonna be executed. Function overloaded are free functions. 

