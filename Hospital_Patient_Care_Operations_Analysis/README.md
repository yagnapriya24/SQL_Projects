# Hospital Patient Care Operations Analysis 🏥📊

A **MySQL-based database and data analytics project** focused on understanding hospital patient-care operations and generating actionable, business-oriented insights using SQL.

The project uses a relational database designed for **CarePlus Hospital**. It manages patient, doctor, room, appointment, and treatment information through interconnected tables and uses SQL queries to analyze patient demand, appointment patterns, treatment performance, doctor workload, room and equipment utilization, and operational challenges.

---

## 📌 Project Overview

Healthcare organizations generate operational data every day. Analyzing this data can help management understand service demand, monitor performance, and identify areas that may need improvement.

In this project, I designed a relational hospital database and used MySQL queries to explore operational questions across five connected tables.

## 🎯 Project Objectives

- Design and implement a relational hospital database using MySQL.
- Create interconnected tables and establish Primary Key (PK) and Foreign Key (FK) relationships.
- Maintain data integrity across related tables.
- Analyze hospital operations using SQL queries.
- Identify patterns and trends in patient care operations.
- Generate insights that can support operational decision-making.

## 🗄️ Database Structure

The database contains **5 interconnected tables**:

| Table | Description |
|---|---|
| `patients` | Patient details, demographics, city, patient type, and registration information. |
| `doctors` | Doctor details, specialty, rating, employment type, and active status. |
| `rooms` | Room type, floor, equipment, capacity, maintenance, and availability information. |
| `appointments` | Patient, doctor, service, priority, cost, and booking-channel details. |
| `treatments` | Appointment, doctor, room, status, attempts, duration, waiting time, and cost details. |

### 🔗 Table Relationships

- **Patients → Appointments:** A patient can have multiple appointments.
- **Doctors → Appointments:** A doctor can handle multiple appointments.
- **Appointments → Treatments:** An appointment can have treatment records.
- **Doctors → Treatments:** A doctor can perform multiple treatments.
- **Rooms → Treatments:** A room can be used for multiple treatments.

## 🔗 Entity Relationship Diagram

The ER diagram represents the database tables and their relationships.

## Entity Relationship Diagram

<img width="1917" height="916" alt="Hospital ER Diagram" src="https://github.com/user-attachments/assets/16284d69-88d1-42a0-8555-5a76fcae351b" />

## 📊 Key Analysis Questions

### 👥 Patient and Appointment Analysis
- What is the total number of patients and appointments?
- What is the total estimated appointment value?
- Which cities have the highest appointment volume?
- Which service types are requested most frequently?
- How are appointments distributed by priority?
- How does appointment volume change over time?
- Which booking channels contribute the most appointments?
- Which patients have the highest appointment counts or cumulative estimated appointment value?

### 🏷️ Patient Type Analysis
- How do General, Corporate, and Insurance patients compare?
- Which patient type has the highest appointment volume?
- What is the estimated appointment value for each patient type?

### 🩺 Treatment Performance Analysis
- What is the average treatment duration?
- What is the average waiting time for different treatment statuses?
- Which treatment statuses occur most frequently?
- Which cities have the highest number of treatments?
- Which cities have problematic treatment outcomes?
- How do treatment outcomes change over time?
- How does appointment priority relate to treatment outcomes?

### 👨‍⚕️ Doctor Analysis
- Which doctors have the highest number of treatments?
- How many completed treatments does each doctor have?
- How does doctor performance vary by treatment outcome?
- What is the average treatment duration for each doctor?

### 🏥 Room and Equipment Analysis
- Which room types are used most frequently?
- Which equipment types are utilized the most?
- What is the treatment volume by room type?
- How do treatment duration and waiting time vary by room type?

### ⚠️ Operational Problem Analysis
- Which appointments required multiple treatment attempts?
- How many appointments required more than one treatment attempt?
- Which treatment statuses indicate operational problems?
- How does waiting time vary by treatment attempt?
- Which cities have the highest number of problematic treatments?

## 🛠️ SQL Concepts Used

This project demonstrates practical use of:

- `SELECT`, `WHERE`, `ORDER BY`
- `GROUP BY` and `HAVING`
- `JOIN` and `LEFT JOIN`
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`
- `COUNT(DISTINCT ...)` and `ROUND()`
- Conditional logic using `CASE`
- `IN` and subqueries
- Date functions and `DATE_FORMAT()`
- Primary Keys and Foreign Keys

## 🔍 Analysis Workflow

```text
Business Question
       ↓
