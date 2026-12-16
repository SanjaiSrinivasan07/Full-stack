# Node.js – Basic Code Examples

These are reference examples for learning. They can be executed after installing Node.js.

## 1. Hello World

```javascript
console.log("Hello World!");
console.log("Welcome to Node.js");
```

## 2. Variables and Functions

```javascript
const student = "Sanjai";

function displayStudent(name) {
    console.log("Student Name: " + name);
}

displayStudent(student);
```

## 3. Creating a Module

**greeting.js**

```javascript
function greet(name) {
    return `Hello ${name}!`;
}

module.exports = greet;
```

**app.js**

```javascript
const greet = require("./greeting");

console.log(greet("Sanjai"));
```

## 4. File System

```javascript
const fs = require("fs");

fs.writeFileSync("sample.txt", "Learning Node.js");

const data = fs.readFileSync("sample.txt", "utf8");

console.log(data);
```

## Expected Learning
- Display output using console.log().
- Create and call functions.
- Understand modules.
- Learn basic file handling.