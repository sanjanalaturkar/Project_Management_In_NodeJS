# Project_Management_In_NodeJS
# Understanding Project Management in NodeJS

## a. Package Managers

### What is a package manager?

A package manager is a tool that helps developers install, update, remove, and manage external libraries or packages that a project needs. Instead of writing everything from scratch, we can reuse ready-made code written by others.

### Why do we need package managers in backend development?

Backend applications often depend on many libraries, such as frameworks, database drivers, and utility tools. A package manager:

* Saves time by providing ready-to-use packages
* Ensures consistent versions across environments
* Makes collaboration easier in team projects

### Problems faced if package managers are not used

If package managers are not used:

* Developers must manually download and manage libraries
* Version conflicts can occur between team members
* Setting up the project on a new system becomes difficult
* Maintaining and updating dependencies becomes error-prone

---

## b. NPM (Node Package Manager)

### What is NPM?

NPM is the default package manager for Node.js. It allows developers to install and manage JavaScript packages needed for Node.js applications.

### Why is NPM important for Node.js applications?

NPM is important because:

* It provides access to thousands of open-source packages
* It simplifies dependency management
* It helps in running scripts like start, test, and build

### How NPM helps in managing dependencies

NPM keeps track of all dependencies in a file called package.json. When someone runs `npm install`, NPM automatically installs all required packages with correct versions.

Example:

```bash
npm install express
```

This installs the Express framework and records it as a dependency.

---

## c. Backend Project Initialization

### Command used to initialize a backend (Node.js) project

The command used is:

```bash
npm init
```

### Explanation of npm init and npm init -y

* `npm init`: Starts an interactive process where the user answers questions like project name, version, and description.
* `npm init -y`: Automatically creates a package.json file with default values, without asking questions.

---

## d. Files and Folders Created After Project Initialization

### package.json

This file contains:

* Project details like name and version
* Dependencies and scripts
  It is essential for managing the project and must be shared with others.

### node_modules

This folder contains all installed packages and their dependencies. It can be very large and is generated automatically.

### package-lock.json

This file records the exact versions of installed packages. It ensures the same dependency versions are installed on all systems.

---

## GitHub Best Practices

### Files/Folders that should not be pushed to GitHub

* `node_modules`: It is large and can be regenerated using `npm install`

### Files that must be committed

* `package.json`: Required to understand project setup and dependencies
* `package-lock.json`: Ensures consistent dependency versions

---

## Submission

* All answers are written in `answer.md`
* File should be pushed to GitHub
* Submit the GitHub repository link
