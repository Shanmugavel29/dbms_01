
[EXP-1-CREATE-ALTER-INSERT.md](https://github.com/user-attachments/files/36705138/EXP-1-CREATE-ALTER-INSERT.md)
# DBMS PRACTICAL – EXPERIMENT 1
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** __________

## EXPERIMENT NO: 1
## TITLE: CREATE, ALTER AND INSERT OPERATIONS

## AIM
To create a database and tables, perform different ALTER TABLE operations, and insert records into the tables using MySQL.

## SOFTWARE REQUIRED
- MySQL Server
- MySQL Command Line Client / MySQL Workbench

## PROCEDURE
1. Open MySQL Command Line Client or MySQL Workbench.
2. Create a database named `DBMS_Lab` and select it using `USE`.
3. Create the `Department` and `Student` tables with suitable data types and constraints.
4. Use `ALTER TABLE` to add a column, modify a column, rename a column and drop a column.
5. Insert department and student records using `INSERT INTO`.
6. Display the inserted records using `SELECT`.

## PROGRAM
```sql
CREATE DATABASE IF NOT EXISTS DBMS_Lab;
USE DBMS_Lab;

-- Create Department table
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50) NOT NULL
);

-- Create Student table
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Student_Name VARCHAR(50) NOT NULL,
    Age INT,
    Dept_ID INT,
    Marks INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);

-- ALTER operation 1: Add a column
ALTER TABLE Student ADD Email VARCHAR(100);

-- ALTER operation 2: Modify a column
ALTER TABLE Student MODIFY Student_Name VARCHAR(100) NOT NULL;

-- ALTER operation 3: Rename a column
ALTER TABLE Student RENAME COLUMN Email TO Student_Email;

-- ALTER operation 4: Drop a column
ALTER TABLE Student DROP COLUMN Student_Email;

-- Insert records into Department
INSERT INTO Department (Dept_ID, Dept_Name) VALUES
(1, 'Computer Science'),
(2, 'Information Technology'),
(3, 'Electronics');

-- Insert records into Student
INSERT INTO Student (Student_ID, Student_Name, Age, Dept_ID, Marks) VALUES
(101, 'Arun', 20, 1, 85),
(102, 'Priya', 21, 2, 90),
(103, 'Kumar', 20, 3, 75),
(104, 'Divya', 22, 1, 95),
(105, 'Rahul', 21, 2, 80);

-- Display the records
SELECT * FROM Department;
SELECT * FROM Student;
```

## OUTPUT
![Experiment 1 MySQL Output](images/exp1-output.png)<img width="1500" height="945" alt="exp1-output" src="https://github.com/user-attachments/assets/9d899be8-65d0-42b2-8650-041efc06df68" />

*Note: The image is an illustrative representation of the expected MySQL output. Run the SQL statements in MySQL to obtain your actual execution output.*

## RESULT
Thus, the database and tables were created successfully. ALTER TABLE operations (ADD, MODIFY, RENAME and DROP) and INSERT operations were performed successfully.
