# Class Diagram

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

### Classes

Person  
- Attributes:  
  - `id : int`  
  - `name : string`  
- Methods:  
  - `Person(id : int, name : string)`  
  - `getId() : int`  
  - `getName() : string`  
  - `displayRole() : void`  

User (inherits from Person)  
- Methods:  
  - `User(id : int, name : string)`  
  - `displayRole() : void`  

Member (inherits from User)  
- Attributes:  
  - `borrowedBooks : int`  
  - `MAX_BORROW : int` (static, e.g. 5)  
- Methods:  
  - `Member(id : int, name : string)`  
  - `borrowBook(book : Book) : void`  
  - `returnBook(book : Book) : void`  
  - `reserveBook(book : Book) : void`  
  - `getBorrowedBooks() : int`  
  - `displayRole() : void`  

Admin (inherits from User)  
- Methods:  
  - `Admin(id : int, name : string)`  
  - `createMember(id : int, name : string, members : vector<Member>&) : void`  
  - `removeMember(id : int, members : vector<Member>&) : void`  
  - `displayRole() : void`  

Book  
- Attributes:  
  - `bookID : int`  
  - `title : string`  
  - `author : string`  
  - `status : BookStatus` (Available, Borrowed, Reserved)  
  - `daysUntilDue : int`  
  - `reservedById : int`  
- Methods:  
  - `Book(id : int, title : string, author : string)`  
  - `getBookID() : int`  
  - `getTitle() : string`  
  - `getAuthor() : string`  
  - `getStatus() : BookStatus`  
  - `setStatus(newStatus : BookStatus) : void`  
  - `setDueInDays(days : int) : void`  
  - `isOverdue() : bool`  
  - `setReservedBy(memberId : int) : void`  
  - `getReservedBy() : int`  

### Relationships (write under the diagram)

- `User` **inherits from** `Person`.  
- `Member` **inherits from** `User`.  
- `Admin` **inherits from** `User`.  
- `Member` **uses** `Book` (association) through `borrowBook`, `returnBook`, `reserveBook`.  

---

## Relationships

- A Library manages multiple Books.
- A Library manages multiple Members.
- A Member can borrow multiple Books.
