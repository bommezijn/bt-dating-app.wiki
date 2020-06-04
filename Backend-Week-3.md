# Theory

[HTTP Statusses](https://httpstatuses.com/)
[Using Middleware Express](https://expressjs.com/en/guide/using-middleware.html)

# Input

With Express 4.X the bodyParser needs to be defined explicitly

Example of parsing database data from Express to the webpage.
Send data to /updateUser && render /user page.
Give it
```jsx
// ./app.js
const bodyParser = require('body-parser');
app.use(bodyParser.urlencoded({extended: true})); //accept any type
app.use(bodyParser.json()); //parse as json
```

```jsx
// ./index.js
  router.post('/updateUser', (req, res, next) => {
    const item = {
      name: req.body.name,
      age: req.body.age,
      gender: req.body.gender,
    };
    const id = req.body.id;
    dbCollection.updateOne({'_id': new ObjectId(id)}, {$set: item}, (err, result) => {
      if (err) throw err;
      console.log(`User ${req.body.id} updated`);
      dbCollection.find().toArray((err, result) => {
        if (err) throw err;
        res.render('./user', {
          allUsers: result,
        });
      });
    });
  });
```

----
CRUD for preferences

|  |  |
|---|---|
|**create**|object of filter to filter through users|
|**read**|retrieve object of users after filter|
|**update**|update object of filter|
|**delete**|delete a preference from preferences array|

# Sources
[* See sources](../wiki/Sources#backend-week-3)