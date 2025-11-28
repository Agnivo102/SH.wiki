
select d.department_name, max(e.salary) "Maximum Salary", e.first_name || ' ' || e.last_name "Full Name" from departments d left outer join employees e on d.department_id = e.department_id where salary = (select max(e.salary), d.department_name from employees e inner join departments d on e.department_id = d.department_id group by d.department_name) group by d.department_name, e.first_name || ' ' || e.last_name order by max(salary);


<img width="1910" height="302" alt="image" src="https://github.com/user-attachments/assets/92b15d7b-0532-4b96-af4d-d493a0020b56" />

select t1.department_name, t1.salary , t2.first_name || ' ' || t2.last_nname from (select max(e.salary) "Maximum Salary", d.department_name "Department" from employees e inner join departments d on e.department_id = d.department_id group by d.department_name order by max(salary) ) t1 inner join employees t2 on t1.department_id = t2.department_id order by t1."Maximum Salary";


<img width="1899" height="237" alt="image" src="https://github.com/user-attachments/assets/a3fb2398-4590-465d-a700-ddbfead48b16" />
