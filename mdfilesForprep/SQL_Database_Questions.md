# SQL & Database Questions (consolidated from prep folder)

63 unique SQL, database-design and transaction questions pulled from the interview posts and question banks in this folder (SQL sections of Capgemini, Accenture, Infosys, Coforge and other posts). The same question is listed once even if several posts raised it. No answers.

## Joins, Set Operations & Query Types (14)

1. What is an SQL JOIN?
2. What are inner joins and outer joins in SQL?
3. What is the difference between INNER JOIN and LEFT JOIN?
4. What is the difference between LEFT JOIN and RIGHT JOIN?
5. When do you use LEFT JOIN?
6. What is a SELF JOIN and what are its real-world use cases (e.g. manager-employee hierarchy)?
7. What is a subquery?
8. What is the difference between UNION and UNION ALL?
9. What is DDL and what are the DDL commands?
10. What is the difference between DDL and DML?
11. What is the difference between DELETE and TRUNCATE?
12. How do you connect a database with Java (JDBC)?
13. How do you call stored procedures in Spring Boot (JDBC/JPA)?
14. What is the SQL equivalent of Collectors.groupingBy() in Java streams?

## Query-Writing Problems (19)

1. Write a basic SQL query to fetch data from a table.
2. Write a query to fetch employee data where employee.department_id = department.department_id and department_name = 'electronics'.
3. Write a query to find employees with salary greater than 7000.
4. Write a query to find the second-highest salary from the employee table.
5. Write a query to find the third-highest salary from the employee table.
6. Write a query to find the employee with the second-highest salary in Bangalore.
7. Write a query to fetch the top 10 salaries.
8. Write a query to count employees by city and gender.
9. Write an UPDATE query.
10. Write a LEFT JOIN query.
11. Write a query using INNER JOIN between two tables.
12. Given a user table with 50 records, write a query to retrieve 20 records starting from the 5th row (first name and last name only).
13. Write a query to remove duplicate records based on multiple columns.
14. How do you detect duplicate rows in SQL?
15. How do you remove duplicates in SQL?
16. How do you find records in one table that do not have a matching record in another table?
17. How do you handle NULL values and conditional mapping in SQL?
18. How do you map values like A -> Apple, B -> Banana in SQL?
19. How do you find the number of tables and their columns in a SQL database?

## Indexing, Pagination & Query Optimization (11)

1. What is the purpose of a database index?
2. How do indexes work and when can they hurt performance?
3. What role do indexed columns play in WHERE and JOIN clauses?
4. What is an indexing strategy for large tables?
5. How would you optimize a slow SQL query?
6. How do you optimize slow SQL queries from a Java application?
7. Why should SELECT * be avoided in production queries?
8. How do you use EXPLAIN to analyze query performance?
9. How do you analyze slow query logs?
10. How do you identify slow queries in production?
11. What is pagination (LIMIT/OFFSET) and how do you implement pagination at the database level?

## Transactions, ACID, Deadlocks & Connection Pools (7)

1. What are ACID properties?
2. Explain ACID properties with a banking transaction example.
3. What are isolation levels in SQL?
4. How do you manage transactions in a database scenario?
5. How does a database deadlock occur and how do you resolve it?
6. How do you fix a database connection pool issue?
7. How will you handle data consistency?

## Schema Design, Normalization & NoSQL (12)

1. What is normalization?
2. What is the difference between normalization and denormalization, and when would you use each?
3. When would you consider denormalization?
4. What is the difference between SQL and NoSQL, and when would you use each?
5. What are the benefits of NoSQL databases over SQL databases?
6. How would you design a database schema for an e-commerce application?
7. How would you design a database schema for a ride-sharing app?
8. How will you design audit tables?
9. How will you handle schema changes?
10. How will you handle high write traffic?
11. How will you handle millions of inserts per second?
12. How will you design a caching layer in front of a database?
