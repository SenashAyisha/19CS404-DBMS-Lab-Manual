# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="877" height="265" alt="641966778-9e474a56-3e88-4816-b2d7-068f1d8040e9" src="https://github.com/user-attachments/assets/1eb8703c-d00b-4f84-9f30-477673efbedc" />

-- 

```
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID;
```

**Output:**

<img width="640" height="543" alt="641967065-ebdeb709-d144-48bf-91cb-1117515680e5" src="https://github.com/user-attachments/assets/c1f1a247-9b47-467a-970f-12c20ab25355" />


**Question 2**
---
What is the total number of appointments scheduled for each day?

Table: Appointments

name type
-- 

```
SELECT DATE(AppointmentDateTime) AS AppointmentDate, COUNT(*) AS TotalAppointments FROM Appointments
GROUP BY DATE(AppointmentDateTime)
ORDER BY AppointmentDate;
```

**Output:**

<img width="721" height="556" alt="641967303-7c613f78-f6ae-40b9-972c-cfd734bc5037" src="https://github.com/user-attachments/assets/e3dcbbc2-d4cf-4463-bb21-0c4ae1cccffd" />


**Question 3**
---
<img width="875" height="245" alt="641967385-3708f7c1-49e9-45cd-8bb9-0aa1e7a93b53" src="https://github.com/user-attachments/assets/ceb7b436-4509-4653-9cd4-6095a9e54d88" />

-- 

```
SELECT Specialty, COUNT(*) AS TotalDoctors FROM Doctors
GROUP BY Specialty
ORDER BY Specialty;
```

**Output:**
<img width="687" height="607" alt="641967486-957f342b-ab8e-4707-9dbf-05d69ff6a6bd" src="https://github.com/user-attachments/assets/9956ec66-7a91-4d7a-ab6d-47557578755c" />


**Question 4**
---
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name type

id INTEGER name TEXT city TEXT email TEXT phone INTEGER
-- 

```
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;

```

**Output:**

<img width="492" height="238" alt="641967730-828e24cc-3566-47bc-b6e0-5cd61d0381c0" src="https://github.com/user-attachments/assets/74c019cc-8b84-40b4-b880-b01b9fb87a97" />


**Question 5**
---
Write a SQL query to find the youngest employee in the company?

Table: employee

name type

id INTEGER name TEXT age INTEGER city TEXT income INTEGER
-- 

```
SELECT name AS Employee_Name, age AS Age FROM employee
WHERE age=(SELECT MIN(age) FROM employee) LIMIT 1;
```

**Output:**

<img width="590" height="237" alt="641967999-0c92abc3-5059-46c5-a43b-8d6c0f200f78" src="https://github.com/user-attachments/assets/e192bcda-9432-4a6e-902a-1af061143500" />


**Question 6**
---
Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no purch_amt ord_date customer_id salesman_id

70001 150.5 2012-10-05 3005 5002

70009 270.65 2012-09-10 3001 5005

70002 65.26 2012-10-05 3002 5001
-- 

```
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

<img width="357" height="252" alt="641968266-029cb74c-16ce-4660-b002-d7e655a307a0" src="https://github.com/user-attachments/assets/f8f69963-e426-4093-87d2-c9a1047c0e12" />


**Question 7**
---
Write a SQL query to find the total number of unique cities in the customer table?

Table: customer

name type

id INTEGER name TEXT city TEXT email TEXT phone INTEGER
-- 

```
SELECT COUNT(DISTINCT city) AS unique_cities
FROM customer;
```

**Output:**

<img width="393" height="247" alt="641968405-6645162a-c27a-4f9b-a10d-260493f8d6a9" src="https://github.com/user-attachments/assets/c3817616-2b86-4903-8e3f-d2bde083466c" />


**Question 8**
---
<img width="806" height="321" alt="641968455-20af72a5-7dd9-416a-8b18-46dfa299cc9c" src="https://github.com/user-attachments/assets/8ca0529d-bb1b-4e29-b2cc-5cc2d91db159" />

-- 

```
SELECT city, SUM(income) AS Income FROM employee
GROUP BY City HAVING SUM(income)>200000;
```

**Output:**

<img width="535" height="457" alt="641968544-efa03965-acb7-4f99-a872-ad70d0e307a8" src="https://github.com/user-attachments/assets/f7e6a04f-5271-4d4d-9d84-d2f0b5c804e4" />

**Question 9**
---
<img width="831" height="286" alt="641968602-c28ab864-d558-43bd-ae5a-6d2f55499fe8" src="https://github.com/user-attachments/assets/84299a5a-38ea-4eed-bd43-fc379de5c33e" />

-- 

```
SELECT (age/5)*5 AS age_group, MIN(salary)
FROM customer1
GROUP BY (age/5)*5
HAVING MIN(salary)<2000;

```

**Output:**

<img width="562" height="277" alt="641968693-a81643f0-1bf8-4f90-97b8-c55c35c949b8" src="https://github.com/user-attachments/assets/4e24f07a-7e24-49fe-9d18-b23f865f14c7" />


**Question 10**
---
<img width="807" height="296" alt="641968750-e33c7e4f-5136-4ae1-97f4-878d107189d5" src="https://github.com/user-attachments/assets/d74b3884-0cbc-4085-a6cf-0722d9e2df45" />

-- 

```
SELECT address, SUM(salary) FROM customer1 GROUP BY address HAVING SUM(salary)>2000;
```

**Output:**

<img width="541" height="420" alt="641968869-f67ae228-a409-4271-9289-4ef1bfa0d793" src="https://github.com/user-attachments/assets/2882a95a-4262-48b2-8925-128b3cd778f3" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
