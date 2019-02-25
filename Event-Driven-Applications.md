* All objects that emit events are members of **EventEmitter** class
* **eventEmitter.on()** function that allows one or more functions to be attached to named events emitted by the object
* When the **EventEmitter** object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.
If we want to break that flow and switch to asynchronous mode then we can use setImmediate() or process.nextTick() methods