# Day Three Class Notes

## JS Event Loop
* Our runtime is the v8 engine
  * This provides our JS with an ecosystem in which our code can execute
  * Built in is the JS Event Loop
     * Call Stack
     * Callback Queue
* JS is single threaded which means only function can run at one time
* v8 says what happens if there is a large function that takes a long time to work, we don't want that to lock up our UI or other things, we are going to let this process run in another place and then run the other functions
* If another function depends on what the larger function returns. WHAAAAT DOOO?
* v8 says 'Yo I got you fam: ASYNC!!!'
* Promises, Callbacks, Async/Await

### Callback
* A function that is to be executed after another function has been finished
* Design pattern for Async

```js
// this function will be used to offload functionality
function callback(data){
  console.log('callback!!!!!', data);
}

function DoesABunch(cd){
  const data = fetch('www.google.com')
  cd(data);
}

DoesABunch(callback); 
}
```

### Promises
* A special type of Function, created with a constructor

```js
const handle Data = () => {
  // get Data and manipulate
}

const errorFirst = (err,data) => {
  if (err) throw err;
  return data;
}

const longTask = (data) => new Promise((resolve, reject) => {
 // specify conditions that satisfy pass / fail
 if (!data) {
  reject(errorFirst('Uh ohhh!'));
 } else {
   resolve(data);
 }
});

longTask(true)
  .then(data => {
     console.log(data)
     return data
   })
  .then(newData => console.log(newData))
  .catch(e => console.warn(e));

const util = require('util');

// util.promisify(function) => returns that function as a promise

const someFunction = (word, cb) => {
  cb(null, word);
}

const promisify = (fn) => (...args) => {
  return new Promise((resolve, reject) => {
    fn(...args, (err, data) => {
      if (err) {
        reject(err);
      } else {
         resolve(data);
      };
    });
  });
};

let promiseSomeFunction = promisify(someFunction);

promiseSomeFunction('My Awesome promise function')
  .then(console.log)
  .catch(console.warn(e));
```

### Async / Await
* Takes small bit of nastyness that can occur in Promise and removes that
* Uses a special syntax for forcing async consideration
```js

// We want to allow no blocking async functionality similarity 

let request(url) => {
  if(url){
  return JSON.stringify({data: "Jacob"});
  } 
  return {error: 'something went wrong'};
}

async function getData(url) {
  try {
    let result = await request(url);
    console.log(result);
  } catch(e) {
    console.warn(message: 'Whhooooppps!');
  }
  let result = await request(url);
  console.log(url);
}

// console.log(getData(url: 'www.google.com'));
getData(url: false);
```

### ASYNC stuff for lab

``` js

// all in asnyc.js

//need to link 

const handler = (err, data) => {
  if (err) {
    console.warn(err);
    return;
  }
  console.log(data);
}

const doCallback = (args, cb) => {
  setTimeout (() => {
    cb(null, args);
  }, 1000);
}

const doPromise = (args) => {
  return new Promise((resolve, reject) => {
    args ? resolve(args) : reject(reason: 'OHHHH NOOOO');
  })
}

module.exports = {
  handler,
  doCallback,
  doPromise
}

// all in __tests__/async.test.js

const asyncModule = require('../lib/async');

let warn;
let log;
let err;

describe('tests our generic logs from handler', () => {
  beforeEach(() => {
    warn = jest.spyOn(global.console, 'warn').mockImplementation(() => {})
    log = jest.spyOn(global.console, 'log').mockImplementation(() => {})
    err = jest.spyOn(global.console, 'error').mockImplementation(() => {})
  });
  afterEach(() => {
    jest.restoreAllMocks();
  });
  it('should use the appropriate log', () => {
    const errorMessage = 'oh no';
    const data = null;
    asyncModule.handler(errorMessage, data);
    expect(warn).toHaveBeenCalled();
    expect(error).not.toHaveBeenCalled();
    expect(log).not.toHaveBeenCalled();
  });
  it('Testing doCallback', () => {
    let data = 'hello';
    let myHandler = (err, data) => {
       expect(err).toBe(null);
       expect(data).toEqual(testData);
       done();
    }
    asyncModule.doCallback(testData, myHandler);
  });
})
```

### Buffers
* Built in object, global

```js
const data = Buffer.from('hair', 'UTF-8');
// 68 61 69 72
console.log(data);
// converting it back to the original string
// hair
console.log(data.toString());
//68616972
console.log(data.toString('hex'));
//104
console.log(data[0]);
data[1] = 111;
//hoir
consol.log(data.toString());
```

### File.Reader.js
*fs = file system
```js
const fs = require('fs');

const showFile = (err, data) => {
  if(err) {
    throw err;
  } else {
    console.log(data);
  }
}

const reader = (file, callback) => {
  fs.readFile(file, (err, data) => {
    if(err) {
      callback(err);
    } else {
      callback(null, data.toString());
    }
  });
}

reader('../data/test.txt', showFile);
```