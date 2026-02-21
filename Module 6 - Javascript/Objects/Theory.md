Question 1: What is an object in JavaScript? How are objects different from arrays?

Answer:
An object in JavaScript is a collection of key-value pairs used to store related data and functions. Each value is accessed using its key (property name).

Example:
let student = {
   name: "Hetvi",
   age: 20,
   city: "Rajkot"
};

Difference between objects and arrays:
1. Objects store data in key-value pairs, while arrays store ordered values.
2. Object elements are accessed using property names, while array elements are accessed using index numbers.
3. Objects can store different types of related data, while arrays are mainly used to store lists of values.

Example:
Array → let arr = [10, 20, 30];
Object → let obj = {name:"Hetvi", age:20};

------------------------------------------------------------

Question 2: Explain how to access and update object properties using dot notation and bracket notation.

Answer:
Object properties can be accessed and updated using dot notation and bracket notation.

1. Dot Notation:
Used when property name is known and simple.

Example:
let student = {name:"Hetvi", age:20};

Access:
console.log(student.name);

Update:
student.age = 21;

------------------------------------------------

2. Bracket Notation:
Used when property name is dynamic or contains spaces.

Example:
let student = {name:"Hetvi", age:20};

Access:
console.log(student["name"]);

Update:
student["age"] = 22;

------------------------------------------------

Summary:
Dot notation → simple and commonly used
Bracket notation → flexible and used for dynamic property names