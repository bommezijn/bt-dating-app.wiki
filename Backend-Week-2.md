# Playground

## [Express.js (Workshopper)](https://github.com/azat-co/expressworks)
  Didn't get it to work because of node not recognizing the `expressworks` command.

## [Frontend vs Backend (article)](https://zellwk.com/blog/frontend-vs-backend/)
The story of a guy that was shocked that it was hard to learn backend eventhough it also was javascript.  
The way how he explained the difference of frontend and backend is pretty smart IMO.
> * Frontend is about perception   
> * Backend is about communication   
  -zellwk, 24-7-2019, https://zellwk.com/blog/frontend-vs-backend/

![](https://zellwk.com/images/2019/frontend-vs-backend/server.png)
This is what zellwk means with backend, the communication layer between the frontend and the database (or API).

With frontend, you have to think about how it is perceived while with backend you have to think differently, it has to work and it should communicate with the other side.
Zellwk's biggest advice is *Don't assume you know anything about what you're learning*

## [Unfurl (tool)](https://dfir.blog/unfurl/)
![image](https://user-images.githubusercontent.com/13199349/81546105-2a1c1c80-937a-11ea-8174-2c5dcd27f603.png)
A tool that explodes the link into different sections, when selecting + hovering a block it will give you a short desciption what that part is / does.

[Video about request and response by Danny de Vries](https://www.youtube.com/watch?v=IRQd5DZRRvg)
To show the visual elements of a page in the browser, the browser requires the resources. This it gets by asking the server to give it to the browser. This is called a request, the receiving part is calledd a response. 

This happens over HTTP. This is good for textual and image resources. it uses a URL(Universal Resource Locator) to reference to the web resource. In the diagram below from the [Youtube video from Danny de Vries](https://www.youtube.com/watch?v=IRQd5DZRRvg) it explains all the facets of an URL. 

![Blow-out diagram of an URL](https://user-images.githubusercontent.com/13199349/81546872-4a001000-937b-11ea-869c-f8f8a1bda84f.png)

A search term, will be a query in the URL, for example Google adds a query when you search for a term
> `https://www.google.com/search?q=backend&`


# Assignments

## Query

Learn about URL's, Queries, and parameters to do some dynamic routing.
  With this assignment, I am going to explore `route paths` to send different filetype when the user requests a specific route. Ex: going to /mp3 will send an mp3 file instead of a webpage.
  I would also find what will happen when you enter different params in the URL and retrieve the logs of those `route parameters` to the server.

[See express.js routing for documentation about routing](https://expressjs.com/en/guide/routing.html)

----

I got it working with an example from digitalocean about receiving images based on the URL you are giving it.

17 mei  
https://www.digitalocean.com/community/tutorials/nodejs-res-object-in-expressjs
https://expressjs.com/en/api.html#res.type
https://www.hostingadvice.com/how-to/nodejs__dirname/
https://github.com/broofa/mime#mimelookuppath

## Templating

With the assignment templating, I will learn more in-depth about how to use the templating engine, for example, dynamically render data and create components and partials for the application.

1. Try out a couple of templating engines such as pug, ejs, or handlebars. Pick one with your team and install it in your project.

----
in the gh-pages repo I switched the _view engine_ to ejs.
_update 25 May 2020_ Updated master to EJS. I prefer ejs over pug (formerly jade) as it is more to vanilla since pug (formerly jade) has a very different structure.

## Comparison chart*
|    ➖ ❌ ✅       | PUG  | EJS  | Handlebars  | VUE  |
|---                 |---   |---   |---          |---   |
| Clear Syntax       |  ➖ | ➖   |  ✅         | ➖  |
| Partials           |  ✅ | ❌   |  ✅         | ✅  |
| Error Handling     |  ❌ | ✅   |  ➖         | ✅     |
| Logic (ex. for/if) |  ✅ | ✅   |  ❌         | ✅✅✅     |
| Readability        |  ✅ | ✅   |  ❌         | ✅  |
| Documentation      |  ✅ | ✅   |  ❌         | ✅  |
| Ranked by slant    | #1   | #5   |  #2         |  #3  |

[* See sources](../wiki/Sources#backend-week-2)

1. Then, instead of responding with HTML files (previous week), create views and try to render a page using the templating engine.
Master branch responds with different page rendered from partials.

2. Render dynamic data using your templating engine.
  Not sure where to start? You can store an array or object on the server and inject the data into the view.

4. Explore the features of the templating engine. Many templating engines have:
    * includes; insert contents of files into another.
    * conditionals; if statements
    * mixins; create reusable blocks of HTML

5. Create different partials and lay-outs (includes) for components of your page e.g., header, footer, or a form.
Created, /filter inserts x amount of cards based on the JSON file.
# Ask yourself upon completion:
remember to make it meaningful and carefully think about how you structure your data. otherwise you end up having something like my object cards with hidden preferences

* **How does express combine the data from the server with the templating?**
Express sends data with the template to populate and create the elements with the engine.
I created a static link to serve the form but also make two cards with data.

* How do partials work? Can you set-up a folder structure for your component system?
  Partials can connect via a single line of code (layouts which EJS doesnt have works without linking).
  APA GEN> https://www.includehelp.com/node-js/ejs-partials.aspx
