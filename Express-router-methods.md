Express has a router method that can help organize routes and their handlers by way of modularizing the routes themselves. In a separate js doc:
```
const express = require('express');
const router = express.Router(); //creates a router instance that you can module.exports
const routeHandlers = require('../path/to/routeHandlers.js');
```
Next, configure the routes as you normally would in your server or app.js:
```
router.get('/', routeHandlers.getHandler);
router.post('/create', routeHandlers.postHandler);
router.put('/delete', routeHandlers.putHandler);
router.put('/update', routeHandlers.putHandler);

module.exports = router //package up this instance of router and redeploy your modularized routes in the server or apps.js file
```
Finally, back in the server.js:
```
const routes = require('/path/to/route.js');

app.use('/test', routes);
```
now, anything sent to the /test route will use the modularized route we just made.
this means all the routes inside the /test head such as /create, /delete, /update are available
but now that it is modularized, you can reused the route template with other routeHandlers.
