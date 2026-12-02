# 📚 Library Management System – Database Analysis using MySQL

## 📌 Project Overview

This project focuses on designing and analyzing a **Library Management System database using MySQL**.

The main objective is to organize library information into related tables and use SQL queries to retrieve meaningful information about books, publishers, library branches, borrowers, book copies, and book loans.

The project demonstrates practical SQL concepts such as `JOIN`, `LEFT JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT()`, and `ORDER BY`.

## 🎯 Project Objectives

- Design a relational database for a library management system.
- Create tables using primary keys and foreign keys.
- Import library data from CSV files into MySQL Workbench.
- Establish relationships between different database tables.
- Write SQL queries to answer practical library-related questions.
- Analyze book availability and borrower loan records.

## 🛠️ Tools and Technologies

- **Database:** MySQL
- **IDE:** MySQL Workbench
- **Query Language:** SQL
- **Data Format:** CSV

## 🗂️ Database Structure

The database contains seven related tables:

| Table Name | Description |
|---|---|
| `tbl_publisher` | Stores publisher names, addresses, and phone numbers. |
| `tbl_book` | Stores book IDs, titles, and publisher information. |
| `tbl_book_authors` | Stores book author information. |
| `tbl_library_branch` | Stores library branch names and addresses. |
| `tbl_book_copies` | Stores the number of copies available at each branch. |
| `tbl_borrower` | Stores borrower details and card numbers. |
| `tbl_book_loans` | Stores book loan details, borrower IDs, branch IDs, and dates. |

## 🔗 Entity Relationship Diagram (ERD)

The database uses primary keys and foreign keys to establish relationships between the seven tables.

The main relationships include:

- Publisher → Book
- Book → Book Authors
- Book → Book Copies
- Library Branch → Book Copies
- Borrower → Book Loans
- Book → Book Loans
- Library Branch → Book Loans

## 📊 SQL Analysis – Seven Use Cases

The following seven questions were solved using SQL queries:

### 1. The Lost Tribe at Sharpstown
**Question:** How many copies of the book "The Lost Tribe" are available at the Sharpstown branch?

**Result:** 5 copies.

### 2. The Lost Tribe Across All Branches
**Question:** How many copies of "The Lost Tribe" are available at each library branch?

**Result:**
- Ann Arbor – 5 copies
- Central – 5 copies
- Saline – 5 copies
- Sharpstown – 5 copies

### 3. Borrowers With No Loan Records
**Question:** Identify borrowers who do not have any matching book loan records.

**Result:** Jane Smith has no matching loan record.

### 4. Sharpstown Loans Due on February 3, 2018
**Question:** Retrieve book titles, borrower names, and addresses for loans from Sharpstown with a due date of February 3, 2018.

**Result:** 6 loan records were found, all belonging to Tom Li.

### 5. Total Loan Records by Branch
**Question:** Calculate the total number of loan records for each library branch.

**Result:**
- Ann Arbor – 20
- Central – 11
- Saline – 10
- Sharpstown – 10

**Total: 51 loan records.**

### 6. Borrowers With More Than Five Loan Records
**Question:** Find borrowers who have more than five loan records, along with their names and addresses.

**Result:**
- Joe Smith – 7
- Tom Li – 14
- Angela Thompson – 11
- Tom Haverford – 6
- Michael Horford – 8

### 7. Stephen King Books at Central
**Question:** Find Stephen King books and the number of copies available at the Central branch.

**Result:**
- It – 5 copies
- The Green Mile – 5 copies

## 💡 Key SQL Concepts Used

| SQL Concept | Purpose |
|---|---|
| SELECT | Retrieves required data. |
| FROM | Specifies the source table. |
| JOIN | Combines related tables. |
| LEFT JOIN | Retains all records from the left table. |
| WHERE | Filters records based on conditions. |
| ORDER BY | Sorts query results. |
| COUNT() | Counts records. |
| GROUP BY | Groups records for analysis. |
| HAVING | Filters grouped results. |
| IS NULL | Identifies missing matching records. |

## 📈 Key Findings

- The Lost Tribe has 5 copies at each of the four library branches.
- Jane Smith has no matching loan record.
- Five borrowers have more than five loan records.
- Ann Arbor has the highest number of loan records, with 20.
- The dataset contains 51 book loan records.
- The two queried Stephen King books each have 5 copies at Central.

**Note:** Loan counts represent records in the supplied dataset and do not necessarily indicate currently active book loans.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Creating relational databases and tables.
- Understanding primary key and foreign key relationships.
- Importing CSV datasets into MySQL Workbench.
- Writing SQL queries using different joins and filtering conditions.
- Performing data analysis using aggregate functions.
- Solving real-world database-related questions.

## 🚀 Conclusion

This project helped me understand how relational databases work and how SQL can be used to retrieve and analyze meaningful information.

It improved my practical knowledge of MySQL, database design, data importing, and SQL query writing.

---

**Project:** Library Management System – Database Analysis using MySQL  
**Author:** Dhiraj N. Bhamburkar

Thank you for visiting this project! 😊
