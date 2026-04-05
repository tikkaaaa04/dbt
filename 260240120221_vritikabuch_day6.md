**--------------------------------------SET-1-------------------------------------**



**1)Create a procedure P1 that inserts numbers from 1 to 10 into table t1 which has only**

**one column named a of int type. Use while loop only.**

delimiter //

create procedure p1()

begin

declare i int default 1;

while i<=10

do

insert  into t1(a) values (i);

set i=i+1;

end while;

end//

delimiter ;



**2) Create a procedure P2 that inserts only even numbers between 1 and 50 into table t2**

**which has only one column named b of int type. Use repeat loop only.**

delimiter //

create procedure p2()

begin

declare i int default 1;

repeat

if i%2=0 then

insert into t2(b) values(i);

end if;

set i= i+1;

until i >=50

end repeat;

end //

delimiter ;



**3) Create a procedure P3 that calculates sum of numbers from 1 to 100 and inserts the**

**final sum as a single row in table t3 which has only one column named c of int type.**

**Use of while loop only.**

delimiter //

create procedure p3()

begin

declare i int default 1;

declare sum int default 0;

while i<=100

do

set sum=sum+i;

set i=i+1;

end while;

insert into t3(c) values(sum);

end //

delimiter ;







**4) Create a procedure P4 that inserts multiplication table of 5 (5 × 1 to 5 × 10) into table**

**t4 which has only one column named d of int type. Use basic loop only.**

delimiter //

create procedure p4()

begin

declare i int default 1;

declare mul int default 1;

basic\_loop: loop

set mul= 5\*i;

set i=i+1;

insert into t4(d) values(mul);

if i>10 then

leave basic\_loop;

end if;

end loop  basic\_loop;

end //

delimiter ;



**5) Create a procedure P5 that inserts numbers from 20 down to 1 into table t5 which**

**has only one column named e of int type. Use repeat loop only.**

delimiter //

create procedure p5()

begin

declare i int default 20;

repeat

insert into t5(e) values(i);

set i= i-1;

until i <=0

end repeat;

end //

delimiter ;





**6) Create a procedure P6 that accepts marks as an input parameter and determines the**

**student’s result. If the marks are greater than or equal to 80, the procedure should**

**display the message 'Distinction'; if the marks are greater than or equal to 60 but less**

**than 80, it should display 'First Class'; if the marks are greater than or equal to 40 but**

**less than 60, it should display 'Pass'; otherwise, it should display 'Fail'.**

delimiter //

create procedure p6(in marks int)

begin

if marks>=80 then

select 'Distinction' as result;

elseif marks>=60 and marks<80 then

select 'First class' as result ;

elseif marks >=40 and marks<60 then

select 'Pass' as result ;

else

select 'Fail' as result;

end if;

end //

delimiter ;



**7) Create a procedure P7 that inserts squares of numbers from 1 to 15 into a table t6**

**which has only one column named g of int type. Use basic loop only.**

delimiter //

create procedure p7()

begin

declare i int default 1;

declare sqr int default 1;

basic\_loop: loop

set sqr= i\*i;

set i=i+1;

insert into t6(g) values(sqr);

if i>15 then

leave basic\_loop;

end if;

end loop  basic\_loop;

end //

delimiter ;





**8) Create a procedure P8 that displays numbers starting from 1. Stop loop when**

**number becomes divisible by 7. Display numbers until that point only. Use basic loop**

**only.**

delimiter //

create procedure p8()

begin

declare i int default 1;

basic\_loop: loop

select i as Numbers;

set i=i+1;

if i%7=0 then

leave basic\_loop;

end if;

end loop  basic\_loop;

end //

delimiter ;



\-------------------------------------SET-2---------------------------------------------------------



**1) Create a stored procedure that accepts an employee number as input and displays**

**all details of that employee.**

delimiter //

create procedure f1(empid int)

begin

select \* from emp

where EMPNO=empid;

end //

delimiter ;



**2) Create a procedure that accepts a department number and displays:**

**a. Total employees in that department**

**b. Average salary**

**c. Highest salary**

