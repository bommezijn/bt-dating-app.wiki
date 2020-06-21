# The different concepts of JavaScript and my understanding of those.
>The following topics will be explained with my current understanding and examples of said concepts.
* Scope
* Context
* Closure
* Hoisting
* Progressive Enhancement
* Progressive Disclosure

## Concepts

### 🔍Scope
Most likely one of the more difficult concepts to comprehend in JavaScript.

The scope is the accessibility of functions, objects, and variables in some parts of the code during runtime. 'Simply' said, scope determines the visibility of variables and other resources in areas of your code.

What is the use of scoping? One of the advantages of scope is that it provides some sort of security to your code, the user only has access to parts of the application they need at a time.

In <img src="https://user-images.githubusercontent.com/13199349/85219751-bcb2d100-b3a6-11ea-9264-d3bb2e198159.png" width="25" height="25"> there are two types of scopes:
* Global Scope
>(variables outside of a function)
* Local Scope
>(variables defined inside a function)

example **Global scope** variable that can be accessed throughout the scopes (obj user can be accessed by function matchUser)
```JSX
let user = {name: 'Nathan', age: 23, like:['Girls','Indomie','Chicken']}
let likedUser = {name: 'Nadine', age: 23, like:['Girls','Boys','Tattoos','Books']}

console.log(`${typeof user} =  ${user.name} is ${user.age} and likes ${user.like}`)

function matchUser(user, likedUser) {
    //Some code...
    return (console.log(`${user.name} matched with ${likedUser.name}`))
}
matchUser(user, likedUser) 
/*  Returns:
    object = Nathan is 23 and likes Girls,Indomie,Chicken
    Nathan matched with Nadine
*/
```

example **Function scope** variable can only be accessed from within the function:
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

https://scotch.io/tutorials/understanding-scope-in-javascript#toc-execution-context