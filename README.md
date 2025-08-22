# JavaScript_Notes

# JavaScript for Testers 

---

## Session 1 – JavaScript Basics 

### Slide 1: Session Agenda
- Introduction to JavaScript
- Why Testers Need JavaScript
- How JS Works & Environment Setup
- Variables & Data Types
- Scope & Constants
- Hoisting
- Operators & Type Conversion
- Truthy / Falsy Values
- Conditional Statements (if-else, switch)
- Loops (for, while, do…while, for…in, for…of)

---

### Slide 2: What is JavaScript?
- High-level, interpreted programming language
- Runs in browsers & Node.js
- Foundation for automation tools

```js
console.log("Hello Tester!");
````

---

### Slide 3: Why Testers Need JavaScript

* DOM Interaction
* JSON Parsing
* Functions for reusable test logic
* OOP Concepts

```js
let response = '{"id":1,"role":"tester"}';
let user = JSON.parse(response);
console.log("Role:", user.role);
```

---

### Slide 4: How JavaScript Works

* Runs line by line
* Synchronous by default
* Supports async code

```js
console.log("Step 1");
setTimeout(() => console.log("Async Step"), 1000);
console.log("Step 2");
```

---

### Slide 5: Environment Setup

* Install Node.js
* Use VS Code
* Run first program

```js
console.log("Environment Ready");
```

---

### Slide 6: Variables in JavaScript

* var → function/global scope
* let → block scope, reassignable
* const → block scope, not reassignable

```js
var oldVar = "Global scope";
let username = "tester";
const BASE_URL = "https://test-app.com";
```

---

### Slide 7: Data Types

* Primitive: String, Number, Boolean, Null, Undefined, BigInt, Symbol
* Non-Primitive: Object, Array, Function

```js
let name = "QA Tester";
let attempts = 3;
let isActive = true;
let salary = null;
let project;
let user = {id: 1, role: "QA"};
let browsers = ["chrome","firefox"];
```

---

### Slide 8: Scope of Variables

* var → function/global
* let, const → block scope

```js
if (true) {
  var env = "QA";
  let role = "admin";
}
console.log(env);
// console.log(role); // Error
```

---

### Slide 9: Constants

* Declared with const
* Cannot be reassigned

```js
const LOGIN_URL = "https://test-app.com/login";
const TIMEOUT = 5000;
```

---

### Slide 10: Hoisting

* var is hoisted with undefined
* let/const cause ReferenceError

```js
console.log(a); // undefined
var a = 10;

// console.log(b); // ReferenceError
let b = 20;
```

---

### Slide 11: Operators

* Arithmetic: + - \* / %
* Comparison: == === != > <
* Logical: && || !
* Assignment: = += -=

```js
let a = 10, b = 5;
console.log(a + b);
console.log(a == "10");
console.log(a === "10");
console.log(a > 0 && b > 0);
```

---

### Slide 12: Type Conversion

* Implicit (coercion)
* Explicit (Number, String)

```js
let str = "100";
let num = Number(str);
console.log(num + 20);

console.log("5" * 2);
```

---

### Slide 13: Truthy & Falsy Values

* Falsy: 0, "", null, undefined, NaN, false
* Truthy: everything else

```js
console.log(Boolean(0));
console.log(Boolean(""));
console.log(Boolean("hello"));
console.log(Boolean(42));
```

---

### Slide 14: if-else Statement

```js
let statusCode = 404;
if (statusCode === 200) {
  console.log("OK");
} else if (statusCode === 404) {
  console.log("Not Found");
} else {
  console.log("Error");
}
```

---

### Slide 15: switch Statement

```js
let role = "tester";
switch(role) {
  case "admin": console.log("Admin Access"); break;
  case "tester": console.log("Tester Access"); break;
  case "guest": console.log("Guest Access"); break;
  default: console.log("Unknown Role");
}
```

---

### Slide 16: Loops

```js
for (let i = 1; i <= 3; i++) {
  console.log("For loop:", i);
}

let j = 1;
while (j <= 3) {
  console.log("While loop:", j);
  j++;
}

