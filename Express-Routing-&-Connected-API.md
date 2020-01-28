# Routing
Routing refers to how an application’s endpoints (URIs) respond to client requests. 

## Route methods
A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.

## Route paths
 in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.

## Route handlers
You can provide multiple callback functions that behave like middleware to handle a request. The only exception is that these callbacks might invoke next('route') to bypass the remaining route callbacks. 

## Response methods
The methods on the response object (res) in the following table can send a response to the client, and terminate the request-response cycle.

