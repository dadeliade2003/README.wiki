# Testing Strategy

## Testing Approach
## Test cases

Test Cases
Test Case 1 – Successful Borrow

Action:
Member borrows an available book.

Expected Result:

* Book status changes to "Borrowed"

* Book is added to member’s borrowed list

* Success message is displayed

Test Case 2 – Borrow Unavailable Book

Action:
Member attempts to borrow a book that is already borrowed.

Expected Result:

* Borrowing is denied

* Error message displayed

* Book status remains unchanged

Test Case 3 – Borrow Limit Exceeded

Action:
Member attempts to borrow a sixth book.

Expected Result:

* Borrowing is denied

* Message: "Borrowing limit reached"

* No changes to book or member records

Test Case 4 – Successful Return

Action:
Member returns a borrowed book.

Expected Result:

* Book status changes to "Available"

* Book removed from member’s borrowed list

* Confirmation message displayed