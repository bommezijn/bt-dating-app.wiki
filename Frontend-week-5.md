## Theory

### prototypes
prototype in js is a property on a function that points to an object

```jsx
./index.js

const students = []; //is actually
const students = new Array();
```
creates a new instance fo array, within this constructor you have built-in methods, which live in the arrays prototype

validate can happen by  `Array.prototype` (see all methods)

basically: objects that every func has that can be extended.

With this you would write cleaner, more maintainable code which can be reused.

```jsx
// changes to user pattern
class User {
    /* for obj params, our last param js obj, if it isnt given, pretend we fill it with emppty
    instead of undefined */
    constructor(name, {age, phone, address, sexPref} = {}) {
        this.name = name
        this.age = age
        this.phone = phone
        this.address = address
        this.sexPref = sexPref
    }
}

let user = new User('Nathan', {age: 23, address: new Address('1','2'), phone: 651644030, sexPref: "Straight" })
console.log(user);

```

### Hoisting

Hoisting can be explained in two ways, 1. easy surface level way or 2. The in-depth explanation with contexts.
> a **strict definition** of hoisting suggests that variables and function declarations are physically moved to the top of your code.

When a variable is declared and it is being interpreted by the JavaScript compiler it creates the execution context (an environment in which JS code runs).

This context decides which part of code has access to which vars, objs, functions, etc.

The following example returns undefined as the declaration is hoisted but the assignment is not.
```jsx
let name;
console.log(`Hi ${name}`); //Hi undefined
name = 'jan'
```

### Closures

Closures, one of the trickier concepts, this works together with hoisting as it is a good example of hoisting with different scopes.

Closure is the combination of a function bundles enclosed with references to iets surrounding state (also known as the lexical ennvironment).

Created every time a function is created, it allows the inner function to have access to the outer function's scope.

```jsx
function init() {
  var name = 'Nathan';
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

### sources
Mozilla. (2020, May 31). Closures. Retrieved 3 June 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures  
Gupta6, D. (2019, August 6). Javascript Execution Context and Hoisting. Retrieved 3 June 2020, from https://towardsdatascience.com/javascript-execution-context-and-hoisting-c2cc4993e37d