Identify Required Tables
       ↓
Join Related Data
       ↓
Filter and Group Data
       ↓
Apply Aggregate Functions
       ↓
Sort and Compare Results
       ↓
Generate Business Insights
```

## 💡 Key Findings

Based on the analysis completed in this project:

- **Delhi** had the highest appointment volume.
- Appointment demand varied across service types and priority levels.
- Appointment volume showed variation across different months.
- **General patients** had the highest patient and appointment volume.
- **Completed treatments** were the most common treatment outcome.
- Doctor workload and treatment counts varied across doctors.
- Room utilization varied across room types.
- Equipment usage varied across treatment records.
- **500 appointments required multiple treatment attempts**, highlighting an area for further operational investigation.

## 📈 Business Insights and Recommendations

1. **Improve appointment scheduling:** Monitor high-demand cities, services, and time periods to support better scheduling and resource allocation.
2. **Optimize doctor workload:** Use doctor-level treatment counts and performance measures to understand workload differences.
3. **Improve room utilization:** Review room-type and equipment usage to support more effective room allocation.
4. **Monitor operational problems:** Track cancellations, no-shows, rescheduled appointments, and multiple treatment attempts to identify areas needing attention.
5. **Understand patient behavior:** Analyze appointment frequency and estimated appointment value to understand patient demand patterns.
6. **Analyze priority-based outcomes:** Compare appointment priority with treatment outcomes to identify patterns in patient-care operations.

## 🧰 Tools and Technologies

- **Database:** MySQL
- **Query Language:** SQL
- **Methods:** Relational Database Design, SQL-Based Data Analysis

## 📁 Repository Structure

```text
Hospital_Patient_Care_Operations_Analysis/
│
├── README.md
│
├── SQL/
│   └── Hospital_Op_Analytics_SQL_Project.sql
│
├── ER_Diagram/
│   └── Hospital_ER_Diagram.png
│
├── Presentation/
│   └── Hospital Patient Care Operations Analysis.pptx
│
└── Screenshots/
    └── SQL_Query_Results.png
```

> The `Screenshots/` folder is optional. Add query-result screenshots if you want to showcase the analysis visually. Folder and file names above should match the files in your repository.

## ▶️ How to Run the Project

### 1. Install MySQL
Install MySQL Server and MySQL Workbench.

### 2. Open the SQL File
Open `SQL/Hospital_Op_Analytics_SQL_Project.sql` in MySQL Workbench.

### 3. Create and Select the Database
The SQL script creates and uses the database:

```sql
CREATE DATABASE careplus_hospital;
USE careplus_hospital;
```

### 4. Create the Tables
Run the table-creation statements for:

```text
patients
doctors
rooms
appointments
treatments
```

### 5. Load the Data
Execute the data-loading statements included in the SQL project.

### 6. Run the Analysis Queries
Execute the analysis queries to explore patient demand, appointment trends, patient types, treatment performance, doctor workload, room utilization, and operational problems.

## 📚 What I Learned

Through this project, I strengthened my understanding of:

- Relational database design
- Primary Key and Foreign Key relationships
- SQL joins and aggregate functions
- Grouping, filtering, and sorting data
- Subqueries and conditional logic using `CASE`
- Date-based analysis
- Translating business questions into SQL queries
- Converting structured data into meaningful operational insights

## ⚠️ Challenges Faced

- Designing relationships across multiple hospital tables.
- Maintaining data integrity using Primary Keys and Foreign Keys.
- Handling CSV data import and validation.
- Ensuring consistency across related tables.
- Formulating meaningful analytical questions.
- Writing SQL queries to investigate operational questions.

## 🎯 Key Takeaway

This project helped me understand that **SQL is not just about retrieving data**. A well-designed relational database combined with structured analysis can reveal patterns, highlight operational challenges, and support data-driven decision-making.

It was a valuable step in strengthening my SQL and Data Analytics skills.

## 👩‍💻 About Me

**Yagnapriya Pichala**  
Aspiring Data Analyst | Computer Science and Engineering Graduate

Interested in:
- SQL and MySQL
- Python
- Power BI
- Excel
- Data Analytics

- **GitHub:** [yagnapriya24](https://github.com/yagnapriya24)
- **LinkedIn:** [Yagnapriya Pichala](https://www.linkedin.com/in/yagnapriya-pichala/)

---

⭐ If you find this project useful, feel free to explore the SQL queries, database structure, and analysis.

**Thank you for visiting!**