**d. Lowest salary**

delimiter //

create procedure f2(dept int)

begin

select count(deptno), avg(sal), max(sal), min(sal)

from emp

where deptno= dept;

end//

delimiter ;





**3) Create a copy of emp table as emp\_sp.**

**Create a stored procedure that:**

**a. Accepts employee number and increment percentage**

**b. Updates the salary accordingly in the emp\_sp table**

**c. Displays old salary and new salary**

create table emp\_sp as select \* from emp;

insert into emp\_sp

select \* from emp;

delimiter //

create procedure f3(in empid int,in inc decimal(5,2))

begin

update emp\_sp

set sal=sal+(sal\*inc/100)

where empno=empid;

select e.sal "old sal",s.sal "new sal" from

emp e join emp\_sp s

on e.empno=s.empno

where e.empno=empid;

end //

delimiter ;





**4) Create a procedure to insert a new employee into emp\_sp table.**

**The procedure should:**

**a. Accept all required employee details as parameters**

**b. Validate that EMPNO does not already exist**

**c. If exists → return a message**

**d. Else → insert record**

delimiter //

create procedure insert\_emp\_sp(

in p\_empno int,

in p\_ename varchar(15),

in p\_job varchar(10),

in p\_mgr int,

in p\_hiredate date,

in p\_sal int,

in p\_comm int,

in p\_deptno int

)

begin

&#x20;   declare cnt int;

&#x20;   select count(\*) into cnt

&#x20;   from emp\_sp

&#x20;   where empno = p\_empno;

&#x20;   if cnt > 0 then

&#x20;       select 'employee already exists' as message;

&#x20;   else

&#x20;       insert into emp\_sp

&#x20;       values(p\_empno, p\_ename, p\_job, p\_mgr, p\_hiredate, p\_sal, p\_comm, p\_deptno);



&#x20;       select 'record inserted successfully' as message;

&#x20;   end if;

end //

delimiter ;



**5) Create a procedure that accepts department number and displays employees who**

**earn more than the average salary of that department.**

delimiter //

create procedure f559(in dept int)

begin

select ename,sal

from emp

where  deptno=dept and sal> (select avg(sal) from emp where

&#x20;            deptno=dept);

end//

delimiter ;



**6) Create a procedure that:**

**a. Accepts department number**

**b. Calculates total salary expense from emp table**

**c. If total expense > 10000 → display “High Expense Department”**

**d. Else → display “Normal Expense Department”**

delimiter //

create procedure dept\_expense(in p\_deptno int)

begin

&#x20;   declare total\_sal int;

&#x20;   select sum(sal) into total\_sal

&#x20;   from emp

&#x20;   where deptno = p\_deptno;

&#x20;   if total\_sal > 10000 then

&#x20;       select 'high expense department' as message;

&#x20;   else

&#x20;       select 'normal expense department' as message;

&#x20;   end if;

end //

delimiter ;



**7) Create a procedure that:**

**a. Accepts employee number**

**b. Based on salary, returns grade:**

**c. SAL >= 3000 → Grade A**

**d. SAL between 2000 and 2999 → Grade B**

**e. SAL < 2000 → Grade C**

delimiter //

create procedure emp\_grade(in p\_empno int)

begin

&#x20;   declare v\_sal int;

&#x20;   select sal into v\_sal

&#x20;   from emp

&#x20;   where empno = p\_empno;

&#x20;   if v\_sal >= 3000 then

&#x20;       select 'grade a' as grade;

&#x20;   elseif v\_sal between 2000 and 2999 then

&#x20;       select 'grade b' as grade;

&#x20;   else

&#x20;       select 'grade c' as grade;

&#x20;   end if;

end //

delimiter ;



**8) Create a procedure that accepts a year and:**

**a. Displays total employees hired in that year**

**b. Displays average salary of those employees**

delimiter //

create procedure hire\_details(in p\_year int)

begin

&#x20;   select

&#x20;   count(\*) as total\_employees,

&#x20;   avg(sal) as avg\_salary

&#x20;   from emp

&#x20;   where year(hiredate) = p\_year;

