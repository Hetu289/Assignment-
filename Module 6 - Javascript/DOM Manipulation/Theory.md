Question 1: What is the DOM (Document Object Model) in JavaScript? How does JavaScript interact with the DOM?

Answer:
The DOM (Document Object Model) is a programming interface that represents an HTML document as a tree structure of objects. Each HTML element becomes an object that JavaScript can access and manipulate.

How JavaScript interacts with the DOM:
1. Selecting HTML elements.
2. Changing content (text, HTML).
3. Modifying styles and attributes.
4. Creating or deleting elements.
5. Handling events like clicks and keyboard input.

Example:
<p id="demo">Hello</p>

<script>
document.getElementById("demo").innerHTML = "Hello JavaScript";
</script>

Explanation:
JavaScript selects the paragraph using its ID and changes its content.

Summary:
DOM → structure of webpage as objects
JavaScript → used to manipulate and control DOM elements

------------------------------------------------------------

Question 2: Explain the methods getElementById(), getElementsByClassName(), and querySelector() used to select elements from the DOM.

Answer:
These methods are used to select HTML elements from the DOM.

1. getElementById():
Selects a single element using its ID.

Example:
let element = document.getElementById("demo");

------------------------------------------------

2. getElementsByClassName():
Selects all elements with a specific class name and returns an HTML collection.

Example:
let elements = document.getElementsByClassName("box");

------------------------------------------------

3. querySelector():
Selects the first element that matches a CSS selector.

Example:
let element = document.querySelector(".box");

------------------------------------------------

Summary:
getElementById → select element by ID
getElementsByClassName → select multiple elements by class
querySelector → select first element using CSS selector