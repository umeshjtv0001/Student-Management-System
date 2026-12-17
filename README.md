# Student-Management-System
# STUDENT MANAGEMENT SYSTEM

## 1. Project Introduction

Student Management System is a software application designed to manage student information and academic records digitally. It helps educational institutions maintain student details, course information, marks, attendance and other academic records in an organized way.

The main purpose of this project is to reduce manual paperwork and make student record management easier and faster.

## 2. Project Objectives

- Maintain student information digitally.
- Manage student registration records.
- Organize course and department details.
- Maintain academic marks and grades.
- Track student attendance.
- Search and update student information.
- Generate student reports.

## 3. Main Modules

### A. Student Registration Module
- Add new student records.
- Generate student IDs.
- Store personal information.
- Maintain contact details.
- Update student registration information.

### B. Student Profile Management
- View student profiles.
- Update personal information.
- Search students by ID or name.
- Display registered student details.
- Delete student records.

### C. Course Management Module
- Add new courses.
- Update course information.
- Manage course names and IDs.
- Assign courses to students.
- Display available courses.

### D. Marks Management Module
- Enter subject-wise marks.
- Update examination marks.
- Calculate total marks.
- Calculate percentage.
- Maintain academic performance records.

### E. Attendance Management Module
- Mark student attendance.
- Record present and absent status.
- Maintain date-wise attendance.
- View attendance history.
- Calculate attendance percentage.

### F. Search and Filter Module
- Search students by name.
- Search by student ID.
- Filter students by course.
- Display selected student records.

### G. Reports Module
- Generate student reports.
- Display academic performance.
- Generate attendance summaries.
- View course-wise student records.

### H. Dashboard Module
- Display total registered students.
- Show available courses.
- Display attendance statistics.
- Provide quick access to management sections.

## 4. Project Architecture

The application follows MVC Architecture with a DAO Layer.

- Model: Defines student, course, marks and attendance data.
- View: Displays the graphical interface using Tkinter.
- Controller: Handles application logic and user requests.
- DAO: Performs database operations.
- Database: Stores student and academic records.

## 5. Project Folder Structure

StudentManagementSystem/

- main.py – Application entry point.
- config.py – Configuration settings.
- requirements.txt – Required libraries.
- README.md – Project documentation.

**database/**
- connection.py
- student_db.sql

**models/**
- student.py
- course.py
- marks.py
- attendance.py

**dao/**
- student_dao.py
- course_dao.py
- marks_dao.py
- attendance_dao.py

**controllers/**
- student_controller.py
- course_controller.py
- marks_controller.py
- attendance_controller.py

**views/**
- login_view.py
- dashboard.py
- student_view.py
- course_view.py
- marks_view.py
- attendance_view.py

**utils/**
- validation.py
- helper.py

## 6. Database Design

The project uses MySQL as its relational database.

Main database tables:

- students – Stores student personal information.
- courses – Stores course details.
- marks – Stores examination and academic marks.
- attendance – Stores student attendance records.
- departments – Stores department information.

### Database Relationships

- A student can have multiple academic records.
- A course can be associated with multiple students.
- A student can have multiple attendance records.
- Student marks are connected to student and subject/course records.

## 7. CRUD Operations

- Create: Register new students and add course records.
- Read: Display student details and academic records.
- Update: Modify student, course and marks information.
- Delete: Remove selected records.

## 8. Technologies Used

- Python – Main programming language.
- Tkinter – Graphical User Interface.
- MySQL – Database management.
- mysql.connector – Database connectivity.
- SQL – Database queries.
- MVC Architecture – Application structure.
- DAO Layer – Database access management.
- VS Code – Development environment.

## 9. Project Workflow

Admin Login → Dashboard → Student Registration → Course Assignment → Marks Management → Attendance Tracking → Reports Generation.

## 10. Key Features

- Student registration and management.
- Student profile management.
- Course management.
- Academic marks management.
- Attendance tracking.
- Student search and filtering.
- Database connectivity.
- Report generation.

## 11. Project Benefits

- Reduces manual paperwork.
- Maintains organized student records.
- Makes student information easily accessible.
- Simplifies academic record management.
- Helps track attendance and performance.
- Improves administrative efficiency.

## 12. Conclusion

Student Management System provides a structured digital solution for managing student information and academic activities. It combines Python, Tkinter and MySQL to maintain student records, course details, marks and attendance efficiently.
