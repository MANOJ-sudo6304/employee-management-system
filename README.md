# Employee Management System (Java)

## 📌 Project Description

This is a **console-based Employee Management System** developed using Java.
The application allows users to perform basic **CRUD operations (Create, Read, Update, Delete)** on employee records.

It is designed using **Object-Oriented Programming (OOP)** principles and follows a clean separation between:

* Data Model (`Employee`)
* Business Logic (`EmployeeService`)
* User Interface (`Main Method`)

---

## 🚀 Features

* ➕ Add new employee
* 👀 View all employees
* 🔍 Search employee by ID
* ✏️ Update employee details
* ❌ Delete employee
* 🚪 Exit application

---

## 🛠️ Technologies Used

* Java (JDK 8+)
* Collections Framework (`ArrayList`)
* OOP Concepts (Encapsulation, Abstraction)

---

## 🧱 Project Structure

```
EmployeeMain.java
 ├── Employee (Model Class)
 ├── EmployeeService (Service Class)
 └── Main Method (UI / Controller)
```

---

## ⚙️ How It Works

1. The program starts with a menu-driven interface.
2. The user selects an operation.
3. The system performs the requested action using `EmployeeService`.
4. Data is stored in memory using `ArrayList`.

---

## ▶️ How to Run

1. Compile the program:

```
javac EmployeeMain.java
```

2. Run the program:

```
java EmployeeMain
```

---

## 🧠 Concepts Covered

* Classes & Objects
* Encapsulation (Getters & Setters)
* Collections (`ArrayList`)
* Loops & Conditional Statements
* Method Reusability

---

## ⚡ Sample Output

```
1. Add
2. View
3. Search
4. Update
5. Delete
6. Exit
Enter choice: 1

Enter ID: 101
Enter Name: Ravi
Enter Salary: 30000
Employee Added!
```

---

## 🔮 Future Enhancements

* Use `HashMap` for faster search (O(1))
* Add input validation
* Store data in a database (MySQL)
* Convert into Spring Boot REST API
* Add GUI (JavaFX / Swing)

---

## 👨‍💻 Author

* Gunti Manoj

---
