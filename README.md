# MySQL-Assignment-2-Querying-Data
MySQL_ Querying Data
use employee; (Already created)
INSERT INTO departments (department_id, department_name) VALUES as given instruction
INSERT INTO locations (location) VALUES as given instruction
INSERT INTO employees (employee_id, employee_name, gender, age, hire_date, designation, department_id, location_id, salary) VALUES as given instruction.
1.	Distinct Values: to retrieve distinct salaries from the Employees table:-
Code: select distinct salary from employees;

2.	2. Alias (AS):aliases for the "age" and "salary" columns as "Employee_Age" and
"Employee_Salary", respectively.
Code: select age as employee_age, salary as employee_salary from employees;

3.	3. Where Clause & Operators: 1) Retrieve employees with a salary greater than ₹50000 and hired before 2016-01-01.
Code: select age as employee_age, salary as employee_salary from employees;
select * from employees where salary > 50000 and hire_date < '2016-01-01';

2) Find the employee whose designation is missing and fill it with "DataScientist".
Code:- select * from employees where designation is null;
update employees set designation = "DataScientist" where designation is null ;

4.	ORDER BY: Find employees sorted by department ID in ascending order and salary in descending order.
Code: select * from employees order by department_id asc, salary desc;
select * from employees order by hire_date asc;

5.	LIMIT: Display the first 5 employees hired in the year 2018.
Code: select * from employees where hire_date like '%2018%' limit 5;

6.	Aggregate Functions: 1) Calculate the sum of all salaries in the Finance department.
Code: select sum(salary) as total_salary from employees where department_id ="7";
2) Find the minimum age among all employees.
Code: select min(age) as lowest_age from employees;

7.	GROUP BY: 1) List the maximum salary for each location.
Code: select location_id, max(salary) as highest_salary from employees group by location_id;
2) Calculate the average salary for each designation containing the word'Analyst'.
Code: select designation, avg(salary) as average_salary from employees where designation like '%Analyst%' group by designation;

8.	HAVING: 1) Find departments with less than 3 employees.
Code: select department_id, count(employee_id) as total_employees from employees group by department_id having count(employee_id) <3;
              2) Find locations with female employees whose average age is below 30.
Code: select l.location, avg(e.age) as Avg_age FROM employees e  inner join locations l ON e.location_id = l.location_id where e.gender = "F" group by l.location having avg(e.age) <30;

9.	Inner Join: List employee names, their designations, and department names where Employees are assigned to a department.
Code: SELECT employees.employee_name,employees.designation,departments.department_name FROM employees  employees INNER JOIN departments departments ON employees.department_id = departments.department_id;

10.	Left Join: List all departments along with the total number of employees in each department, including departments with no employees.
Code:- SELECT d.department_name,count(e.employee_id) as Total_employees FROM departments d 
Left JOIN employees e ON d.department_id = e.department_id group by d.department_name;

11.	Right Join: Display all locations along with the names of employees assigned to each location. If no employees are assigned to a location, display NULL for employee name.
Code:- select l.location, e.employee_name FROM employees e  right join locations l ON e.location_id = l.location_id;
