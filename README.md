# 💻 Advanced Programming Course Project

**Course:** Advanced Programming

**Status:** Complete

This repository contains the core project for the "Advanced Programming" course, focusing on Object-Oriented Programming (OOP) principles, database connectivity, and multi-tier architecture using Java.

---

## 📂 Project Overview

| Project | Concept | Description |
| --- | --- | --- |
| **University Management System** | CRUD & Persistence | A comprehensive system for managing students, teachers, and courses using Java and SQL. |

---

## 1️⃣ University Management System

**Location:** `/University-System`

This project is a robust management platform designed to handle university administrative tasks. It features a tiered access system for three distinct user roles: Students, Teachers, and Managers. The system ensures data persistence by interfacing with a MySQL database.

### Key Components

* **Role-Based Access Control**:
* **Manager**: Handles course creation, capacity management, and user registration.
* **Teacher**: Manages student grades and course updates.
* **Student**: Handles course enrollment and views academic records.


* **Database Integration**: Utilizes the `JDBC` (Java Database Connectivity) API to perform CRUD operations on a relational database (`universitydb`).
* **Data Validation**: Implements strict checks for grade ranges ($0-20$), course capacities, and unique credentials.

### Technical Implementation

* **`Main.java`**: The entry point of the application, managing the console-based User Interface (UI) and session logic.
* **`Database.java`**: The data access layer that handles SQL connection strings, statement execution, and result set processing.
* **Class Hierarchy**: Uses inheritance (e.g., `Person`, `Student`, `Teacher`) to maintain a clean and extensible code structure.

### 💻 How to Run

1. **Database Setup**: Ensure a MySQL server is running and create a database named `universitydb`.
2. **Driver**: Include the `mysql-connector-java` JAR in your project's build path.
3. **Execution**:
```bash
javac Main.java
java Main

```



---

## 🛠 Tech Stack

* **Language:** Java
* **Database:** MySQL
* **APIs:** JDBC (Java Database Connectivity)
* **Approach:** The project emphasizes the separation of concerns by isolating the UI logic from the backend database operations, showcasing professional software development practices in a Java environment.

## **Date:** June 2022
