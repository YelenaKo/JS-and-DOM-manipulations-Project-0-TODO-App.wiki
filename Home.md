# JavaScript

* [ES6](#new-in-es6--ecmascript-6-)
* [Closures](#closures)
* [IIFE](#iife)
* First-Class Functions
* Execution Stack
* Event Loop
* Callbacks
* Promises
* Asinc/Await
* this
---
## New in ES6 ( ECMAScript 6 )

* let, const
* Arrow Functions
```
ES5
var x = function(a, b) {
   return a * b;
}

ES6
const sum = (a, b) => a + y;
```
* Classes
```
class User {
  constructor(name) {
    this.username = name;
  }
}
let user = new User("Bob");
```
* Default parameter values
```
function myFunction(a = 1, b = 2) {
  return a + b;
}
console.log(myFunction());
```
---

[⏫](#javascript)

---

## Closures
---

Closure Scope Chain:

* Global Scope
* Function Scope
* Local Scope

```
* global scope
var x = 1;
function one(a){
  return function two(b){
    return function three(c){
      * outer functions scope
      return function four(d){
        * local scope
        return a + b + c + d + e;
      }
    }
  }
}
```


[⏫](#javascript)

---

## IIFE

_Immediately-Invoked Function Expression (ES5)_

```
IIFE
(function () {  
    var tmp = ···;
}()); 

console.log(tmp);
```
---
[⏫](#javascript)

---