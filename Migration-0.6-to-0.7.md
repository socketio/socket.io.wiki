This document is a starter guide for migrating Socket.IO v 0.6.x applications to Socket.IO v 0.7.x.

# Client

### Loading the client

In v 0.7, load the client with:
```html
<script src="http:<uri:port>/socket.io/socket.io.js"></script>
```

### Connecting to Socket.IO
In v 0.6.x you would instantiate a socket and connect to it with something like:
```javascript
var socket = new io.Socket(uri, options);
socket.connect();
```
In v 0.7.x this is changed to:
```javascript
var socket = io.Connect(uri, options);
```
A full list of options can be found at https://github.com/LearnBoost/Socket.IO.

### WebSocketMain.swf and WebSocketMainInsecure.swf
You no longer need to set SWF_LOCATION. The appropriate version will be sent automatically.


# Server

### Sending Data to Client
v 0.6 automatically converted object to JSON. You would send data to a client with:
```javascript
socket.send(data);
```
In v 0.7 you need to specify JSON with:
```javascript
socket.json.send(data[, callback]);
```
To send an event in v 0.7, use:
```javascript
socket.emit(event[, optional args, ...][, callback]);
```

More information on the above can be found at https://github.com/LearnBoost/Socket.IO-node.

### Session ID
If you made use of the sessionId property of socket in v 0.6, this is now simply .id
```javascript
// Version 0.6
var sid = socket.sessionId;

// Version 0.7
var sid = socket.id;
```