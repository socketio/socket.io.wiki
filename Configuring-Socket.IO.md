# Configurable options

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
 * A function this called when the client is performing a handshake with the server.

* **log level** defaults to `3`
 * The amount of detail that the server should output to the logger.

* **close timeout** defaults to `25` seconds
 * The timeout for the client, when it closes the connection it still X amounts of seconds to do re open of the connection. This value is send to the client after a successful handshake.

* **heartbeat timeout** defaults to `15` seconds
 * The timeout for the client when it should send a new heart beat to the server. This value is send to the client after a successful handshake.



# Using the configure method

Socket.IO can be configured using the Express styled configuration methods. It supports the `configure` method that can take an optional `environment` flag and a callback function:

```js
var io = require('socket.io').listen(80);

// regular configurations
io.configure(function(){
 ..
});

// configuration for when the environment variable is set to development
io.configure('development', function(){
  ..
});
```

Inside these configuration blocks you can enable, disable or set configuration values

```js
var io = require('socket.io').listen(80);
io.configure('production', function(){
  io.enable('browser client etag');
  io.set('log level', 1);
});
```