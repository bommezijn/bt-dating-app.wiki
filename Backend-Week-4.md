# Week 4 - Database connection

## Theory
Before you start you'll probably want to read a bit about Databases, JSON, and MongoDB. We'll cover this in the lecture but make sure you fully understand these concept, the resources below can help.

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

The following Image structures the types into four categories  
![](https://www.tutorialspoint.com/assets/questions/images/113180-1532341943.jpg)

The ones we are focussing on this course is `SQL(relational)` & `NoSQL` (in focus of our feature).
### SQL
Relational Database Management System (RDMS)
fixed schema
**Pros**  
✅ Strong enforced consistency _(well designed & pre-defined schema)_  
✅ Fixed schema _(normalized)_  
✅ Best for data validity & dynamic query support  
✅ SO MUCH EXPERT SUPPORT _(SQL is aged)_.  

**cons**  
❌ Specified Structured query language (SQL) _(would mean an extra language to learn if not known)_.  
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

### Connect

| Key  |  Value |
|---|---|
| **Clustername**  | bt-dating  |
| **Username** | _bommezijn_  |
| **password** | _notGonnaTellYou_  |
| **url** | _notGonnaTellYou_  |



[Sources can be found here.](../Wiki/Sources.md#Backend-Week-4)
