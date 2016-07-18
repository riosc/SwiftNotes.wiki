# Rules
1. Always add **documentation** to functions, specially the generic ones.
2. **Types** always start with **UpperCaseLetters**. **Functions** and **variables** names **lowerCaseLetters**
3. **Use Type inference**. Explicit but obvious types get in the way of readability.
4. **Don't use type inference** in case of **ambiguity** or when defining contracts(which is why, for example  functions haven an explicits return type).
5. **Defaults to structs** unless you actually need a class only feature or reference semantics.
6. Mark **classes** as **final** unless you've explicitly designed them to be inheritable.
7. Use the trailing closure Syntax, except when that closure is immediately followed by another opening brace.
8. Use guard to exit functions early.
9. **Eschew force-unwraps** and implicitly unwrap optionals. They are occasional useful, but needing them constantly is usually a sign something is wrong.
10.  **Don't repeat your self**. I you find you have written a very similar piece of code more than a couple of times, extract it into a function. Consider making that function protocol extension.
11. **Favor `map` and `reduce`**. But don't force it: user a `for` loop when it makes sense. The purpose of higher order functions is to make code more readable. An obfuscated use of `reduce` when a simple `for` loop would be clearer defeats this purpose.
12. Favor immutability: default to let unless you know you need mutation. But use mutation when it makes the code clearer or more efficient. Wrap that mutation in a function to isolate unexpected side effects.
13 **Swift Generics tent to lead to very long function signatures**. Unfortunately, we have yet settle on a good way of breaking up long function declarations into multiple lines. 