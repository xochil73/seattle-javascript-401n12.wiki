express.Router() - It is a mini express application without all the bells and whistles of an express application, just the routing stuff.
router.use() (middleware)-  a way to do something before a request is processed. This could be things like checking if a user is authenticated, logging data for analytics, or anything else we'd like to do before we actually spit out information to our user.
Middleware:  Important functions to use for modifying the req and res of express.  Middleware is any number of functions that are invoked by the Express.js routing layer before your final request handler is made. Middelware must be in the correct order of functionality.

app.get('/',
  //Do Something...
cors.initialize(),

  //Do Something Else...
auth.verify(),

  //Send the Response
function(req,res) {
  res.render(index);
}
});

All Middleware functions carry the 'next()' parameter that let you know which function will go next in the chain. The last function in the chain does not need the 'next()' parameter.

app.use will run middleware on all requests.  But you can modify so that only certain app.use will run with certain app.get...




