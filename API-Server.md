**router.param(name, callback) - adds callback triggers to route parameter where name is the name of the parameter, and callback is the name of the callback function.**

* The parameters of the callback function are:
* req, the request object
* res, the response object
* next, indicating the next middlewear function
* the value of the NAME parameter
* the name of the parameter

# MOGOOSE

Has four types of middlewear: DOCUMENT, MODEL, AGGREGATE, QUERY
**Document middleware** is supported for the following document functions. In document middleware functions, this refers to the document.
validate
save
remove
init

**Query middleware** is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

count
deleteMany
deleteOne
find
findOne
findOneAndDelete
findOneAndRemove
findOneAndUpdate
remove
update
updateOne
updateMany

**Aggregate middleware** is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.

aggregate

**Model middleware** is supported for the following model functions. In model middleware functions, this refers to the model.

insertMany

All middleware types support pre and post hooks. How pre and post hooks work is described in more detail below.

# PRE Middlewear Funtions

**Pre middleware** functions are executed one after another, when each middleware calls next.
In mongoose 5.x, instead of calling next() manually, you can use a function that returns a promise. In particular, you can use async/await.
If you use next(), the next() call does not stop the rest of the code in your middleware function from executing. Use the early return pattern to prevent the rest of your middleware function from running when you call next().

# POST Middlewear Functions

post middleware are executed after the hooked method and all of its pre middleware have completed.
**Asynchronous Post Hooks** - If your post hook function takes at least 2 parameters, mongoose will assume the second parameter is a next() function that you will call to trigger the next middleware in the sequence.
**Save/Validate Hooks** - The save() function triggers validate() hooks, because mongoose has a built-in pre('save') hook that calls validate(). This means that all pre('validate') and post('validate') hooks get called before any pre('save') hooks.




