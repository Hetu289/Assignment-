Question 1: Explain the setTimeout() and setInterval() functions in JavaScript. How are they used for timing events?

Answer:
setTimeout() and setInterval() are JavaScript timing functions used to execute code after a specific time delay.

1. setTimeout():
setTimeout() executes a function only once after a specified delay (in milliseconds).

Syntax:
setTimeout(function, time);

Example:
setTimeout(function(){
   console.log("Hello after 2 seconds");
}, 2000);

------------------------------------------------

2. setInterval():
setInterval() repeatedly executes a function at a specified interval (in milliseconds).

Syntax:
setInterval(function, time);

Example:
setInterval(function(){
   console.log("Runs every 2 seconds");
}, 2000);

------------------------------------------------

Use in timing events:
1. Creating delays before an action.
2. Running animations.
3. Auto-refreshing content.
4. Showing notifications after time.
5. Running repeated tasks.

Summary:
setTimeout → runs once after delay
setInterval → runs repeatedly at interval

------------------------------------------------------------

Question 2: Provide an example of how to use setTimeout() to delay an action by 2 seconds.

Answer:
Example:
setTimeout(function(){
   alert("Action executed after 2 seconds");
}, 2000);

Explanation:
1. The function waits for 2000 milliseconds (2 seconds).
2. After the delay, the alert message appears.