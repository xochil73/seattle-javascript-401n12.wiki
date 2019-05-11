REDUX `combineReducers(reducers)`
As your app grows more complex, you'll want to split your reducing function into separate functions, each managing independent parts of the state.
The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore.
You can control state key names by using different keys for the reducers in the passed object. 
A popular convention is to name reducers after the state slices they manage, so you can use ES6 property shorthand notation