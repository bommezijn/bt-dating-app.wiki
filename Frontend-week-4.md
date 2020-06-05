## Theory

These chapters from [Eloquent JavaScript](https://eloquentjavascript.net/):

* [Chapter 15: Handling Events](https://eloquentjavascript.net/15_event.html)
* [Chapter 18: HTTP and Forms](https://eloquentjavascript.net/18_http.html)

## Practicum

In this lesson you continue building the Frontend code for the job story designed in the Project Tech course. The Frontend code will be based on the principles of Progressive Enhancement.

* Show progress in small groups
* Document your findings in the wiki (progress)
* Work on job story

## Homework

* Continue working on job story. Make sure to finish HTML & CSS. Start working on the client side JavaScript Enhancement
* Research Looping and Higher Order functions, document your findings in your Wiki and think about the implementation of these two concepts into your Feature

### Looping

Replacing the standard loop with `.map()`, `.reduce()` and `.filter()`. When should it be implemented?
Besides these three there is also `.forEach()` which behaves like the three named above.

#### research

##### forEach
`.forEach()` is pretty similar to a traditional for loop. A forEach is easier to read and it is easier to write.
see the difference:
```JSX
// Traditional for loop
for (var index = 0; index < array.length; i++){
  //actions here
} 

// forEach
array.forEach( function(i){
  //actions here
});
```
Besides that it is easier, it is also beneficial, when using `forEach` you pass an individual function with it's own scope. Whereas a `for` loop messes the scope you are in up. This is a bad thing.

Use the forEach whenever you have a generic usecase. If you dont, you need to get another tool from the JavaScript shed.

##### map

`.map()` when you want to tranform elements in an array.

```JSX
/* .map creates object of animalSpecies. ex: dog,dog,fish,fish,dog,pig,pig,dog*/

const mappedAnimalSpecies = animals.map(getSpecies)
console.log(`animals contain the following species: ${mappedAnimalSpecies}`)
```

#### filter

`filter()` when nyou want to select a single element from an array.
```JSX
/* Tables the filtered object of animals by species tag 'dog' and puts it in object */
const filteredDoggyArray = animals.filter(isDog)
console.table(filteredDoggyArray)
```

#### reduce

`.reduce()` is useful whenn you want derive a rinngle elementnnfrom multiple elements in an array.

```jsx
const tallyReduceSpecies = mappedAnimalSpecies.reduce(function (allSpecies, singleSpecies){
    if (singleSpecies in allSpecies) {
        allSpecies[singleSpecies]++
    }
    else {
        allSpecies[singleSpecies] = 1
    }
    return allSpecies
}, {});

```

#### implementation of .filter .map .reduce
https://gist.github.com/dewarian/e442274e39690a94b195bf136d6cdf45

### Higher Order Functions

in the most simple terms, _Functions that operate on other functions_. Either by taking them as an arg or by returning them, are called higher-order functions.

Taking a function as an argument is usually called a callback function. The array functions are a good example of HOF's.
map()
sort()
reduce()
filter()
```
//Without HOF
const birthYear = [1975, 1997, 2002, 1995, 1985];
const ages = [];

for(let i = 0; i < birthYear.length; i++) {
  let age = 2018 - birthYear[i];
  ages.push(age);
}
// prints [ 43, 21, 16, 23, 33 ]
console.log(ages);

//With HOF
const birthYear = [1975, 1997, 2002, 1995, 1985];
const ages = birthYear.map(year => 2018 - year);
// prints [ 43, 21, 16, 23, 33 ]
console.log(ages);
```
#### research
[HOF by eloquent](https://eloquentjavascript.net/05_higher_order.html)

#### implementation
Builder Pattern
https://gist.github.com/dewarian/cbe881bd133efb1064e7f74b865801f9
Implementation of HOF + Looping
https://gist.github.com/dewarian/e442274e39690a94b195bf136d6cdf45

[* See sources](../wiki/Sources#frontend-week-4)

Lombard, J. (2018, November 28). Why and when to use forEach, map, filter, reduce, and find in JavaScript. Retrieved 4 June 2020, from https://medium.com/@JeffLombardJr/understanding-foreach-map-filter-and-find-in-javascript-f91da93b9f2c