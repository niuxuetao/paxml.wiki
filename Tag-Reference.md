## ```<rest>```

This acts as a RESTful client to talk to a REST-compliant server.

Parameters:

* **target**: the url of the REST service
* **method**: the method of the REST service that is supported by the server, could be get/post/delete/put
* **contentType**: the "Content-Type" header in the request, defaults to "application/json"
* **value**: the request body. If it is Paxml data structure, then this tag will automatically serialize the data structure into either xml or json depending on the contentType parameter.
* **xmlRootTag**: in case automatic request xml serialization happens, the the root tag of the xml request body. Defaults to "request".
* **xmlRootListItemTag**: in case automatic request xml serialization happens, and the data structure is a list, this determines the list item tag name in the xml.
* **username**: the username of HTTP-basic-auth
* **password**: the password of HTTP-basic-auth
* **simple** (defaults to true): runs in simple (true) more or in advanced (false) mode. Simple mode means any 4xx or 5xx HTTP response code from server will cause runtime exception hence terminate execution, and the result of running this tag is the response body. Advanced mode means any HTTP response code will not break the execution, and the result of running this tag is a complex structure which contains peoperties: ```.code``` (being the response code), ```.headers``` (being the response headers map), ```.body``` (being the response body).
* **parseResponse** (defaults to true): true to parse response body into Paxml data structure, false to leave the response body as string.

