This document is a starter guide for migrating Socket.IO v0.6.x applications to Socket.IO v0.7.x.

# Client

### Loading the client

In v0.7, load the client with:

```html
<script src="http:<uri:port>/socket.io/socket.io.js"></script>
```

If your web app and socket.io are on the same server and port, you can simply do:

```html
<script src="/socket.io/socket.io.js"></script>
```

### Connecting to Socket.IO

In v0.6.x you would instantiate a socket and connect to it with something like:

```javascript
var socket = new io.Socket(host, options);
socket.connect();
```

In v0.7.x you should use `io.connect`, without `new`.

```javascript
var socket = io.connect(uri, options);
```

In addition, you no longer need to pass `port`, `host`, `secure`. You simply pass a URL:

```javascript
// connect at the same host / port as your website
var socket = io.connect();

// different port or host
var socket = io.connect('http://url.com');

// secure
var socket = io.connect('https://localhost');
```

### Flash SWF

You no longer need to set `WEB_SOCKET_SWF_LOCATION` global. It's always automatically loaded, as long as `socket.io.js` is being loaded correctly. You can still set it if you want to serve the `.swf` file from a different location.

### Configuration options

Some configuration options changed names. Configuration options are passed as the second argument to `io.connect`.

<table>
<tr>
<td>connectTimeout</td><td>'connect timeout'</td>
</tr>
<tr>
<td>tryMultipleTransports</td><td>'try multiple transports'</td>
</tr>
<tr>
<td>reconnectionDelay</td><td>'reconnection delay'</td>
</tr>
<tr>
<td>maxReconnectionAttempts</td><td>'max reconnection attempts'</td>
</tr>
</table>

For example:

```js
io.connect('http://localhost', { 'connect timeout': 5000 });
```

# Server

### Listening on connections

To listen on events, you now listen on `io.sockets` instead of `io`:

```js
var io = require('socket.io').listen(app)
io.sockets.on('connection', function (socket) { });
```

We made this change because socket.io now supports _multiple sockets_ (multiplexing) over the same connection:

```js
io.of('/chat').on('connection', function (sockets) { });
io.of('/news').on('connection', function (sockets) { });
```

More information on the above can be found [here](http://socket.io/#how-to-use).

### Sending Data to Client

In v0.6, `socket.send` would automatically convert an object like `{ a: 'b' }` to JSON. You would send data to a client with:

```js
socket.send({ a: 'b' });
```

While this is cool, it poses a fundamental problem. JSON not only encodes objects, but also strings, numbers, etc! So, the API is more clear if you explicitly state you want to pass JSON (since there's a performance penalty associated with encoding/decoding JSON). In v0.7, use the `json` flag:

```js
socket.json.send(data[, callback]);
```

Now you can also emit and receive __custom events__ between the browser and server. 

```javascript
socket.emit('custom event'[, arguments][, callback]);
socket.on('custom event', callback);
```

Arguments for events get encoded in JSON automatically for you.
More information on the above can be found [here](http://socket.io/#how-to-use).

### Broadcasting a message

In v0.7.0, if you want to send a message from a particular socket to _the rest of the sockets_, you can use the `broadcast` flag:

```js
socket.broadcast.send('a message');
socket.broadcast.emit('a event'[, arguments]);
```

### Sending a message to everyone

If you want to send a message to _everyone_ you can reference `io.sockets`:

```js
io.sockets.send('message');
io.sockets.emit('event');
```

### Session ID

If you made use of the `sessionId` property of socket in v0.6, this is now simply `.id`.

```js
// v0.6.x
var sid = socket.sessionId;

// v0.7.x
var sid = socket.id;
```

### sending messages to a client

```js
// v0.6.x
socket.clients[sid].send({ a: 'b' });

// v0.7.x
socket.sockets.sockets[sid].json.send({ a: 'b' });
```

### Sending and emitting messages to a particular socket

```js
io.sockets.socket(< session id>).send('my message')
io.sockets.socket(< session id>).emit('event name'[, arguments])
```