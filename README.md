# 🎓 University Course Management System

A MySQL database project for managing university departments, students, courses, instructors, and enrollments.

## ✨ Features
- Create a relational database with five connected tables.
- Insert sample records and maintain data with `INSERT`, `UPDATE`, and `DELETE`.
- Use primary keys and foreign keys.
- Query data with `WHERE`, `JOIN`, `GROUP BY`, `HAVING`, and `DISTINCT`.
- Analyze data with `COUNT()`, `AVG()`, and `MAX()`.
- Practice nested subqueries, `YEAR()`, `CONCAT()`, and window functions.

## 🧰 Tools
- MySQL
- MySQL Workbench
- SQL

## 🗂️ Database Tables

| Table | Purpose |
|---|---|
| `Departments` | University department details |
| `Students` | Student information |
| `Courses` | Course details and department mapping |
| `Instructors` | Instructor information and salary |
| `Enrollments` | Student-course enrollment records |

## 🚀 How to Run
1. Open MySQL Workbench.
2. Open the `.sql` file in this repository.
3. Execute the script from top to bottom.
4. Refresh the Schemas panel and open `university_course_db`.
5. Run the final `SELECT` statements to view table records.

> **Important:** This script creates a database and inserts fixed IDs. If you run it more than once, duplicate database/table or primary-key errors may occur. Use a fresh database or clear the existing tables before rerunning.

## 📸 Screenshots

Upload your real MySQL Workbench screenshots into a repository folder named `screenshots`, then keep the filenames below or edit them to match your files.

### Database and tables
![Database and tables](screenshots/database-tables.png)

### Table records
![Table records](screenshots/table-records.png)

### INSERT, UPDATE and DELETE results
![DML results](screenshots/dml-operations.png)

### JOIN and aggregate query results
![JOIN and aggregate results](screenshots/joins-aggregates.png)

### Subquery and window function results
![Advanced SQL results](screenshots/advanced-queries.png)

## 🎥 Project Demo Video
[Add your YouTube or Google Drive demo video link here](YOUR_VIDEO_LINK_HERE)

## 📁 Repository Structure
```text
University-Course-Management-System/
├── README.md
├── University Course Management System(2).sql
└── screenshots/
    ├── database-tables.png
    ├── table-records.png
    ├── dml-operations.png
    ├── joins-aggregates.png
    └── advanced-queries.png
```

## 💻 Complete SQL Code

The complete SQL script from this project is included below.

