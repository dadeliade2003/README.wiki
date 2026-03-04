# System Design
This section describes the overall architecture and object-oriented structure of the Smart Library Management System (SLMS).

## System Overview
The system is designed using object-oriented principles. It consists of core classes that represent real-world entities such as books and members. The system manages borrowing and returning operations while enforcing borrowing constraints.

## Main Classes
# Book Class 
The book class represents a book stored within the smart library management system. Each book contains identifying information such as its title, author and unique identifier. The class is responsible for managing the book's availability status and supporting operations such as borrowing and returning. The status of a book is automatically updated when a borrowing or return action is successfully completed. The book class interacts with the member, librarian and reservation classes to manage borrowing and reservation activities within the system.

# Attributes
* bookID (int) - A unique identifier used to distinguish each book in the system
* title (string) - The title of the book 
* author (string) - The author of the book 
* status (BookStatus) - Represents the availability of the book (Available, Borrowed, Reserved)

# Methods 
* borrowBook() - updates the status of the book to 'Borrowed' when a member successfully borrows the book
* returnBook() - Updates the status of the book to available when a borrowed book is returned
* getstatus() - returns the current status of the book.

# Member Class 
The member class represents a registered user of the library system who is allowed to borrow, return, and reserve books. Each member has a unique identifier and maintains records of borrowed and reserved books. Members are limited to borrowing a maximum of five books at a time according to the system constraints. The member class interacts with the book, reservations, and notification classes to manage borrowing operations and provide system alerts such as due date reminders and reservation updates

# Attributes 
* memberID(int) – A unique identifier for the member
* name (string) - The name of the member 
* borrowedBooks(vector) – A collection of books currently borrowed by the member
* reservedBooks(vector) – A collection of books reserved by the member
* borrowlimit(int) - The maximum number of books a member can borrow (5)

# Member
* borrowBook(BookID) – Allows a member to borrow a book if it is available and the borrowing limit has not been reached
* returnBook(bookID) - Allows a member to return a previously borrowed book
* reserveBook(bookID) - Allows a member to reserve a book that is currently on loan
* recieveNotification(message) - Sends notifications to the member regarding due dates, overdue books, or available reservations

#Librarian class 
The librarian class represents a staff member responsible for managing the library's book collection and assisting with borrowing and reservation processes. Librarians are responsible for maintaining accurate records of books and ensuring that borrowing and reservation requests are properly handled. The librarian can also generate reports that provide an overview of library activities such as borrowed books or overdue items

# Attributes
* librarianID (int) – A unique identifier for the librarian 
* name (string) - The name of the librarian 

#Methods
* addBook(book) – Adds a new book to the library collection
* updateBook(bookID) – Updates the details of an existing book
* removeBook(bookid) – Removes a book from the system 
* viewBorrowedBooks() - Displays a list of currently borrowed books
* generateReport() - Generates reports related to library usage or overdue books

# Administrator Class
The administrator class represents a system administrator responsible for managing library users and configuring system rules. Administrators have the highest level of control within the system and can manage both members and librarian accounts. They are also responsible for configuring system constraints such as borrowing limits and library policies. 

# Attributes 
* adminID(int) - A unique identifier for the administrator
* name (string) - The name of the administrator

#Methods
* addMember(member) - Registers a new member in the system
* addLibrarian(librarian) - Registers a new librarian in the system
* removeMember(memberID) - Removes a member from the system 
* set borrowLimit(limit) - Configures the maximum number of books a member can borrow
* setLibraryRules() – Updates system policies and rules

Library Class
The library class represents the central component of the smart library management system. It is responsible for storing and managing the collection of books and registered members within the system. The library maintains records of available books and manages the interactions between members, books, and reservations

# Attributes 
* book (vector) - A collection of books available in the library 
* members (vector) – A collection of registered members

# Methods 
* addBook(book) – Adds a new book to the library collection
* removeBook(bookid) – Removes a book from the system
* findBook(bookID) – Searches for a specific book using its identifier
* registerMember(member) - Adds a new member to the system

# Reservation Class
The reservation class represents the reservation of a book by a member when the book is currently unavailable. Reservations allow members to request a book and be notified when it becomes available. Each reservation has an expiry period of three days. If the book is not collected within this time, the reservation automatically expires

# Attributes
* reservationID(int) – A unique identifier for the reservation 
* bookID(int) – The identifier of the member who made the reservation 
* reservation Date (date) - The date the reservation was created
* expiryDate(date) - The date the reservation expires (3 days after reservation)

# Methods 
* createReservation(member, book) – Creates a reservation for a book
* cancelReservation() - cancels an existing reservation
* checkExpiry() - Checks whether a reservation has expired

# Notification Class
The notification class is responsible for sending alerts and reminders to members regarding important library events. These notifications include reminders for book due dates, overdue books, and alerts when reserved books become available. This class helps improve communication between the system and library members. 

# Attributes 
* notificationID(int) – A unique identifier for the notification 
* message (string) - The content of the notification message
* dateSent(date) - The date the notification was sent 

#Methods
* sendNotification(member) - Sends a notification to a specific member

## Design Principles
- Encapsulation: Each class manages its own data and behaviour.
- Modularity: Responsibilities are divided across classes.
- Constraint Enforcement: Borrowing limits and status checks are handled within system logic.


