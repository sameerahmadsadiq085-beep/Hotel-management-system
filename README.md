# Hotel-management-system
PROBLEM STATEMENT
Hotels and restaurants frequently face challenges in managing room occupancy, organizing dining reservations, and processing complex billing (combining stay and meal costs). Reliance on manual or fragmented systems often leads to overbooking, billing errors, and operational inefficiencies. This project aims to solve these real-world problems by developing a comprehensive, console-based Hospitality Management System (HMS) that automates these processes. The system will ensure secure, persistent record-keeping and rapid access to guest and order information, improving operational flow and data integrity.  
 PROJECT OBJECTIVES
This project is specifically designed to meet and exceed the core objectives of the Programming Fundamentals course using C++:  
Programming Concepts: To correctly utilize fundamental concepts, including loops (for the main navigation menu and data display), conditional statements (for login security and input validation), and user-defined functions for modularity.  
File I/O and Persistence: To implement robust File I/O operations to store and load all data (Guest Records, Room Status, Menu Items, and Bills) from text files, ensuring data persists between program sessions.  
Structured Design: To design a solution based on a clear algorithm, using distinct functions for each module (e.g., checkInGuest(), takeOrder(), generateFinalBill()).  
Data Structure Implementation: To implement the C++ std::vector for the dynamic storage and management of guest, room, and restaurant records.  
 SCOPE OF WORK
The final delivered program is a fully functional, console-based application implemented in C++. The scope covers the following essential modules:  
User Authentication and Access Control: A secure main menu requiring a valid username and password to access administrative and billing functions.  
Guest Registration and Room Management: Creation and storage of guest records linked to specific room numbers, tracking room types (Standard/Deluxe) and occupancy status.  
Restaurant Point of Sale (POS): A digital menu system where staff can select items, quantities, and link the charges to a guest’s room or a walk-in table.  
Consolidated Billing and Payment: Generation of comprehensive bills that include both accommodation charges and restaurant orders, ensuring a clear status (PAID/UNPAID).  
 PROPOSED SYSTEM DESIGN
Algorithm (Step-by-Step):  
System Initialization: The main() function calls loadAllData() to populate vectors (rooms, menu, guests) from external files.  
Authentication Loop: The user is presented with a Main Menu for Login or System Exit.  
Module Operation: Upon successful login, the user selects a task (e.g., 1. Check-in, 2. Order Food).  
Data Validation: The system utilizes robust input validation to ensure that alphabet entries into numeric fields do not cause system crashes or infinite loops.  
Data Persistence: After every successful transaction or modification, saveAllData() is called immediately to write records back to the external file.  
System Exit: Selecting 'Exit' triggers a final save to ensure data integrity.  
Data Structure(s) to be Implemented:
The core data structure used for all dynamic lists (Guests, Rooms, Menu Items) is the C++ std::vector. The std::vector serves as a dynamic array, allowing for efficient storage and retrieval of records as the business grows. 
TECHNOLOGIES/TOOLS
Language: C++  
IDE: Visual Studio / CodeBlocks / DevC++ / VS Code.


    cout << "System shutting down safely..." << endl;
    return 0;
}
