# Testing Strategy
| Test ID | Requirement / Rule                         | Test Description                                              | Expected Result                                                                 | Actual Result |
|--------|---------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------|--------------|
| T1     | Member can borrow books when available      | Member borrows an available book                              | Status changes to **Borrowed**, borrowed count increases, success message shown | As expected  |
| T2     | Borrow limit of 5 books                     | Same member attempts to borrow a 6th book                     | Borrowing refused, message about limit reached, borrowed count stays at 5       | As expected  |
| T3     | Overdue detection                           | Set due days for a book to negative and call `isOverdue()`    | Function returns true, message indicates book is overdue                        | As expected  |
| T4     | Return only borrowed books                  | Try to return a book that was never borrowed                  | Return refused, message says book was not borrowed                              | As expected  |
| T5     | Reserve only borrowed books                 | Try to reserve a book that is Available                       | Reservation refused, message says book is not currently borrowed                | As expected  |
| T6     | Reservation of a borrowed book              | Second member reserves a book currently Borrowed              | Status changes to **Reserved**, `reservedById` set to reserving member’s ID     | As expected  |
| T7     | Reservation blocks other borrowers          | Different member tries to borrow a Reserved book              | Borrowing refused, message says book is reserved by another member              | As expected  |
| T8     | Polymorphism via base pointer               | Call `displayRole()` through `Person*` pointing to a Member   | Correct overridden method runs, 
| T9  | Search existing book by title                | Call `searchBooksByTitle(books, "ExistingTitle")` where at least one book matches           | Matching book(s) printed with correct ID, title and author                                      | Search for books by title                    |
| T10 | Search non‑existent book title               | Call `searchBooksByTitle(books, "MissingTitle")`                                             | Message "No books found" shown, no book details printed                                         | Handle unsuccessful search clearly           |
| T11 | List borrowed books for member with loans    | After a member borrows some books, call `listBorrowedBooksForMember(books, thatMember)`     | Console lists exactly the books that member has borrowed                                        | View personal borrowing information          |
| T12 | List borrowed books for member with no loans | Call `listBorrowedBooksForMember(books, memberWithoutLoans)` for a member with no current loans | Message that there are no books currently borrowed by this member                               | Clear output when member has no active loans |
| T13 | Show overdue books (at least one overdue)    | Make one book overdue so `isOverdue()` is true, then call `showOverdueBooks(books)`         | That book appears under "Overdue Books" with correct details                                    | Identify and report overdue books            |
| T14 | Show overdue books (none overdue)            | Ensure all books are within due date, then call `showOverdueBooks(books)`                   | Message "There are no overdue books at the moment" printed                                      | Handle "no overdue" case clearly             |
| T15 | Simulated login with valid member ID         | Run `simulateLoginById(members, books)` and enter a valid existing member ID                | "Login successful" with member name/ID shown and that member’s borrowed books listed            | Member login and view of borrowing info      |
| T16 | Simulated login with invalid member ID       | Run `simulateLoginById(members, books)` and enter an ID that does not exist                 | "Login failed: no member with that ID" shown, program continues without crashing                | Safe handling of invalid login attempts      |

## Testing Approach
## Test cases

Test Cases
Test Case 1 – Successful Borrow (Validates R1, R5)

Requirement(s): R1, R5
Action: Member borrows an available book.
Expected Result:

* Book status changes to "Borrowed".

* Book is added to the member’s borrowed list.

* Confirmation message is displayed.

Test Case 2 – Borrow Unavailable Book (Validates R2)

Requirement(s): R2
Action: Member attempts to borrow a book that is already borrowed.
Expected Result:

* Borrowing is denied.

* Error message is displayed.

* Book status remains unchanged.

Test Case 3 – Borrow Limit Exceeded (Validates R3)

Requirement(s): R3
Action: Member attempts to borrow a sixth book.
Expected Result:

* Borrowing is denied.

* Message indicating borrowing limit is reached.

* No changes are made to system records.

Test Case 4 – Successful Return (Validates R4, R6)

Requirement(s): R4, R6
Action: Member returns a borrowed book.
Expected Result:

* Book status changes to "Available".

* Book is removed from the member’s borrowed list.

* Confirmation message is displayed.

Test Case 5 – System Storage Validation (Validates R7, R8)

Requirement(s): R7, R8
Action: Add new book and register new member.
Expected Result:

* Book is added to library collection.

* Member is added to member collection.

Test Case 6 – Search Existing Book (Validates R2, R7)
Requirement(s): R2, R7
Action: Member searches for a book by a title that exists.
Expected Result:

* Matching book details are displayed (ID, title, author).

* Book status (e.g. “Available” or “Borrowed”) is shown correctly.

* No error message is displayed.

Test Case 7 – Search Non‑existent Book (Validates R2)
Requirement(s): R2
Action: Member searches for a book using a title that does not exist.
Expected Result:

* A clear “No books found” style message is displayed.

* No book details are shown.

* System continues running without errors.

Test Case 8 – View Member’s Borrowed Books (Validates R1, R5)
Requirement(s): R1, R5
Action: Member views their current borrowed books list.
Expected Result:

* All books currently borrowed by the member are listed with correct titles and IDs.

* Members with no loans see a message indicating there are no borrowed books.

* Information matches the internal system records.

Test Case 9 – Overdue Book Detection (Validates R6, R9)
Requirement(s): R6, R9
Action: A borrowed book is set past its due date and the system checks for overdue books.
Expected Result:

* The overdue book appears in the overdue list with correct title and ID.

* A message clearly indicates that the book is overdue.

* No books that are still within their due date are marked as overdue.

Test Case 10 – No Overdue Books (Validates R6)
Requirement(s): R6
Action: System checks for overdue books when all loans are within their allowed period.
Expected Result:

* A clear message is displayed stating there are no overdue books.

* No book details are listed.

* System continues running without errors.

Test Case 11 – Simulated Login Success (Validates R1)
Requirement(s): R1
Action: User enters a valid existing member ID in the simulated login.
Expected Result:

* A “Login successful” message is displayed with the member’s name and ID.

* The member’s current borrowed books are shown.

* Information matches the stored member and book data.

Test Case 12 – Simulated Login Failure (Validates R1)
Requirement(s): R1
Action: User enters a member ID that does not exist in the system.
Expected Result:

* A “Login failed: member not found” style message is displayed.

* No member or book data is shown.

* Program continues without crashing or corrupting data.