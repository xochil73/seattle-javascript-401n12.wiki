**conditional rendering **- creating distinct components that encapsulate behavior you need. Then, you can render only some of them, depending on the state of your application. Conditional rendering in React works the same way conditions work in JavaScript. Use JavaScript operators like if or the conditional operator to create elements representing the current state, and let React update the UI to match them.
**lists and keys** - You can build collections of elements and include them in JSX using curly braces {}. In React, transforming arrays into lists of elements is nearly identical to how you do it in JavaScript. A “key” is a special string attribute you need to include when creating lists of elements.
**composition vs inheritance** - React has a powerful composition model, and we recommend using composition instead of inheritance to reuse code between components.
**thinking in react** - when building in React, it is helpful to follow these steps:
 Break The UI Into A Component Hierarchy - but how do you know what should be its own component? Just use the same techniques for deciding if you should create a new function or object. One such technique is the single responsibility principle, that is, a component should ideally only do one thing. If it ends up growing, it should be decomposed into smaller subcomponents.
 Build A Static Version in React
Identify The Minimal (but complete) Representation Of UI State
Identify Where Your State Should Live



