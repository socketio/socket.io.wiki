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
})'
```