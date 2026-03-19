## Overview

The implementation of the Library Management System will follow an object-oriented approach using C++. The system will consist of three main classes:     Book, Member, and Library. Each class will be implemented based on the previously designed UML diagram and pseudocode.

Planned Class Structure
Book Class

* Stores book ID, title, author, and status.

* Provides a method to retrieve the current status.

Member Class

* Stores member ID and name.

* Maintains a list of borrowed books.

* Provides methods to borrow and return books.

Library Class

* Maintains a collection of books.

* Maintains a collection of members.

* Coordinates borrowing and returning logic.

* Enforces borrowing limits.

Implementation Strategy

* Create header and source files for each class.

* Implement constructors for object initialisation.

* Implement validation within borrowing functions.

* Test each function individually before integrating.

* Use a main() function to simulate system behaviour.

## Implemented Features and Enhancements
In the final implementation, the planned class structure was extended to support several additional behaviours. The Member class not only stores a list of borrowed books, but also provides functions to list a member’s current loans and to check for overdue items based on a fixed due date. The Book class tracks its current status (available, borrowed, reserved), which is updated automatically whenever borrow, return or reserve operations are performed. A set of helper functions in the main program implement searching by title or author, generating an overdue list, and simulating a simple login so that actions are performed on a specific member. Finally, the program executes a sequence of automated console tests and prints a library summary showing the total books, members and status counts, making it easy to verify that the implementation meets the stated requirements.