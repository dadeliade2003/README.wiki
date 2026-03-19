Core Classes
Person
Person is a general base class that stores shared user information such as a unique identifier and name. It represents any user of the system and provides common operations for working with this information.

Member
Member inherits from Person and represents a library member who can borrow and reserve books. It keeps track of how many books the member has currently borrowed and enforces the rule that a member can only hold a limited number of books at a time.

Admin
Admin also inherits from Person and represents an administrator who manages member accounts. It can create new members, remove existing members from the system, and generally manage the list of active users.

Book
Book represents an item in the library collection. It stores details such as a book ID, title, author, status (for example Available, Borrowed, Reserved), who has reserved it, and any due‑date information. Keeping all book‑related data and behaviour inside this class shows encapsulation.

Key Behaviours and Rules
Member actions
Member implements the main user‑side behaviours through methods such as borrowBook, returnBook, and reserveBook.

borrowBook checks the current number of borrowed books, the book’s status, and any existing reservation before allowing a loan; if valid, it marks the book as Borrowed, sets a due period, and increments the member’s borrowed count.

returnBook ensures only borrowed books can be returned, resets the book’s status and due information, and decrements the borrowed count.

reserveBook allows a member to reserve a book that is currently borrowed by someone else by marking it as Reserved and recording the reserving member’s ID.

* Admin actions
* Admin focuses on account management through methods such as createMember and removeMember. These operations construct new Member objects, add them to a collection of members, or search for and remove existing members by ID, simulating typical administrative tasks.

* Book status and overdue checks
* The Book class includes operations to update and query its state, including a method such as isOverdue that checks whether a borrowed book has passed its allowed borrowing period. This helps the system identify overdue items and supports rules around borrowing limits and due dates.

* Use of OOP principles
* Inheritance is demonstrated by deriving Member and Admin from Person, while encapsulation is shown by grouping related data and methods inside each class. Where base‑class references or pointers are used to work with Person objects that are actually Member or Admin instances, the program illustrates polymorphism.

Program Flow and Tests
The main function ties everything together and acts as a simple test harness for the system. At start‑up, it initialises a small set of Book objects with different titles and IDs, creates one or more Member objects, and creates an Admin object. It then runs through a series of scenarios that exercise the key methods: a member borrows multiple books up to the limit, attempts an extra borrow that should fail, returns books, reserves a borrowed book, and tries edge cases such as invalid returns or reservations. Additional steps use the overdue‑check logic by simulating books that are past their due date. Finally, the admin is used to add a new member and remove an existing one, demonstrating that the member list is updated. Throughout this sequence, the program prints messages to the console so that you can see how each action changes the internal state of books and members, confirming that the implementation behaves as intended and that the object‑oriented design from the class diagram has been realised in code.