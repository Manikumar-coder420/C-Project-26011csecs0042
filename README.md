
# Library Book Fine Management System

## Overview
The Library Book Fine Management System is a C programming project designed to track borrowed books, calculate overdue days, and determine fines for late book returns.

It uses parallel arrays to store book titles, allowed borrowing days, actual days kept, and fine amounts.

## Features
- Records borrowed book titles.
- Stores allowed borrowing days.
- Records the actual number of days each book is kept.
- Calculates overdue days automatically.
- Calculates fines at ₹2 per overdue day.
- Displays all borrowed book records.
- Calculates the total fine for all books.
- Displays only overdue books.
- Validates user input to reject invalid day values.

## Technologies Used
- Programming Language: C
- Header Files:
  - `stdio.h`
  - `string.h`

## Arrays Used

| Array | Data Type | Purpose |
|---|---|---|
| `bookTitles[50][45]` | char | Stores book titles |
| `allowedDays[50]` | int | Stores permitted borrowing days |
| `daysKept[50]` | int | Stores actual days kept |
| `fines[50]` | float | Stores calculated fines |
| `count` | int | Stores the number of borrowed books |

## Fine Calculation

**Overdue Days:**

    overdueDays = daysKept[i] - allowedDays[i]

If the overdue days are negative or zero, they are treated as zero.

**Fine Amount:**

    fine = overdueDays * 2.0

The fine rate is ₹2 per overdue day.

## Input Validation
- The number of books must be between 1 and 50.
- Allowed days must be greater than zero.
- Days kept must not be negative.
- Invalid day values terminate the program with an error message.

## Sample Output

    Enter number of borrowed books: 2

    Enter details for book 1:
    Book title: C Programming
    Allowed days: 10
    Days kept: 15

    Enter details for book 2:
    Book title: Python
    Allowed days: 7
    Days kept: 5

    ========== BOOK DETAILS ==========
    Book Title               Allowed   Kept   Fine
    C Programming            10        15     Rs. 10.00
    Python                   7         5      Rs. 0.00

    Total Fine: Rs. 10.00

    ========== OVERDUE BOOKS ==========
    Book: C Programming | Overdue Days: 5 | Fine: Rs. 10.00

## How to Compile and Run

### Step 1: Save the program
Save the C source code as:

    library_fine.c

### Step 2: Compile the program

    gcc library_fine.c -o library_fine

### Step 3: Run the program

**Windows:**

    library_fine.exe

**Linux / macOS:**

    ./library_fine

## Concepts Demonstrated
- Arrays and strings
- Two-dimensional character arrays
- Parallel arrays
- Loops (`for`)
- Conditional statements (`if-else`)
- Arithmetic operations
- Input validation
- Basic library management logic

## Author
Manikumar

## License
This project is created for educational purposes.
