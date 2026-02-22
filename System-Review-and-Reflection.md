## Critical Reflection and System Evaluation

This project provided practical experience in designing and implementing a multi-file C++ application using Object-Oriented Programming principles. Through the development of the Library Management System, I strengthened my understanding of class design, file structure, and how separate header (.h) and implementation (.cpp) files interact during compilation.

One of the key learning outcomes was understanding the importance of separating declarations from definitions. Ensuring that functions were correctly declared in header files and defined in corresponding source files reinforced my understanding of translation units and the use of the scope resolution operator. Debugging redefinition errors and scope-related issues highlighted the importance of maintaining consistency across files.

The implementation of validation logic improved my understanding of defensive programming. By enforcing borrowing rules — such as preventing a member from borrowing more than the allowed number of books or borrowing an unavailable book — the system maintains logical consistency and protects the integrity of its internal state.

The use of an enumeration (BookStatus) enhanced clarity and type safety when managing book availability. This demonstrated the value of using appropriate data types to improve readability and reduce logical errors.

The debugging process was a significant part of the learning experience. Interpreting compiler diagnostics and resolving issues such as duplicate definitions, missing includes, and scope mismatches strengthened my ability to analyse errors systematically rather than applying random fixes.

Overall, this assignment developed my confidence in structured C++ development, object-oriented design and disciplined debugging practices