# ⚡ WEEK 2 DEVELOPMENT JOURNAL
## Installation and Setup of React.js, Express.js, Node.js, MongoDB, and Angular

**Repository:** Full-stack Development  
**GitHub:** https://github.com/sanjai-sanjai07/Full-stack  
**Week:** 02  
**Focus:** Installation, Configuration, Environment Setup and Practical Implementation

---

## 1. Introduction

The second week focused on installing and configuring the major technologies used in modern full-stack web development.

I explored React.js and Angular for frontend development, Node.js as a JavaScript runtime, Express.js for backend development, and MongoDB for database management.

The primary objective was to prepare a functional development environment and understand how each technology contributes to a complete web application.

## 2. Technology Overview

| Technology | Category | Primary Purpose |
|---|---|---|
| React.js | Frontend Library | Building reusable UI components |
| Node.js | JavaScript Runtime | Running JavaScript on the server |
| Express.js | Backend Framework | Developing REST APIs |
| MongoDB | NoSQL Database | Storing application data |
| Angular | Frontend Framework | Building structured web applications |
| MongoDB Compass | Database GUI | Managing databases visually |
| npm | Package Manager | Installing and managing dependencies |

## 3. System Requirements

The following tools were required:

- Visual Studio Code
- Git and GitHub account
- Node.js LTS
- npm
- MongoDB Community Server or MongoDB Atlas
- MongoDB Shell (mongosh)
- Modern web browser
- Internet connection

**Recommended setup:** Use a current Node.js LTS release compatible with the versions of the frameworks being installed.

## 4. Installation and Configuration

### 4.1 Node.js and npm Installation

**Step 1:** Visit the official Node.js website:

https://nodejs.org/

Download and install the recommended LTS version.

**Step 2:** Open the VS Code integrated terminal.

**Step 3:** Verify the installation:

```bash
node -v
npm -v
```

**Step 4:** Verify the Node.js runtime:

```bash
node -e "console.log('Node.js is working successfully!')"
```

**Expected result:** Node.js and npm version numbers should be displayed.

**Learning outcome:** Understood how Node.js executes JavaScript outside the browser and how npm manages project dependencies.

### 4.2 React.js Installation and Setup

React is a JavaScript library used to develop interactive user interfaces.

**Step 1:** Create a React project using Vite:

```bash
npm create vite@latest react-app -- --template react
```

**Step 2:** Navigate into the project:

```bash
cd react-app
```

**Step 3:** Install dependencies:

```bash
npm install
```

**Step 4:** Start the development server:

```bash
npm run dev
```

**Step 5:** Open the local URL displayed in the terminal, normally:

```text
http://localhost:5173
```

**Step 6:** Explore the project files:

- `src/` – Application source code
- `src/App.jsx` – Main React component
- `src/main.jsx` – Application entry point
- `index.html` – HTML entry page
- `package.json` – Project dependencies and scripts

**Learning outcome:** Understood component-based UI development and how to run a React development server.

### 4.3 Node.js Project Setup

Node.js allows JavaScript to execute outside the browser and provides server-side development capabilities.

**Step 1:** Create a project directory:

```bash
mkdir node-app
cd node-app
```

**Step 2:** Initialize the Node.js project:

```bash
npm init -y
```

**Step 3:** Create an `index.js` file.

Add the following code:

```javascript
console.log("Welcome to Node.js Development!");

const message = "Full Stack Development";
console.log(message);
```

**Step 4:** Execute the file:

```bash
node index.js
```

**Expected output:**

```text
Welcome to Node.js Development!
Full Stack Development
```

**Step 5:** Verify project configuration:

```bash
npm list --depth=0
```

**Learning outcome:** Understood Node.js execution, package initialization, and basic project organization.

### 4.4 Express.js Installation and Setup

Express.js is a lightweight Node.js framework used to develop backend applications and REST APIs.

**Step 1:** Create the backend directory:

```bash
mkdir express-server
cd express-server
```

**Step 2:** Initialize npm:

```bash
npm init -y
```

**Step 3:** Install Express:

```bash
npm install express
```

**Step 4:** Create a file named `server.js`.

**Step 5:** Add the following code:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
    res.send("Express Server is Running Successfully!");
});

app.get("/api/status", (req, res) => {
    res.json({
        success: true,
        message: "Backend API is working!"
    });
});

const PORT = 5000;

app.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

**Step 6:** Start the backend:

```bash
node server.js
```

**Step 7:** Test the following URLs in your browser:

```text
http://localhost:5000/
http://localhost:5000/api/status
```

**Expected result:** The browser should display a success message and a JSON API response.

**Learning outcome:** Understood Express routing, HTTP requests, responses, and backend server execution.

### 4.5 MongoDB Installation and Setup

MongoDB is a NoSQL database that stores information in flexible, JSON-like documents.

**Step 1:** Visit:

https://www.mongodb.com/try/download/community

Download MongoDB Community Server for your operating system.

**Step 2:** Install MongoDB using the installation wizard. On Windows, the installer can configure MongoDB as a Windows service.

**Step 3:** Install MongoDB Shell (mongosh) separately if it is not already installed.

**Step 4:** Verify the server installation.

For Windows, in a standard default installation:

```powershell
& "C:\Program Files\MongoDB\Server\9.0\bin\mongod.exe" --version
```

The installed version and path may differ.

For macOS or Linux, if the executable is on PATH:

```bash
mongod --version
```

**Step 5:** Start the MongoDB service on Windows:

```powershell
net start MongoDB
```

**Step 6:** Connect using MongoDB Shell:

```bash
mongosh
```

**Step 7:** Verify the database connection:

```javascript
show dbs
```

**Step 8:** Create a practice database:

```javascript
use FullStackDB
```

**Step 9:** Insert a sample document:

```javascript
db.students.insertOne({
    name: "Developer",
    course: "Full Stack Development",
    week: 2
})
```

**Step 10:** Retrieve the document:

```javascript
db.students.find()
```

**Learning outcome:** Understood database installation, shell access, database creation, collections, and CRUD fundamentals.

**Alternative:** MongoDB Atlas provides a managed cloud database if local MongoDB installation is unavailable.

### 4.6 Angular Installation and Setup

Angular is a TypeScript-based framework for developing structured and scalable web applications.

**Step 1:** Install Angular CLI:

```bash
npm install -g @angular/cli
```

**Step 2:** Verify the installation:

```bash
ng version
```

**Step 3:** Create a new Angular project:

```bash
ng new angular-app
```

Follow the prompts to configure routing and styling.

**Step 4:** Navigate into the application:

```bash
cd angular-app
```

**Step 5:** Start the development server:

```bash
ng serve --open
```

Alternatively:

```bash
ng serve
```

Then open:

```text
http://localhost:4200
```

**Step 6:** Explore the project structure:

- `src/app/` – Application components and logic
- `src/assets/` – Static resources, if configured
- `src/index.html` – Main HTML page
- `angular.json` – Angular configuration
- `package.json` – Dependencies and scripts
- `tsconfig.json` – TypeScript configuration

**Learning outcome:** Understood Angular CLI, project generation, TypeScript-based development, and the Angular development server.

---

## 5. Recommended Project Folder Organization

To maintain a clean and scalable development environment, the following structure is recommended for future practical exercises.

```text
Full-stack/
│
├── journal/
│   ├── week-1/
│   │   └── JOURNAL.md
│   │
│   └── week-2/
│       └── JOURNAL.md
│
├── frontend/
│   ├── react-app/
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── assets/
│   │   │   ├── App.jsx
│   │   │   └── main.jsx
│   │   └── package.json
│   │
│   └── angular-app/
│       ├── src/
│       ├── angular.json
│       └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── docs/
│
├── .gitignore
└── README.md
```

**Note:** This is a recommended learning structure, not a claim about the current repository structure. React and Angular are separate frontend applications and can be maintained independently.

## 6. .gitignore Best Practices

A `.gitignore` file prevents unnecessary and sensitive files from being uploaded to GitHub.

Recommended root `.gitignore`:

```gitignore
# Dependencies
node_modules/
frontend/*/node_modules/
backend/node_modules/

# Environment variables
.env
.env.*
!.env.example

# Build outputs
dist/
build/
coverage/
.angular/

# Logs
logs/
*.log
npm-debug.log*

# Operating system files
.DS_Store
Thumbs.db
desktop.ini

# IDE settings
.vscode/
.idea/

# Temporary files
*.tmp
*.swp
```

**Important practices:**

- Never upload database credentials or API secrets.
- Keep `package.json` and lockfiles in Git.
- Maintain `.env.example` with placeholder values.
- Do not ignore source code or required configuration files.
- Check ignored files using:

```bash
git status
git check-ignore -v .env
```

## 7. Hands-on Deliverables

| No. | Deliverable | Verification |
|---|---|---|
| 1 | Node.js environment | `node -v` |
| 2 | npm installation | `npm -v` |
| 3 | React application | `npm run dev` |
| 4 | Node.js sample program | `node index.js` |
| 5 | Express backend | `node server.js` |
| 6 | MongoDB connection | `mongosh` |
| 7 | MongoDB sample database | `db.students.find()` |
| 8 | Angular application | `ng serve` |
| 9 | Git ignore configuration | `git status` |

## 8. Challenges Faced

| Challenge | Solution / Learning |
|---|---|
| Node.js and npm version compatibility | Checked the official framework requirements before installation. |
| npm installation errors | Rechecked Node.js installation and package manager configuration. |
| React development server issues | Verified dependencies and executed `npm install`. |
| Express server port conflicts | Changed the development port when necessary. |
| MongoDB connection problems | Verified that the database service was running and checked the connection string. |
| Angular CLI command errors | Checked CLI installation and terminal PATH configuration. |
| Git tracking of generated files | Configured `.gitignore` to exclude dependencies and build files. |

## 9. Important Learning Outcomes

By the end of Week 2, I developed an understanding of:

1. Installing and verifying Node.js and npm.
2. Creating React applications using Vite.
3. Executing JavaScript programs with Node.js.
4. Developing backend applications using Express.js.
5. Creating databases and collections in MongoDB.
6. Managing databases using MongoDB Shell.
7. Generating Angular applications using Angular CLI.
8. Organizing frontend and backend project directories.
9. Maintaining clean Git repositories using `.gitignore`.
10. Running and testing development servers locally.

## 10. Week 2 Conclusion

Week 2 provided practical exposure to the major technologies used in full-stack web development.

I learned how to configure the development environment, create frontend applications, execute backend programs, develop REST endpoints, and manage database operations.

I also understood the importance of project organization, dependency management, version compatibility, and repository cleanliness.

This practical foundation prepares me for integrating frontend applications with backend APIs and connecting those APIs to MongoDB.

---

## 11. Next Week – Learning Goals

- Connect React frontend applications to Express REST APIs.
- Implement CRUD operations.
- Connect Express.js with MongoDB.
- Understand frontend-backend communication.
- Explore API testing using Postman.
- Build a small full-stack application.

**Final Reflection:** Installation is only the first step. The real achievement is understanding how individual technologies communicate to create a complete, functional application. 🚀