end //

delimiter ;



**9) Create a copy of Emp table as “Emp\_Copy”. Ensure all records of emp get copied in**

**the new table**

**Create a procedure that will add a new record in Emp\_Copy table as per following**

**specifications:**

**a. Accepts all employee details as IN parameters**

**b. Returns via OUT parameter:**

**c. Status Message should be "Inserted Successfully" if the new empno is unique.**

**And the record should get added in the Emp\_Copy table.**

**d. Else if the empno is duplicate then the message should be "Employee Already**

**Exists" and records should not get added in the Emp\_Copy table.**

create table emp\_copy as

select \* from emp;

delimiter //

create procedure insert\_emp\_copy(

in p\_empno int,

in p\_ename varchar(15),

in p\_job varchar(10),

in p\_mgr int,

in p\_hiredate date,

in p\_sal int,

in p\_comm int,

in p\_deptno int,

out p\_msg varchar(50)

)

begin

&#x20;   declare cnt int;

&#x20;   select count(\*) into cnt

&#x20;   from emp\_copy

&#x20;   where empno = p\_empno;



&#x20;   if cnt > 0 then

&#x20;       set p\_msg = 'employee already exists';

&#x20;   else

&#x20;       insert into emp\_copy

&#x20;       values(p\_empno, p\_ename, p\_job, p\_mgr, p\_hiredate, p\_sal, p\_comm, p\_deptno);

&#x20;       set p\_msg = 'inserted successfully';

&#x20;   end if;

end //

delimiter ;



**10) There are two tables namely Customers\_2026 and Transactions\_2026.**

**Customers\_2026 table structure:**

**No. ColumnName Data Type Constraints**

**1 CustID Numeric Primary Key**

**2 CustName String Cannot be blank**

**3 Cust\_Bill\_Number Numeric Cannot be less than 500**

**4 CustPassport\_No String Can be blank but cannot repeat**

**Transactions\_2026 table structure:**

**No. ColumnName Data Type Constraints**

**1 CustID Numeric Must be taken from Customer\_2026 table \& it**

**is mandatory.**

**2 CusTrID Numeric Primary Key and Auto number**

**3 Amount Numeric Cannot be negative and cannot exceed 100000**

**Create the above two tables by applying all the constraints.**

**There will be a Error\_Log\_table.**

**It’s structure will be as follows:**

**No. ColumnName Data Type**

**1 RecID Numeric (Auto number)**

**2 Error\_date Date**

**3 Error\_Number Numeric**

**4 Error\_Message String**



**Create a Procedure named “Add\_Record” which will take customer id, name, bill no,**

**passport number and amount as the parameters.**

**The procedure should add record in both the tables.**

**In case of any error the error details should go in the table named Error\_Log\_table.**



create table customers\_2026(

custid int primary key,

custname varchar(50) not null,

cust\_bill\_number int check (cust\_bill\_number >= 500),

custpassport\_no varchar(20) unique

);



create table transactions\_2026(

custrid int auto\_increment primary key,

custid int,

amount int check (amount >= 0 and amount <= 100000),

foreign key (custid) references customers\_2026(custid)

);



create table error\_log\_table(

recid int auto\_increment primary key,

error\_date date,

error\_number int,

error\_message varchar(255)

);



delimiter //

create procedure add\_record(

in p\_custid int,

in p\_name varchar(50),

in p\_bill int,

in p\_passport varchar(20),

in p\_amount int

)

begin

&#x20;   declare exit handler for sqlexception

&#x20;   begin

&#x20;       insert into error\_log\_table(error\_date, error\_number, error\_message)

&#x20;       values(curdate(), 1, 'error occurred while inserting record');

&#x20;   end;



&#x20;   insert into customers\_2026

&#x20;   values(p\_custid, p\_name, p\_bill, p\_passport);



&#x20;   insert into transactions\_2026(custid, amount)

&#x20;   values(p\_custid, p\_amount);

end //

delimiter ;

**-----------------------------------------------------------SET 3----------------------------------------------------------------------**