```sql
CREATE DATABASE university_course_db;
USE university_course_db;
SHOW DATABASES;

CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

INSERT INTO Departments VALUES
(1,'Information Technology'),
(2,'Mathematics'),
(3,'Business Studies');
SELECT * FROM Departments;

CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Email VARCHAR(80),
    BirthDate DATE,
    EnrollmentDate DATE
);

INSERT INTO Students VALUES
(1,'Aarav','Patel','aarav@gmail.com','2002-03-14','2023-06-12'),
(2,'Diya','Shah','diya@gmail.com','2003-07-21','2023-07-10'),
(3,'Krish','Mehta','krish@gmail.com','2002-11-05','2024-01-15'),
(4,'Anaya','Desai','anaya@gmail.com','2003-02-18','2024-02-01'),
(5,'Reyansh','Joshi','reyansh@gmail.com','2002-09-09','2023-08-20'),
(6,'Myra','Trivedi','myra@gmail.com','2003-04-25','2024-03-11'),
(7,'Vivaan','Rao','vivaan@gmail.com','2002-12-30','2023-09-05'),
(8,'Aadhya','Iyer','aadhya@gmail.com','2003-06-16','2024-04-08'),
(9,'Ishaan','Kapoor','ishaan@gmail.com','2002-01-27','2023-10-18'),
(10,'Saanvi','Nair','saanvi@gmail.com','2003-08-13','2024-05-06'),
(11,'Arjun','Reddy','arjun@gmail.com','2002-05-19','2023-11-22'),
(12,'Kiara','Malhotra','kiara@gmail.com','2003-10-02','2024-06-17');
SELECT * FROM Students;

CREATE TABLE Courses (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(50),
    DepartmentID INT,
    Credits INT,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

INSERT INTO Courses VALUES
(201,'SQL Basics',1,4),
(202,'Data Structures',2,5),
(203,'Statistics',2,3),
(204,'Business Analytics',3,4);
SELECT * FROM Courses;

CREATE TABLE Instructors (
    InstructorID INT PRIMARY KEY,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Email VARCHAR(80),
    DepartmentID INT,
    Salary INT,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

INSERT INTO Instructors VALUES
(11,'Rohan','Kulkarni','rohan@gmail.com',1,72000),
(12,'Meera','Chauhan','meera@gmail.com',2,68000),
(13,'Kabir','Sethi','kabir@gmail.com',1,81000),
(14,'Tara','Menon','tara@gmail.com',3,65000);
SELECT * FROM Instructors;

CREATE TABLE Enrollments (
    EnrollmentID INT PRIMARY KEY,
    StudentID INT,
    CourseID INT,
    EnrollmentDate DATE,
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

INSERT INTO Enrollments VALUES
(1,1,201,'2023-06-15'),
(2,2,201,'2023-07-12'),
(3,3,201,'2024-01-18'),
(4,4,201,'2024-02-05'),
(5,5,201,'2023-08-22'),
(6,6,201,'2024-03-14'),
(7,7,201,'2023-09-08'),
(8,8,201,'2024-04-11'),
(9,9,201,'2023-10-21'),
(10,10,201,'2024-05-09'),
(11,11,201,'2023-11-25'),
(12,12,201,'2024-06-20'),
(13,1,202,'2023-06-20'),
(14,2,202,'2023-07-18'),
(15,3,202,'2024-01-22'),
(16,4,202,'2024-02-10'),
(17,5,202,'2023-08-28'),
(18,6,202,'2024-03-20'),
(19,7,202,'2023-09-15'),
(20,8,202,'2024-04-18'),
(21,9,203,'2023-10-25'),
(22,10,203,'2024-05-15'),
(23,11,204,'2023-11-28'),
(24,12,204,'2024-06-25');
SELECT * FROM Enrollments;

INSERT INTO Departments VALUES (9,'Temporary Department');
SELECT * FROM Departments;
UPDATE Departments SET DepartmentName='Updated Department' WHERE DepartmentID=9;
SELECT * FROM Departments;
DELETE FROM Departments WHERE DepartmentID=9;
SELECT * FROM Departments;

INSERT INTO Students VALUES
(99,'Dev','Patel','dev@gmail.com','2003-01-10','2024-07-01');
SELECT * FROM Students;
UPDATE Students SET FirstName='Devansh' WHERE StudentID=99;
SELECT * FROM Students;
DELETE FROM Students WHERE StudentID=99;
SELECT * FROM Students;

INSERT INTO Courses VALUES (299,'Python Basics',1,3);
SELECT * FROM Courses;
UPDATE Courses SET Credits=4 WHERE CourseID=299;
SELECT * FROM Courses;
DELETE FROM Courses WHERE CourseID=299;
SELECT * FROM Courses;

INSERT INTO Instructors VALUES (99,'Nisha','Verma','nisha@gmail.com',1,50000);
SELECT * FROM Instructors;
UPDATE Instructors SET Salary=55000 WHERE InstructorID=99;
SELECT * FROM Instructors;
DELETE FROM Instructors WHERE InstructorID=99;
SELECT * FROM Instructors;

INSERT INTO Enrollments VALUES (99,1,201,'2024-07-01');
SELECT * FROM Enrollments;
UPDATE Enrollments SET EnrollmentDate='2024-07-05' WHERE EnrollmentID=99;
SELECT * FROM Enrollments;
DELETE FROM Enrollments WHERE EnrollmentID=99;
SELECT * FROM Enrollments;

SELECT * FROM Students
WHERE EnrollmentDate > '2022-12-31';

SELECT Courses.CourseID,Courses.CourseName,
Departments.DepartmentName,Courses.Credits
FROM Courses
JOIN Departments
ON Courses.DepartmentID=Departments.DepartmentID
WHERE Departments.DepartmentName='Mathematics'
LIMIT 5;

SELECT Courses.CourseName,
COUNT(Enrollments.StudentID) AS TotalStudents
FROM Courses
JOIN Enrollments
ON Courses.CourseID=Enrollments.CourseID
GROUP BY Courses.CourseID,Courses.CourseName
HAVING COUNT(Enrollments.StudentID)>5;

SELECT Students.StudentID,Students.FirstName,Students.LastName
FROM Students
JOIN Enrollments
ON Students.StudentID=Enrollments.StudentID
JOIN Courses
ON Enrollments.CourseID=Courses.CourseID
WHERE Courses.CourseName IN ('SQL Basics','Data Structures')
GROUP BY Students.StudentID,Students.FirstName,Students.LastName
HAVING COUNT(DISTINCT Courses.CourseID)=2;

SELECT DISTINCT Students.StudentID,Students.FirstName
FROM Students
JOIN Enrollments
ON Students.StudentID=Enrollments.StudentID
JOIN Courses
ON Enrollments.CourseID=Courses.CourseID
WHERE Courses.CourseName IN ('SQL Basics','Data Structures');

SELECT AVG(Credits) AS AverageCredits
FROM Courses;

SELECT MAX(Instructors.Salary) AS MaximumSalary
FROM Instructors
JOIN Departments
ON Instructors.DepartmentID=Departments.DepartmentID
WHERE Departments.DepartmentName='Information Technology';

SELECT Departments.DepartmentName,
COUNT(DISTINCT Enrollments.StudentID) AS TotalStudents
FROM Departments
LEFT JOIN Courses
ON Departments.DepartmentID=Courses.DepartmentID
LEFT JOIN Enrollments
ON Courses.CourseID=Enrollments.CourseID
GROUP BY Departments.DepartmentID,Departments.DepartmentName;

SELECT Students.StudentID,Students.FirstName,Courses.CourseName
FROM Students
INNER JOIN Enrollments
ON Students.StudentID=Enrollments.StudentID
INNER JOIN Courses
ON Enrollments.CourseID=Courses.CourseID;

SELECT * FROM Students
WHERE StudentID IN (
    SELECT StudentID
    FROM Enrollments
    WHERE CourseID IN (
        SELECT CourseID
        FROM Enrollments
        GROUP BY CourseID
        HAVING COUNT(*)>10
    )
);

SELECT StudentID,FirstName,
YEAR(EnrollmentDate) AS EnrollmentYear
FROM Students;

SELECT InstructorID,
CONCAT(FirstName,' ',LastName) AS FullName
FROM Instructors;

SELECT EnrollmentID,StudentID,CourseID,
COUNT(*) OVER (ORDER BY EnrollmentDate,EnrollmentID) AS RunningTotal
FROM Enrollments;

SELECT * FROM Students;
SELECT * FROM Departments;
SELECT * FROM Courses;
SELECT * FROM Instructors;
SELECT * FROM Enrollments;

```

## 🎯 Learning Outcomes
This project helped me practice relational database design, data manipulation, table relationships, joins, aggregate queries, subqueries, and window functions.

## 👩‍💻 Author
**Your Name**  
Aspiring Data Analyst | SQL Learner

⭐ If you find this project useful, feel free to star the repository.
