Display the first name and last name of all employees in uppercase.

Select upper(first_name) "First name", upper(last_name) "Last name" from employees;


Display the first name of all employees in lowercase.

Select lower(first_name) "First name", lower(last_name) "Last name" from employees;


Display the first name and last name using INITCAP (capitalize first letter only).

Select initcap(first_name) "First name", initcap(last_name) "Last name" from employees;



Display the first name and its length.

Select first_name, length(first_name) from employees;


Display the first name and show only the first three characters

Select substr(first_name, 1, 3) from employees;


Display the first name and the position of the letter ‘a’ in it

Select first_name,  instr(first_name, a) from employees;


Display the first name and replace all occurrences of ‘a’ with ‘@’




Display the first name right-padded with * up to 15 characters

Select rapd(first_name, 15, '*') from employees;



Display the first name left-padded with # up to 20 characters

Select lapd(first_name, 20, '#') from employees;



Display the first name and last name concatenated as Full_Name

Select concat(rapd(first_name, length(first_name)+1, ' '), last_name) "Full name" from employees;



Display the employee name, salary, and the rounded salary to the nearest thousand

Select concat(rapd(first_name, length(first_name)+1, ' '), last_name) "Full name", salary, round(salary, 0) from employees;



Display the employee name, salary, and the truncated salary to the nearest hundred

Select concat(rapd(first_name, length(first_name)+1, ' '), last_name) "Full name", salary, trunc(salary, 0) from employees;



Display the employee name and salary raised to power 2.




Display the employee name and salary after adding 500 bonus

Select concat(rapd(first_name, length(first_name)+1, ' '), last_name) "Full name", salary + 500 "Salary" from employees;



Display the employee name, commission_pct, and the total pay


Select concat(rapd(first_name, length(first_name)+1, ' '), last_name) "Full name", salary + commission_pct "Salary" from employees;


Display the employee name and their hire date in the format DD-MON-YYYY

Select 


Display the employee name, hire_date, and next Monday after hire_date
Display the employee name, hire_date, and last day of the hire month
Display the employee name and the number of months worked till today
Display the employee name and the hire year
Display the employee name and hire_date + 30 days using date arithmetic.
Display the employee name, hire_date, and add 6 months to hire_date using ADD_MONTHS.
Display the employee name and the day name (e.g., Monday, Tuesday) of their hire_date