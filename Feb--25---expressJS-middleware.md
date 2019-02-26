Middleware is essentially a subcontractor for a larger function.  When the larger function does it's job the subcontractor comes in and does a small job in the background and the larger function isn't over until the smaller function runs.  

Consider this code block from the readings here https://www.tutorialspoint.com/expressjs/expressjs_middleware.html
`var express = require('express');`
`var app = express();`

`//Simple request time logger`
`app.use(function(req, res, next){`
   `console.log("A new request received at " + Date.now());`
   
   `//This function call is very important. It tells that more processing is`
   `//required for the current request and is in the next middleware`
   `function/route handler.`
   `next();`
`});`

`app.listen(3000);`

every time a route fires this middleware logs the time then sends it along to the routes handler.  
