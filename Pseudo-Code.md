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
    ADD book to member's borrowed list

    DISPLAY "Book borrowed successfully"

END FUNCTION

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
    ADD book to member's borrowed list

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


















