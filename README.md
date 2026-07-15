# Login and Registration System (C++)

## Overview
This project is a simple **Login and Registration System** developed in **C++** using **Object-Oriented Programming (OOP)** and **File Handling**. The system allows users to register with a username and password, stores the credentials in a text file, and verifies them during login.

---

## Features

- User Registration
- User Login
- Username Validation
- Duplicate Username Detection
- File Handling using `ifstream` and `ofstream`
- Object-Oriented Programming (Classes and Objects)
- Error Handling with Appropriate Messages

---

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- File Handling (`fstream`)
- Visual Studio 2022

---

## Project Structure

```text
Login-Registration-System/
│
├── main.cpp
├── users.txt
└── README.md
```

---

## How It Works

### Registration

1. User enters a username and password.
2. The program checks whether the username already exists.
3. If the username is unique, the credentials are stored in `users.txt`.
4. A success message is displayed.

### Login

1. User enters a username and password.
2. The program reads the credentials from `users.txt`.
3. If the username and password match, login is successful.
4. Otherwise, an error message is displayed.

---

## Example File Storage

Contents of `users.txt`:

```text
Ali
12345

Ahmed
password123

Sara
abc@123
```

---

## Concepts Used

- Classes and Objects
- Member Functions
- Encapsulation
- File Handling
- Loops
- Conditional Statements
- Functions
- Strings

---

## Requirements

- C++ Compiler
- Visual Studio 2022
- Windows Operating System

---

## Future Improvements

- Password Encryption (Hashing)
- Password Masking
- Forgot Password Feature
- Admin Panel
- Multiple User Accounts
- Database Integration (MySQL/SQLite)
- GUI Version

---

## Learning Outcomes

This project demonstrates:

- Object-Oriented Programming in C++
- Reading and Writing Files
- User Authentication
- Data Persistence
- Input Validation

---

## Author
***Iftikhar Ahmed***
***Software Engineering Student***
Developed as a C++ OOP project for learning file handling and authentication systems.
