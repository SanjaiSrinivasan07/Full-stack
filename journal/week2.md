# Week 2 Journal: Installing & Configuring Full-Stack Technologies

**Repository:** https://github.com/sanjai-sanjai07/Full-stack  
**Author:** Sanjai  
**Topic:** Installation & Setup of React.js, Express.js, Node.js, MongoDB, and Angular  

---

## 1. Objective
Set up and verify the core runtime, backend framework, frontend frameworks/libraries, and database tools required for full-stack development inside the local workspace linked to `sanjai-sanjai07/Full-stack`.

---

## 2. Stack & Installation Commands Used
| Tool / Framework | Role in Stack | Setup / Verification Commands |
| :--- | :--- | :--- |
| **Node.js (LTS)** | JavaScript runtime & `npm` package manager | Install Node.js 26.13.0 (LTS), then verify with `node -v` and `npm -v`. |
| **Express.js** | Lightweight Node.js web/API framework | Initialize backend (`npm init -y`) and install with `npm install express`. |
| **React.js** | Component-based frontend library | Scaffold via Vite (`npm create vite@latest react-app -- --template react`) and run `npm install` + `npm run dev`. |
| **Angular** | Full-featured TypeScript frontend framework | Install CLI (`npm install -g @angular/cli`), create workspace (`ng new angular-app`), and run `ng serve`. |
| **MongoDB** | NoSQL document database | Install MongoDB Community Edition (or use MongoDB Atlas) and verify `mongod` / `mongosh` or MongoDB Compass. |

---

## 3. Hands-On Work & Deliverables
1. **Runtime & CLI Verification:** Confirmed `node` and `npm` work properly in the VS Code integrated terminal.
2. **Backend Skeleton (Node.js + Express.js):** Created a backend directory, initialized `package.json`, installed `express`, and verified a basic server route.
3. **Frontend Workspaces (React.js & Angular):** Initialized starter projects for both React (using Vite) and Angular (using Angular CLI) to confirm local dev servers start cleanly.
4. **Database Setup (MongoDB):** Installed MongoDB Community Server / configured connection access and checked local service/client connectivity.
5. **Version Control Sync:** Added a proper `.gitignore` (excluding `node_modules/`, build folders, and environment files) and pushed Week 2 progress to `github.com/sanjai-sanjai07/Full-stack`.

---

## 4. Key Takeaways & Challenges
* **Takeaway:** Keeping `node_modules` ignored in Git and organizing frontend/backend folders early keeps the repository clean and fast to clone.
* **Challenge & Resolution:** Avoided port collisions and global CLI path issues by verifying each tool's version command (`node -v`, `ng version`) and running each dev server on its own port.