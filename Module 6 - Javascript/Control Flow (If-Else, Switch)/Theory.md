Question 1: What is control flow in JavaScript? Explain how if-else statements work with an example.

Answer:
Control flow in JavaScript refers to the order in which program statements are executed. It helps in decision-making and controlling program execution based on conditions.

One common control flow structure is the if-else statement.

if-else Statement:
The if-else statement is used to execute different blocks of code depending on whether a condition is true or false.

Syntax:
if(condition){
   // code executed if condition is true
}
else{
   // code executed if condition is false
}

Example:
let age = 18;

if(age >= 18){
   console.log("You are eligible to vote");
}
else{
   console.log("You are not eligible to vote");
}

Explanation:
If the condition age >= 18 is true, the first block runs. Otherwise, the else block runs.


Question 2: Describe how switch statements work in JavaScript. When should you use a switch statement instead of if-else?

Answer:
A switch statement is used to execute one block of code among many options based on the value of an expression.

Syntax:
switch(expression){
   case value1:
      // code
      break;

   case value2:
      // code
      break;

   default:
      // code
}

Example:
let day = 2;

switch(day){
   case 1:
      console.log("Monday");
      break;

   case 2:
      console.log("Tuesday");
      break;

   case 3:
      console.log("Wednesday");
      break;

   default:
      console.log("Invalid day");
}

Explanation:
The switch checks the value of day. When it matches a case, that block executes. The break statement stops further execution.

When to use switch instead of if-else:
1. When comparing one variable against multiple values.
2. When conditions are based on equality only.
3. When code readability is important for many options.

Summary:
if-else → best for range-based or complex conditions
switch → best for multiple equality-based choices

