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
| T8     | Polymorphism via base pointer               | Call `displayRole()` through `Person*` pointing to a Member   | Correct overridden method runs, printing the member role                        | As expected  |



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