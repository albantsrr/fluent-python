# 1.1 - Create a Card Deck with Pythonic Features

## Solution

```python
import collections
import random

Card = collections.namedtuple('Card', ['rank', 'suit'])

class FrenchDeck:
    ranks = [str(n) for n in range(2, 11)] + list('JQKA')
    suits = 'spades hearts diamonds clubs'.split()

    def __init__(self):
        self._cards = [Card(rank, suit) for suit in self.suits
                                        for rank in self.ranks]

    def __len__(self):
        return len(self._cards)

    def __getitem__(self, position):
        return self._cards[position]

# Test cases
deck = FrenchDeck()
print(f"Deck length: {len(deck)}")
print(f"First card: {deck[0]}")
print(f"Last card: {deck[-1]}")
print(f"Top three cards: {deck[:3]}")
print(f"Random card: {random.choice(deck)}")

card_to_find = Card('Q', 'hearts')
print(f"Is {card_to_find} in deck? {card_to_find in deck}")

card_not_in_deck = Card('J', 'stars')
print(f"Is {card_not_in_deck} in deck? {card_not_in_deck in deck}")

print("Iterating through a slice (Aces):")
for card in deck[12::13]:
    print(card)

print("Iterating through the whole deck (first 5 cards):")
for i, card in enumerate(deck):
    if i >= 5:
        break
    print(card)
```

## Explanation

The `FrenchDeck` class leverages the Python Data Model by implementing the `__len__` and `__getitem__` special methods.
`__len__` allows the `len()` built-in function to work directly on `FrenchDeck` instances, returning the size of the internal `_cards` list.
`__getitem__` enables the `[]` operator for item access and slicing. By delegating to the `_cards` list's `__getitem__`, the `FrenchDeck` automatically gains support for positive and negative indexing, as well as complex slicing operations.
The presence of `__getitem__` also makes the `FrenchDeck` iterable, meaning it works seamlessly with `for` loops, `random.choice()`, and the `in` operator (which performs a sequential scan if `__contains__` is not explicitly implemented). The `collections.namedtuple` provides a lightweight way to create `Card` objects, which are essentially immutable data bundles.

## Common mistakes

- Forgetting to delegate the actual work of `__len__` and `__getitem__` to the internal list, leading to reimplementing basic list behaviors.
- Not understanding that implementing `__getitem__` automatically confers iterability and slicing capabilities, and thus writing redundant methods.
- Incorrectly defining `ranks` or `suits`, leading to an incomplete or malformed deck.

## Professional perspective

From a professional perspective, this design exemplifies "composition over inheritance" and "Pythonic" code. Instead of inheriting from `list` (which would expose too much internal state and methods not relevant to a deck), `FrenchDeck` *contains* a list and delegates sequence behavior to it. This makes the code readable and maintainable because users interact with the deck using standard Python constructs (`len()`, `[]`, `for`, `in`), rather than custom methods. It also promotes reusability, as the `FrenchDeck` instantly integrates with standard library functions like `random.choice()` and `sorted()`. The use of `namedtuple` for `Card` is a good choice for simple, immutable data structures, improving readability compared to plain tuples or custom classes with only `__init__`.

# 1.2 - Implement a 2D Vector Class with Operator Overloading

## Solution

```python
import math

class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        # Using !r to get the standard representation of x and y,
        # which is good practice for __repr__
        return f'Vector({self.x!r}, {self.y!r})'

    def __abs__(self):
        return math.hypot(self.x, self.y) # Equivalent to sqrt(x**2 + y**2)

    def __add__(self, other):
        x = self.x + other.x
        y = self.y + other.y
        return Vector(x, y)

    def __mul__(self, scalar):
        # We assume scalar is a number
        return Vector(self.x * scalar, self.y * scalar)

    def __bool__(self):
        # A vector is truthy if its magnitude is not zero
        return bool(abs(self)) # Explicitly convert to bool

# Test cases
v1 = Vector(2, 4)
v2 = Vector(2, 1)

print(f"v1: {v1}")
print(f"Magnitude of v1: {abs(v1)}")

v3 = v1 + v2
print(f"v1 + v2: {v3}")

v4 = v1 * 3
print(f"v1 * 3: {v4}")

v5 = Vector(0, 0)
print(f"Is v5 truthy? {bool(v5)}")

v6 = Vector(1, 0)
print(f"Is v6 truthy? {bool(v6)}")
```

## Explanation

The `Vector` class demonstrates operator overloading by implementing several special methods:
- `__repr__`: Provides an unambiguous string representation, useful for debugging and inspection, showing how to recreate the object. The `!r` conversion flag in the f-string ensures that `self.x` and `self.y` are represented using their `repr()` form, which is crucial for distinguishing `Vector(1, 2)` from `Vector('1', '2')`.
- `__abs__`: Allows the `abs()` built-in function to return the vector's magnitude. `math.hypot` is used for efficient and accurate calculation of the Euclidean norm.
- `__add__`: Overloads the `+` operator for vector addition, creating a new `Vector` instance without modifying the operands.
- `__mul__`: Overloads the `*` operator for scalar multiplication, also returning a new `Vector`.
- `__bool__`: Determines the truthiness of a `Vector` instance. It returns `False` if the vector's magnitude is zero, otherwise `True`. This makes `Vector` instances behave consistently in boolean contexts (e.g., `if v:`).

## Common mistakes

