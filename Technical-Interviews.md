**Describe the difference between a function declaration and a function expression.**Function expressions load only when the interpreter reaches that line of code. So if you try to call a function expression before it's loaded, you'll get an error! If you call a function declaration instead, it'll always work, because no code can be called until all declarations are loaded. In other words a function declaration declares the name of the function and the return type. You must declare an identifier before you can use it. A Function prototype is a declaration of a function that declares the types of the function's parameters and defines them. A Function definition defines the function itself.

**Explain the concept of separation of concerns as pertains to web development, and the roles of HTML, CSS, and JavaScript.** separation of concerns is a design principle for separating a computer program into distinct sections, so that each section addresses a separate concern. A concern is a set of information that affects the code of a computer program. We separate and modualarize the code because it makes the code more effiecient and easier to maintain, and is also best practice. HTML provides the mark-up language to display to the user, CSS provides the user experience and style and JavaScript creates the interaction on your app.

**Define the term semantic HTML, give a few examples of semantic tags in HTML, and why we use them whenever possible.** Semantic HTML or semantic markup is HTML that introduces meaning to the web page rather than just presentation. For example, a <p> tag indicates that the enclosed text is a paragraph. This is both semantic and presentational, because people know what paragraphs are and browsers know how to display them.

**Describe OOP (Object Oriented Programming) including how prototype chains work.** Simple OOP answer: grouping data into “objects” with attributes. More complex: The four principles of object-oriented programming are encapsulation, abstraction, inheritance, and polymorphism. Encapsulation - Encapsulation is achieved when each object keeps its state private, inside a class. Other objects don’t have direct access to this state. Instead, they can only call a list of public functions — called methods. Abstraction - Abstraction can be thought of as a natural extension of encapsulation. Applying abstraction means that each object should only expose a high-level mechanism for using it. This mechanism should hide internal implementation details. It should only reveal operations relevant for the other objects. Think — a coffee machine. It does a lot of stuff and makes quirky noises under the hood. But all you have to do is put in coffee and press a button. Inheritance - Objects are often very similar. They share common logic. But they’re not entirely the same. So we can create a (child) class by deriving from another (parent) class. This way, we form a hierarchy. The child class reuses all fields and methods of the parent class (common part) and can implement its own (unique part). Polymorphism - Say we have a parent class and a few child classes which inherit from it. Sometimes we want to use a collection — for example a list — which contains a mix of all these classes. Or we have a method implemented for the parent class — but we’d like to use it for the children, too. Simply put, polymorphism gives a way to use a class exactly like its parent so there’s no confusion with mixing types. But each child class keeps its own methods as they are. This typically happens by defining a (parent) interface to be reused. It outlines a bunch of common methods. Then, each child class implements its own version of these methods.
How prototype chains work: Prototype chaining is used to build new types of objects based on existing ones. Constructor functions have a property called prototype. Adding properties and methods to the prototype property will automatically add the method or property to all objects created by the constructor function. Prototype chaining is an extension of this idea. The prototype property is just a regular javascript object so it’s possible to create a function’s prototype using another constructor function. When you do this, all of the properties and methods from the constructor function’s prototype are automatically added to new the prototype object. This makes it easy to create a constructor function that builds objects that are an extended version of an existing one.

**How could you create new instances of an object?** 
* * Using the Object() constructor:
* * var d = new Object(); 
* * Using Object.create() method:
* * var a = Object.create(null); 
* * Using the bracket's syntactig sugar:
* * var b = {}; 
* * Using a function constructor
* * var Obj = function(name) {
* *   this.name = name
* * }
* * var c = new Obj("hello"); 
**What does the keyword ‘this’ belong to in OOP?** THIS keyword is the reference variable. It refers to the current object. It can be used to invoke the current class constructor. It is used for referring the exact location of the input to get the output. It can be passed as an argument to a method call in the program.  
**Talk about Built-In Objects including a. Browser Object Model, b. Document Object Model c. Global Javascript Objects** a.The Browser Object Model (BOM) allows JavaScript to "talk to" the browser. b.The Document Object Model (DOM) is a programming interface for HTML and XML documents. It represents the page so that programs can change the document structure, style, and content. The DOM represents the document as nodes and objects. That way, programming languages can connect to the page. c.The global object provides variables and functions that are available anywhere. Mostly, the ones that are built into the language or the host environment. In a browser it is named “window”, for Node.JS it is “global”, for other environments it may have another name. For instance, we can call alert as a method of window.


**When a user interacts with the HTML on a web page, there are three steps involved in getting it to trigger the JavaScript code. Together these steps are event handling. Describe these three steps.**

**What does JavaScript’s JSON object do to JSON data and what does it convert a JavaScript object into?**
**301**

**Explain why we use templating in web development.**

**Describe the difference between imperative and declarative programming styles.**

**What is “state”?**

**Imagine I have no knowledge of web application development. Describe an example of client/server architecture for me.**

**In as much detail as you can manage, describe what happens when I type a link into my address bar and hit “enter”**

**A potential client comes to you with an idea for a web application, but no knowledge of how to implement it. Walk them through what you, as a developer, would recommend that they do to implement their idea into production. Include estimates of time and point out where they may expect to incur costs. Make sure you justify every decision; remember that your client has no technical knowledge, only an idea. You want to give them confidence that their idea can be implemented and work without imploding.**

**What is Redux?** it is a tool to manage state using actions

**Explain Node’s event loop**

**What is a Javascript Promise?**

**What is the difference between a Binary Tree and a Binary Search Tree?**

**What is a Binary Heap?**

**What’s the difference between ES5 and ES6?**

**What is Webpack?**

**Explain the difference between a library and a framework.**

**What is “state”?**  all the information your app needs to render to the user

**Explain the difference between application state and view state?** App state is the state of your application which is continuous.  UI state is what the user sees and is not continuous. 

**What’s the difference between a Javascript ES6 class and a ES5 constructor function?**

**How does the internet work?**

**When a user types in google.com in their bar, what is happening under the hood?**

**If your homepage is taking 10 seconds to load, how would you debug that?**

**If you have a SQL database where you only want to fetch records that start with T, but you have 20 million records, how do you avoid iterating over all 20 million records?**

**How are a GET and POST structured differently?**

** Express is used to build restful API's in applications

** What is a restful API - what action can you do with the API, what kind of objects can you make with the API... a request that has all the information it needs to receive a response... Has to have ACTIONS: HTTP(GET,POST,PUT,DELETE) and the resources will be represented by something in the URL.

** Route is a mapping between a URL and an action.

** Component is an encapsulation of UI function (CSS, HTML,JS, and JSX)

** the BIG O of INORDER, PREORDER and POSTORDER: TIME O(n) SPACE O(H)

**Mongoose JS is a ORM(Object Relational Mapper)