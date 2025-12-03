Display the average salary for each department.


Select avg(salary), department_id from employees group by department_id;




Find the maximum and minimum salary in each job title.

Select j.job_title, e.job_id, e.salary maximum, e.salary minimum from employees e inner join job j on e.job_id = j.job_id where (e.maximum, e.job_id) in (select max(salary), job_id from employees group by job_id) or (e.minimum, e.job_id) in (select max(salary), job_id from employees group by job_id);


Select job_title, job_id, salary maximum, salary minimum from employees where (maximum, job_id) in (select max(salary), job_id from employees group by job_id) or (minimum, e.job_id) in (select max(salary), job_id from employees group by job_id);



Display the number of employees working in each department.

Select count(*), department_id from employees group by department_id;


Show the total salary expense for each manager.

Select e.employee_id, e.first_name || ' ' || e.last_name "Manager Name", d.sal from employees e, (select sum(salary) sal, manager_id man from employees group by manager_id) d where e.employee_id = d.manager_id;


List the average commission percentage of employees grouped by job_id.

Select avg(commission_pct), job_id from employees group by job_id;


Display departments having more than 5 employees using HAVING.

Select department_id, count(*) from employees group by department_id having count(*) > 5;

Find the total number of employees hired in each year

Select extract(year from hire_date) year, count(*) group by extract(year from hire_date);

Show the department name and the total salary of employees whose total salary is above 50,000.

Select d.department_name, e.first_name || ' ' || e.last_name "Full name", e.salary from employees e inner join departments d on e.department_id = d.department_id where e.salary > 50000;


Find the average salary by job_id, but display only those jobs where the average salary is above 10,000.


Select avg(salary), job_id from employees group by job_id having avg(salary) > 10000;

Display each manager’s ID and the count of employees reporting to them.

Select manager_id, count(*) from employees group by manager_id;


List departments where the maximum salary exceeds 12,000.

Select department_id, salary from employees where salary > (select max(salary), department_id from employees group by department_id having max(salary) > 12000);


Display the job_id having an average salary less than 7,000.

Select job_id, avg(salary) from employees group by job_id having avg(salary) < 7000;


Find departments having more than one distinct job_id.


Select department_id, count(job_id) from employees group by department_id having count(job_id) > 1


Show job titles where the total salary paid is more than 1,00,000.

Select e.job_id, j.title, salary + commission_pct "Total Salary)


Display locations having more than 2 departments 
Display the details of employees who earn more than the average salary of their department.
Find employees whose salary is greater than the average salary of all employees.
Display the department name and average salary of those departments where the average salary is greater than the company-wide average.
List the employees who have the highest salary in their respective departments.
Display the employees whose salary is less than the minimum salary of department 90.