- Modifying `self` or `other` within `__add__` or `__mul__` instead of returning a new `Vector`. Infix operators are expected to create new objects.
- Forgetting `!r` in `__repr__` for attribute representation, which can lead to misleading output if attributes could be of different types (e.g., numbers vs. strings).
- Not explicitly converting the result of `abs(self)` to `bool` in `__bool__`, as `__bool__` must return `True` or `False`.
- Incorrectly calculating the magnitude in `__abs__`.

## Professional perspective

This implementation follows the principle that operator overloading should mimic the behavior of built-in types. Arithmetic operators like `+` and `*` are expected to be pure functions that return new objects without side effects on their operands, which enhances predictability and avoids subtle bugs. The choice of `__repr__` for debugging output is standard, allowing developers to easily inspect vector states. The `__bool__` implementation makes the `Vector` class intuitively usable in conditional logic, aligning with Python's truthiness rules. For a real-world library, one would also implement `__rmul__` for commutative scalar multiplication (`scalar * vector`) and potentially `__str__` for a user-friendly display, and consider immutability for `Vector` instances to ensure predictable behavior. Comprehensive unit tests for all overloaded operators would be crucial.

# 1.3 - Understand Special Method Invocation

## Solution

```python
class MyContainer:
    def __init__(self, items):
        self._items = list(items)

    def __len__(self):
        print(">>> __len__ method called by interpreter")
        return len(self._items)

# 1. Correctly getting the length (Pythonic way)
my_list = [1, 2, 3, 4, 5]
my_container_instance = MyContainer(my_list)

print("--- Using len() built-in function ---")
length = len(my_container_instance)
print(f"Length of my_container_instance: {length}")

# 2. Attempting direct special method invocation (discouraged)
print("\n--- Directly calling __len__() ---")
try:
    length_direct = my_container_instance.__len__()
    print(f"Length via direct call: {length_direct}")
    print("Directly calling __len__() works, but is generally discouraged.")
except AttributeError as e:
    print(f"Error: {e}")

# Explanation for discouragement:
print("\nExplanation:")
print("For user-defined classes, Python's len() built-in function calls the __len__ special method.")
print("It's preferred to use len(obj) because it's idiomatic, more readable, and for built-in types (like lists, strings),")
print("len() is often optimized by the CPython interpreter to directly read a size field, making it much faster than a method call.")
print("While direct calls like obj.__len__() work, they bypass potential optimizations and are less 'Pythonic'.")
print("The special methods are primarily intended for the interpreter to call, not for direct user invocation.")

# 3. Primary exception for direct invocation: __init__
print("\n--- Exception: Direct __init__ invocation ---")
class ChildContainer(MyContainer):
    def __init__(self, items, extra_info):
        # Direct call to superclass's __init__ is common and necessary
        super().__init__(items)
        self.extra_info = extra_info
        print(">>> ChildContainer __init__ called")

child_instance = ChildContainer([6, 7], "Some additional data")
print(f"ChildContainer items length: {len(child_instance)}")
print(f"ChildContainer extra info: {child_instance.extra_info}")
print("Direct invocation of __init__ (via super().__init__()) is a common and acceptable use case in user code,")
print("specifically when initializing a superclass from a subclass's __init__ method.")
```

## Explanation

The `MyContainer` class, by implementing `__len__`, signals to the Python interpreter that it can respond to the `len()` built-in function. When `len(my_container_instance)` is called, the interpreter looks for and invokes `my_container_instance.__len__()`. This is the Pythonic way to get the length.

Directly calling `my_container_instance.__len__()` also works because `__len__` is just a regular method on the object. However, it is generally discouraged for several reasons:
1.  **Readability and Idiomatic Python:** `len(obj)` is the standard, more readable way to express "get the length" in Python.
2.  **Interpreter Optimizations:** For built-in types (like `list`, `str`), `len()` is highly optimized by the CPython interpreter. It doesn't actually call a method but directly reads a size field from the underlying C structure, which is much faster. Direct method calls bypass these optimizations.
3.  **Consistency:** Using the built-in function ensures consistency across all types that support the "sized" protocol.

The primary exception where direct invocation of a special method is common and acceptable in user code is `__init__`. When a subclass defines its own `__init__` method, it often needs to call the `__init__` method of its superclass to ensure proper initialization of the inherited parts. This is typically done using `super().__init__(...)`.

## Common mistakes

- Directly calling special methods like `obj.__iter__()` or `obj.__str__()` instead of using `iter(obj)` or `str(obj)`.
- Not understanding that `len()` works differently for built-in types versus user-defined types (direct field read vs. method call).
- Forgetting to call the superclass's `__init__` in a subclass, which can lead to uninitialized attributes.

## Professional perspective

An experienced engineer understands that special methods define the "protocol" or "interface" of an object within the Python Data Model. They are primarily hooks for the interpreter and built-in functions/operators. Therefore, the best practice is to interact with these protocols via the standard built-in functions (`len()`, `iter()`, `str()`, `abs()`, etc.) or operators (`+`, `[]`, `in`), rather than direct special method calls. This approach ensures code is idiomatic, benefits from potential optimizations, and is more robust to changes in how the interpreter handles these operations. The exception for `__init__` is a fundamental pattern in object-oriented programming for proper class initialization and inheritance. When debugging, an engineer might temporarily call `obj.__repr__()` to inspect an object's state, but this is a diagnostic tool, not standard application code.