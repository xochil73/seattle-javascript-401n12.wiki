* All objects that emit events are members of **EventEmitter** class
* **eventEmitter.on()** function that allows one or more functions to be attached to named events emitted by the object
* When the **EventEmitter** object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.
* If we want to break that flow and switch to asynchronous mode then we can use setImmediate()--allows running some task asynchronously and process.nextTick() methods-- used to defer the execution of a function until the next Event Loop Iteration.
* The listener can be invoked only once using **eventEmitter.once()** method while every time the event is emitted using **eventEmitter.on()** method
* An **Event Handler** is a callback function that will be called when an event is triggered
* A **Main Loop **listens for event triggers and calls the associated event handler for that event
* We access the **EventEmitter** class through the events module. Once imported we’ll need to create a new object from the class to start using it. ex.
                               **const EventEmitter = require('events').EventEmitter;**
*                              **const myEventEmitter = new EventEmitter;**
* **EventEmitter** has an **emit** method that we we use to trigger the event.
* To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method. It’s important to note that in the EventEmitter that comes built-in with Node you must pass a reference to the exact function you wish to remove when using the removeListener method. This means wherever you wish to remove the event, you’ll need to make sure the function is able to be referenced from that place in your code. For this reason it is often best to name your event handling functions and declaring them before you register the event listener, as opposed to leaving them anonymous.