let k = 1;
do {
  console.log("Do...While loop:", k);
  k++;
} while (k <= 3);
```

---

### Slide 17: for…in vs for…of

```js
let user = {id: 1, role: "tester"};
for (let key in user) {
  console.log(key, ":", user[key]);
}

let browsers = ["chrome","firefox","edge"];
for (let b of browsers) {
  console.log("Running on:", b);
}
```

---

### Slide 18: Recap

* Environment setup
* Variables, Data Types, Scope
* Constants & Hoisting
* Operators & Type Conversion
* Truthy/Falsy values
* Conditionals
* Loops

```js
const BASE_URL = "https://test-app.com";
let browsers = ["chrome", "firefox"];
for (let browser of browsers) {
  let statusCode = 200;
  if (statusCode === 200) {
    console.log("Test Passed on", browser);
  }
}
```

---

## Session 2 – Functions, Objects, Arrays, Strings, Numbers

### Slide 1: Session Agenda

* Functions
* Objects
* Arrays
* Strings
* Numbers

---

### Slide 2: Functions

```js
function add(a, b) {
  return a + b;
}
console.log(add(5, 3));

const multiply = function(x, y) {
  return x * y;
};
console.log(multiply(4, 2));

const subtract = (x, y) => x - y;
console.log(subtract(10, 6));
```

---

### Slide 3: Functions for Testers

```js
function isStatusOk(code) {
  return code === 200;
}
console.log(isStatusOk(200));
console.log(isStatusOk(404));
```

---

### Slide 4: Objects

```js
let user = {
  id: 101,
  name: "Tester",
  role: "QA"
};
console.log(user.name);
console.log(user["role"]);

user.active = true;
```

---

### Slide 5: Object Methods

```js
let user = {
  name: "QA Tester",
  role: "tester",
  showDetails: function() {
    return `${this.name} is a ${this.role}`;
  }
};
console.log(user.showDetails());
```

---

### Slide 6: Arrays

```js
let browsers = ["chrome", "firefox", "edge"];
console.log(browsers[0]);
console.log(browsers.length);

browsers[2] = "safari";
console.log(browsers);
```

---

### Slide 7: Array Methods

```js
let nums = [10, 20, 30];
nums.push(40);
nums.pop();
nums.forEach(n => console.log("Number:", n));
```

---

### Slide 8: Arrays with Objects

```js
let users = [
  {id: 1, role: "admin"},
  {id: 2, role: "tester"},
  {id: 3, role: "guest"}
];
for (let user of users) {
  console.log(user.id, user.role);
}
```

---

### Slide 9: Strings

```js
let str = "Automation Testing";
console.log(str.length);
console.log(str.toUpperCase());
console.log(str.includes("Test"));
console.log(str.slice(0, 10));
```

---

### Slide 10: String Templates

```js
let name = "Tester";
let role = "QA";
console.log(`${name} is working as ${role}`);
```

---

### Slide 11: Numbers

```js
let num = 123.456;
console.log(Number.isInteger(num));
console.log(num.toFixed(2));
console.log(parseInt("50"));
console.log(parseFloat("12.34"));
```

---

### Slide 12: Math Object

```js
console.log(Math.round(4.6));
console.log(Math.floor(4.6));
console.log(Math.ceil(4.1));
console.log(Math.max(10, 20, 30));
console.log(Math.min(10, 20, 30));
console.log(Math.random());
```

---

### Slide 13: Recap

* Functions → reusable logic
* Objects → key–value data
* Arrays → ordered lists
* Strings → manipulation & search
* Numbers & Math → calculations

```js
function getUserSummary(user) {
  return `${user.name} is a ${user.role}`;
}

let users = [
  {name: "Alice", role: "admin"},
  {name: "Bob", role: "tester"}
];

for (let u of users) {
  console.log(getUserSummary(u));
}

let scores = [85, 90, 78];
let avg = scores.reduce((a,b) => a+b, 0) / scores.length;
console.log("Average Score:", avg);
```

```


