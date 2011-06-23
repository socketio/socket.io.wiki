# Configuring Socket.IO

Socket.IO can be configured in the same fasion as you would do with your Express application. It allows the usage of **configure**, **set**, **enable** and **disable**.

The following options can be configured.

* **origins** defaults to `*:*`
  * The origins that are allowed to connect to the Socket.IO server.

* **store** defaults to `MemoryStore`
  * A store instance that is used to for client storage logic. See [MemoryStore](https://github.com/LearnBoost/Socket.IO-node/blob/master/lib/stores/memory.js) for working implementation.

* **logger** defaults to `Logger`
  * A logger instance that is used to output log information. See [Logger](https://github.com/LearnBoost/Socket.IO-node/blob/master/lib/logger.js) for working implementation.

* **heartbeats** defaults to `true`
 * Should we use heartbeats to check the health of Socket.IO connections.

* **resource** defaults to `/socket.io`
 * The begin point where Socket.IO starts looking for incoming connections. This should be the same between the client and the server.

* **transports** defaults to `websocket, htmlfile, xhr-polling, jsonp-polling`
 * A array of allowed transport methods. The flashsocket transport is disabled by default, and can be enabled by setting the transports with the `flashsocket` option included.

* **authorization** defaults to `false`
 * A function that is called when the client is performing a handshake with the server.

* **log level** defaults to `3`
 * The amount of detail that the server should output to the logger.

* **close timeout** defaults to `25` seconds
 * The timeout for the client, when it closes the connection it still X amounts of seconds to do re open of the connection. This value is send to the client after a successful handshake.

* **heartbeat timeout** defaults to `15` seconds
 * The timeout for the client when it should send a new heart beat to the server. This value is send to the client after a successful handshake.

* **heartbeat interval** defaults to `20` seconds
 * The timeout for the server, we should receive a heartbeat from the client within this interval. This should be greater than the `heartbeat timeout`.

* **polling duration** defaults to `20` seconds
 * The maximum duration of one HTTP poll, if it exceeds this limit it will be closed.

* **flash policy server** defaults to `true`
 * Enable the flash policy server if the flashsocket transport is enabled.

* **flash policy port** defaults to `843`
 * By default the Adobe Flash Player will check port 843 on your server to see if flashsocket connections are allowed. Because the port number is below 1024 you will need root privileges to bind to that port. Some users forward port 843 to a higher number so they don't have run the node instance as root.

* **destroy upgrade** defaults to `true`
 * Do we need to destroy non-socket.io upgrade requests.

* **browser client** defaults to `true`
 * Does Socket.IO need to serve the static resources like socket.io.js and WebSocketMain.swf etc.

* **browser client minification** defaults to `false`
 * Does Socket.IO need to send a minified build of socket.io.js.

* **browser client etag** defaults to `false`
 * Does Socket.IO need to send a ETag header for the static requests.

* **browser client handler** defaults to `false`
 * A function that should serve all static handling, including socket.io.js et al.

> ### The authorization function
> This function receives 2 arguments:
> 
> 1. `Object` data A object containing data about the request that needs to be authorized.
> 2. `Function` callback The callback function.
> 
> The data object contains the following information:
> 
> ```json
> {
>   query: uri.query || {} // a query string object from nodes url parse module
> , header: req.headers    // the headers that where send with this request
> , request: req           // reference to the full request object
> , path: path             // the path of the request
> , protocol: 1            // number indicating the Socket.IO protocol version
> , transport: ''          // transport that was targeted to handle this request or undefined
> , id: ''                 // session id or undefined
> , static: false          // if this request was targeting a static file path
> }
> ```
> 
> The callback function accepts 2 arguments:
> 
> 1. `String` error If this argument exists the authorization will fail and a message will be added to the log
> 2. `boolean` authorized Is the user authorized to establish a connection.

> ### The browser client handler function
> 
> This function receives 2 arguments:
> 
> 1. `HTTPRequest` req The request object
> 2. `HTTPResponse` res The response object
> 
> The client handle should take care of all the handling of requests, this includes caching and error handling.

## Understanding the configure method

The Socket.IO configuration method mimics the same behavior that you might know from the Express web framework. It allows you to configure Socket.IO based on `NODE_ENV` environment flags such as _production_ and _development_.

When the `configure()` is called without an environment flag it will run in every environment. In side the configure function you can use the **set**, **enable** and **disable**. The example below will enable the flashsocket and etag for `production` and only allow websocket connection when developing.

```js
var io = require('socket.io').listen(80);

io.configure('production', function(){
  io.enable('browser client etag');
  io.set('log level', 1);

  io.set('transports', [
    'websocket'
  , 'flashsocket'
  , 'htmlfile'
  , 'xhr-polling'
  , 'jsonp-polling'
  ]);
});

io.configure('development', function(){
  io.set('transports', ['websocket']);
});
```

### How do you set the NODE_ENV flag

The following example will set the `NODE_ENV` flag to _production_.
```
NODE_ENV=production node app.js
```

## Advised production settings

Socket.IO is configured to make the development process easier, thats why certain settings like `browser client etag` is set to false by default. This will, for example prevent caching on the socket.io.js file.

The following options advised to be set in production:

```js
io.enable('browser client minification');  // send minified client
io.enable('browser client etag');          // apply etag caching logic based on version number
io.set('log level', 1);                    // reduce logging
io.set('transports', [                     // enable all transports (optional if you want flashsocket)
    'websocket'
  , 'flashsocket'
  , 'htmlfile'
  , 'xhr-polling'
  , 'jsonp-polling'
]);
```