Each service has a method called buildRequest and receive a ApiRequestBuilder instance as a first argument. This object is used to create a request that will be send to a remote server.

## Building the request

#### withMethod 

When creating a request, you are expected to provide the HTTP method you wish to perform. You can specify any method you'd like, including a custom method that might not be part of RFC 7231 (like "MOVE").

You can create and send a request using methods on a client that map to the HTTP method you wish to use.

Common HTTP methods

* GET
* POST
* HEAD
* PUT
* DELETE
* OPTIONS
* PATCH

````php
$requestBuilder->withMethod ('GET');
````

#### withUri

When creating a request, you can provide the URI as a string or an instance of Psr\Http\Message\UriInterface.

````php
$requestBuilder->withUri('http://jsonplaceholder.typicode.com/posts/');
````