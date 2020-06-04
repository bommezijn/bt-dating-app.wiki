# Week 4 - Database connection

## Theory
Before you start, you'll probably want to read a bit about Databases, JSON, and MongoDB. We'll cover this in the lecture, but make sure you fully understand these concepts, the resources below can help.

## Playground

There are plenty of different databases. The following list is an overview of all types of databases.
* Centralised database.
* Distributed database.
* Personal database.
* End-user database.
* Commercial database.
* NoSQL database.
* Operational database.
* Relational database.
* Cloud database.
* Object-oriented database.
* Graph database.

The following image divides the type of databases in categories of type. For this course, we will focus on NoSQL and relational databases and why this project will benefit from a NoSQL database such as MongoDB.

![](https://www.tutorialspoint.com/assets/questions/images/113180-1532341943.jpg)

### SQL
Relational Database Management System (RDMS)
fixed schema
**Pros**  
✅ Strong enforced consistency _(well designed & pre-defined schema)_  
✅ Fixed schema _(normalized)_  
✅ Best for data validity & dynamic query support  
✅ SO MUCH EXPERT SUPPORT _(SQL is aged)_.  

**cons**  
❌ Specified Structured query language (SQL) _(would mean an extra language to learn if the developer has no previous experience)_.  
❌ Costs to scale

### NoSQL
non-relational Database Management System (DMS), Used for large sets of distributed data.  
Database is called a document.

**Pros**  
✅ Scaleable  
✅ No fixed schema _(de-normalized)_  
✅ Big Data storage needs  
✅ No specific declarative query language _(no standard interface)_   
✅ Best for fast data and scaling  

**cons**  
❌ Not a good fit for complex queries  
❌ No standard interface  
❌ Limited to community support (1998 first call, but still RDMS, 2009 first real NoSQL )

### My choice
In the Pro/Con list I specifically searched for pro's and con's that fit my application, budget and needs.  
Herein I found that my application needs to be fast, have a flexible schema to accommodate the multiple kinds of user data (preferences in my case).
But also the application doesn't need to be strict and valid.  Another factor would be the time needed for potentional coworkers to learn, understand and be proficient with SQL.

Therefore my choice goes to _**NoSQL**_ as it is fast, easy to scale and can be implemented with an interface of choice, like Javascript.

## Assignments

For this project, I went for MongoDB as it was a prerequisite. What MongoDB offers is a wide array of documentation about the different ways of connecting, editing, the inner workings, and how to work with MongoDB if you were, for example, creating an API in a different language, so your company can use it in different platforms.

It is possible to extend MongoDB's functionality with Mongoose. Mongoose is built on top of MongoDB and defined as an 'Object modeling tool for MongoDB' (ZeMoon, 2019).

Mongoose allows for schemes that are structured formats for your data that the data would need to adhere to. This kind of structure would be ideal if the database always receives the same data structure.

But this is the opposite of MongoDB, whereas it is versatile for having virtually no structure, and the schema would be unpredictable.

Another benefit for MongoDB would be that it is great for larger applications which a dating app, in this case, would be able to scale to a larger size.

If I had to give other potential database options, I would also suggest FireBase. Firebase is a BaaS (Backend as a Server) that only runs in the cloud. It brings Identity management, realtime data views, file storage, hosting, cloud messaging, and more to the table. Companies such as AliBaba, Lyft, The New York Times, and more were adopters of this BaaS.

For the dating app, the following features that FireBase brings would be of interest:
* Realtime Database
* Cloud Messaging
* Authentication
* Storage
* Natural Language Processing (NLP)


### Connect

Creating and connecting to a MongoDB database is relatively easy as the steps are short, clear, and detailed. Also, because its cloud environment MongoDB Atlas helps to make creating and connecting to the database easier as you won't have to create a local instance of the database, keep that running and create calls on that local instance. Atlas helps the user to have a fast, secure database in the air that allows for quickly developing and proving proof of concepts. But the tier that is currently used (free plan) is highly disregarded for production.

The issue for me was making an instance of connection the most difficult as I wanted to separate the NodeJS server and MongoDB connection, thus creating cleaner code. 

To make the connection to MongoDB even more secure, I used two NPM packages; [dotenv](https://www.npmjs.com/package/dotenv) and [dotenv-extended](https://www.npmjs.com/package/dotenv-extended). These modules allow storing configuration variables in a secure file that is only accessible for the developer (or team) IF you do not push the .env file to the repository.

For a detailed explanation, I would redirect you to the respective pages of the NPM packages.

####  Example of user credentials for MongoDB Atlas
| Key  |  Value |
|---|---|
| **Clustername**  | bt-dating  |
| **Username** | _bommezijn_  |
| **password** | _notGonnaTellYou_  |
| **url** | _notGonnaTellYou_  |

### Storage

#### Visualisation MongoDB database
The visualization of the database. The database is within a single cluster that isn't sharded. As the database is small and compact enough that it doesn't suffer any read/write loss. The cluster contains a single database that houses multiple collections.  
![mongodb db visual-2](https://user-images.githubusercontent.com/13199349/83800877-76702900-a6a8-11ea-88e1-225ff91a9243.jpg)


A user collection contains the following fields:
||Type|Description|
|-|-|-|
|_id|`ObjectId()`| (BSON) Hexadecimal string that consists of timestamp, random, incremental values.|
|name|`STRING`| Stores the name of user in STRING format|
|age|`STRING`| Stores the age of user in STRING format.|
|movieGenre|`ARRAY`| Stores the prefered genres in an array.|

> Field age has to be updated to type of INT32

### Session
I am storing data with an expiration date. The most common use case would be storing user information between HTTP requests. A good example would be a webshop, remembering which items you have saved while you aren't logged in. This is with sessions; it stores the product_id and amount in the session with an expiration date. MediaMarkt, for example, when logged in, sends the user an e-mail 'you left something in the cart' when the cart soon will expire.

In Express, this is done with the NPM package `express-session`. Express-session is a cookie-based session management library.  
Example of a session storage:
```jsx
// .index.js
const session = require('express-session')
...
app.use(session({secret:  'mySecret'}));
let sess;
app.get('/somePath', (req, res)=> {
    sess=req.session;
    sess.userId = req.body.id;
    sess.minAge = req.body.minAge;
    sess.maxAge = req.body.maxAge
})

// And using session to determine what to show: (READ)
app.get('/somePath', (req, res)=> {
    if(sess.email){
        return res.redirect('/admin');
    }
})
```

----
[Sources can be found here.](../Wiki/Sources.md#Backend-Week-4)  
ZeMoon. (2019, May 27). Difference between MongoDB and Mongoose. Retrieved 4 June 2020, from,  https://stackoverflow.com/a/28712309  
Google. (n.d.). Firebase Use Cases. Retrieved 4 June 2020, from https://firebase.google.com/use-cases