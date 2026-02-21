Question 1: What is error handling in JavaScript? Explain the try, catch, and finally blocks with an example.

Answer:
Error handling in JavaScript is a process used to manage runtime errors so that the program does not crash and can continue executing smoothly.

JavaScript uses try, catch, and finally blocks to handle errors.

1. try block:
The code that may cause an error is written inside the try block.

2. catch block:
If an error occurs in the try block, the catch block executes and handles the error.

3. finally block:
The finally block always executes whether an error occurs or not. It is used for cleanup operations.

Syntax:
try{
   // risky code
}
catch(error){
   // handle error
}
finally{
   // always executed
}

Example:
try{
   let result = x + 10;   // x is not defined
}
catch(error){
   console.log("Error occurred:", error.message);
}
finally{
   console.log("Execution completed");
}

Explanation:
1. The try block generates an error because x is undefined.
2. The catch block handles and prints the error message.
3. The finally block runs regardless of the error.

------------------------------------------------------------

Question 2: Why is error handling important in JavaScript applications?

Answer:
Error handling is important because:

1. Prevents application crashes.
2. Helps identify and debug errors easily.
3. Improves user experience by showing meaningful messages.
4. Maintains program flow even when errors occur.
5. Ensures data integrity and reliability.

Summary:
Error handling improves stability, debugging, and overall application performance.