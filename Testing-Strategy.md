# Testing Strategy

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