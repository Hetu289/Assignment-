Question 1: What are JavaScript events? Explain the role of event listeners.

Answer:
JavaScript events are actions or occurrences that happen in the browser, usually as a result of user interaction or browser activity. Examples include clicking a button, typing on a keyboard, loading a page, or moving the mouse.

Examples of events:
click, submit, mouseover, keypress, load, change

Role of event listeners:
Event listeners are used to detect events and execute specific code when an event occurs. They allow developers to make web pages interactive by responding to user actions.

Example:
A button click event can trigger a message display or perform a calculation.

Summary:
Event → action that occurs in browser
Event listener → code that waits for and responds to the event

------------------------------------------------------------

Question 2: How does the addEventListener() method work in JavaScript? Provide an example.

Answer:
The addEventListener() method is used to attach an event listener to an HTML element. It waits for a specified event and then executes a function when that event occurs.

Syntax:
element.addEventListener("event", function);

Example:
<button id="btn">Click Me</button>

<script>
let button = document.getElementById("btn");

button.addEventListener("click", function(){
   alert("Button clicked!");
});
</script>

Explanation:
1. The button element is selected.
2. addEventListener listens for the click event.
3. When the button is clicked, the function runs and displays an alert.

Summary:
addEventListener attaches an event handler without overwriting existing handlers and supports multiple events.