Question 1: What is JavaScript? Explain the role of JavaScript in web development.

Answer:
JavaScript is a client-side scripting language used to make web pages interactive and dynamic. It runs inside the browser and works together with HTML and CSS.

Role of JavaScript in web development:
1. Adds interactivity such as buttons, pop-ups, sliders, and animations.
2. Performs form validation before sending data to the server.
3. Manipulates DOM to change HTML content without reloading the page.
4. Handles events like mouse click, keyboard input, and hover effects.
5. Fetches data asynchronously using AJAX without refreshing the page.
6. Can also be used for backend development using Node.js.

In short:
HTML provides structure, CSS provides design, and JavaScript provides behavior.

Question 2: How is JavaScript different from other programming languages like Python or Java?

Answer:
JavaScript is mainly used for web development, while Python and Java are general-purpose programming languages.

Differences:
1. Execution:
   JavaScript runs mainly in browsers.
   Python runs on an interpreter.
   Java runs on JVM.

2. Typing:
   JavaScript is dynamically typed.
   Python is dynamically typed.
   Java is statically typed.

3. Usage:
   JavaScript is used for frontend and backend web development.
   Python is used in AI, data science, and scripting.
   Java is used in enterprise applications and Android development.

4. Compilation:
   JavaScript is interpreted (JIT compiled).
   Python is interpreted.
   Java is compiled into bytecode.

5. Syntax:
   JavaScript has C-like syntax.
   Python has simple and readable syntax.
   Java has strict and verbose syntax.

Main difference:
JavaScript focuses on interactive web pages, while Python and Java are used for broader software development.

Question 3: Discuss the use of <script> tag in HTML. How can you link an external JavaScript file to an HTML document?

Answer:
The <script> tag is used to add JavaScript code inside an HTML document. It allows browsers to execute JavaScript.

Uses of <script> tag:
1. Writing internal JavaScript code.
2. Linking external JavaScript files.
3. Executing JavaScript in the browser.

Internal JavaScript example:
<script>
alert("Hello World");
</script>

External JavaScript linking:
<script src="script.js"></script>

Here, script.js is an external JavaScript file. Using external files keeps HTML clean and allows code reuse.

Best practice:
Place the <script> tag before the closing </body> tag to improve page loading speed.