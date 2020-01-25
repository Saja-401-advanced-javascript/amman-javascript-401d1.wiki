# HTTP and REST

## Hyper Text Transfer Protocol (HTTP)
 a stateless request-response application layer protocol.
Used to build: 
- distributed
- collaborative
- hypermedia information systems 
In the client-server computing model a host designed to provide a service is called a server. 
 HTTP is often associated with serving .html files but is also used to transfer images, videos, .json, .xml, binary executables, and much more

### HTTP Requests
* The first line of the request contains the METHOD, URL, and HTTP VERSION
* The following lines are the request HEADERS,  A header is a key value pair separated using a colon. Headers containing more than one value separate each value using a semicolon.
* Safe methods : should only be used for information retrieval and should not change the server state.
* Idempotent methods: means if two identical requests are made they should get an identical response.
* Cacheable: means the client should be able to cache the response.

### HTTP Response
* The first line of the response contains the HTTP VERSION, STATUS CODE, and STATUS MESSAGE.
* The following lines are the request headers and are formatted exactly the same way as the request headers.

## REST
 Is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state. 
 
A “RESTful Endpoint” is a URI that identifies the resource.
Example:
 RESTful Endpoint: http://api.server.com/api/v1/people

http:// - Protocol/Scheme
api.server.com - Domain or Server
/api/v1 - API Endpoint
/people - The resource (This identifies a collection: all people)
/people/12345 - A more specific resource: The person with id 12345.

### REST Documentation (Swagger)
The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)