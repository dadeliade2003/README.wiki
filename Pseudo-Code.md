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

END FUNCTION








