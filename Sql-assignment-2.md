Display the first name and last name of all employees in uppercase.

Select upper(first_name) "First name", upper(last_name) "Last name" from employees;

<img width="1006" height="754" alt="image" src="https://github.com/user-attachments/assets/9b151df6-784c-4be5-99c5-862f3d3c378a" />



Display the first name of all employees in lowercase.

Select lower(first_name) "First name", lower(last_name) "Last name" from employees;

<img width="1000" height="653" alt="image" src="https://github.com/user-attachments/assets/4e4e32bd-7622-4ede-a8e8-94925ef21fa4" />



Display the first name and last name using INITCAP (capitalize first letter only).

Select initcap(first_name) "First name", initcap(last_name) "Last name" from employees;


<img width="1073" height="774" alt="image" src="https://github.com/user-attachments/assets/219c38db-eb72-4f87-9cba-957db02e7a12" />



Display the first name and its length.

Select first_name, length(first_name) from employees;

<img width="718" height="519" alt="image" src="https://github.com/user-attachments/assets/88794f54-8d3f-4fa6-90f0-b028bd9ad9c8" />



Display the first name and show only the first three characters

Select substr(first_name, 1, 3) from employees;

<img width="646" height="519" alt="image" src="https://github.com/user-attachments/assets/f43c4dbc-6d45-4832-bf8a-714060d500e8" />



Display the first name and the position of the letter ‘a’ in it

Select first_name,  instr(first_name, 'a') from employees;

<img width="766" height="651" alt="image" src="https://github.com/user-attachments/assets/1025eb3d-6de9-4efa-8e8d-4156dfa37524" />


Display the first name and replace all occurrences of ‘a’ with ‘@’




Display the first name right-padded with * up to 15 characters

Select rpad(first_name, 15, '*') from employees;

<img width="735" height="742" alt="image" src="https://github.com/user-attachments/assets/8f1bd17b-1c28-40db-8656-dda9acb9858c" />



Display the first name left-padded with # up to 20 characters

Select lpad(first_name, 20, '#') from employees;

<img width="684" height="596" alt="image" src="https://github.com/user-attachments/assets/b07ae944-e278-4fd9-a215-8d978e0b3614" />



Display the first name and last name concatenated as Full_Name

Select concat(rpad(first_name, length(first_name)+1, ' '), last_name) "Full name" from employees;

<img width="1138" height="672" alt="image" src="https://github.com/user-attachments/assets/afaf2d05-ee58-40a6-bd93-cc49df393535" />



Display the employee name, salary, and the rounded salary to the nearest thousand

Select concat(rpad(first_name, length(first_name)+1, ' '), last_name) "Full name", salary, round(salary, 0) from employees;

<img width="1296" height="725" alt="image" src="https://github.com/user-attachments/assets/ff7590bf-2f12-4864-a587-a3da96c2b5e2" />



Display the employee name, salary, and the truncated salary to the nearest hundred

Select concat(rpad(first_name, length(first_name)+1, ' '), last_name) "Full name", salary, trunc(salary, 0) from employees;

<img width="1408" height="619" alt="image" src="https://github.com/user-attachments/assets/b01476ad-bab7-44c5-ab41-0419f5602749" />



Display the employee name and salary raised to power 2.




Display the employee name and salary after adding 500 bonus

Select concat(rpad(first_name, length(first_name)+1, ' '), last_name) "Full name", salary + 500 "Salary" from employees;

<img width="1396" height="721" alt="image" src="https://github.com/user-attachments/assets/3d21b483-b235-406b-a1e7-fcda4882c4af" />



Display the employee name, commission_pct, and the total pay


select concat(rpad(first_name, length(first_name)+1, ' '), last_name) "Full name", salary + nvl(commission_pct, 0) "Total Pay" from employees;

<img width="1593" height="666" alt="image" src="https://github.com/user-attachments/assets/88ca3b92-b5a7-48b7-b6ad-1e04abfe6013" />



Display the employee name and their hire date in the format DD-MON-YYYY

select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", to_char(hire_date, 'dd-MON-yyyy') "Date of hire" from employees;

<img width="1594" height="744" alt="image" src="https://github.com/user-attachments/assets/f70df552-34d7-4be8-b711-e2c780db5421" />


Display the employee name, hire_date, and next Monday after hire_date

<img width="684" height="48" alt="image" src="https://github.com/user-attachments/assets/fe9f99ce-cc60-4fea-8b86-cb4b201d94f0" />



 select first_name || ' ' || lastg_name "Full Name", hire_date + (select where extract(day from hire_date) like 'monday'




Display the employee name, hire_date, and last day of the hire month

 select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", hire_date, last_day(hire_date) from employees;


<img width="1437" height="684" alt="image" src="https://github.com/user-attachments/assets/86f29a8b-27f8-488f-9fea-6a600afb57af" />


Display the employee name and the number of months worked till today

  select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", round(((sysdate - hire_date) / 12), 0) from employees;

<img width="1822" height="875" alt="image" src="https://github.com/user-attachments/assets/ddf594eb-1464-47c9-a03d-97c5b4ab2791" />


Display the employee name and the hire year

 select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", extract(year from hire_date) from employees;

<img width="1416" height="822" alt="image" src="https://github.com/user-attachments/assets/cee4dce6-cea8-47b8-bdc3-20d6108f06e3" />


Display the employee name and hire_date + 30 days using date arithmetic.

 select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", hire_date + 30 from employees;

<img width="1465" height="612" alt="image" src="https://github.com/user-attachments/assets/11d6b5a9-e41f-44d4-a21d-df71f55376fd" />


Display the employee name, hire_date, and add 6 months to hire_date using ADD_MONTHS.

 select concat(rpad(first_name, length(first_name)+1), last_name) "Full name", add_months(hire_date, 6) from employees;

<img width="1442" height="670" alt="image" src="https://github.com/user-attachments/assets/6bbd8e89-90f1-47e4-94e8-3edcfd5b7167" />

Display the employee name and the day name (e.g., Monday, Tuesday) of their hire_date

 select first_name || ' ' || last_name "Full Name", to_char(hire_date, 'Day') from employees;

<img width="1116" height="843" alt="image" src="https://github.com/user-attachments/assets/745e121f-abd4-4350-9630-719e7cd0e9c5" />

