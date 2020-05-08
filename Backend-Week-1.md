
# Package
- [x] 1. Create boilerplate
- [x] 2. Install a package (google-auth-library) (don't forget to download the Service Account Credentials JSON)[https://github.com/googleapis/google-auth-library-nodejs#download-your-service-account-credentials-json-file]
- [x] 3. improve *dev experience* (install nodemon)
- [x] 4. Create runscripts (run, serve, build)


## Q/A Ask yourself upon completion:
* **How does require work under the hood?**
*Node runs a single-threaded JS engine (specifically google V8 engine) outside a browser. It does this in an async way, which means it continues it jobs and will reply back when it receives an answer.*
* **What's the difference between dependencies and devDependencies?**
*One is for running the program while the other is for developing the program but is not needed in prod.*
* **What are the differences between global and local dependencies?**
*Global dependencies will be installed on the machine while local is just for that project it is installed in.*
* **What tasks can you run with npm run scripts?**
*`npm run scripts` runs the scripts object from `package.json`.*

# Serve
- [x] 1. Create a server (with express) (`npx express-generator`)
- [x] 2. Create multiple routes
- [x] 3. If route does not exist respond with 404
- [x] 4. Serve  static files. (JS, CSS, IMG)

## Q/A Ask yourself upon completion:   
* **How does the `app instance` work? What makes it possible you can do things like `app.get`  or `app.listen`?**
  
  *From reading the express documentation   the `app` object denotes the express application, this way it creates an instance of the `express()`. This in turn creates the application which is a top-level function that is exported by the express module which we called in with npm.   And because it is a function we can invoke methods such ass `/listen` and `.get`*.

* **What are the `req` and `res` parameters?**   

  *`req` and `res` are HTTP Request and HTTP Response to the middleware function. The naming of these args is purely a convention.*
* **The confusing part is that your laptop is both the client and the server. It's a `local development` environment.**.   

  *The confusing part for most people I guess is that your laptop is running a server via the command line while 'deploying' your pages. That is why it is called local development, you are developing in a local environment unaffected by the big bad internet*.

----

(Installed express with nodemon so I don't have to restart the damn server)[https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/skeleton_website]

----

## Comments about this week

Assignments were doable and understandable after reading into it and helped me progress through express which I have been stuck on in the past.