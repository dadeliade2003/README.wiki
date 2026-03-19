FUNCTION borrowBook(memberID, bookID)

    FIND member using memberID
    FIND book using bookID

    IF member is not registered
        DISPLAY "Member not found"
        RETURN

    IF book status is not "Available"
        DISPLAY "Book is not available"
        RETURN

    IF member has already borrowed 5 books
        DISPLAY "Borrowing limit reached"
        RETURN

   SET book status to "Borrowed"
   ADD book to member's borrowedBooks list
   DISPLAY "Book borrowed successfully"

  END FUNCTION


FUNCTION returnBook(memberID, bookID)

    FIND member using memberID
    FIND book using bookID

    IF book is not currently borrowed
        DISPLAY "Invalid return"
        RETURN

    SET book status to "Available"
    REMOVE book from member's borrowed list

    DISPLAY "Book returned successfully"

END FUNCTION
FUNCTION registerMember(memberID, name)

    CREATE new Member object
    SET member.memberID = memberID
    SET member.name = name
    INITIALISE member.borrowedBooks as empty list

    ADD member to listOfMembers

    DISPLAY "Member registered successfully"

END FUNCTION


FUNCTION addBook(bookID, title, author)

    CREATE new Book object
    SET book.bookID = bookID
    SET book.title = title
    SET book.author = author
    SET book.status = "Available"

    ADD book to listOfBooks

    DISPLAY "Book added successfully"

END FUNCTION


FUNCTION processBorrow(memberID, bookID)

    FIND member in listOfMembers using memberID
    FIND book in listOfBooks using bookID

    IF member not found
        DISPLAY "Member not found"
        RETURN

    IF book not found
        DISPLAY "Book not found"
        RETURN

    CALL member.borrowBook(bookID)

END FUNCTION


FUNCTION processReturn(memberID, bookID)

    FIND member in listOfMembers using memberID
    FIND book in listOfBooks using bookID

    IF member not found
        DISPLAY "Member not found"
        RETURN

    IF book not found
        DISPLAY "Book not found"
        RETURN

    CALL member.returnBook(bookID)

FUNCTION createMember(newId, newName, membersList)

    CREATE member WITH id = newId, name = newName
    ADD member TO membersList
    PRINT "Admin created member", newId, newName
END FUNCTION

FUNCTION createMember(newId, newName, membersList)

    CREATE member WITH id = newId, name = newName
    ADD member TO membersList
    PRINT "Admin created member", newId, newName

END FUNCTION
FUNCTION removeMember(targetId, membersList)

    FOR EACH member IN membersList
        IF member.id == targetId THEN
            REMOVE member FROM membersList
            PRINT "Admin removed member", targetId
            RETURN
        END IF
    END FOR

    PRINT "Member", targetId, "not found"

END FUNCTION
START PROGRAM

INITIALISE list of books
CREATE Member Alice
CREATE Admin Super Admin

// Automated tests
RUN Test 1: borrow 5 books
RUN Test 2: attempt 6th borrow (expect fail)
RUN Test 3: set book overdue and check isOverdue
RUN Test 4: reservation behaviour
RUN Test 5–7: invalid return and reservation edge cases
RUN Test 8: polymorphism using Person pointer

// Admin demo
Admin creates new member
Admin removes existing member
DISPLAY final member list

END PROGRAM

END FUNCTION

## Explanation of Pseudo Code

borrowBook(memberID, bookID)

The borrowBook function first searches for the member and the book using their respective IDs. This ensures that both objects exist before any operation is performed.

The function then validates three conditions:

It checks whether the member is registered.

It verifies that the book is currently available.

It ensures that the member has not exceeded the borrowing limit.

If any of these conditions fail, the function displays an appropriate message and terminates early using RETURN.

If all conditions are satisfied, the system updates the book’s status to "Borrowed" and adds the book to the member’s borrowedBooks list. A confirmation message is then displayed.


returnBook(memberID, bookID)

The returnBook function locates the member and the book using their IDs. It checks whether the book is currently marked as borrowed.

If the book is not borrowed, the function displays a message and exits.

If valid, the system updates the book’s status to "Available" and removes the book from the member’s borrowed list. A confirmation message is displayed to indicate successful return.






