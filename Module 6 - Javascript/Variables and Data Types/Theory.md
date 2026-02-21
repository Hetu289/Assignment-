Question 1: What are variables in JavaScript? How do you declare a variable using var, let, and const?

Answer:
Variables in JavaScript are containers used to store data values. The stored data can be changed and used later in the program.

JavaScript provides three ways to declare variables:

1. var:
   var is the old way of declaring variables. It has function scope and allows redeclaration and updates.

   Example:
   var name = "Hetvi";

2. let:
   let is the modern way to declare variables. It has block scope and allows updating but does not allow redeclaration in the same scope.

   Example:
   let age = 20;
   age = 21;

3. const:
   const is used to declare constant variables. It has block scope and does not allow reassignment.

   Example:
   const pi = 3.14;

Difference summary:
var → function scoped, can redeclare
let → block scoped, can update but cannot redeclare
const → block scoped, cannot update or redeclare


Question 2: Explain the different data types in JavaScript. Provide examples for each.

Answer:
JavaScript supports two categories of data types: Primitive and Non-primitive.

1. Primitive Data Types:

a) Number:
   Used to store numeric values.
   Example:
   let num = 10;

b) String:
   Used to store text values.
   Example:
   let name = "Hetvi";

c) Boolean:
   Represents true or false.
   Example:
   let isStudent = true;

d) Undefined:
   A variable declared but not assigned a value.
   Example:
   let x;

e) Null:
   Represents an intentional empty value.
   Example:
   let data = null;

f) Symbol:
   Used to create unique identifiers.
   Example:
   let id = Symbol("id");

g) BigInt:
   Used for very large integers.
   Example:
   let big = 12345678901234567890n;

2. Non-Primitive Data Type:

a) Object:
   Used to store collections of data.
   Example:
   let student = {name:"Hetvi", age:20};

b) Array:
   Used to store multiple values in a single variable.
   Example:
   let arr = [1,2,3,4];


   Question 3: What is the difference between undefined and null in JavaScript?

Answer:
Undefined and null both represent absence of value, but they are different.

Undefined:
1. A variable is declared but not assigned any value.
2. It is assigned automatically by JavaScript.
3. Type is undefined.

Example:
let x;
console.log(x);  // undefined

Null:
1. Represents intentional absence of value.
2. Assigned manually by the programmer.
3. Type is object (this is a known JavaScript behavior).

Example:
let y = null;
console.log(y);  // null

Difference summary:
Undefined → variable declared but not assigned
Null → variable intentionally assigned empty value