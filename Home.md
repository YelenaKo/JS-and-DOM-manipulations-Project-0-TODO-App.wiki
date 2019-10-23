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
                                       
* global scope                          │
var x = 1;                              │
                                        │
function one(a){                        │
    return function two(b){           ┐ │
                                      │ │
      * outer functions scope  ⇧      │ │
                                      │ │
        return function three(b){   ┐ │ │
                                    │ │ │
        * local scope   ⇧           │ │ │
        return a + b + c + x;       │ │ │
        }                           ┘ │ │
    }                                 ┘ │
}                                       │
                                        │
            
let sum = one(10);
let sum1 = sum(20);
let sum2 = sum1(30);

alert(sum2) // 61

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