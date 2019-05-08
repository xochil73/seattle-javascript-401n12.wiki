## redux readme - Redux - a predictable state container for JavaScript
## redux motivation - with so many areas where state needs to be controlled, it is important to have a tool that can help it become a huge mess..  Enter Redux...
## redux core concepts - the App's state is an object, but it looks like a 'model' except there are no setters so things do not change willy nilly. To change something in the state, you need to dispatch an action. An action is a plain JavaScript object that describes what happened. Enforcing that every change is described as an action lets us have a clear understanding of what’s going on in the app. If something changed, we know why it changed. 
Finally, to tie state and actions together, we write a function called a reducer. Again, nothing magical about it—it’s just a function that takes state and action as arguments, and returns the next state of the app. It would be hard to write such a function for a big app, so we write smaller functions managing parts of the state. And we write another reducer that manages the complete state of our app by calling those two reducers for the corresponding state keys.
## redux three principles - SINGLE SOURCE OF TRUTH - The state of your whole application is stored in an object tree within a single store.
STATE IS READ ONLY - The only way to change the state is to emit an action, an object describing what happened.
CHANGES ARE MADE WITH PURE FUNCTIONS - To specify how the state tree is transformed by actions, you write pure reducers.
## redux actions - Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch(). Actions are plain JavaScript objects. Actions must have a type property that indicates the type of action being performed. Types should typically be defined as string constants. Once your app is large enough, you may want to move them into a separate module.
ACTION CREATORS - Action creators are exactly that—functions that create actions. It's easy to conflate the terms “action” and “action creator”, so do your best to use the proper term.  In Redux, action creators simply return an action.
## redux reducers - Reducers specify how the application's state changes in response to actions sent to the store. Remember that actions only describe what happened, but don't describe how the application's state changes. IMPORTANT: You'll often find that you need to store some data, as well as some UI state, in the state tree. This is fine, but try to keep the data separate from the UI state.
HANDLING ACTIONS - Now that we've decided what our state object looks like, we're ready to write a reducer for it. The reducer is a pure function that takes the previous state and an action, and returns the next state. t's called a reducer because it's the type of function you would pass to Array.prototype.reduce(reducer, ?initialValue). It's very important that the reducer stays pure. Things you should never do inside a reducer:

Mutate its arguments;
Perform side effects like API calls and routing transitions;
Call non-pure functions, e.g. Date.now() or Math.random()
## redux store - the STORE is what brings actions and reducers together.  The STORE has the following responsibilities: Holds application state;
Allows access to state via getState();
Allows state to be updated via dispatch(action);
Registers listeners via subscribe(listener);
Handles unregistering of listeners via the function returned by subscribe(listener).  It's easy to create a store if you have a reducer. In the previous section, we used combineReducers() to combine several reducers into one. We will now import it, and pass it to createStore().

## redux usage with react - `npm install --save react-redux` 