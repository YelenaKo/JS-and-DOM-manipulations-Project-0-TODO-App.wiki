### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---

# JavaScript

_[ # ES6](#new-in-es6--ecmascript-6-)_

_[ # Closures and Execution Stack](#closures-and-execution-stack)_

_[ # Prototypes](#prototypes)_

_[ # Functions](#functions)_

   * _[IIFE](#iife)_
   * _[First-Class Functions](#first-class-function)_



_# Event Loop_

_# Callbacks_

_# Promises_

_# Async/Await_

_# this_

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
console.log(myFunction()); // 3
```
[▲ Page Up](#javascript)

---

## Closures and Execution Stack

> _A closure is a first-class function with references to its lexical environment (a lifetime from declaration to the end)_

The Closure Scope Chain is:

* Global Scope
* Outer Functions Scope
* Local Scope

Execution Stack: 
> _A function gets added to call stack when it is being invoked by another function and gets removed from call stack when is completed, another function continues to exist in call stack until completion_

```                                      
* global scope                          
let x = 1;                              ↑
                                        │
function one(a){               ⇧        │
    return function two(b){           ┐ │
                                      │ │
      * outer functions scope  ⇧      │ │
                                      │ │
        return function three(c){   ┐ │ │
                                    │ │ │
        * local scope   ⇪           │ │ │
        return a + b + c + x;       │ │ │
        }                           ┘ │ │
    }                                 ┘ │
}                                       │
                                        ↓

* Execution Stack  
                                      
let sum1 = one(10);    ↱ ↴  //gets removed from call stack when is completed
let sum2 = sum1(20);   ↑ │  //gets removed from call stack when is completed
let sum3 = sum2(30);     ↓

console.log(sum1)  // function two(){return function three(){...}}
console.log(sum2)  // function three() {}
console.log(sum3)  // 61

```
[▲ Page Up](#javascript)

---

## Prototypes

> _A prototype ` [[Prototype]] ` is an internal and hidden property (another object or null) of an object that allows adding new methods and properties to your object constructor_

> _` __proto__ ` is a  getter/setter for ` [[Prototype]] `, in other words, we can use ` __proto __ ` to access to  ` [[Prototype]] ` property of another object_

> _` .prototype ` is a constructor property (an object or null)  and adds properties or methods to an object._

[▲ Page Up](#javascript)

---
## Functions

### IIFE

_Immediately-Invoked Function Expression (ES5)_
```
(function () {...})();
```

```
var iife = (function () {  
    var a = "Immediately-Invoked Function Expression"
    return a
}()); 

console.log(iife); // Immediately-Invoked Function Expression 

```

[▲ Page Up](#javascript)

---
### First-Class Function

> _The first-class function can be returned as a result of another function, can be passed as an argument to another function, and can be assigned to a variable, object, or array_

```
let firstClassFunction = function asVariable(){
  alert("hi!")
}
firstClassFunction(); // hi!
```
```
function asArgument(){
  let msg ="as an argument" 
  return(msg) 
}
function secondFunction(arg1, arg2){ 
  console.log(arg1 + arg2 + "!")
}

secondFunction( "Function can be passed ", asArgument() ) 
                  //Function can be passed as an argument! 

```
[▲ Page Up](#javascript)

---

### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 
---