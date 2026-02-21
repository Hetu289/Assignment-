Question 1: What are the different types of operators in JavaScript? Explain with examples.

Answer:
Operators in JavaScript are symbols used to perform operations on variables and values.

1. Arithmetic Operators:
These operators are used to perform mathematical calculations.

Examples:
let a = 10;
let b = 5;

a + b  → Addition (15)
a - b  → Subtraction (5)
a * b  → Multiplication (50)
a / b  → Division (2)
a % b  → Modulus (0)
a++    → Increment
a--    → Decrement

------------------------------------------------

2. Assignment Operators:
These operators are used to assign values to variables.

Examples:
let x = 10;   // Assign value
x += 5;       // x = x + 5 → 15
x -= 2;       // x = x - 2 → 13
x *= 2;       // x = x * 2 → 26
x /= 2;       // x = x / 2 → 13
x %= 3;       // x = x % 3 → 1

------------------------------------------------

3. Comparison Operators:
These operators are used to compare two values and return true or false.

Examples:
let a = 10;
let b = "10";

a == b   → true (value comparison)
a === b  → false (value + type comparison)
a != b   → false
a !== b  → true
a > 5    → true
a < 5    → false
a >= 10  → true
a <= 5   → false

------------------------------------------------

4. Logical Operators:
These operators are used to combine multiple conditions.

Examples:
let x = true;
let y = false;

x && y  → AND → false
x || y  → OR  → true
!x      → NOT → false

Question 2: What is the difference between == and === in JavaScript?

Answer:
Both == and === are comparison operators, but they work differently.

== (Loose Equality):
1. Compares only values.
2. Performs type conversion if needed.

Example:
10 == "10"  → true

------------------------------------------------

=== (Strict Equality):
1. Compares both value and data type.
2. Does not perform type conversion.

Example:
10 === "10" → false

------------------------------------------------

Summary:
==  → value comparison with type conversion
=== → value and type comparison without conversion


