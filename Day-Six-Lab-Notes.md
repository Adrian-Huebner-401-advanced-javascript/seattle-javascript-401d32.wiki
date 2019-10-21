# JSON server
* A light weight, json powered REST HTTP server

* Install: npm json-server
* json-server db.json

## Tree
* node_modules (folder)
* db.json
* package-lock.json
* package.json

```js
//db.json file
{
  "categories": [
     {
        "test": "my sweet category"
     }
  ]
}

//server.js

'use strict';

const jsonServer = require('json-server');
const server = jsonServer.create();
const route = jsonSever.router('db.json');
const middlewares = jsonServer.defaults();

router.render = (req, res) => {
   res.jsonp({
      results: res.locals.data,
   })
}

server.use(router);
server.use(middleware);
server.listen(3000, () => {
   console.log('Json-server awaiting requests');
})
```
## Swagger
* Tool to document API

### Swagger Inspector

```json
// routes.json
{
   "/api/": "/$1",
   "/api/*/*": "/$1/$2"
}
```