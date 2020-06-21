# The different concepts of JavaScript and my understanding of those.
>The following topics will be explained with my current research and knowledge and examples of said concepts.
1. [Scope](../wiki/Frontend-A1#Scope)
2. [Context](../wiki/Frontend-A1#Context)
3. [Closure](../wiki/Frontend-A1#Closure)
4. [Hoisting](../wiki/Frontend-A1#Hoisting)
5. [Progressive Enhancement](../wiki/Frontend-A1#progressive-enhancement)
6. [Progressive Disclosure](../wiki/Frontend-A1#Progressive-disclosure)
7. [Sources](../wiki/Frontend-A1#Sources)

## Concepts

### Scope
Most likely, one of the more difficult concepts to comprehend in JavaScript.

The scope is the accessibility of functions, objects, and variables in some parts of the code during runtime. 'Simply' said, scope determines the visibility of variables and other resources in areas of your code.

What is the use of scoping? One of the advantages of scope is that it provides some sort of security to your code; the user only has access to parts of the application they need at a time.

In <img src="https://user-images.githubusercontent.com/13199349/85219751-bcb2d100-b3a6-11ea-9264-d3bb2e198159.png" width="25" height="25"> there are two types of scopes:
* Global Scope
>(variables outside of a function)
* Local Scope
>(variables defined inside a function)

Global scope lives as long as your app lives while local scope lives as long as the function is called and executed...

#### ECMAScript 6
ES6 introduced new variable keywords `let` and `const` to use instead of `var`. The benefit of these new keywords is that they support the declaration of local scope inside a block statement.

```JSX
if (true) {
    // this 'if' conditional block doesn't create a scope
    // name is in the global scope because of the 'var' keyword
    var name = 'Nathan';
    // activity is in the local scope because of the 'let' keyword
    let activity = 'Coding';
    // currentLang is in the local scope because of the 'const' keyword
    const currentLang = 'JavaScript';
}

console.log(name); // Nathan
console.log(activity); // Uncaught ReferenceError: activity is not defined
console.log(currentLang); // Uncaught ReferenceError: currentLang is not defined
```

#### Global Scope
example **Global scope** variable that can be accessed throughout the scopes  
(obj user can **also** be accessed by function matchUser)
```JSX
let user = {name: 'Nathan', age: 23, like:['Girls','Indomie','Chicken']}
let likedUser = {name: 'Nadine', age: 23, like:['Girls','Boys','Tattoos','Books']}

console.log(`${typeof user} =  ${user.name} is ${user.age} and likes ${user.like}`)

function matchUser(user, likedUser) {
    //Some code...
    return (console.log(`${user.name} matched with ${likedUser.name}`))
}
const match = matchUser(user, likedUser) 
/*  Returns:
    object = Nathan is 23 and likes Girls,Indomie,Chicken
    Nathan matched with Nadine
*/
```

#### Function Scope
example **Function scope** variable can only be accessed from within the function:  
(Obj user can **only** be accessed by function matchUser)
```jsx
function matchUser() {
    let user = {name: 'nathan', age: 23, like:['Girls','Indomie','Chicken']}
    console.log(`${typeof user} =  ${user.name} is ${user.age} and likes ${user.like}`)
    //Some more code...
}
matchUser()
console.log(`${typeof user} `)
/* Returns:
   object = Nathan is 23 and likes Girls,Indomie,Chicken
   undefined
*/
```
Statements such as if (block), switch (condition), for, and while (loops) don't create a new scope like functions. These will remain inside a block within the scope they were already defined.

#### Lexical Scope
The lexical scope is simply said a nested function scope. The inner functions have access to variables and other resources of their parent scope. Child functions are thus lexically bound to the execution context of their parent.

But don't forget, this is a one-way commute, variables declared in the child scope cannot be accessed by its parents
  ([read more about execution context](/wiki/Frontend-A1#Context))

----

### Context
As explained above, the scope is about the visibility of variables, but as I've mentioned in lexical scoping, '...lexically bound to the execution context of their parent'. But what is context, and are there other contexts besides the execution context?

>Context refers to the object to which a function belongs  
>-Kevin Chisholm

Context is related to objects; it refers to the object to which a function belongs. The best example that can be done in any browser console is `console.log(this)`. It returns the window object where pretty much everything of the webpage exists.

To be able to keep track of the context, the engine uses a data structure called `call stack`.

#### Execution context
(Function) Execution context is being created when a function is being called with the function declaration. When the function is called, it will create an execution context.

The execution context happens in two stages, the creation and execution phase.

#### Creation Phase
When the script executes for the first time, the engine creates a global execution context, during this phase it performs a few tasks and stores variables and functions
* Create a global object (`window` for browsers, `global` for NodeJS )
* Create a `this` object and bind it to the global object
* Setup a memory heap*
* Store the function declarations in the memory heap and variables within the global execution context with initial values `undefined`.


| Global Execution Context <br /> Creation phase (browser) |
|---|
| Global Object: Window  |
| This: window  |
| name: `undefined` |
| matchUser: `function(){..}` |
| activity: `undefined` |
| user: `undefined` |

*A memory heap is a memory segment used for storing objects, strings, and closures. For nodeJS, this memory heap gets stored in a Resident Set, a container for the containers (Pandora's box?).

When created, it moves to the next phase, the execution phase.

#### Execution Phase
This phase happens after the creation phase; the engine executes the code line by line, here it assigns values to variables and executes function calls. Whenever a function gets called, the engine creates a new Function Execution Context. `This` is similar to the global execution context, but instead of creating a global object, it creates the argument object with references to all parameters passed into the function.

> Example of the contexts based on the example ( matchUser() ) in the global scope.

| Global Execution Context <br /> Execution phase (browser) |
|:-:|
| Global Object: Global  |
| This: window  |
| user: `undefined` |
| likedUser: `undefined` |
| match: `undefined` |
| matchUser: `function(){..}` |
|🔽|

| Function Execution Context <br /> Creation phase (browser) |
|:-:|
| Global Object: arguments |
| This: window |
| user: `undefined` |
| match: `undefined` |
| likedUser: `undefined` |

After the creation phase, it assigns the variables to the parameters and returns the result.

| Global Execution Context <br /> Execution phase (browser) |
|:-:|
| Global Object: Global  |
| This: window  |
| user: `undefined` |
| likedUser: `undefined` |
| match: `Nathan matched with Nadine` |
| matchUser: `function(){..}` |
|🔼|

| Function Execution Context <br /> Exc phase (browser) |
|:-:|
| Global Object: arguments |
| This: window |
| user: `Object{Nathan...}` |
| likedUser: `Object{Nadine...}` |

----

### Closure

Closures, one of the trickier concepts, this works together with hoisting as it is an excellent example of hoisting with different scopes.

The closure is the combination of a function bundle enclosed with references to its surrounding state (also known as the lexical environment).

Created every time a function is created, it allows the inner function to have access to the outer function's scope.

```JSX
function init() {
  var name = 'Nathan';
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

----

### Hoisting

Hoisting can be explained in two ways, 1. an easy surface-level way or 2. The in-depth explanation with contexts.
> a **strict definition** of hoisting suggests that variables and function declarations are physically moved to the top of your code.

When a variable is declared, and the JavaScript compiler is interpreting it creates the execution context (an environment in which JS code runs).

This context decides which part of code has access to which vars, objects, functions, etc.

The following example returns undefined as the declaration is hoisted, but the assignment is not.
```jsx
let name;
console.log(`Hi ${name}`); //Hi undefined
name = 'Jan'
```

Even though some explain it as a mechanism that is moved on top of their respective scope before code execution, it does not mean that the entirety of the variable or function is moved but just the declaration. The assignment stays in its original place.

----

### Progressive Enhancement
Progressive Enhancement is a methodology that allows web developers to concentrate on building the best possible website while balancing issues inherent in those websites being accessed by multiple unknown user-agents(Dwyer, 2009).

Progressive Enhancement is the principle of starting with a solid foundation and adding on top of that. The perfect illustration of this would be a cake.
The cake consists of the fundamental, the soft part which we all like. On top of that, when the cake is complete, we can decorate the cake (CSS). When we call it a day with it being pretty, we top it off with the interaction, blowing the candles.

Cake example             |  Human body example
:-------------------------:|:-------------------------:
![](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_javascript.png?format=jpg&quality=90&v=1487158840)  |  ![](https://scontent-ams4-1.cdninstagram.com/v/t51.2885-15/fr/e15/p1080x1080/100963385_107407560893608_6736304356341673805_n.jpg?_nc_ht=scontent-ams4-1.cdninstagram.com&_nc_cat=1&_nc_ohc=4Uaa3XOWJC0AX9NVcXm&oh=a5cc57174048dad805b86160853e4d10&oe=5EF659F5)


Another example that I use when I have to explain what I am studying and what I aspire to be is the human body.
The body consists of three parts, the skeleton (HTML), the skin (CSS), and the brain (JS). It summarizes the core of web development; without the other, it cannot function, stand up or be pleasant to the eyes. The Instagram post from thecodecrumbs visually presents it well, in my opinion (thecodecrumbs, 2020).

#### Core principles

No internet connection throughout the world is equal, anywhere in the world, we as developers should prepare for this by developing a solid core that can be used without CSS or JS for that matter. If the core works, you have a minimum viable product that anyone can use in the world.

**This can be further divided into six core principles**
* Basic content should be accessible to all web browsers
* Basic functionality should be accessible to all web browsers
* Sparse, semantic markup contains all content
* Enhanced layout is provided by externally linked CSS
* Enhanced behavior is provided by unobtrusive, externally linked JavaScript
* End-user, web browser preferences, are respected

Luna May wrote a great article about Progressive Enhancement and how to apply it. Instead of using metaphors or actual dev lingo, she categorized it into three layers **functional**. **usable** and **pleasurable** (Johansson, 2020).

The functional layer consists and focusses on the semantic usage and concrete structure of HTML, no feature can be built the right way if the HTML isn't precise. Luna quoted the following;
> every form element, such as input fields and radio buttons, should be treated as a form.
> -Luna May Johansson

The usable layer focusses on the usability of the feature and enhancing it. Enhancement should add to the usability of the feature. Examples of such are `:hover :focus` but also basic styling.

The pleasurable layer, the creme de la creme, making it pleasurable. It focusses on the pleasure part of the UX. in this stage; you add JS, animations, and other functions that improve the experience. An example would be _saving on change_. This would allow the user only to have to type the change and not physically send it themselves.

----

#### Context of BT-Dating-App

In the context of the dating app, how does it provide the best possible experience for all devices and all internet speeds?

1. The cake itself should stand all on its own; when using the app it should work without CSS or javascript for that matter, it should be built on HTML and forms, the match should be shown with a photo, header, paragraphs and all that within an article if we want to keep it semantically correct.  
My feature specifically, filtering on genre preferences, should be a form with input and a submit button without any styling; when sent, it posts a request. It responds with a list of users matching the filter.
2. The form should be visually consistent with the style guide, which can be hidden and shown whenever desired, the users are presented in a visually pleasing way that is easily readable without too much scrolling.
3. When Javascript enters the game, it should make the user experience even more pleasurable; the user won't have to submit anymore. Still, when selecting a genre, it saves the preference and already shows the list of people matching the filter.

----

### Progressive Disclosure 

> Is an interaction technique that delays the appearance of advanced or little-used options to reduce the number of errors and facilitate user learning
> -Ortega, 2018

Progressive disclosure is the art of removing complexity, simplifying, and making the right choices to create a product as easy as possible for the user while hiding semi-unrelated items for the eyes until navigating to the extra bits. An example of this would be the NS ticket machines.
![](https://www.amsterdamtips.com/news/wp-content/uploads/2019/02/ns-ticket-machine-screen.jpg)

At first glance at the machine, you will not see all available options. First, you get to pick between the four most essential choices; then you proceed with the next step.

Probably, in my opinion, the easiest way to explain **Progressive Disclosure** is the following; Only show necessary information at a point of interaction, remove or hide the more advanced interaction until the user actively searches for it.

![](https://user-images.githubusercontent.com/799683/28683839-1e6314ca-72d0-11e7-98f6-0b99587635f0.png)

----


## Sources
> Written in APA 7th edition

Ahmed, H. (2017, February 15). Understanding scope in javascript. Scotch.Io. https://scotch.io/tutorials/understanding-scope-in-javascript

Broodryk, W. (2019, May 15). The art of progressive disclosure in web design. Webflow. https://webflow.com/blog/the-art-of-progressive-disclosure-in-web-design

Chisholm, K. (2018, February 28). What is the difference between scope and context in JavaScript. Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Dwyer, S. (2009, April 22). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

Gagliardi, V. (2020, February 7). Guide: How To Inspect Memory Usage in Node.js. VALENTINO GAGLIARDI. https://www.valentinog.com/blog/node-usage/

Gupta, D. (2019, August 6). **[PAID]** Javascript Execution Context and Hoisting. Towardsdatascience. https://towardsdatascience.com/javascript-execution-context-and-hoisting-c2cc4993e37d

JavaScriptTutorial.net. (2020, January 30). Understanding JavaScript Execution Context By Examples. JavaScript Tutorial. https://www.javascripttutorial.net/javascript-execution-context/

Johansen, P. (2019, November 21). Working with Tables in GitHub Markdown. Pluralsight. https://www.pluralsight.com/guides/working-tables-github-markdown

May, L. (2019, July 4). 3 Layers of Progressive Enhancement - Luna May. Medium. https://medium.com/@lunamayjohansson/3-layers-of-progressive-enhancement-84ec77424694

MDN contributors. (2020a, March 4). Memory Management. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management

MDN contributors. (2020b, May 31). Closures. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

[APA references created by Scribbr](https://www.scribbr.nl/bronnengenerator/apa/#/).