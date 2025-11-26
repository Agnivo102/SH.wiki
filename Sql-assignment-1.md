Select all columns from the EMPLOYEES table. •

Select * from employees;

<img width="1903" height="971" alt="image" src="https://github.com/user-attachments/assets/a712acff-2e45-41df-8ae4-8a22347f3ed9" />



 Retrieve the first and last names of all employees. 

Select first_name, last_name from employees;

<img width="778" height="444" alt="image" src="https://github.com/user-attachments/assets/6efb23ad-6763-4222-9f58-e72c80375912" />



• Show all employees whose salary greater then 4000 or less then 14000. 

Select * from employees where salary between 4000 and 14000;


<img width="1881" height="954" alt="image" src="https://github.com/user-attachments/assets/0b084ff7-e71f-47f1-a1a1-7f0a3138cfb6" />



• List employees whose salary is greater than 5000.


Select * from employees where salary > 5000;

<img width="1849" height="744" alt="image" src="https://github.com/user-attachments/assets/44922032-3afb-4cfb-9d10-4f97cf2396af" />



 • Find employees who work in department 90. 

Select * from employees where department_id = 90;

<img width="1803" height="204" alt="image" src="https://github.com/user-attachments/assets/39bdae02-0fbb-4873-b1fb-7fc172430d3a" />



• Display employees whose job_id is 'MAN'. 


Select * from employees where job_id like 'MAN';


<img width="1813" height="421" alt="image" src="https://github.com/user-attachments/assets/eb1d0db8-362f-4552-ab51-624b2efdf0f5" />



• List employees without department .

Select * from employees where department_id is null;


<img width="1793" height="156" alt="image" src="https://github.com/user-attachments/assets/8723f14f-665b-456e-a065-7ab3059ebf61" />


 • Show employees with a commission percentage. 

Select * from employees where commission_pct is not null;


<img width="1809" height="851" alt="image" src="https://github.com/user-attachments/assets/abbf69a0-77c4-4bcc-ba85-c6aa25046507" />




• Get employees without a manager. •

Select * from employees where manager_id is null;

<img width="1807" height="129" alt="image" src="https://github.com/user-attachments/assets/efb45e94-b15f-42ba-8de2-53ee6d897d9f" />



 Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.


Select first_name || ' ' || last_name "Full name", salary, salary * 0.1 "PF", salary * 0.12 "HRA", salary + (salary * 0.12) - (salary *0.1) "Total Salary" from employees;

<img width="1895" height="643" alt="image" src="https://github.com/user-attachments/assets/48ff1cd9-926f-458c-9544-db70cc4f278e" />


 • Select the employees whose last name start with ‘L’. 

Select * from employees where last_name like 'L%';


<img width="1796" height="213" alt="image" src="https://github.com/user-attachments/assets/f4d2ca64-71d0-483e-838a-582500b87c0d" />



• Select job IDs from employees table. 

Select job_id from employees;




• Find the employees in department 50. 

Select * from employees where department_id = 50;

<img width="1836" height="916" alt="image" src="https://github.com/user-attachments/assets/c27e2b3b-f503-496a-a954-9b7867af843a" />



• List employees with first names starting with 'A'. 

Select * from employees where first_name like 'A%';

<img width="1812" height="336" alt="image" src="https://github.com/user-attachments/assets/52fe13be-33da-4d2f-a973-93e01a31838a" />



• Find employees whose names contain the letter 'e'. 

Select * from employees where last_name like '%e%' or first_name like '%e%';

<img width="1832" height="932" alt="image" src="https://github.com/user-attachments/assets/d704a4d6-85d2-4e9e-98a4-e82ec2ed1e15" />



• Display employees having First Name start with ‘P’ and working in department 80.


Select * from employees where first_name like 'P%' AND department_id = 80;

<img width="1792" height="174" alt="image" src="https://github.com/user-attachments/assets/b85891a9-e458-457a-bc87-173f473ce192" />



 • Show the full name (first + last name) of each employee. 

Select first_name || ' ' || last_name "Full name" from employees;

<img width="850" height="878" alt="image" src="https://github.com/user-attachments/assets/2e8a5a6e-2ec1-4ef5-a588-31dad4e68644" />



• List employees where the salary is between 3000 and 6000.

Select * from employees where salary between 3000 and 6000;

<img width="1803" height="697" alt="image" src="https://github.com/user-attachments/assets/9071220e-f03d-409e-ae42-53284b3b0ece" />



 • Show the employee’s first name who receive a commission.

Select first_name from employees where commission_pct is not null;


<img width="844" height="850" alt="image" src="https://github.com/user-attachments/assets/4f820fb2-32b3-4ee5-b367-e354bc603a05" />



 • List employees who don’t receive a commission.

Select * from employees where commission_pct is null;

<img width="1805" height="761" alt="image" src="https://github.com/user-attachments/assets/8f96960e-377a-4bd2-829c-b973b1c6289b" />


