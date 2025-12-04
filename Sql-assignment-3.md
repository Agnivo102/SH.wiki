Display the average salary for each department.


Select avg(salary), department_id from employees group by department_id;

<img width="848" height="511" alt="image" src="https://github.com/user-attachments/assets/7498da4a-c6ce-45bf-82e7-ded799a1e056" />



Find the maximum and minimum salary in each job title.

select job_id, max(salary) maximum, min(salary) minimum from employees group by job_id;


<img width="1045" height="591" alt="image" src="https://github.com/user-attachments/assets/1ff841dc-3526-4320-b370-5813519ee21a" />




Display the number of employees working in each department.

Select count(*), department_id from employees group by department_id;

<img width="864" height="449" alt="image" src="https://github.com/user-attachments/assets/4b005317-c2f6-4daf-b325-c35403e0a394" />



Show the total salary expense for each manager.

Select e.employee_id, e.first_name || ' ' || e.last_name "Manager Name", d.sal "Salary Expense" from employees e, (select sum(salary) sal, manager_id from employees group by manager_id) d where e.employee_id = d.manager_id;


<img width="1896" height="593" alt="image" src="https://github.com/user-attachments/assets/dc790c90-5662-4aac-bf3c-bb88377c60b7" />



List the average commission percentage of employees grouped by job_id.

Select avg(commission_pct), job_id from employees group by job_id;


<img width="851" height="591" alt="image" src="https://github.com/user-attachments/assets/74940998-4df2-47b7-9db9-cca39a0ff3eb" />



Display departments having more than 5 employees using HAVING.

Select department_id, count(*) from employees group by department_id having count(*) > 5;

<img width="1080" height="188" alt="image" src="https://github.com/user-attachments/assets/f45e36ae-d518-4752-aa48-a351d56110c1" />



Find the total number of employees hired in each year

Select extract(year from hire_date) year, count(*) from employees group by extract(year from hire_date);


<img width="1216" height="318" alt="image" src="https://github.com/user-attachments/assets/15b2b1ed-217d-4cdd-ba07-dfb71b62f986" />



Show the department name and the total salary of employees whose total salary is above 50,000.

Select d.department_name, sum(e.salary) from employees e inner join departments d on e.department_id = d.department_id  where e.salary > 50000 group by d.department_name;


<img width="1870" height="219" alt="image" src="https://github.com/user-attachments/assets/d706a910-5e51-475d-aee1-07714c7ed164" />



Find the average salary by job_id, but display only those jobs where the average salary is above 10,000.


Select avg(salary), job_id from employees group by job_id having avg(salary) > 10000;

<img width="1020" height="293" alt="image" src="https://github.com/user-attachments/assets/dfadc7f6-d953-4f62-99c2-0bce6a968d3d" />



Display each manager’s ID and the count of employees reporting to them.

Select manager_id, count(*) from employees group by manager_id;


<img width="825" height="593" alt="image" src="https://github.com/user-attachments/assets/493adf47-1e6c-4c24-9b1d-76ad0e8946ab" />



List departments where the maximum salary exceeds 12,000.

select max(salary), department_id from employees group by department_id having max(salary) > 12000;


<img width="1182" height="225" alt="image" src="https://github.com/user-attachments/assets/f05dda26-f85f-41b0-bbe5-3b281bcb2f1a" />



Display the job_id having an average salary less than 7,000.

Select job_id, avg(salary) from employees group by job_id having avg(salary) < 7000;


<img width="1027" height="282" alt="image" src="https://github.com/user-attachments/assets/d65c56af-d79a-4f6a-91ca-ed89526cc3d4" />



Find departments having more than one distinct job_id.


Select department_id, count(distinct(job_id)) from employees group by department_id having count(distinct(job_id)) > 1;


<img width="1357" height="291" alt="image" src="https://github.com/user-attachments/assets/73f888d4-de9d-418f-8db1-5f2b4b73709a" />




Show job titles where the total salary paid is more than 1,00,000.

Select job_id, sum(salary) from employees group by job_id having sum(salary) > 100000;

<img width="1046" height="158" alt="image" src="https://github.com/user-attachments/assets/b94d994f-3b56-4fa9-aa1d-b3c385f801b1" />



Display locations having more than 2 departments 


 select l.location_id, l.street_address, l.postal_code, count(d.department_id) from locations l inner join departments d on d.location_id = l.location_id group by l.location_id, l.street_address, l.postal_code having count(d.department_id) > 2


<img width="825" height="252" alt="image" src="https://github.com/user-attachments/assets/816d911d-34d0-40e4-8114-41f1b12476e2" />



Display the details of employees who earn more than the average salary of their department.

select e.employee_id, e.first_name || ' ' || e.last_name "Full Name", e.salary from employees e, (select avg(salary) sal, department_id dept from employees group by department_id) d where e.salary > d.sal and e.department_id = d.dept;

<img width="829" height="681" alt="image" src="https://github.com/user-attachments/assets/e420ea3e-448c-4fc8-af66-4b3a55d156ba" />



Find employees whose salary is greater than the average salary of all employees.

select employee_id, first_name || ' ' || last_name "Full Name", salary from employees where salary > (select avg(salary) from employees);


<img width="868" height="648" alt="image" src="https://github.com/user-attachments/assets/8829fdd4-ab45-4e34-b976-3048db5facf0" />



Display the department name and average salary of those departments where the average salary is greater than the company-wide average.

select d.department_name, avg(e.salary) from departments d inner join employees e on d.department_id = e.department_id group by d.department_name having avg(e.salary) > (select avg(salary) from employees);

<img width="1896" height="305" alt="image" src="https://github.com/user-attachments/assets/34240e60-d375-4218-8401-81e88fa1d19f" />


List the employees who have the highest salary in their respective departments.

select e.department_id, e.employee_id, e.first_name || ' ' || e.last_name "Full Name", e.salary from employees e, (select max(salary) sal, department_id dept from employees group by department_id) d where e.department_id = d.dept and e.salary = d.sal;

<img width="1896" height="385" alt="image" src="https://github.com/user-attachments/assets/8f5477cf-0631-4b1d-9a4a-157fd6575b71" />


Display the employees whose salary is less than the minimum salary of department 90.

select employee_id, first_name || ' ' || last_name "Full Name", salary from employees where salary < (select min(salary) from employees where department_id = 90);


<img width="1790" height="804" alt="image" src="https://github.com/user-attachments/assets/8abe40a0-18d2-413f-a156-ea58f5f8da62" />



