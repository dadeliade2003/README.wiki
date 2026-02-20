## System Testing and Validation

The system was tested using structured validation scenarios including valid borrowing, duplicate borrowing attempts, invalid member IDs, invalid book IDs, and exceeding the borrowing limit. All invalid operations were correctly handled, demonstrating robust validation logic. The system was tested using structured validation scenarios to ensure both functional correctness and robustness. Test cases included valid borrowing operations, duplicate borrowing attempts, invalid member IDs, invalid book IDs, and exceeding the borrowing limit. The results confirm that the system correctly permits valid transactions while preventing invalid operations. All error conditions were handled appropriately, demonstrating effective validation logic and reliable system behaviour.

## Test Case Breakdown

* Test 1 – Valid Borrow:
 Confirms that a registered member can successfully borrow an available book.

* Test 2 – Duplicate Borrow Attempt:
 Verifies that the system prevents a book from being borrowed more than once while already issued.

* Test 3 – Invalid Member ID:
 Ensures the system rejects borrowing attempts from unregistered members.

* Test 4 – Invalid Book ID:
Confirms the system correctly handles attempts to borrow non-existent books.

* Test 5 – Borrow Limit Exceeded:
 Demonstrates enforcement of the maximum borrowing limit per member, preventing excessive








<img width="1505" height="762" alt="testing 01" src="https://github.com/user-attachments/assets/e53fbf65-6a89-4d45-b7c9-3bc284901a3d" />
