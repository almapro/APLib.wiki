# WebSockets Class

This class is required when using WebSockets support within the library.  

To run a WebSockets [Server](https://github.com/almapro/APLib/wiki/WebSockets\Server), you need to first [initiate](#init) this class with a function that accepts two arguments: a client connection & a message.

## Functions
### init

This function must be called first to use WebSockets.  
It accepts an argument which is a function which will handle any messages coming from any client.  
**Example:**  
```
\APLib\WebSockets::init(
    function($client, $message){
        echo "A client with the IP address '{$client->remoteAddress}' sent: {$message}\r\n";
    }
);
```
The argument function will get called every time a client sends a message.

### respond

This function is called when ever a client sends a message and then passes the client along with the message received to the function you pass to [init](#init) function.  

**NOTE:** DO NOT CALL THIS FUNCTION MANUALLY

### add

This function adds a client to the list of active clients and assigns an Array object containing three keys:  
```
"verified" => false,
"key"      => null,
"ip"       => "CLIENT_IP"
```

These three keys can be used to verify a client and authorize it (if necessary).  
The keys can be get using [get](#get) function & set using [set](#set) function.  

**NOTE:** DO NOT CALL THIS FUNCTION MANUALLY

### remove

This function removes a client from the list of active clients.  

**NOTE:** DO NOT CALL THIS FUNCTION MANUALLY. IF YOU NEED TO REMOVE A CLIENT, JUST CLOSE THE CONNECTION USING `$client->close();`

### set

This function sets the data associated with the client.  
**Example:**  
```
\APLib\WebSockets::set($client, $data);
```

**NOTE:** $data COULD BE ANYTHING AND WILL OVERRIDE THE EXISTING DATA.

### get

This function gets the data associated with the client.  
By default, this function would return the Array object assigned with the client in [add](#add) function.

## Examples

 - [A simple server](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/Simple-Server/)
 - [Bind address '0.0.0.0'](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/All-Interfaces-Server/)
 - [API server](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/API-Server/)
 - [Apache2 mod_proxy_wstunnel server implementation](https://github.com/almapro/APLib-Examples/tree/master/WebSockets-examples/Apache2-Proxy-Server/)