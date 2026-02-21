Question 1: Explain the different types of loops in JavaScript (for, while, do-while). Provide a basic example of each.

Answer:
Loops in JavaScript are used to execute a block of code repeatedly until a condition becomes false.

1. for loop:
The for loop is used when the number of iterations is known.

Syntax:
for(initialization; condition; increment){
   // code
}

Example:
for(let i = 1; i <= 5; i++){
   console.log(i);
}

Explanation:
The loop starts from 1 and runs until 5, printing numbers 1 to 5.

------------------------------------------------

2. while loop:
The while loop runs as long as the condition is true. It is used when the number of iterations is unknown.

Syntax:
while(condition){
   // code
}

Example:
let i = 1;

while(i <= 5){
   console.log(i);
   i++;
}

Explanation:
The loop continues until i becomes greater than 5.

------------------------------------------------

3. do-while loop:
The do-while loop executes the code at least once before checking the condition.

Syntax:
do{
   // code
}while(condition);

Example:
let i = 1;

do{
   console.log(i);
   i++;
}while(i <= 5);

Explanation:
The loop runs first, then checks the condition.


Question 2: What is the difference between a while loop and a do-while loop?

Answer:
Both while and do-while loops execute code repeatedly based on a condition, but they differ in when the condition is checked.

while loop:
1. Condition is checked before executing the loop body.
2. If the condition is false initially, the loop will not run at all.

Example:
let i = 10;

while(i < 5){
   console.log(i);
}

(Output: loop will not execute)

------------------------------------------------

do-while loop:
1. Condition is checked after executing the loop body.
2. The loop runs at least once even if the condition is false.

Example:
let i = 10;

do{
   console.log(i);
}while(i < 5);

(Output: 10 will be printed once)

------------------------------------------------

Summary:
while → condition checked first
do-while → code runs first, condition checked later


