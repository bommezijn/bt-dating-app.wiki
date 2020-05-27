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

#### research

#### implementation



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