# sql-intern-training-task-5-vishaljain

---

## 🎯 Objective

The objective of this task is to:

* Understand and use **SQL aggregate functions** such as `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
* Learn how to **group data** using the `GROUP BY` clause
* Analyze **age-wise and marks-wise student performance**
* Apply the **HAVING clause** to filter aggregated results
* Understand the difference between **WHERE** and **HAVING**
* Handle **NULL values** in aggregate functions correctly
* Perform **real-world data analysis** using structured queries
* Improve SQL query readability and analytical thinking

---

## 🧰 Tools Used

The following tools were used to complete this task:

* **MySQL Database** – For storing and managing student data
* **XAMPP** – Local server environment
* **phpMyAdmin** – Web-based interface for executing SQL queries
* **SQL (Structured Query Language)** – For querying and analyzing data
* **Web Browser** – To access phpMyAdmin

---

## 🗄️ Database Used

* **Database Name:** `intern_training_db`

This database was created to isolate learning tasks and avoid affecting other databases.

---

## 📋 Database Tables Used

### Table Name: `students`

This table stores basic academic and personal information of students.

| Column Name  | Data Type    | Description                        |
| ------------ | ------------ | ---------------------------------- |
| `id`         | INT          | Unique identifier for each student |
| `name`       | VARCHAR(50)  | Student full name                  |
| `email`      | VARCHAR(100) | Student email address              |
| `age`        | INT          | Student age                        |
| `department` | VARCHAR(50)  | Department name                    |
| `marks`      | INT          | Student marks (0–100)              |

---

## 📝 Notes

* The `marks` column was added later using `ALTER TABLE`
* Aggregate functions were applied mainly on `age` and `marks`
* The `students` table was used for all practice queries
* NULL values were handled carefully during aggregation

---
