
<img width="1398" height="712" alt="Screenshot 2026-03-19 162821" src="https://github.com/user-attachments/assets/111891a3-eff6-491f-a43e-35eb9fb95cb4" />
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
This test run demonstrates several automated tests executed in sequence. First, the admin creates a new member (Bob) and removes an existing member (Alice), and the updated member list is printed, confirming that the admin operations correctly modify the member collection (validates R5, R8). Next, the system reports that there are currently no overdue books, showing the behaviour of the overdue‑check feature when no items are late (validates R6). The test then uses searchBooksByTitle with queries for “Harry” and “Data Structures”; in both cases no matches are found, and the program prints clear “No books found” messages without errors (validates R7). Finally, the borrowing tests show a member successfully borrowing 5 books (Test 1), followed by a sixth borrow attempt that correctly fails with a “FAIL” status and a message that the member currently has 5 books (Test 2), and an overdue check that marks a specific book as overdue (Test 3), as well as a reservation test where a second borrower is prevented from borrowing a reserved book (Test 4). Together, these outputs confirm that borrowing, limits, overdue detection, and reservation rules work as intended and match the expected results defined in Test Cases 1–4 and requirements R1–R4, R6, and R7.

<img width="1505" height="762" alt="testing 01" src="https://github.com/user-attachments/assets/e53fbf65-6a89-4d45-b7c9-3bc284901a3d" />


<img width="1418" height="326" alt="testing 09" src="https://github.com/user-attachments/assets/6189058a-cc98-4fea-9479-b46aad46dd44" />
After executing the automated console tests, the system prints a final “Library Summary” section to show the overall state of the library. This output displays the total number of books and members currently stored, and breaks books down by status (available, borrowed, reserved). In the test run shown, the summary confirms that all 6 books and 1 member created in the test data are correctly tracked, with 5 books borrowed and 1 still available. This demonstrates that the borrowing, returning and reservation logic updates the internal collections as expected and provides a clear overview for the librarian at the end of a session.