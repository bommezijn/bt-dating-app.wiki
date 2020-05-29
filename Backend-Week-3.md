# Theory

[HTTP Statusses](https://httpstatuses.com/)
[Using Middleware Express](https://expressjs.com/en/guide/using-middleware.html)

# Input

With Express 4.X the bodyParser needs to be defined explicitly
```jsx
// ./app.js
const bodyParser = require('body-parser');
app.use(bodyParser.urlencoded({extended: true})); //accept any type
app.use(bodyParser.json()); //parse as json
```

```jsx
// ./index.js
router.post('/filter', function(req, res) {
  const minAge = req.body.minAge;
  const maxAge = req.body.maxAge;
  const distance = req.body.distance;
  const sexPref = req.body.sexPref;
  res.render('post', {
    title: 'sent Data', minAge: minAge, maxAge: maxAge, distance: distance, sexPref: sexPref
  });
});
```

----
CRUD for preferences

create: object of filter to filter through users
read: retrieve object of users after filter
update: update object of filter
delete:

# Sources
https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes
[* See sources](../wiki/Sources#backend-week-3)