**1. Create a user defined function fn\_annual\_salary(emp\_id INT) that returns the annual**

**salary of an employee by calculating (SAL × 12) + (COMM × 12), treating NULL**

**commission as 0.**

delimiter //

create function fn\_annual\_salary(emp\_id int)

returns int

deterministic

begin

&#x20;   declare annual\_salary int;

&#x20;   select (sal \* 12) + (ifnull(comm, 0) \* 12)

&#x20;   into annual\_salary

&#x20;   from my\_emp

&#x20;   where empno = emp\_id;



&#x20;   return annual\_salary;

end //

delimiter ;



**2. Create a function fn\_experience\_category(emp\_id INT) that calculates total years of**

**experience from HIREDATE till the current date and returns 'Junior' if experience is**

**less than 2 years, 'Mid-Level' if between 2 and 5 years, and 'Senior' if more than 5**

**years.**

delimiter //

create function fn\_experience\_category(emp\_id int)

returns varchar(20)

deterministic

begin

&#x20;   declare exp\_years int;

&#x20;   declare category varchar(20);

&#x20;   select timestampdiff(year, hiredate, curdate())

&#x20;   into exp\_years

&#x20;   from my\_emp

&#x20;   where empno = emp\_id;

&#x20;   if exp\_years < 2 then

&#x20;       set category = 'junior';

&#x20;   elseif exp\_years between 2 and 5 then

&#x20;       set category = 'mid-level';

&#x20;   else

&#x20;       set category = 'senior';

&#x20;   end if;

&#x20;   return category;

end //

delimiter ;



**3. Develop a function fn\_salary\_grade(emp\_id INT) that returns 'Grade C' if SAL is less**

**than 1500, 'Grade B' if salary is between 1500 and 3000, and 'Grade A' if salary is**

**above 3000.**

&#x20;delimiter //

create function fn\_salary\_grade(emp\_id int)

returns varchar(10)

deterministic

begin

&#x20;   declare salary int;

&#x20;   declare grade varchar(10);

&#x20;   select sal into salary

&#x20;   from my\_emp

&#x20;   where empno = emp\_id;

&#x20;   if salary < 1500 then

&#x20;       set grade = 'grade c';

&#x20;   elseif salary between 1500 and 3000 then

&#x20;       set grade = 'grade b';

&#x20;   else

&#x20;       set grade = 'grade a';

&#x20;   end if;

&#x20;   return grade;

end //

delimiter ;



**4. Create a function fn\_team\_size(manager\_id INT) that returns the total number of**

**employees reporting to a given manager based on the MGR column.**

&#x20;delimiter //

create function fn\_team\_size(manager\_id int)

returns int

deterministic

begin

&#x20;   declare team\_count int;

&#x20;   select count(\*)

&#x20;   into team\_count

&#x20;   from my\_emp

&#x20;   where mgr = manager\_id;

&#x20;   return team\_count;

end //

delimiter ;



**5. Create a function fn\_salary\_vs\_dept\_avg(emp\_id INT) that compares an employee’s**

**salary with the average salary of their department and returns 'Above Avg', 'Below**

**Avg', or 'Equal Avg' accordingly.**

delimiter //

create function fn\_salary\_vs\_dept\_avg(emp\_id int)

returns varchar(20)

deterministic

begin

&#x20;   declare emp\_salary int;

&#x20;   declare dept\_avg decimal(10,2);

&#x20;   declare dept\_no int;

&#x20;   declare result varchar(20);

&#x20;   select sal, deptno

&#x20;   into emp\_salary, dept\_no

&#x20;   from my\_emp

&#x20;   where empno = emp\_id;

&#x20;   select avg(sal)

&#x20;   into dept\_avg

&#x20;   from my\_emp

&#x20;   where deptno = dept\_no;

&#x20;   if emp\_salary > dept\_avg then

&#x20;       set result = 'above avg';

&#x20;   elseif emp\_salary < dept\_avg then

&#x20;       set result = 'below avg';

&#x20;   else

&#x20;       set result = 'equal avg';

&#x20;   end if;

&#x20;   return result;

end //

delimiter ;

