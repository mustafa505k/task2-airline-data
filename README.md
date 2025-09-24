# task2-airline-data
This repository contains the solution for Task 2 of my SQL Developer Internship.  It includes the database schema design, table creation scripts, table data and table Update for an Airline Management System (airlinedb).

# Airline Database (airlinedb)

This repository contains the **structure and sample data** of a simple Airline Database (`airlinedb`) created using MySQL. It includes two tables: **Airline** and **Flight**.

## Sample Data

### Airline Table
| Airline_ID | Airline_Name | Country  |
|------------|--------------|---------|
| 1          | Indigo       | India   |
| 2          | Emirates     | UAE     |
| 3          | Air India    | India   |

### Flight Table
| Flight_ID | Airline_ID | Flight_Number | Source     | Destination | Departure_Time     | Arrival_Time       |
|-----------|------------|---------------|-----------|------------|------------------|------------------|
| 1         | 1          | IND101        | Delhi     | Mumbai     | 2025-09-25 08:00 | 2025-09-25 10:00 |
| 2         | 2          | EMR202        | Dubai     | London     | 2025-09-25 14:00 | 2025-09-25 18:00 |
| 3         | 3          | AI303         | Mumbai    | Delhi      | 2025-09-25 09:00 | 2025-09-25 11:00 |

> ⚠️ Note: This repository contains **sample data only for demonstration purposes**. You can modify or extend it as needed.


## Interview Questions:

01. Difference between NULL and 0?
-NULL means no value at all, an empty space. It's not a number. 0 is a specific numerical value. Think of NULL as an unknown or missing value, while 0 is a known, explicit value, like a score of zero on a test.

02. What is a default constraint?
-A default constraint automatically inserts a default value into a column if no other value is specified when a new row is created. For example, you could set a default value of 'USA' for a 'country' column.

03. How does IS NULL work?
-IS NULL is used in a WHERE clause to check for rows where a specific column has a NULL value. You can't use = to check for NULL because NULL isn't a value you can compare. You must use IS NULL or IS NOT NULL.

04. How do you insert multiple rows?
-You can insert multiple rows at once using a single INSERT statement. You provide a list of values for each row, separated by a comma.

05. Can we insert partial values?
-Yes, you can insert partial values into a table. You do this by specifying the column names you are providing values for in the INSERT statement. Any columns not listed will either be assigned their default value or be set to NULL.

06. How do you check if a NULL field is empty?
-A NULL field is, by definition, empty. You check for it using IS NULL.

07. How do you rollback a deletion?
-You can rollback a deletion if you are working within a transaction. After performing the DELETE operation, you can use the ROLLBACK command to undo the changes, as long as you have not yet used the COMMIT command.

08. How do you select some specific columns only?
-You can select specific columns by listing their names after the SELECT keyword, separated by commas. For example: SELECT first_name, last_name, email FROM employees;

09. How to insert values using SELECT?
-You can use INSERT INTO ... SELECT to copy data from one table to another. The SELECT statement pulls the data, and the INSERT statement places it into the new table. This is useful for migrating data or creating backups.

10. What's ON DELETE CASCADE?
-ON DELETE CASCADE is a rule applied to a foreign key. When you delete a row from the parent table, all corresponding rows in the child table that reference the deleted row are also automatically deleted. This ensures data consistency.
