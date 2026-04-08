# ITDPA2-44 Assignment - Durrah Kamies

## Overview

This assignment consists of two main sections covering database management and programming concepts:

1. **Database Systems** (Oracle DBMS and MongoDB) - 100 Marks
2. **Python Programming Applications** (Data Structures & Graph Theory) - 100 Marks

---

## Section A: Database Systems (100 Marks)

### Deliverable 1: Oracle DBMS - Video Reservation System (50 Marks)

**Scenario:** A local video rental service database system for managing member information, video titles, copies, and rental transactions.

#### Key Components:
- **MEMBER** table: Stores member details (ID, name, address, phone, join_date)
- **TITLE** table: Contains video catalog (ID, name, description, rating, category, release_date)
- **COPY_OF_TITLE** table: Physical copies with availability status
- **RENTAL** table: Rental transactions with dates and member associations
- **RESERVATION** table: Title reservation system

#### Tasks:
1. **Data Definition Language (DDL)**
   - Create 5 tables with primary and foreign key constraints (15 marks)
   - Insert at least 5 records per table (10 marks)

2. **Data Selection and Manipulation**
   - Update movie prices (4 marks)
   - Generate customer rental history reports (4 marks)

3. **Advanced Database Objects**
   - Create views (MemberInfo, MOVIE_VIEW) (8 marks)
   - Create indexes (1 mark)
   - Implement stored procedures for discount calculations (5 marks)

### Deliverable 2: MongoDB - Eduvos Enrolment System (50 Marks)

**Scenario:** Eduvos enrolment database for managing departments, instructors, modules, and students.

#### Key Components:
- **DEPARTMENT** collection: Academic departments
- **INSTRUCTOR** collection: Teaching staff
- **MODULE** collection: Course modules with unique codes
- **STUDENT** collection: Student records with enrollment details

#### Tasks:
1. **Database Design**
   - Entity Relationship Diagram (8 marks)
   - Database and collection creation (8 marks)

2. **CRUD Operations**
   - Insert sample data (15 marks)
   - Query operations (sorting, filtering) (9 marks)
   - Update and delete operations (6 marks)
   - Export collections to JSON (4 marks)

---

## Section B: Python Programming Applications (100 Marks)

### Question 1: ER Visit Scheduler (50 Marks)

**Scenario:** Emergency room patient scheduling system with priority-based consultation management.

#### Requirements:
1. **Patient Class** (5 marks)
   - Store: name, surname, ID number
   - Method to display patient information

2. **Scheduler Class** (15 marks)
   - Add patients to schedule
   - Retrieve next patient (priority-based)
   - Display waiting list
   - Save/load consultations to/from file

3. **Data Structure Implementation** (20 marks)
   - Priority queue for patient scheduling
   - Ensure critical patients (priority 1-5) seen first

4. **Main Menu** (10 marks)
   - User interface with sentinel-controlled loop
   - Access to all application functionalities

### Question 2: Social Media Connections Manager (50 Marks)

**Scenario:** Graph theory implementation for social media network analysis.

#### Requirements:
1. **Connections Manager Class** (39 marks)
   - Add users (nodes)
   - Add connections (edges)
   - View all users and connections
   - Display network graph visualization

2. **Main Menu** (11 marks)
   - User interface with persistent menu
   - Access to all network management features

3. **OOP Implementation**
   - Object-oriented design principles
   - Graph data structure implementation

---

## Project Structure

```
ITDPA ASSIGNMENT/
├── Instructions.txt                    # Main assignment instructions
├── Instructions (itdpa assisgnment).txt  # Python programming section
├── qUESTION1.ipynb                   # ER Visit Scheduler implementation
├── Question2NEW.ipynb               # Social Media Manager implementation
├── consultations.txt                 # Consultation records storage
└── .ipynb_checkpoints/              # Jupyter notebook checkpoints
```

---

## Technologies Used

### Database Systems:
- **Oracle DBMS**: Relational database for video reservation system
- **MongoDB**: NoSQL document database for enrolment system
- **SQL**: Standard Query Language for relational operations
- **NoQL**: MongoDB Query Language for document operations

### Programming:
- **Python 3**: Primary programming language
- **Jupyter Notebooks**: Interactive development environment
- **Object-Oriented Programming (OOP)**: Core programming paradigm
- **Data Structures**: Priority queues, graphs
- **File I/O**: Text file operations for data persistence

---

## Installation & Setup

### Database Setup:
1. Install Oracle Database Express Edition
2. Install MongoDB Community Server
3. Configure database connections and permissions

### Python Environment:
```bash
pip install jupyter notebook matplotlib networkx
```

---

## Usage Instructions

### Database Sections:
1. Execute SQL scripts in Oracle SQL Developer for Deliverable 1
2. Run MongoDB queries in MongoDB Compass or Shell for Deliverable 2

### Python Applications:
1. Open Jupyter notebooks in the ITDPA ASSIGNMENT folder
2. Run cells sequentially for each question
3. Follow menu prompts for interactive testing

---

## Assessment Criteria

- **Functionality**: Correct implementation of all specified features
- **Code Quality**: Clean, well-structured, and documented code
- **Database Design**: Proper normalization and relationship management
- **OOP Principles**: Proper class design and encapsulation
- **Error Handling**: Robust input validation and exception handling
- **Documentation**: Clear comments and README documentation

---

## Submission Requirements

- All database scripts and query results
- Complete Jupyter notebook implementations
- JSON exports of MongoDB collections
- Evidence of testing and validation
- This README file

---

**Student:** Durrah Kamies  
**Course:** ITDPA2-44  
**Assignment:** Database and Programming Applications  
**Date:** 2023
