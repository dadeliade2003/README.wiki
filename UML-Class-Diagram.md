## UML Class Diagram

# 
<img width="1132" height="611" alt="OOP design" src="https://github.com/user-attachments/assets/4a409fad-5713-4b44-9a20-1294d5f1209e" />
Overview

The following UML class diagram represents the structure of the Library Management System. It illustrates the relationships between the core classes: Book, Member, and Library. The diagram shows attributes, methods, and associations between objects.

Class Descriptions
Book Class

The Book class represents an individual book within the library system.
It stores information such as the book ID, title, author, and status.
The class contains methods to borrow and return a book, as well as retrieve its status.

Member Class

The Member class represents a registered library member.
It stores the member ID, name, and a list of borrowed books.
The class contains methods to borrow and return books and retrieve the list of currently borrowed books.

Library Class

The Library class manages the overall system.
It stores a collection of books and registered members.
This class is responsible for adding books, registering members, and coordinating borrowing and return operations.

Relationships

A Member can borrow multiple Book objects (0..*).

Each Book can be associated with one Member at a time (1).

The Library manages multiple Book and Member objects.