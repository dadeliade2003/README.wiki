# UML Class Diagram

This diagram represents the structure of the Smart Library Management System (SLMS), showing the main classes, their attributes, methods, and relationships.

---

## Classes

### Book
Attributes:
- bookID : int
- title : string
- author : string
- status : string

Methods:
+ borrowBook()
+ returnBook()
+ getStatus()

---

### Member
Attributes:
- memberID : int
- name : string
- borrowedBooks : list<Book>

Methods:
+ borrowBook(bookID)
+ returnBook(bookID)
+ getBorrowedBooks()

---

### Library
Attributes:
- listOfBooks : list<Book>
- listOfMembers : list<Member>

Methods:
+ addBook(Book b)
+ registerMember(Member m)
+ borrowBook(memberID, bookID)
+ returnBook(memberID, bookID)

---

## Relationships

- A Library manages multiple Books.
- A Library manages multiple Members.
- A Member can borrow multiple Books.
