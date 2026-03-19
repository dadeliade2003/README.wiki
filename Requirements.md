# Functional Requirements
R1: The system shall allow users to access and view their records.

R2: The system shall allow a member to borrow, return, and reserve a book.

R3: The system shall prevent a member from borrowing a book if the book status is "Borrowed".

R4: The system shall enforce a maximum borrowing limit of five books per member.

R5: The system shall allow a member to receive notifications(due date, available reservations, overdue books)

R6: The system shall update the book status to "Borrowed" when successfully borrowed.

R7: The system shall update the book status to "Available" when successfully returned.

R8: The system shall store and manage a collection of books within the library.

R9: The system shall store and manage a collection of registered members.

R10: The system shall allow a librarian to add, update and remove books

R11: The Libarian keeps a record of borrowed books and reservation requests

R12: The librarian can have an overview of the reports on dashboard

R13: The administrator can add new members and librarians, and can also remove members

R14: The administrator can set library rules, such as setting up limits for borrowing a book, and notify members with a due date 

R15: The system will set a reservation expiry date up to 3 days

R16 – The system shall prevent a member from borrowing more than 5 books at the same time and display a suitable error message when the limit is reached.  

R17 – The system shall assign a due period (e.g. 14 days) when a book is borrowed and maintain this as an attribute of the book.  

R18 – The system shall provide an `isOverdue` check that can identify when a borrowed book has passed its due period and report this in the console output.  

R19 – The system shall reject an attempt to return a book that is not currently recorded as Borrowed and display an explanatory message.  

R20 – The system shall allow a member to reserve a book that is currently Borrowed, changing its status to Reserved and storing the reserving member’s ID.  

R21 – The system shall prevent borrowing of a book that is Reserved by another member and display a suitable error message.  

R22 – The system shall model different user roles (Person, User, Member, Admin) using inheritance and shall override `displayRole` to demonstrate polymorphism.  

R23 – The system shall allow an Admin user to create new Member accounts and add them to an internal collection in memory.  

R24 – The system shall allow an Admin user to remove an existing Member account by ID from the internal collection and report success or failure.  

R25 – The system shall provide automated console tests that demonstrate normal flows and key edge cases (borrow limit, invalid return, invalid reservation, reservation blocking, and polymorphism via base‑class pointers).

## Non functional Requirements
R1 – Performance: The system shall respond to common operations (searching, borrowing, returning) within a fraction of a second for the small data sets used in this prototype.

R2 – Consistency: The system shall maintain data consistency so that every borrow, return, and reserve operation leaves book and member records in a valid state.

R3 – Maintainability: The system shall be maintainable and extensible by using an object‑oriented design with clear classes and encapsulated member functions.

R4 – Usability: The system shall provide a simple text‑based console interface with clear prompts and error messages so that users can perform basic tasks without prior training.

R5 – Testability: The system shall support testability by providing clearly defined functions and automated console test cases with observable output (including a final library summary).

R6 – Security: The system shall restrict access to member‑specific operations (such as viewing personal loans) to a simulated “logged‑in” user, so that test data for other members is not exposed by default.

R7 – Scalability constraints: The prototype shall support at least a small collection of books and members (for example 10–20 books and several members) without any noticeable drop in performance during the demo.
