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