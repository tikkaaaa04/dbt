**----------------------------------------------------SET-1------------------------------------------------------**



**1) Create a trigger on MyEmp2 table which will transfer the deleted records from myEmp2 table into another table Backup\_MyEmp2.**

**Note  Backup\_MyEmp2 table’s structure should be same as that of MyEmp2 table**

drop table If Exists my\_emp2;

create table my\_emp2 (

empno int primary key,

ename varchar(15),

job varchar(20),

mgr int,

hiredate date,

sal int,

comm int,

deptno int

);

drop table if Exists backup\_myemp2;

create table backup\_myemp2(

empno int primary key,

ename varchar(15),

job varchar(20),

mgr int,

hiredate date,

sal int,

comm int,

deptno int

);

drop trigger if Exists after\_employee\_delete;



delimiter //

create trigger after\_employee\_delete

after delete on my\_emp2

for each row

begin

insert into backup\_myemp2(empno,ename,job,mgr,hiredate,sal,comm,deptno) values (old.empno,old.ename,old.job,old.mgr,old.hiredate,old.sal,old.comm,old.deptno);

end;

//

delimiter ;



select \* from my\_emp2;

select \* from backup\_myemp2;

delete from my\_emp2 where empno=101;



**2) Create a trigger on MyEmp2 table which will add newly inserted record’s empno, ename, and salary into another table New\_Joinees.**

**Note  New\_joinees table should have columns Record number(auto number), empno, ename \& salary.**

drop table If Exists myemp2;

create table myemp2 (

empno int primary key,

ename varchar(15),

job varchar(20),

mgr int,

hiredate date,

sal int,

comm int,

deptno int

);

drop table if Exists new\_joinees;

create table new\_joinees(

record\_number int  auto\_increment primary key ,

empno int,

ename varchar(15),

job varchar(20),

mgr int,

hiredate date,

sal int,

comm int,

deptno int

);

drop trigger if Exists after\_employee\_insert;



delimiter //

create trigger after\_employee\_insert

after insert on myemp2

for each row

begin

insert into new\_joinees(empno,ename,job,mgr,hiredate,sal,comm,deptno) values (new.empno,new.ename,new.job,new.mgr,new.hiredate,new.sal,new.comm,new.deptno);

end;

//

delimiter ;





**3) Create a trigger on MyEmp2 table which will add the old salary, new salary and empno in a table named Salary\_Changes, whenever in MyEmp2 table salary gets updated.**

**Note  Salary\_Changes table should have columns Record number(auto number), empno, old salary and new salary.**

drop table If Exists myemp2;

create table myemp2 (

empno int primary key,

ename varchar(15),

job varchar(20),

mgr int,

hiredate date,

sal int,

comm int,

deptno int

);

drop table if Exists salary\_changes;

create table salary\_changes(

record\_number int  auto\_increment primary key ,

empno int,

osal int,

nsal int

);

drop trigger if Exists after\_employee\_update;



delimiter //

create trigger after\_employee\_update

after update on myemp2

for each row

begin

insert into salary\_changes(empno,osal,nsal) values (new.empno,old.sal,new.sal);

end;

//

delimiter ;





**4) Create a table MyEmp3 which will be copy of MyEmp2 along with all its records.**

**Create table MyEmp3\_Summary which will have columns Deptno, Total Salary, Max Salay, Min Salay and Average Salary. Whenever a record is added in the MyEmp3 then the table MyEmp3\_Summary should get refreshed.**

create table myemp3 as select \* from myemp2;

drop table if exists myemp3\_summary;

create table myemp3\_summary(

deptno int primary key,

total\_salary int,

max\_salary int,

min\_salary int,

avg\_salary decimal(10,2)

);

insert into myemp3\_summary(deptno, total\_salary, max\_salary, min\_salary, avg\_salary)

select deptno, sum(sal), max(sal), min(sal), avg(sal)

from myemp3

group by deptno;

drop trigger if exists after\_myemp3\_insert;

delimiter //

create trigger after\_myemp3\_insert

after insert on myemp3

for each row

begin

if exists (select 1 from myemp3\_summary where deptno = new.deptno) then

update myemp3\_summary

set

total\_salary = (select sum(sal) from myemp3 where deptno = new.deptno),

max\_salary = (select max(sal) from myemp3 where deptno = new.deptno),

min\_salary = (select min(sal) from myemp3 where deptno = new.deptno),

avg\_salary = (select avg(sal) from myemp3 where deptno = new.deptno)

where deptno = new.deptno;

else

insert into myemp3\_summary(deptno, total\_salary, max\_salary, min\_salary, avg\_salary)

values(new.deptno, new.sal, new.sal, new.sal, new.sal);

end if;

end;

//

delimiter ;



**5) Create a table MyEmp4 which will be copy of MyEmp2 along with all its records.**

**Create a table Employees\_Total\_Salary which will have empno and total salary as the two columns.**

**Whenever the salary gets updated from MyEmp4 table then the updated salary + commission should get added in the Employees\_Total\_Salary table. For employees who do not have any commission consider it as 10% of salary.**



create table myemp4 as select \* from myemp2;

drop table if exists employees\_total\_salary;

