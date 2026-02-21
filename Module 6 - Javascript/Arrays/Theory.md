Question 1: What is an array in JavaScript? How do you declare and initialize an array?

Answer:
An array in JavaScript is a data structure used to store multiple values in a single variable. Each value is stored at a specific index starting from 0.

Ways to declare and initialize an array:

1. Using square brackets:
let arr = [1, 2, 3, 4];

2. Using Array constructor:
let arr = new Array(1, 2, 3, 4);

3. Empty array initialization:
let arr = [];
arr[0] = 10;
arr[1] = 20;

Example:
let fruits = ["Apple", "Banana", "Mango"];

Explanation:
The array fruits stores multiple values, and each value can be accessed using its index.


Question 2: Explain the methods push(), pop(), shift(), and unshift() used in arrays.

Answer:
These methods are used to add or remove elements from arrays.

1. push():
Adds one or more elements to the end of an array.

Example:
let arr = [1, 2];
arr.push(3);
Result: [1, 2, 3]

------------------------------------------------

2. pop():
Removes the last element from an array.

Example:
let arr = [1, 2, 3];
arr.pop();
Result: [1, 2]

------------------------------------------------

3. shift():
Removes the first element from an array.

Example:
let arr = [1, 2, 3];
arr.shift();
Result: [2, 3]

------------------------------------------------

4. unshift():
Adds one or more elements at the beginning of an array.

Example:
let arr = [2, 3];
arr.unshift(1);
Result: [1, 2, 3]

------------------------------------------------

Summary:
push → add element at end
pop → remove element from end
shift → remove element from beginning
unshift → add element at beginning


