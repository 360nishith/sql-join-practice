# SQL JOIN Queries Documentation

## Tables
- Employees(emp_id, name, dept_id)  
- Departments(dept_id, dept_name)

---

## INNER JOIN
```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id;


```
## LEFT JOIN
```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id;

```
## RIGHT JOIN
```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employees e
RIGHT JOIN Departments d ON e.dept_id = d.dept_id;
