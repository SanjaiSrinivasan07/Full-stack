# Express.js – Basic Code Examples

These examples are for future practice after installing Node.js and Express.js.

## 1. Basic Server

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Welcome to Express.js!");
});

app.listen(3000, () => {
    console.log("Server started");
});
```

## 2. GET Route

```javascript
app.get("/students", (req, res) => {
    res.json({
        name: "Sanjai",
        course: "Full Stack Development"
    });
});
```

## 3. POST Route

```javascript
app.use(express.json());

app.post("/students", (req, res) => {
    res.json({
        message: "Student information received",
        student: req.body
    });
});
```

## 4. Middleware

```javascript
app.use((req, res, next) => {
    console.log("Request received");
    next();
});
```

## Expected Learning
- Create a web server.
- Understand routing.
- Work with HTTP methods.
- Understand middleware.