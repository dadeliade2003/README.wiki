## UML Class Diagram

<img width="1917" height="700" alt="UML diagram (updated)" src="https://github.com/user-attachments/assets/1779154e-2cb6-47f8-bf36-683886073273" />

The UML class diagram represents the object-orientated structure of the Smart Library Management System. It illustrates the main classes within the system, their attributes, methods, and the relationships between them. These classes model the real-world entities involved in managing a library and allow the system to handle book borrowing, reservations, and user management efficiently. 
The book class represents individual books within the library system. Each book has attributes such as a unique book ID, title, author and a status indicating whether the book is available, borrowed or reserved. The class also includes methods that allow books to be borrowed and returned and to update their current status
The member class represents registered users who are able to borrow and reserve books. Members have attributes such as member ID, name and a collection of borrowed books. The methods within this class allow members to borrow books, return books, and view their currently borrowed books. 
The user (base class) serves as a general representation of all system users. Both librarians and administrators inherit from this class. It stores common user information such as user ID, name, and email address, while also allowing users to view their system records
The librarian class extends the base user class and is responsible for managing the library's book collection. Librarians can add new books, update book details, remove books from the system, manage reservations, and generate simple reports such as lists of borrowed or overdue books.
The administrator class represents system administrators who manage the overall configuration of the library system. Administrators can add and remove members and librarians, enforce borrowing limits, and configure library rules such as the maximum number of books a member can borrow. 
The library class acts as a central management component of the system. It maintains collections of books and registered members, and provides functionality to add books, remove books, register members, and search for books within the library. 
The reservation class manages the process of reserving books. It records reservation details such as reservation ID, the book being reserved, the member making the reservation, and the reservation expiry date. It also contains methods to create and cancel reservations, as well as check if a reservation has expired. 
The notification class is responsible for informing members about important events such as due dates, overdue books, or available reservations. Notifications contain a message and a date timestamp and can be sent to members when necessary. 
Finally, the BookStatus enumeration defines the possible states of a book within the system. These states include Available, Borrowed, and Reserved. This ensures that the system consistently tracks the availability of each book. 
Together, these classes form the core architecture of the Smart Library Management System and demonstrate how object-orientated design principles are used to structure the system and manage library operations effectively.



