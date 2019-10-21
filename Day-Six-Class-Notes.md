# HTTP and Rest

* WRRC = Web Request, Response Cycle
* HTTP = Hyper Text Transfer Protocol
   * The language that machines use to communicate over the web
   * Starts with a verb like: get, post, patch, delete
   * Includes a location: localhost: 3000 + (/apps, /categories)
   * Always has a request and a response

## HTTP in a Restful Way
* REST = Representational State Transfer
* A client(browser) wants some info, is going to request 
   * A design pattern that utilizes HTTP
### Restfulness
* Our HTTP verbs represents what action is being performed
   * GET (always for fetching)
   * POST (always creating)
   * PATCH/PUT (change an item, replace an item)
   * DELETE (removes an item)
* REST
   * Our location is always going to include a resource
   * If we are fetching categories we are always going to be fetching '/categories'
       * If we want to do specific things add parameters
   * For every resource we represent the functionality performed with a verb and a resource

### Design Pattern: Representing State
* Our backends are stateless, they don't care about user is logged in, anything that the user is doing on the front end. All they know is: I need to handle this one request.
* Return appropriate requested information
* The client is responsible for state
   * It traditionally saves this to its URL