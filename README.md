# Student Management System (Python + SQL)

## 📌 Overview

The **Student Management System** is a simple application built using **Python** and **SQL** to manage student records efficiently. It allows users to perform operations such as adding, updating, deleting, and viewing student data stored in a relational database.

This system is ideal for schools, colleges, or small institutions looking for a lightweight and efficient way to manage student information.

---

## 🚀 Features

* Add new student records
* View all students
* Update student details
* Delete student records
* Search students by ID or name
* Store and retrieve data using SQL database

---

## 🛠️ Technologies Used

* **Python 3.x**
* **SQLite / MySQL** (SQL Database)
* **sqlite3 / mysql-connector-python** (Python database connectors)

---

## 🗄️ Database Schema

### Table: students

```sql id="f1m9ap"
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    age INT,
    gender VARCHAR(10),
    course VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ▶️ Usage

Run the application:

```bash id="4c1qwe"
python main.py
```

### Available Operations:

* Add Student
* View Students
* Update Student
* Delete Student
* Search Student

---

## 🧠 How It Works

1. The application connects to the SQL database
2. User selects an operation from the menu
3. Python executes SQL queries (INSERT, SELECT, UPDATE, DELETE)
4. Results are displayed in the console

---

## 💡 Example Queries

### Insert Student

```sql id="y2m8as"
INSERT INTO students (name, age, gender, course, email)
VALUES ('John Doe', 20, 'Male', 'Computer Science', 'john@example.com');
```

### View Students

```sql id="h8d3pl"
SELECT * FROM students;
```

### Update Student

```sql id="p4k9zc"
UPDATE students
SET course = 'Information Technology'
WHERE id = 1;
```

### Delete Student

```sql id="q7r2ws"
DELETE FROM students
WHERE id = 1;
```

---

## ✅ Advantages

* Easy to use and understand
* Lightweight and fast
* Can be extended with GUI or web interface
* Suitable for small to medium datasets

---

## ⚠️ Limitations

* Basic console-based interface
* Not optimized for large-scale systems
* Limited security features

---

## 🔮 Future Improvements

* Add GUI (Tkinter / PyQt)
* Web-based interface (Flask / Django)
* Role-based access (Admin/User)
* Data export (CSV, Excel)
* Advanced search and filtering

---


