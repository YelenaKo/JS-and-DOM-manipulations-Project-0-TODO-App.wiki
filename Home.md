### [◁◁ Cheat Sheets Home page](https://github.com/YelenaKo/cheat-sheets) 

---

# JavaScript

_[ # New in ES6](#new-in-es6)_

   * _[let, const](#let-const)_
   * _[Default parameter values](#default-parameter-values)_
   * _[for...of / for...in](#forof-iterable-objects-like-string-or-array--forin-object)_
   * _[Arrow Functions](#arrow-functions)_
   * _[Classes](#classes)_
   * _[getPrototypeOf / setPrototypeOf](#prototypes)_

_[ # Closures and Execution Stack](#closures-and-execution-stack)_

_[ # Loop](#loop)_ 

_[ # Arrays](#arrays)_ 

_[ # Objects](#objects)_ 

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
## New in ES6
### ( ECMAScript 6 - ECMAScript 2015 )

### **let, const**
```
let a = "string";
let b = 5, c = 6, d =7;
let e = 8, 
    f = 9, 
    g =10;
const x = "x";
console.log(a, b, c, d, e, f, g, x)
// string 5 6 7 8 9 10 x
```

### Default parameter values
```
function myFunction(a = 1, b = 2) {
  return a + b;
}
console.log(myFunction()); // 3
```

### **for...of** (iterable objects like String or Array) / **for...in** (object)

```
const word = "Hello";

for (const letter of word) {
  console.log(letter);
}
    // H
    // e
    // l
    // l
    // o
```
```
const numbers = new Map([['one', 1], ['two', 2], ['three', 3]]);

for (const [key, value] of numbers) {
  console.log(value);
}
    // 1
    // 2
    // 3
```
```
const object = {one: 1, two: 2, three: 3};

for (const number in object) {  
    console.log(object[number] + ' - ' + number);

}
    // 1 - one
    // 2 - two
    // 3 - three
```

###  Arrow Functions
```
ES5
var x = function(a, b) {
   return a * b;
}

ES6
const sum = (a, b) => a + y;
```
### Classes
```
class User {
  constructor(name) {
    this.username = name;
  }
}
let user = new User("Bob");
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
## Loop
  
> _**for:**_
```
let stringOrArray = "go";

for (let i = 0; i < stringOrArray.length; i++) {
  console.log(stringOrArray[i])
}
```
> _**for () {if (){ break }}:**_
```
let stringOrArray = "string";

for (let i = 0; i < stringOrArray.length; i++) {
  if (i === 3 ) { break; }
  console.log(stringOrArray[i])
}
```
> _**for of:**_
```
let stringOrArray = "go";

for (let i of stringOrArray){
  console.log(i)
}
```
> _**for in:**_ 
```
const object = {one: 1, two: 2, three: 3};

for (const number in object) {  
    console.log(object[number] + ' - ' + number);
}
Output:
    // 1 - one
    // 2 - two
    // 3 - three
```
> _**forEach:**_
```
let array = [1, 2, 3];
array.forEach(i => {
  console.log(i)
}); 
```
> _**while:**_ <br>
   loops code as long as a condition is true
```
let stringOrArray = "go";
let i = 0;

while (i < stringOrArray.length) {
  console.log(stringOrArray[i])
  i++;
}
```
> _**do {} while () :**_ <br>
  will execute the code once, before checking the condition, then loops the code as long as a condition is true
```
let stringOrArray = "go";
let i = 0;

do {
  console.log(stringOrArray[i]);
  i++;
} while (i < stringOrArray.length)
```
> _**map:**_
```
array.map(function(item, index, array) {});
```
```
let nums = [ 1, 2, 3 ];
let n = nums.map((item, i, array) => {console.log(item * 2, i, array)});

//output
2 0 [ 1, 2, 3 ]
4 1 [ 1, 2, 3 ]
6 2 [ 1, 2, 3 ]
```
```
let nums = [ 1, 2, 3 ];
let n = nums.map(item => item );
console.log(n) // [ 1, 2, 3 ]
```
```
let users = [
    {
     room: 10,
     key: 11,   
    },
    {
     room: 20,
     key: 22,   
    },
    {
     room: 30,
     key: 33,   
    },      
]

users.map(( item ) => {console.log(item.room + " " + item.key)})

//output
10 11
20 22
30 33
```
[▲ Page Up](#javascript)

---
## Arrays

let arr = new Array();

```
let arr = new Array();
let arr = [];
```

### Array methods:

### .map()

```
array.map(function(item, index, array) {});
```
```
let nums = [ 1, 2, 3 ];
let n = nums.map((item, i, array) => {console.log(item * 2, i, array)});

//output
2 0 [ 1, 2, 3 ]
4 1 [ 1, 2, 3 ]
6 2 [ 1, 2, 3 ]
```
```
let nums = [ 1, 2, 3 ];
let n = nums.map(item => item );
console.log(n) // [ 1, 2, 3 ]
```
```
let users = [
    {
     room: 10,
     key: 11,   
    },
    {
     room: 20,
     key: 22,   
    },
    {
     room: 30,
     key: 33,   
    },      
]

users.map(( item ) => {console.log(item.room + " " + item.key)})

//output
10 11
20 22
30 33
```

[▲ Page Up](#javascript)

---
## Objects

#### Object constructor syntax

`let obj = new Object();` 

```
                                                           | *convert function to an ES6 class
function User(fName, lName) {                              | class User {
    this.firstName = fName;                                |    constructor(fName, lName) {
    this.lastName = lName;                                 |        this.firstName = fName;
    this.info = () => {                                    |        this.lastName = lName;
        console.log(this.firstName + " " +                 |        this.info = () => { 
                    this.lastName)}                        |            console.log(this.firstName + " " +
}                                                          |                        this.lastName)}   
                                                           |    }                                 
                                                           | }  
let worker = new User("Bob", "Newman");

worker.info();  // Bob Newman 
```
#### Object literal syntax

`let obj = {};` 
```
let user = {     
    firstName: "Bob",  
    lastName: "Newman"        
  };

console.log(user.firstName+ " " + user.lastName)  // Bob Newman
```
### Using object methods:

`Object.keys(obj)` – returns an array of keys

`Object.values(obj)` – returns an array of values

`Object.entries(obj)` – returns an array of [key, value] pairs
```
let user = {     
    firstName: "Bob",  
    lastName: "Newman"        
  };

console.log(Object.keys(user))     //  [ 'firstName', 'lastName' ]
console.log(Object.values(user))   //  [ 'Bob', 'Newman' ]
console.log(Object.entries(user))  //  [[ 'firstName', 'Bob' ], [ 'lastName', 'Newman' ]]
```

### Transforming object to array and using .map() array method

`Object.entries(obj)` from object to array

`Object.fromEntries(array)` from array to object


```
let users = {
    user1: 10,
    user2: 20,
    user3: 30,
};

Object.entries(users).map(item => console.log(item[0] +": " + item[1]))

// output:
user1: 10
user2: 20
user3: 30
```

`Object.values(obj)` – returns an array of values
```
let treats = {
    pie:{
        cost: 5, 
        weight: 30 ,
        max: 0
    } ,
    latte:{
        cost: 3, 
        weight: 15,
        max: 0
    }, 
    macaron:{
        cost: 1, 
        weight: 3,
        max: 0
    } 
}

console.log( Object.values(treats).map(i => i.cost)) ) 

 //[ 5, 3, 1 ]
```

---
[▲ Page Up](#javascript)

---

## Prototypes

> _A prototype ` [[Prototype]] ` is an internal and hidden property (another object or null) of an object that allows adding new methods and properties to your object constructor_

> _` __proto__ ` is a  getter/setter for ` [[Prototype]] `, in other words, we can use ` __proto __ ` to access to  ` [[Prototype]] ` property of another object. Later, `Object.setPrototypeOf` and `Object.getPrototypeOf` were added_

> _` .prototype ` is a constructor property (an object or null)  and adds properties or methods to an object._

**Prototypal inheritance:**

``__proto__``
```
let numbers = {
    first: 'one',
    second: 'two',
}

let favoriteNumbers = {
    __proto__: numbers,
    third: 'three'
}

let superNumbers = {
    seventh: 'seven'
};
superNumbers.__proto__ = numbers;

console.log(favoriteNumbers.first)   // one
console.log(superNumbers.second)     // two
```
**Add new methods or new properties to objects constructors:**

``.prototype``
```
                                         *convert function to an ES6 class
function OfficeUser (name, group) {  |    class OfficeUser {     
    this.name = name;                |        constructor(name, group) {
    this.groupName = group;          |            this.name = name;
}                                    |            this.groupName = group;
                                     |          }
                                     |     }

OfficeUser.prototype.access = false;
let manager = new OfficeUser("Bob", "office")
manager.access = true
console.log(manager.access)    // true
```
### .apply() .bind() .call()

`function.prototype .apply ( this, [arg, arg] )` - single Array or an Array Object

`function.prototype .call ( this, arg, arg  )` - arguments as a List

`function.prototype .bind ()` - creates a new function that wraps the original function object
```
let numbers = {
    first: 1,
    second: 2,
}

function enumeration( nList ){ console.log( nList + this.first + ', ' + this.second)}

enumeration .apply (numbers, ['The list of numbers is: '])    // The list of numbers is: 1, 2
enumeration .call  (numbers,  'The list of numbers is: ' )    // The list of numbers is: 1, 2

let favouriteNumbers = enumeration.bind(numbers, 'My favourite numbers are: ')
favouriteNumbers()                                            // My favorite numbers are: 1, 2
```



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