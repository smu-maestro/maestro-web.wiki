First things first, you need to include the Parse SDK in your project:

`npm install --save parse`

Include the package wherever you need to call the backend using:

```javascript
const Parse = require('parse') //ES5 include
```

or

```javascript
import { Parse } from 'parse' //ES6 module
```

Afterwards, to configure Parse, you need to add the following lines, replacing the serverURL if needed:

```
Parse.initialize('maestroBackend');
Parse.serverURL = 'http://localhost:1337/parse';
```

To query the database, you need to create a query object that takes the object name you're looking for in the constructor:

```javascript
var query = new Parse.Query('lesson');
```

If you need to just list all the returned ObjectId's for later queries, you need to actually run the query:

```javascript
query.find()
```

This is a promise. You can either use callbacks or promises to extract the data. Using promises, if you want to just print the returned ObjectIds, it looks like this:
```javascript
query.find()
.then((results) => {
  results.forEach((result) => {
    console.log(result.id);
  });
});
```
If you want to get the first lesson, one way of doing that is: 
```javascript
var query = new Parse.Query('lesson');
query.find().then((results) => {
  return query.get(results[0].id);
}).then((result) => {
  console.log(result.attributes);
});
```
Notice that instead of using find() to get the individual lesson, you use .get(). This function takes a single parameter: the ObjectId you're looking for. If you wanted to query a different object type, you would create a second query inside the first promise.

TODO: Update for dynamic quizzes.

