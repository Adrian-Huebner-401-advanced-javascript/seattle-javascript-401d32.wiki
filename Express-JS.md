# Express

* What is Express?
  * Express: A framework used to build HTTP powered APIs in Javascript
    * Pretty framework centric

* What is a Framework? vs What is a Library?
  * Framework: General "blank" application that can be easily customized into a wide variety of specific real applications
    * Gives you a lot of code, and let's the developer add small pieces of their own code
  * Library: Collection of non-volatile resources used by the computer
    * Gives you small pieces of code, that you fit into your larger code base

* Non opinionated. This means it's going to make a lot of decisions for you
  * It wants you to be able to make all the things

* What is React?
  * Kind of in the middle of a framework and a library, but a little more on the library side

## Middleware
* A piece of functionality that sits between the incoming request, and outgoing response

## HTTP Routes
* 200: OKAY, this means that everything went as expected
* 404: not found, when the specified location does not exist
* 401: Unauthorized, user lacks authorization credentials 
* 400: bad request, when the client has improper request formatting
* 500: server error, this is the worst case scenario

## Function Currying
* A function that returns another function

```js
// server.js
// installs needed:
  // npm init -y
  // npm install express jest superagent
  // npm install eslint

'use strict';

const express = require('express');

const app = express();
app.use(express.json());

// memory based data storage
// stores post objects
const db = [];

function LOGGER(request, response, next){
  console.log('${request.method}');
  next();
}

function logNumbers(request, response, next){
  console.log('Here are you're numbers', request.numbers);
  next();
}

function addsNumbers(request, response, next){
  request.numbers = [1,2,3];
  next();
}

/**
* @returns {array} db, status code 200 [...posts];
* @returns {error} status code 500 - server error
*/

app.get('/posts', (request, response) => {
  response.json(db);
});

app.post('/posts', (request, response) => {
  const newPost = {
    name: request.body.name;
    content: request.body.content;
  };
  db.push(newPost);
  response.json(newPost);
});

// app.patch();
// app.delete();

module.exports = {
  app,
  start: () => {
    app.listen(process.env.PORT || 3000, () => {
    console.log('my server is running on 3000');
    });
  },
}

// __tests__/routes.test.js

// npm install --save supertest

'use strict';

const server = require('server.js');
const supertest = require('supertest');
const mockRequest = supertest(server.app);

describe('Testing Server Routes', () => {
  it('Should send an array of posts', () => {
    mockRequest.get('/posts')
      .then(results => {
        expect(results.status).toBe(200);
        expect(results.body.length).toBe(0);
        done();
      });
  });
  it('Should post a new post', (done) => {
    mockRequest
      .post('/posts')
        .send({name: 'post1', content: 'my first post'})
        .then(results => {
           expect(results.status).toBe(200);
           expect(results.body.name).toEqual('post1');
           done();
        });
    });
});

// index.js

```

```js
// function currying

function myCurriedFunction(name){
  return function(greeting){
    return '${greeting} ${name}'
  }
}
```

### Documentation

npm install --save express-swagger-generator
- Create a folder called: docs
  - In that folder, have a folder: configs
     - jsdoc.config.json
     - swagger.js
       - It's going to bring in new stuff and is going to run some documentation for us