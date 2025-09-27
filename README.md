📚 Library Management System (Using OOP in Java)
🔹 Project Overview

This is a mini Library Management System built in Java using Object-Oriented Programming (OOP) concepts.
It allows you to manage books and users, and supports basic operations like issuing and returning books.

The project is written as a multi-class Java program and runs in the terminal.

🔹 Features

Add new books and users

Issue a book to a user

Return a borrowed book

List all books (with status: available / issued)

List only available books

List all users (with borrowed books)

Search for books by title

🔹 Technologies Used

Java (Core Java, OOP concepts)

VS Code (code editor)

Terminal / Command Prompt (to run the program)

🔹 Project Structure
LibrarySystem/
│
├── Book.java      # Class representing a book
├── User.java      # Class representing a user
├── Library.java   # Class containing main logic for managing books & users
├── Main.java      # Entry point (menu-driven interface)
└── README.md      # Project documentation

🔹 How to Run
1. Clone the Repository
git clone https://github.com/your-username/LibrarySystem.git
cd LibrarySystem

2. Compile the Project
javac *.java

3. Run the Program
java Main


If you are using a folder path with spaces, run:

java -cp . Main

🔹 Sample Usage

Menu Example:

Library Menu:
1. Add book
2. Add user
3. Issue book
4. Return book
5. List all books
6. List available books
7. List users
8. Search books by title
0. Exit


Example Flow:

Add a book → "Clean Code"

Add a user → "Alice"

Issue book id 1 to user id 1

List all books → shows book as "Issued to userId 1"

🔹 Learning Outcome

This project gives a solid understanding of OOP concepts in Java:

Encapsulation (private fields, getters, setters)

Abstraction (separate classes for Book, User, Library)

Polymorphism (overridden toString() methods)

Association (Library uses Book and User objects)

🔹 Future Improvements

Add due dates and late fee calculation

Save/load data from a file or database

Build a GUI (Swing/JavaFX) or a web version (Spring Boot + REST)

Unit testing with JUnit

🔹 Author

👩‍💻 Racharla Renuka
📧 racharlarenuka3225@gmail.com