create table employees\_total\_salary(

empno int primary key,

total\_salary decimal(10,2)

);

drop trigger if exists after\_myemp4\_update;

delimiter //

create trigger after\_myemp4\_update

after update on myemp4

for each row

begin

if new.comm is not null then

insert into employees\_total\_salary(empno, total\_salary)

values(new.empno, new.sal + new.comm)

on duplicate key update total\_salary = new.sal + new.comm;

else

insert into employees\_total\_salary(empno, total\_salary)

values(new.empno, new.sal + (new.sal \* 0.10))

on duplicate key update total\_salary = new.sal + (new.sal \* 0.10);

end if;

end;

//

delimiter ;





\--------------------------------------------------SET-2--------------------------------------------------------



**1)Create a procedure PC1 that uses a cursor to display employee name and salary for all employees.**

drop procedure if exists pc1;

delimiter //

create procedure pc1()

begin

declare v\_ename varchar(15);

declare v\_sal int;

declare done int default 0;

declare cur cursor for

select ename, sal from myemp2;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename, v\_sal;

if done = 1 then

leave loop1;

end if;

select v\_ename as ename, v\_sal as salary;

end loop;

close cur;

end;

//

delimiter ;

call pc1();



**2)Create a procedure PC2 that uses a cursor to calculate the total salary of all employees and display the final total.**

drop procedure if exists pc2;

delimiter //

create procedure pc2()

begin

declare v\_sal int;

declare v\_total int default 0;

declare done int default 0;

declare cur cursor for select sal from myemp2;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_sal;

if done = 1 then leave loop1; end if;

set v\_total = v\_total + v\_sal;

end loop;

close cur;

select v\_total as total\_salary;

end;

//

delimiter ;

call pc2();



**3)Create a procedure PC3 that prints only employees whose salary is greater than 3000 using a cursor.**

drop procedure if exists pc3;

delimiter //

create procedure pc3()

begin

declare v\_ename varchar(15);

declare v\_sal int;

declare done int default 0;

declare cur cursor for select ename, sal from myemp2 where sal > 3000;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename, v\_sal;

if done = 1 then leave loop1; end if;

select v\_ename as ename, v\_sal as salary;

end loop;

close cur;

end;

//

delimiter ;

call pc3();



**4)Create a procedure PC4 hat uses a cursor to count how many employees are working in department 10.**

drop procedure if exists pc4;

delimiter //

create procedure pc4()

begin

declare v\_count int default 0;

declare v\_deptno int;

declare done int default 0;

declare cur cursor for select deptno from myemp2;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_deptno;

if done = 1 then leave loop1; end if;

if v\_deptno = 10 then

set v\_count = v\_count + 1;

end if;

end loop;

close cur;

select v\_count as employees\_in\_dept10;

end;

//

delimiter ;

call pc4();



**5)Create a procedure PC5 that uses a cursor to display employees in descending order of salary.**

drop procedure if exists pc5;

delimiter //

create procedure pc5()

begin

declare v\_ename varchar(15);

declare v\_sal int;

declare done int default 0;

declare cur cursor for select ename, sal from myemp2 order by sal desc;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename, v\_sal;

if done = 1 then leave loop1; end if;

select v\_ename as ename, v\_sal as salary;

end loop;

close cur;

end;

//

delimiter ;

call pc5();



**6)Create a procedure PC6 that uses a cursor to print employee name and department number for employees who do not receive commission.**

drop procedure if exists pc6;

delimiter //

create procedure pc6()

begin

declare v\_ename varchar(15);

declare v\_deptno int;

declare done int default 0;

declare cur cursor for select ename, deptno from myemp2 where comm is null;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename, v\_deptno;

if done = 1 then leave loop1; end if;

select v\_ename as ename, v\_deptno as deptno;

end loop;

close cur;

end;

//

delimiter ;

call pc6();



**7)Create a procedure PC7 that uses a cursor to display only the first 5 employees, based on the order in which they were entered in the table.**

drop procedure if exists pc7;

delimiter //

create procedure pc7()

begin

declare v\_ename varchar(15);

declare v\_count int default 0;

declare done int default 0;

declare cur cursor for select ename from myemp2;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename;

if done = 1 then leave loop1; end if;

set v\_count = v\_count + 1;

if v\_count > 5 then leave loop1; end if;

select v\_ename as ename;

end loop;

close cur;

end;

//

delimiter ;

call pc7();



**8)Create a procedure PC8 that uses a cursor to print employee names along with experience in years from HIREDATE till today.**

drop procedure if exists pc8;

delimiter //

create procedure pc8()

begin

declare v\_ename varchar(15);

declare v\_hiredate date;

declare v\_exp int;

declare done int default 0;

declare cur cursor for select ename, hiredate from myemp2;

declare continue handler for not found set done = 1;

open cur;

loop1: loop

fetch cur into v\_ename, v\_hiredate;

if done = 1 then leave loop1; end if;

set v\_exp = timestampdiff(year, v\_hiredate, curdate());

select v\_ename as ename, v\_exp as experience\_years;

end loop;

close cur;

end;

//

delimiter ;

call pc8();



