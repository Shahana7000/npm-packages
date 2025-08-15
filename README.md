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

**Author:** _Your Name_  
**Repository:** `npm-packages`
