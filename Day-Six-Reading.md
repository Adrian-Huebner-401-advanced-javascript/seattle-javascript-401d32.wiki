# Class Day Six Readings

## HTTP: The Protocol
* HTTP: Hypertext Transfer Protocol

### Helpful Hints, Status Codes:

* 1xx: Informational Messages
* 2xx: Successful
  * 202 Accepted
  * 204 No Content
  * 205 Reset Content
  * 206 Partial Content
* 3xx: Redirection
  * 301 Moved Permanently
  * 303 See Other
  * 304 Not Modified
* 4xx: Client Error
  * 400 Bad Request
  * 401 Unauthorized
  * 403 Forbidden
  * 405 Method Not Allowed
  * 409 Conflict
* 5xx: Server Error
  * 501 Not Implemented
  * 503 Service Unavailable

## What is RESTful API?
* API = Application Program Interface
  * Has a structured request and response

### What is Restful?
* Representational State Transfer
  * Can be used by virtually any programming language
  * Relies on a stateless, client-server protocol, almost always HTTP

### HTTP Methods
* GET: Retrieve data from a specific source
* POST: Submit data to be processed to a specific resource
* PUT: Update a specified resource
* DELETE: Delete a specified resource
* HEAD: Same as get but does not receive a body
* OPTIONS: Returns the supported HTTP methods
* PATCH: Update partial resources