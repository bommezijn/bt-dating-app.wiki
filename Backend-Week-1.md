
# Package
- [x] 1. Create boilerplate
- [x] 2. Install a package (firebase)[https://github.com/firebase/firebase-js-sdk]
- [x] 3. improve *dev experience* (install nodemon)
- [x] 4. Create runscripts (run, serve, build

**Installed packages**
  * dependencies
    * assert
    * body-parser
    * dotenv
    * dotenv-expand
    * express
    * express-session
    * mongodb
  * devdependencies
    * eslint
    * esling-config-google
    * nodemon
    
## Q/A Ask yourself upon completion:
* **How does `require` work under the hood?**
*Node runs a single-threaded JS engine (specifically google V8 engine) outside a browser. It does this in an async way, which means it continues its jobs and will reply back when it receives an answer.  And `require` is a preinstalled module from Node which loads another module on the server by linking the path to the module with a variable to access the module functionalities*
* **What's the difference between dependencies and devDependencies?**
*One is for running the program while the other is for developing the program but is not needed in prod.*
* **What are the differences between global and local dependencies?** 
*Global dependencies will be installed on the machine while local is just for that project it is installed in.*
* **What tasks can you run with npm run scripts?**
*`npm run scripts` runs the scripts object from `package.json`. Scripts that you would run often and want it to be quickly accessible. ex: `npm run devstart` in my project runs `nodemon ./bin/www`.*

## Things I have done

I created the repo initialized git and npm and the first few actions were:
* `npm install i -g nodemon` to install a server reload tool so I don't have to restart the server.  Did this globally as I would most likely use this in more projects. If I wanted it solely for this repo `--save-dev` would've done the trick.
* `npm i lodash --save-dev` to install lodash and make an example of requiring the module, creating two variables `const _ = require('lodash');` && `const _array = require('lodash/array');`. With this module I made a Verrrrry quick example of chunking an array.
* Installed _Google-Auth_Library_, uninstalled it with `npm uninstall [PACKAGE]` installed _Twillio-chat_, uninstalled that one and finally installed and kept _firebase_ as a dependency.

# Serve
- [x] 1. Create a server (with express) (`npx express-generator`)
- [x] 2. Create multiple routes
- [x] 3. If the route does not exist respond with 404
- [x] 4. Serve static files. (JS, CSS, IMG)

## Q/A Ask yourself upon completion:   
* **How does the `app instance` work? What makes it possible you can do things like `app.get`  or `app.listen`?**
  
  *From reading the express documentation   the `app` object denotes the express application, this way it creates an instance of the `express()`. This, in turn, creates the application which is a top-level function that is exported by the express module which we called in with npm.   And because it is a function we can invoke methods such ass `/listen` and `.get`*.

* **What are the `req` and `res` parameters?**   

  *`req` and `res` are HTTP Request and HTTP Response to the middleware function. The naming of these args is purely a convention.*
* **The confusing part is that your laptop is both the client and the server. It's a `local development` environment.**.   

  *The confusing part for most people I guess is that your laptop is running a server via the command line while 'deploying' your pages. That is why it is called local development, you are developing in a local environment unaffected by the big bad internet*.


## Things I've done
* With the use of `npx express-generator` created a boilerplate for the project with pug(jade).
    * The `npx [PACKAGE]` doesn't install a package but rather execute the package(binary). The real magic in `npx` is that you can execute a package that wasn't installed. For example _express-generator_
* Created a new route in the *index.js*. by using the `.get` method I can tell express that when I navigate to /about, it needs to open the about page.
    ```jsx
    /* GET about page */
    router.get('/about', function(req, res) {
      res.render('about', {title: 'About me', name:'Nathan'});
      router.use(express.static('public'));
    });
    ```
    This creates a route to the about page with two parameters `title`,`name` and allows the route to serve static pages such as images, css and JS by telling express to bind an application-level middleware to an instance, in this case to the variable that has been bound to express and `express.router()`.
* the `404 response` was created automatically for me by express-generator. But can be found in [app.js on line 25](https://github.com/dewarian/bt-dating-app/blob/c7483a81adb840aa530f3562fde60f4d3cc73771/app.js#L25).
    Express uses the package `http-errors` to create an easier way of handling HTTP errors.
* As mentioned above, added express routing to use static files within the /about route. Here it reads the folder public for any static files. (Layout.jade)[views/layout.jade] also uses static files to style and add javascript to the pages.
    * To finish the assignment I added an image to the about page and to the 404 response.
----

(Installed express with nodemon so I don't have to restart the damn server)[https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/skeleton_website]
[Difference between NPM and NPX](https://stackoverflow.com/questions/50605219/difference-between-npx-and-npm)

----

## Comments about this week

Assignments were doable and understandable after reading into it and helped me progress through express which I have been stuck on in the past.

Changed the package from google to firebase to make the chat functionality achievable.