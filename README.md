# npm-packages
# 📦 NPM Commands Cheat Sheet

A complete reference of commonly used npm commands for installing packages, organized by category with explanations and usage examples.

---

## 1️⃣ Install a Package (Locally)

| Command | Description | Example |
|---------|-------------|---------|
| `npm install <package>` | Install a package into the current project | `npm install express` |

---

## 2️⃣ Install a Package (Globally)

| Command | Description | Example |
|---------|-------------|---------|
| `npm install -g <package>` | Install a package globally so it’s available everywhere | `npm install -g nodemon` |

---

## 3️⃣ Install a Specific Version

| Command | Description | Example |
|---------|-------------|---------|
| `npm install <package>@<version>` | Install a specific version of a package | `npm install lodash@4.17.21` |

---

## 4️⃣ Install Multiple Packages

| Command | Description | Example |
|---------|-------------|---------|
| `npm install <pkg1> <pkg2>` | Install more than one package at once | `npm install express mongoose cors` |

---

## 5️⃣ Install as Development Dependency

| Command | Description | Example |
|---------|-------------|---------|
| `npm install --save-dev <package>` | Install for development only (not production) | `npm install --save-dev jest` |
| `npm i -D <package>` | Shorthand for dev install | `npm i -D eslint` |

---

## 6️⃣ Install as Optional Dependency

| Command | Description | Example |
|---------|-------------|---------|
| `npm install --save-optional <package>` | Install an optional dependency | `npm install --save-optional fsevents` |
| `npm i -O <package>` | Shorthand for optional install | `npm i -O fsevents` |

---

## 7️⃣ Install from Git Repository

| Command | Description | Example |
|---------|-------------|---------|
| `npm install git+https://<repo-url>` | Install directly from a Git repo | `npm install git+https://github.com/expressjs/express.git` |

---

## 8️⃣ Install from Local Path

| Command | Description | Example |
|---------|-------------|---------|
| `npm install ./path/to/folder` | Install a local package | `npm install ../my-local-package` |

---

## 9️⃣ Install Peer Dependencies (Legacy)

| Command | Description | Example |
|---------|-------------|---------|
| `npm install <package> --legacy-peer-deps` | Bypass peer dependency issues | `npm install react --legacy-peer-deps` |

---

## 🔟 Install All Dependencies from package.json

| Command | Description | Example |
|---------|-------------|---------|
| `npm install` | Install everything listed in `package.json` | `npm install` |

---

## 1️⃣1️⃣ Install Exact Version (No ^ or ~)

| Command | Description | Example |
|---------|-------------|---------|
| `npm install <package> --save-exact` | Install and lock exact version | `npm install react --save-exact` |

---

## 📌 Notes
- `npm i` is shorthand for `npm install`.
- Use `-g` for global installs, `-D` for dev dependencies.
- Run `npm update` to update packages.
- View installed packages:  
  - Local: `npm list --depth=0`  
  - Global: `npm list -g --depth=0`

---

**Author:** Shahana Parveen  
**Repository:** `npm-packages`
# 📚 Popular NPM Packages & Their Uses

A categorized list of the most widely used npm packages, with explanations on why they’re used and when to use them.

---

## 1️⃣ Backend Frameworks

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `express` | Minimal and flexible Node.js web framework | To build REST APIs and web apps easily | `npm install express` |
| `fastify` | Fast and low-overhead web framework | For high-performance APIs | `npm install fastify` |
| `nestjs` | Progressive Node.js framework built with TypeScript | Enterprise-grade applications | `npm install @nestjs/core` |

---

## 2️⃣ Frontend Frameworks

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `react` | JavaScript library for building UIs | Component-based UI development | `npm install react react-dom` |
| `vue` | Progressive JavaScript framework | Reactive and flexible UI apps | `npm install vue` |
| `angular` | TypeScript-based web application framework | Large-scale web applications | `npm install @angular/core` |

---

## 3️⃣ Database & ORM

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `mongoose` | MongoDB object modeling tool | Manage MongoDB data with schemas | `npm install mongoose` |
| `prisma` | Next-gen ORM for Node.js & TypeScript | Database access with type safety | `npm install prisma` |
| `sequelize` | Promise-based ORM for SQL databases | Easy database queries in Node.js | `npm install sequelize` |

---

## 4️⃣ HTTP Requests

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `axios` | Promise-based HTTP client | Simplify API requests | `npm install axios` |
| `node-fetch` | Lightweight `fetch` API for Node.js | Make HTTP calls like in the browser | `npm install node-fetch` |
| `got` | Modern HTTP request library | Advanced HTTP requests with less code | `npm install got` |

---

## 5️⃣ Authentication & Security

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `jsonwebtoken` | JSON Web Token implementation | Authentication via tokens | `npm install jsonwebtoken` |
| `bcrypt` | Password hashing library | Securely store passwords | `npm install bcrypt` |
| `passport` | Authentication middleware | Simplify authentication strategies | `npm install passport` |

---

## 6️⃣ Development Tools

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `nodemon` | Automatically restart Node.js app on changes | Improve development workflow | `npm install --save-dev nodemon` |
| `concurrently` | Run multiple npm scripts at once | Manage multiple dev tasks | `npm install concurrently` |
| `eslint` | Linting utility for JavaScript/TypeScript | Enforce code quality | `npm install eslint` |

---

## 7️⃣ Utility Libraries

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `lodash` | Utility functions for JavaScript | Simplify data manipulation | `npm install lodash` |
| `moment` | Date/time manipulation library | Easily work with dates | `npm install moment` |
| `chalk` | Terminal string styling | Add colors to CLI output | `npm install chalk` |

---

## 8️⃣ Testing

| Package | Description | Why Use It? | Install |
|---------|-------------|-------------|---------|
| `jest` | JavaScript testing framework | Write and run unit tests | `npm install --save-dev jest` |
| `mocha` | Flexible JavaScript test framework | For backend & async tests | `npm install --save-dev mocha` |
| `chai` | Assertion library | Improve test readability | `npm install --save-dev chai` |

---

## 📌 Notes
- Install production dependencies without `--save-dev`.
- Use `--save-dev` for packages only needed during development.
- Always check package documentation for usage examples.

---

**Author:** Shahana Parveen  
**Repository:** `npm-packages`

