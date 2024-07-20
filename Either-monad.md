## Either monad

Represents a value of one of two possible types (a disjoint union). Instances of Either are an instance of A or B which are typically represented as Left and Right where conventionally Left is the error or exceptional side and Right is the correct one.

Typically, `Either` is used to handle errors or exceptional cases in a way that avoids using exceptions.

An `Either` type is generally defined as

```java
public sealed interface Either<L, R> permits Left, Right

public record Left<L, R>(L value) implements Either<L, R> {

}

public record Right<L, R>(R value) implements Either<L, R> {

}
```

The main advantage of using `Either` is that it forces the programmer to handle both the success and error cases explicitly, which can lead to more robust and error-resistant code.

## The problem with exceptions

1. Methods that throw exceptions do not indicate this in their type signature especially when we are referring to RuntimeExceptions which makes it less clear in which cases the method/function can fail.
2. When the codebase is large and several people contribute to it, it is easy to forget to catch a specific exception of interest and this could result in a runtime error, application crash or unwanted state.
3. Chaining operations with exceptions often requires verbose try-catch blocks, making the code harder to read and maintain.
4. Exceptions can disrupt the normal control flow, making it harder to follow the logic of the program. This can lead to complex and hard-to-maintain code, especially in large codebases.
5. While exceptions carry the error information, they can be easily caught and rethrown at different layers of the codebase, potentially losing context and making difficult to find the source of the error.

## Advantages of using Either monad

1. The type signature of functions using Either explicitly shows that the function can return either a successful result or an error. This makes the function's behavior more predictable and understandable from its type alone. An added benefit is that there is no need to keep up to date `throws` in the type signature nor in the javadoc.
2. Using Either, the developer is forced to handle both success and error cases. 
3. `Either` works well with functional programming constructs like map, flatMap, and for-comprehensions (ideally native in the language). This allows for chaining of operations that may fail.
4. Values of `Either` are immutable, meaning they cannot be altered once created. This immutability simplifies reasoning about the code and helps avoid side effects.

## Use cases

TBD