Question 1: What are functions in JavaScript? Explain the syntax for declaring and calling a function.

Answer:
Functions in JavaScript are reusable blocks of code designed to perform a specific task. They help reduce repetition and make programs easier to manage.

Syntax for declaring a function:
function functionName(){
   // code
}

Syntax for calling a function:
functionName();

Example:
function greet(){
   console.log("Hello World");
}

greet();

Explanation:
The function greet is declared and then called to execute its code.


Question 2: What is the difference between a function declaration and a function expression?

Answer:
Function Declaration:
1. Defined using the function keyword with a name.
2. Hoisted (can be called before declaration).
3. Easier to read.

Example:
function add(a, b){
   return a + b;
}

------------------------------------------------

Function Expression:
1. Function assigned to a variable.
2. Not hoisted (cannot be called before definition).
3. Useful for anonymous functions.

Example:
const add = function(a, b){
   return a + b;
};

------------------------------------------------

Summary:
Function declaration → hoisted and defined normally
Function expression → stored in variable and not hoisted


Question 3: Discuss the concept of parameters and return values in functions.

Answer:
Parameters:
Parameters are variables listed in the function definition that receive values when the function is called.

Example:
function add(a, b){
   return a + b;
}

Here, a and b are parameters.

Arguments:
Values passed during function call are called arguments.
add(2, 3);

------------------------------------------------

Return Values:
A return value is the value that a function sends back after execution using the return keyword.

Example:
function square(x){
   return x * x;
}

let result = square(4);
console.log(result);  // 16

Explanation:
The function square returns the calculated value to the caller.

------------------------------------------------

Summary:
Parameters → inputs to the function
Return value → output from the function