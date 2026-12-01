# Bank Transaction Management System

**Student Name:** Sahil Kumar\
**Project:** Bank Transaction Management System\
**Programming Language:** C\
**Project Type:** Console-based DSA project

## 1. Project Overview

The Bank Transaction Management System is a menu-driven C application
that manages customer accounts and processes deposit and withdrawal
requests. It demonstrates the use of three dynamic data structures: a
linked list, a queue, and a stack.

## 2. Technologies Used

-   C programming language
-   GCC compiler
-   Standard C libraries: `stdio.h`, `stdlib.h`, and `string.h`
-   Visual Studio Code (or any C-compatible IDE)

## 3. Data Structures Used

### Linked List --- Account Management

A linked list stores customer account records. Each account contains: -
Account ID - Customer name - Account balance - Pointer to the next
account

Operations include creating, finding, displaying, and deleting accounts.

### Queue --- Pending Transactions

A queue stores deposit and withdrawal requests until they are processed.
It follows **FIFO (First In, First Out)** order.

Operations include adding a transaction, viewing pending transactions,
and processing the next transaction.

### Stack --- Transaction History and Undo

A stack stores successfully processed transactions. It follows **LIFO
(Last In, First Out)** order.

The most recently processed transaction is handled first when the user
selects the undo option.

## 4. Main Features

1.  Create a bank account.
2.  Display all accounts and balances.
3.  Delete an account.
4.  Add a deposit request to the pending queue.
5.  Add a withdrawal request to the pending queue.
6.  View pending transactions.
7.  Process the next pending transaction.
8.  View processed transaction history.
9.  Undo the last processed transaction, when possible.
10. Release dynamically allocated memory when the program exits.

The program checks for duplicate account IDs, unknown account IDs,
non-positive transaction amounts, and insufficient balance during
withdrawal.

## 5. Project Files

``` text
Bank-Transaction-Management-System/
├── bank_transaction_system.c
└── README.md
```

## 6. Requirements

-   A C compiler such as GCC
-   A terminal or command prompt
-   An editor or IDE such as Visual Studio Code

## 7. How to Compile and Run

Open a terminal in the folder containing `bank_transaction_system.c`.

### Compile

``` bash
gcc bank_transaction_system.c -o bank
```

### Run on Windows

``` bash
bank.exe
```

### Run on Linux or macOS

``` bash
./bank
```

## 8. Available Menu Options

When the program starts, it displays this menu:

``` text
===== BANK TRANSACTION MANAGEMENT SYSTEM =====
 1. Create Account
 2. Display All Accounts
 3. Delete Account
 4. Add Deposit      (to queue)
 5. Add Withdrawal   (to queue)
 6. View Pending Transactions
 7. Process Next Transaction
 8. View Transaction History
 9. Undo Last Transaction
 0. Exit
Enter choice:
```

Enter the number for the operation you want to perform.

## 9. How the System Works

1.  Create an account with a unique account ID, customer name, and
    opening balance.
2.  Add deposit or withdrawal requests. Valid requests are placed in the
    queue.
3.  Process pending requests in FIFO order.
4.  Successful transactions update the account balance and are pushed
    onto the history stack.
5.  View the transaction history, which displays the latest processed
    transaction first.
6.  Select undo to reverse the latest transaction if the account still
    exists and the reversal is possible.

A withdrawal is rejected during processing if the account does not have
enough balance.

## 10. Important Implementation Details

-   `malloc()` dynamically allocates memory for account and transaction
    nodes.
-   `free()` releases memory for deleted nodes and during program
    cleanup.
-   `findAccount()` searches the account linked list by account ID.
-   `enqueue()` and `dequeue()` manage the pending transaction queue.
-   `push()` and `pop()` manage the transaction history stack.
-   `freeAll()` releases the remaining accounts and queued or stacked
    transactions before the program exits.

## 11. Limitations

-   Account and transaction data are held in memory while the program
    runs.
-   The program does not save records to a file or database.
-   The application is console-based and does not provide a graphical
    interface.
-   This is an educational project, not a production banking system.

## 12. Future Enhancements

-   Add file handling to preserve account and transaction records
    between runs.
-   Add customer authentication.
-   Add account statements and transaction reports.
-   Develop a graphical user interface.
-   Add database connectivity.

## 13. Conclusion

This project demonstrates how linked lists, queues, and stacks can be
applied to a practical account and transaction management problem using
C. It provides practice with dynamic memory allocation, pointers,
searching, queue operations, stack operations, and basic transaction
validation.
