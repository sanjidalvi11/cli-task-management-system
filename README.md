# ✅ CLI Task Management System

A Command-Line Interface (CLI) based Task Management System built with **Node.js**. It supports adding, viewing, searching, updating, and deleting tasks using JSON file storage — without any external libraries or databases.

---

## 🚀 Features

- ➕ Add a new task
- 📋 View all tasks
- 🔍 Search tasks
- ✏️ Update an existing task
- ❌ Delete a task
- 💾 Persistent storage in a JSON file (`tasks.json`)

---

## 🛠️ Technologies Used

- Node.js (built-in modules only)
- JavaScript
- JSON file storage
- CLI (Command Line Interface)

---

## 📁 Project Structure

```text
cli-task-management-system/
├── task-manager/
│   ├── app.js
│   ├── taskService.js
│   ├── fileHandler.js
│   ├── utils.js
│   └── tasks.json
├── TODO.md
└── README.md
```

- `app.js` — entry point / CLI menu
- `taskService.js` — task operations (add, view, search, update, delete)
- `fileHandler.js` — reading and writing the JSON data file
- `utils.js` — helper functions
- `tasks.json` — stored task data
- `TODO.md` — project requirements / task list

---

## ▶️ How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/sanjidalvi11/cli-task-management-system.git
```

### 2️⃣ Go to project folder

```bash
cd cli-task-management-system
```

### 3️⃣ Run the program

```bash
node task-manager/app.js
```

Then follow the on-screen menu to add, view, search, update, or delete tasks.

> No `npm install` is needed — the project uses only Node.js built-in modules.

---

## 🎯 Learning Outcomes

- Node.js CLI application development
- File handling with JSON
- Modular JavaScript structure
- CRUD operations without a database

---

## 👤 Author

- Name: Sanjid Alvi
- Role: Aspiring Data Analyst
- GitHub: https://github.com/sanjidalvi11

---

## 📄 License

This project is open-source and free to use for learning purposes.
