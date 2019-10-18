# Mongo and NoSQL

## SQL vs noSQL

### Pros and Cons of these two database types
* SQL is relational: connects tables with other tables
* One universal language that all tables/dbs share
* But it can be restrictive when we need things to change
  * It requires predetermined tables and fields
  * This lets use do really powerful like JOINS
* noSQL does not have a universal language, but is more dynamic
  * We can alter values and add properties to 'collections' much more easily
  * We have to be careful about corrupting previous values

### Mongo
* Our noSQL flavor: 
   * Mongoose: ORM (Object-Relational Mapping)

```js
'use strict';
const mongoose = require('mongoose');
const MONGOOSE_URI = 'mongodb://localhost:27017/class05'
mongoose.connect(MONGOOSE_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

const Messages = require('./models/messages-schema');
const handleCreate = () => {
  const newMessage = new Messages({text: 'I should be uppercased'});
  newMessage.save()
   .then(message => console.log(message))
   .catch(err => console.log('whoops', err));
}

const handleFetch = () => {
  Messages.find('bad')
  .then(allMessages => console.log(allMessages))
  .catch(err => console.error(err));
}

handleCreate();

// schema file: (models/messages-schema)

'use strict';
const mongoose = require('mongoose');
const messages = mongoose.Schema({
  text: { type: String, required: true},
  createdAt: { type: Date, required: true, default: new Date() },
  updatedAt: { type: Date, required: true, default: new Date() }
})

messages.post('find', function(record) {
  console.log(record);
})

messages.post('save', function(record) {
  record.text = record.text.toUpperCase();
})

const model = mongoose.model('messages', messages);
module.exports = model;
```
`npm init -y`
`npm install --save mongoose`
`mongod --dbpath db`
* You will need a db file in your tree

### Testing
* We will be using Super Goose that will be provided to us

```js
// file: __tests__/supergoose.js

'use strict';

const mongoose = require('mongoose');
const MongoMemoryServer = require('mongodb-memory-server').default;

let mongoServer;

async function startDB(){
  mongoServer = new MongoMemoryServer();
  const mongoURI = await mongoServer.getConnectionString();
  const mongooseOptions = {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  }
  await mongoose.connect(mongoURI, mongooseOptions);
}

async function endDB(){
 await mongoose.disconnect();
 beforeAll(startDB);
 afterAll(stopDB);
 if (module.parent){
   describe('supergoose', () => {
     it('can connect', async () => {
       expect(mongoose.connection.db).toBeDefined();
     })
   })
 }
}


// file: __tests__/messages.test.js

'use strict';

const Messages = require('../models/messages-schema');
// const messages = new Message;
require('./supergoose.js')

describe('Messages Model', () => {
  it('Can create a new message', (done) => {
    const newMessage = new Messages({text: 'texting messages'})
    newMessages.save()
      .then(message => {
        expect(message.text).toBe('testing messages');
        done();
      }) .catch(err => {
          console.log(err)
    });
  });
})
```