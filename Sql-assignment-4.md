Display the average salary for each department.


Select avg(salary), department_id from employees group by department_id;




Find the maximum and minimum salary in each job title.

Select j.job_title, e.job_id, e.salary maximum, e.salary minimum from employees e inner join job j on e.job_id = j.job_id where (e.maximum, e.job_id) in (select max(salary), job_id from employees group by job_id) or (e.minimum, e.job_id) in (select max(salary), job_id from employees group by job_id);


Select job_title, job_id, salary maximum, salary minimum from employees where (maximum, job_id) in (select max(salary), job_id from employees group by job_id) or (minimum, e.job_id) in (select max(salary), job_id from employees group by job_id);



Display the number of employees working in each department.
Show the total salary expense for each manager.
List the average commission percentage of employees grouped by job_id.
Display departments having more than 5 employees using HAVING.
Find the total number of employees hired in each year
Show the department name and the total salary of employees whose total salary is above 50,000.
Find the average salary by job_id, but display only those jobs where the average salary is above 10,000.
Display each manager’s ID and the count of employees reporting to them.
List departments where the maximum salary exceeds 12,000.
Display the job_id having an average salary less than 7,000.
Find departments having more than one distinct job_id.
Show job titles where the total salary paid is more than 1,00,000.
Display locations having more than 2 departments 
Display the details of employees who earn more than the average salary of their department.
Find employees whose salary is greater than the average salary of all employees.
Display the department name and average salary of those departments where the average salary is greater than the company-wide average.
List the employees who have the highest salary in their respective departments.
Display the employees whose salary is less than the minimum salary of department 90.