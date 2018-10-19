# WebSockets\Server Class

This class uses:  
`\Ratchet\Server\IoServer`  
`\Ratchet\Http\HttpServer`  
`\Ratchet\WebSocket\WsServer`  
to create a WebSockets server.  

## Functions
### init

This function initiates the WebSockets server.  
It accepts a required argument which is the server port, and an optional argument which is the binding address.  
By default, the binding address is `127.0.0.1`.  

### run

This function runs the WebSockets server after it's been initialized.

## Examples

 - [A simple server](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/Simple-Server/)
 - [Bind address '0.0.0.0'](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/All-Interfaces-Server/)
 - [API server](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/API-Server/)
 - [Apache2 mod_proxy_wstunnel server implementation](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/Apache2-Proxy-Server/)