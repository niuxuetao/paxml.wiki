## ```<rest>```

This acts as a RESTful client to talk to a REST-compliant server.

Parameters:

* **simple** (defaults to true): runs in simple (true) more or in advanced (false) mode. Simple mode means any 4xx or 5xx HTTP response code from server will cause runtime exception hence terminate execution, and the result of running this tag is the response body. Advanced mode means any HTTP response code will not break the execution, and the result of running this tag is a complex structure which contains peoperties: ```.code``` (being the response code), ```.headers``` (being the response headers map), ```.body``` (being the response body).

