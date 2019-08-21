In Express, middleware are the functions that request and response pass through before a response is sent to the client. In Express, they can be divided between app level and route level, but they must all have a next parameter **next** and pass control to the next function with **next()**. In this way, the request / response objects can be passed through a list of middleware chained by nexts before a response is sent back. Middleware can be used quite flexibly: 
```
// this middleware will be called on any requests received

app.use( (req,res,next) => { 
  next();
});
```

```
// this middleware will be called on every time a request is received from a specific resource path irrelevant of // the HTTP method used, such as GET. This function is said to have a mount path of /welcome.

app.use( '/welcome', (req, res, next) => {
  req.welcome = true;
  next();
});
```
```
// this middleware is called a route handler as it uses an HTTP method GET and passes in a handler function

app.get( '/welcome', (req, res, next) => {
  res.send = 'hi';
});
```
Middleware functions are also used to handle errors and send error status codes back to the client. An error handler function is specific - Express will not recognize the error handling function unless it has the specific parameter signature ( err, req, res, next ):

```
// Error handler function must have **next** even if not used, otherwise the next object will be interpreted as //regular middleware and fail to handle errors.

app.use( (err, req, res, next) => {
  res.status(500).send(err, 'error!');
});
```
