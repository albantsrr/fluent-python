# 1.1 - Create a Card Deck with Pythonic Features

## Context

You are developing a card game application. A core component of this application is a standard 52-card deck. You need to represent this deck in a way that is easy to manipulate and integrates well with Python's built-in functionalities.

## Objective

To implement a custom class that behaves like a standard Python sequence, leveraging the Python Data Model.

## Requirements

1. Define a `Card` namedtuple to represent individual playing cards with `rank` and `suit`. Ranks should range from '2' to 'A' (Ace), and suits should be 'spades', 'hearts', 'diamonds', 'clubs'.
2. Create a `FrenchDeck` class that stores a list of `Card` objects.
3. The `FrenchDeck` must support the `len()` built-in function, returning the total number of cards in the deck.
4. The `FrenchDeck` must support item access using `[]` notation (e.g., `deck[0]`, `deck[-1]`), allowing both positive and negative indexing.
5. The `FrenchDeck` must automatically support slicing (e.g., `deck[::13]`).
6. The `FrenchDeck` must be iterable, allowing `for card in deck: ...` loops.
7. The `FrenchDeck` must work with `random.choice()` to pick a random card.
8. The `FrenchDeck` must work with the `in` operator to check if a card is present in the deck.

## Constraints

- Do not implement custom methods for iteration, random selection, or checking card presence. Rely solely on special methods to enable these behaviors through Python's built-in functions and operators.
- The `FrenchDeck` should be immutable from an external perspective; direct modification of cards within the deck is not required for this exercise.

## Expected output

A Python class `FrenchDeck` that can be instantiated and used as follows:

```python
deck = FrenchDeck()
print(len(deck))
print(deck[0])
print(deck[-1])
print(deck[:3])
print(random.choice(deck))
card = Card('Q', 'hearts')
print(card in deck)
```

## Hint

Focus on implementing `__len__` and `__getitem__` to achieve sequence-like behavior.

# 1.2 - Implement a 2D Vector Class with Operator Overloading

## Context

You are working on a physics simulation library where you need to represent two-dimensional vectors. These vectors should support common mathematical operations like addition and scalar multiplication, and have a clear string representation.

## Objective

To create a custom class that emulates numeric types by overloading arithmetic operators and providing a useful string representation.

## Requirements

1. Define a `Vector` class that takes two arguments, `x` and `y`, representing its coordinates.
2. Implement the `__repr__` special method so that the vector instances are represented unambiguously, like `Vector(3, 4)`. This representation should be suitable for debugging.
3. Implement the `__abs__` special method so that the `abs()` built-in function returns the magnitude of the vector (Euclidean norm). The magnitude should be calculated as `sqrt(x**2 + y**2)`.
4. Implement the `__add__` special method to support vector addition. Adding two `Vector` instances should result in a new `Vector` instance where corresponding components are summed (e.g., `Vector(x1, y1) + Vector(x2, y2) = Vector(x1+x2, y1+y2)`).
5. Implement the `__mul__` special method to support scalar multiplication. Multiplying a `Vector` instance by a number (integer or float) should produce a new `Vector` where both components are multiplied by the scalar (e.g., `Vector(x, y) * scalar = Vector(x*scalar, y*scalar)`).
6. Implement the `__bool__` special method. A `Vector` should evaluate to `False` in a boolean context if its magnitude is zero (i.e., `Vector(0, 0)`), and `True` otherwise.

## Constraints

- The arithmetic operations (`+`, `*`) should return new `Vector` instances and not modify the original operands.
- Only the `__repr__` method is required for string representation; `__str__` is not needed for this exercise.
- Do not implement `__rmul__` or other reversed operators for this exercise.

## Expected output

A `Vector` class that can be used as follows:

```python
v1 = Vector(2, 4)
v2 = Vector(2, 1)
print(v1)
print(abs(v1))
v3 = v1 + v2
print(v3)
v4 = v1 * 3
print(v4)
v5 = Vector(0, 0)
print(bool(v5))
print(bool(v1))
```

## Hint

Remember that `__repr__` should ideally return a string that could be used to recreate the object. For `__bool__`, consider using `abs()` internally.

# 1.3 - Understand Special Method Invocation

## Context

You are reviewing existing Python code and notice several direct calls to special methods (e.g., `my_object.__len__()`). You want to ensure the code follows best practices regarding the Python Data Model.

## Objective

To demonstrate the proper way to interact with special methods and understand when direct invocation is appropriate.

## Requirements

1. Create a simple class `MyContainer` that internally stores a list of items.
2. Implement the `__len__` special method for `MyContainer` to return the number of items.
3. Write a code snippet that correctly gets the length of an instance of `MyContainer` using the Pythonic way.
4. Write a code snippet that attempts to get the length by directly calling the special method, and explain why this is generally discouraged for user-defined types.
5. Discuss the primary exception where direct invocation of a special method is common and acceptable in user code, providing an example.

## Constraints

- The `MyContainer` class should be minimal, focusing only on the `__len__` method.
- The explanation should be based on the principles outlined in the chapter regarding how special methods are used by the interpreter.

## Expected output

A `MyContainer` class, code demonstrating `len(my_container)` and `my_container.__len__()`, and a brief explanation of why `len()` is preferred, along with an example of when direct special method invocation (`__init__`) is appropriate.

## Hint

Recall that the Python interpreter is the primary caller of most special methods, and built-in functions often provide additional services or optimizations.

```
solutions.md