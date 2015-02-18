This should explain the main differences between 0.9x and 1.0, and should help ease the migration process. It's gonna rule, and is still a work in progress.

## Authentication differences

### Socket.io uses middleware now
You can give a Socket.io server arbitrary functions via `io.use()` that are run when a socket is created. Check out this example:
```js
var srv = http();
var sio = require('socket.io')(srv);
var run = 0;
sio.use(function(socket, next){
  run++; // 0 -> 1
  next();
});
sio.use(function(socket, next) {
  run++; // 1 -> 2
  next();
});
var socket = require('socket.io-client')();
socket.on('connect', function(){
  // run == 2 here
});
```

### ... so its cleaner to do auth via middleware now
The old `io.set()` and `io.get()` methods are deprecated and only supported for backwards compatibility. Here is a translation of an old authorization example into middleware-style.

```js
io.set('authorization', function (handshakeData, callback) {
  // make sure the handshake data looks good
  callback(null, true); // error first, 'authorized' boolean second 
});
```
vs.
```js
io.use(function(socket, next) {
  var handshakeData = socket.handshake;
  // make sure the handshake data looks good as before
  // if error do this:
    // next(new Error('not authorized');
  // else just call next
  next();
});
```

### Namespace authorization?
```js
io.of('/namespace').use(function(socket, next) {
  var handshakeData = socket.handshake;
  next();
});
```

## RedisStore Changes

If you were using the RedisStore included with 0.9, you will need to change things a bit for 1.0. First, you'll need to install the socket.io-redis module:
```
npm install socket.io-redis --save
```

Then, from within your node app, you'll need to replace your previous socket.io+redis-related configuration code with the following:
```js
var redis = require('socket.io-redis');

io.adapter(redis({
  host: 'localhost',
  port: 6379
}));
```


## socket.io-client changes

The `force new connection` option has been changed to `forceNew`. So, when creating a new socket client and forcing a new connection, do something like this:
```js
var socket = io('http://localhost', {forceNew: true});
socket.on('connect', function() {
  // Connected!
});
```


## Log differences

### Logging is now based on debug
To print all debug logging, set the environment variable DEBUG to &#42;. ie: `DEBUG=* node index.js`

To print only socket.io related logging: `DEBUG=socket.io:* node index.js`.

To print logging only from the socket object: `DEBUG=socket.io:socket node index.js`.

This pattern should hopefully be making sense at this point. The names of the files in socket.io/lib are equivalent to their debug names.

Debug also works in the browser; logs are persisted to localstorage.
To use: open the developer console and type `debug.enable('socket.io:*')` (or any debug level) and then refresh the page. Everything is logged until you run `debug.disable()`.

See more at the debug documentation [here](https://www.npmjs.org/package/debug).

## Shortcuts

In general there are some new shortcuts for common things. The old versions should still work, but shortcuts are nice.

### Broadcasting to all clients in default namespace
Previously:
```js
io.sockets.emit('eventname', 'eventdata');
```
Now:
```js
io.emit('eventname', 'eventdata');
```
Neat. Note that in both cases, these messages reach all clients connected to the default '/' namespace, but not clients in other namespaces.

### Starting the server
Previously:
```js
var io = require('socket.io');
var socket = io.listen(80, { /* options */ });
```
Now:
```js
var io = require('socket.io');
var socket = io({ /* options */ });
````

## Exposed Events
Some of the reserved events from before seem to be missing from 1.0.

Those include: `'connecting'`, `'connect_failed'`, `'reconnect_failed'`, `'reconnect'`, and `'reconnecting'`. The newer architecture aims to simplify the connection / reconnection process and reduce the number of reserved events to prevent collision.

I'm not 100% sure if this is correct yet, about the exposed events. Looking through the source though this seems to be the case.

On a reconnection now instead of `'reconnect'` another `'connect'` event is fired instead.

As for the `'(re)connecting'` and `'(re)connect_failed'` socket events: connection failure can probably be assumed from lack of successful connection, and the same can be said for connecting.

The socket.io-client manager (lib/manager.js) emits `'connect_error'`, `'connect_timeout'`, `'open'`, `'close'`, `'reconnect_failed'`, `'reconnect_attempt'`, and `'reconnect_error'` events via Emitter (not through socket.io). You can subscribe to these by providing a manager to sockets and listening like so:
```js
var manager = io.Manager('url', { /* options */ });
var socket = manager.socket('/namespace');
manager.on('event_name_like_reconnect_attempt', function() {

}); 
```

## Configuration differences

### io.set is gone

Instead do configuration in server initialization like this:
```js
var socket = require('socket.io')({
  // options go here
});
```

Options like log-level are gone. `io.set('transports')`, `io.set('heartbeat interval')`, `io.set('heartbeat timeout'`, and `io.set('resource')` are still supported for backwards compatibility.

## Parser / Protocol differences
This is only relevant for updating things like socket.io implementations in other languages, custom socket.io clients, etc.

### Difference 1 - packet encoding
Parsing is now class based and asynchronous. Instead of returning a single encoded string, encode calls callback with an array of encodings as the only argument. Each encoding should be written to the transport in order. This is more flexible and makes binary data transport work. Here's an example:
```js
var encoding = parser.encode(packet);
console.log(encoding); // fully encoded packet
```
vs.
```js
var encoder = new parser.Encoder();
encoder.encode(packet, function(encodings) {
  for (var i = 0; i < encodings.length; i++) {
    console.log(encodings[i]); // encoded parts of the packet
  }
});
```

### Difference 2 - packet decoding
Decoding takes things a step further and is event-based. This is done because some objects (binary-containing) are both encoded and decoded in multiple parts. This example should help:
```js
var packet = parser.decode(decoding);
console.log(packet); // formed socket.io packet to handle
```
vs.
```js
var decoder = new parser.Decoder();
decoder.on('decoded', function(packet) {
  console.log(packet); // formed socket.io packet to handle
});
decoder.add(encodings[0]); // say encodings is array of two encodings received from transport
decoder.add(encodings[1]); // after adding the last element, 'decoded' is emitted from decoder
```