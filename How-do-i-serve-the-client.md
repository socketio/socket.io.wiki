The client is served automatically by the Node.JS server. In your `<head>` tag of your HTML, include:

```html
<script src="http:<uri:port>/socket.io/socket.io.js"></script>
```

If your web app and socket.io are on the server server and port, you can simply include:

```html
<script src="/socket.io/socket.io.js"></script>
```