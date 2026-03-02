# System Design

This section describes the overall architecture and object-oriented structure of the Smart Library Management System (SLMS).

## System Overview

The system is designed using object-oriented principles. It consists of core classes that represent real-world entities such as books and members. The system manages borrowing and returning operations while enforcing borrowing constraints.

## Main Classes

### 1. Book
Represents a book in the library.

Attributes:
- bookID (unique identifier)
- title
- author
- status (Available / Borrowed)

Methods:
- borrowBook()
- returnBook()
- getStatus()

### 2. Member
Represents a registered library member.

Attributes:
- memberID
- name
- borrowedBooks (list of books)

Methods:
- borrow(Book b)
- return(Book b)
- getBorrowedBooks()

### 3. Library System
Manages the overall system operations.

Attributes:
- listOfBooks
- listOfMembers

Methods:
- addBook(Book b)
- registerMember(Member m)
- borrowBook(memberID, bookID)
- returnBook(memberID, bookID)

## Design Principles

- Encapsulation: Each class manages its own data and behaviour.
- Modularity: Responsibilities are divided across classes.
- Constraint Enforcement: Borrowing limits and status checks are handled within system logic.


