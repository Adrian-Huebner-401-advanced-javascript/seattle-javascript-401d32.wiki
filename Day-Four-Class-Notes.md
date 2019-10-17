# Day Four Class Notes

## Data Modeling
* Data Modeling: Process of taking real world data and finding a correlation in a computer language
* Data Types in JS:
  1. Objects: Representing multiple types of differing data
  2. Arrays: Representing similar types of data
  3. String: Great for representing organic language
  4. Number: Representing things that require arithmetic operations
  5. Boolean: Things with binary state
* Starts conceptually it needs to move to a stated logic
* The output of data modeling which is known as a schema

## Core Behaviors of Modeling
* CRUD
  1. Create
  2. Read
  3. Update
  4. Delete (Destroy)

### Interfacing with our data
* What is our API?
  * API = Application Programming Interface
* The specific means in which data models interact with our layer
  * SQL db, mongoDB, etc
* Normalization and Validation
  * Shaping data so that it's consistent and scalable

Interface:
```js
let categories = new Category();
catergories.create({name: 'My Name is Here'}); //Create
categories.get(); //Read
categories.update(1, {name: 'Test'}); //Update
categories.delete(1); //Delete(Destroy)
```

Persistant Layer:
```js
class categories {
  constructor(schema){
    this.schema = schema;
    this.data = [];
  }
  delete()
  get()
  update()
  create()
}
```

Lab Demo:

```js
'use strict';
const schema = {
  id: {type: String, required: true},
  text : {type: String, required: true},
  createdAt : {type: String, required: true},
  updatedAt: {type: String, required: true}
}

class Messages {
  constructor() {
    this.schema = schema;
    this.data = [];
  }
  get(id) {
    let response = this.data;
    if(id){
      response = response.filter((message) => message.id === id);
    }
    return response;
  }
  create(record) {
   let newMessage = this.sanitize(entry);
  }
  update() {

  }
  delete() {

  }
  sanitize(entry) {
   let record = {}
   //runs the check on whether or not you should be able to modify any part of the data(creating and updating)
   //check the type for keys
   //also make sure our output matches the schema without putting to much effort on the user
   Object.keys{this.schema}.forEach(field => {
     if(this.schema[field].required){
       record[field] = entry[field];
       if(entry[field]){
         record[field] = entry[field];
       }
     } else() {
       if(field === 'id') {
         record.id === uuid();
       } else if (field === 'createdAt'){
         record.createdAt = new Date();
       } else if (field === 'updatedAt'){
         record.updatedAt = new Date();
       }
     } else {
       
     }
   });
  }
}

module.exports = Messages;
```