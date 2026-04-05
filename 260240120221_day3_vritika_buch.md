**1. Display the average, lowest, highest and difference in lowest and highest salaries**

**for each department number.**

select deptno,

avg(sal),min(sal),max(sal),max(sal)-min(sal) difference

from emp

group by deptno;



**2. Display the number of employees within each job.**

select job, count(\*) as 'total employees'

from emp

group by job;



**3. Display the lowest salaries job-wise within each department number.**

select job,deptno,min(sal)

from emp

group by job,deptno;

**4. Display only those jobs where the minimum salary is greater than or equal to**

**3000.**

select job,min(sal)

from emp

group by job

having min(sal)>=3000;



**5. Display the records sorted as per the job. Make sure that within each job the**

**records are sorted as per the highest to lowest salaries.**

select \*

from emp

order by job, sal desc;



**6. Display Deptno, total of that salary and Grade. Grade should be A if the total is**

**greater than 10000, else it should be B. Sort the summary output as per the**

**highest to lowest Grade.**

select deptno, sum(sal) as "total",

case

when sum(sal)>10000 then 'A'

else

'B'

end as "grade"

from emp

group by deptno

order by total desc;

 

**7. Calculate and display only the average salaries paid to all those employees where**

**the employee name starts with A and name starts with S.**

select avg(sal) from emp

where ename like 'A%' or 'S%';



**8. Product exactly same output as shown below:**

select concat("The total of job type ",job," is ",sum(sal)) "Job Wise Total Salaries"

from emp

where job <> "president"

group by job

order by job;



**9. Display Mgr code and number of sub ordinates reporting to them for only those**

**managers who have at least 3 sub ordinates.**

select mgr,count(empno)

from emp

group by mgr

having count(empno)>=3;



**10. Produce exactly same output as shown below:**

select deptno "Deptno", sum(sal) "Total Salary",0.1\*sum(sal) "Tax:10% of Total",0.9\*sum(sal) "Net Total:Deducting Tax"

from emp

group by deptno

order by deptno;



\-------------------------------------------------------------------------------------------



**The below 10 questions are based on the Products2 table:**



**11. Display the Highest sales for each product within a country for each continent.**

select continent,country,pname,max(sales) "Highest sales"

from products2

group by pname,country,continent;



**12. Display the average sales for each product region-type wise within each area for**

**each country.**

select country,area,region\_type, pname, avg(sales)

from products2

group by pname, region\_type, area, country;



**13. Display the country-wise number of products for each product**

select country,pname,count(pname)

from products2

group by country,pname;



**14. Display the Country wise total of sales for each Continent. The summary records**

**should be shown as per highest to lowest sequence of totals. But in the final**

**display only first 2 records should be shown.**

select continent,country,sum(sales)

from products2

group by country,continent

order by sum(sales) desc

limit 2;





**15. Display the exact following report:**

select concat(continent,"-",country,"-",area,"-",region\_type)as "Geography", sum(sales) as "Total Sales"

from products2

group by continent, country, area, region\_type;



**16. Display the product name wise total sales excluding records of Rural region of**

**North area.**

select pname,sum(sales)

from products2

where area <> "North" and region\_type <> "Rural"

group by pname;



**17. Display country wise average sales excluding country India**

select country, avg(sales)

from products2

where country <> "India"

group by country;



**18. Display product name wise total sales for all the transactions done from**

**transaction id 23 onwards.**

select pname,sum(sales)

from products2

where trans\_id>=23

group by pname;



**19. Display Country wise count of transactions done.**

select country, count(trans\_id)

from products2

group by country;



**20. Display Country wise average sales done of Samsung only.**

select country,pname,avg(sales)

from products2

where pname="Samsung"

group by country;



**The below 2 questions are based on the India table:**



**21. Display product name wise count of records from India table.**

select pname, count(pname)

from india

group by pname;



**22. Display product name wise total of quantity for the transactions having quantity**

**above 1.**

select pname,sum(qty)

from india

where qty>1

group by pname;



**The below 3 questions are based on the Code\_Data table:**



**23. Display the total amount as per code which will be grouped by 3rd, 4th, 5th and 6th**

**characters of code column’s values.**

select substr(code,3,4), sum(amount)

from code\_data

group by substr(code,3,4);



**24. The last 4 digits of code values represent the year. Display year wise total amount.**

select substr(code,8,4) as year,sum(amount) "total"

from code\_data

group by substr(code,8,4);



**25. Display the average amount as per the 6th character of code column’s values.**

select substr(code,6,1),avg(amount)

from code\_data

group by substr(code,6,1);



\----------------------------------------------------

**1)Display the employee names and department names of all the employees working in**

**the job type Salesman as well as Analyst**

select emp.ename,dept.dname

from emp inner join dept

on emp.deptno=dept.deptno

where job='salesman' or job='analyst';



**2) Display the following report.**

select emp.ename as "ENAME",concat(emp.ename," works in ",dept.dname) as "DEPARTMENT NAME"

from emp inner join dept

on emp.deptno=dept.deptno;



**3. Display the highest salary for each job within each department as per the**

**following report –**

select dept.dname as "DEPARTMENT", emp.job as "JOB",  max(emp.sal) as "HIGHEST SAL"

from emp inner join dept

on emp.deptno=dept.deptno

group by dept.dname,emp.job

order by dept.dname;



**4. Display employee name, department name, location and job for all employees of**

**MANAGER job having salary above 2900.**

select emp.ename,dept.dname,dept.loc,emp.job

from emp inner join dept

on emp.deptno=dept.deptno

where emp.job="MANAGER" and emp.sal>2900;



**5. Display the names of the customers who are going to depart on time.**

select c.custname

from customers c inner join flights f

on c.flightno=f.flightno

where f.status='departure on time';



**6. Display the names of those customers who are not flying from Pune to Bangalore**

select c.custname

from customers c inner join flights f

on c.flightno=f.flightno

where f.route <> 'pune-bangalore';



**7. Display the names of those customers who all are going from Gate number 1.**

select c.custname

from customers c inner join flights f

on c.flightno=f.flightno

where f.gateno='g1';



**8. Display the names of those customers who are going to Chandigad through King**

**Fisher airlines only.**

select c.custname

from customers c inner join flights f

on c.flightno=f.flightno

where f.flightname="king fisher" and f.route like "%chandigad";



**9. generate the following output.**

&#x20;    select

&#x20;    c.custid, c.cname, p.amount,

&#x20;    case

&#x20;    when p.status = 'paid' then 'customer present in payment\_details'

&#x20;    else 'customer absent in payment\_details'

&#x20;    end as remark

&#x20;    from customer\_details c left outer join payment\_details p

&#x20;    on c.custid = p.custid order by remark desc;



&#x20;**10. display the customer id customer name, status and amount of the customers who have paid as well as those who have not paid.**

&#x20;    select c.custid, c.cname, p.status, p.amount

&#x20;    from customer\_details c left outer join payment\_details p

&#x20;    on c.custid = p.custid;



**14. display transaction id, continent name, country name, city name, amount allocated and amount spent.**

&#x20;     select

&#x20;        t.trid as transaction\_id,

&#x20;        ct.name\_of\_continent as continent\_name,

&#x20;        cy.name\_of\_country as country\_name,

&#x20;        t.name\_of\_city as city\_name,

&#x20;        ct.continent\_amount\_allocated as continent\_allocated,

&#x20;        cy.country\_amount\_allocated as country\_allocated,

&#x20;        t.amount\_spent as amount\_spent

&#x20;    from country\_master cy

&#x20;    inner join continent\_master ct

&#x20;        on cy.continentid = ct.continentid

&#x20;    inner join transactions t

&#x20;        on t.countryid = cy.countryid;



15\. **display the total amount spent for each city, within each country from each continent.**

&#x20;    **select**

&#x20;        ct.name\_of\_continent as continent\_name,

&#x20;        cy.name\_of\_country as country\_name,

&#x20;        t.name\_of\_city as city\_name,

&#x20;        sum(t.amount\_spent) as total\_amount\_spent

&#x20;    from country\_master cy

&#x20;    inner join continent\_master ct

&#x20;        on cy.continentid = ct.continentid

&#x20;    inner join transactions t

&#x20;        on t.countryid = cy.countryid

&#x20;    group by

&#x20;        ct.name\_of\_continent,

&#x20;        cy.name\_of\_country,

&#x20;        t.name\_of\_city

&#x20;    order by

&#x20;        ct.name\_of\_continent,

&#x20;        cy.name\_of\_country,

&#x20;        t.name\_of\_city;



\-----------------------------------------------------------------------------------



**1. display patient name, doctor name, and department for completed appointments.**

&#x20;    select p.patientname, d.doctorname, de.departmentname, a.appointmentstatus

&#x20;    from patients p inner join appointments a

&#x20;    on p.patientid = a.patientid

&#x20;    inner join doctors d on

&#x20;    d.doctorid = a.doctorid

&#x20;    inner join departments de on

&#x20;    de.departmentid = d.departmentid

&#x20;    where a.appointmentstatus like 'completed';



**2. list appointments in march 2024 with treatment cost > 600.**

&#x20;       select \*

&#x09;from appointments

&#x09;where year(appointmentdate) = 2024

&#x20; 	and month(appointmentdate) = 3

&#x20; 	and treatmentcost > 600;



**3. show doctors from cardiology department who handled more than 3 appointments.**

&#x09;select

&#x20;   	d.doctorname,

&#x20;   	count(a.appointmentid) as totalappointments

&#x09;from

&#x20;   	doctors d

&#x09;join

&#x20;   	departments dept on d.departmentid = dept.departmentid

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;where

&#x20;   	dept.departmentname = 'cardiology'

&#x09;group by

&#x20;   	d.doctorid,

&#x20;   	d.doctorname

&#x09;having

&#x20;   	count(a.appointmentid) > 3;



**4. display total revenue generated per department.**

&#x20;	select

&#x20;       dept.departmentname,

&#x20;       sum(a.treatmentcost) as totalrevenue

&#x20;    	from

&#x20;       departments dept

&#x20;    	join

&#x20;       doctors d on dept.departmentid = d.departmentid

&#x20;   	join

&#x20;      appointments a on d.doctorid = a.doctorid

&#x20;    	where

&#x20;        a.appointmentstatus = 'completed'

&#x20;    	group by

&#x20;        dept.departmentid,

&#x20;        dept.departmentname;



**5. list patients who never had a cancelled appointment.**

&#x09;select

&#x20;  	patientid,

&#x20;   	patientname

&#x09;from

&#x20;  	patients

&#x09;where

&#x20;   	patientid not in (

&#x20;       select patientid

&#x20;       from appointments

&#x20;       where appointmentstatus = 'cancelled');



**6. show doctors earning more than 140000 who handled completed appointments.**

&#x20;   select distinct

&#x20;   d.doctorname,

&#x20;   d.salary

&#x20;   from

&#x20;   doctors d

&#x20;   inner join

&#x20;   appointments a on a.doctorid = d.doctorid

&#x20;   where

&#x20;   d.salary > 140000

&#x20;   and a.appointmentstatus = 'completed';





**7. display patients treated by doctors from oncology department.**

&#x09;select p.patientname

&#x09;from patients p

&#x09;join appointments a on p.patientid = a.patientid

&#x09;join doctors d on a.doctorid = d.doctorid

&#x09;join

&#x20;   	departments dept on d.departmentid = dept.departmentid

&#x09;where

&#x20;   	dept.departmentname = 'oncology';



**8. show total appointments per month.**



&#x09;select

&#x20;  	monthname(appointmentdate) as month,

&#x20;   	year(appointmentdate) as year,

&#x20;   	count(appointmentid) as totalappointments

&#x09;from

&#x20;   	appointments

&#x09;group by

&#x20;   	year,

&#x20;   	month(appointmentdate),

&#x20;   	month

&#x09;order by

&#x20;   	year,

&#x20;   	month(appointmentdate);



9\. **find top 3 doctors based on total treatment revenue generated**.

&#x09;select

&#x20;   	d.doctorname,

&#x20;   	sum(a.treatmentcost) as totalrevenue

&#x09;from

&#x20;   	doctors d

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;where

&#x20;   	a.appointmentstatus = 'completed'

&#x09;group by

&#x20;   	d.doctorid,

&#x20;   	d.doctorname

&#x09;order by

&#x20;   	totalrevenue desc

&#x09;limit 3;



1**0. display patients from usa who had appointments in april 2024.**

&#x09;select

&#x20;   	p.patientname,

&#x20;   	p.country,

&#x20;   	a.appointmentdate

&#x09;from

&#x20;   	patients p

&#x09;join

&#x20;   	appointments a on p.patientid = a.patientid

&#x09;where

&#x20;   	p.country = 'usa'

&#x20;  	and a.appointmentdate between '2024-04-01' and '2024-04-30';



**-11. list departments that had no cancelled appointments.**

&#x09;select

&#x20;   	departmentname

&#x09;from

&#x20;   	departments

&#x09;where

&#x09;departmentid not in (

&#x20;     	select distinct

&#x20;      	d.departmentid

&#x20;      	from

&#x20;      	appointments a

&#x20;      	join

&#x20;      	doctors d on a.doctorid = d.doctorid

&#x20;      	where a.appointmentstatus = 'cancelled');





&#x20;**12. show doctors who handled more than 5 completed appointments.**

&#x09;select

&#x20;   	d.doctorname,

&#x20;   	count(a.appointmentid) as completedcount

&#x09;from

&#x20;   	doctors d

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;where

&#x20;   	a.appointmentstatus = 'completed'

&#x09;group by

&#x20;   	d.doctorid,

&#x20;   	d.doctorname

&#x09;having count(a.appointmentid) > 5;



**13. display total revenue generated by each doctor.**

&#x09;select

&#x20;   	d.doctorname,

&#x20;   	d.specialization,

&#x20;   	sum(a.treatmentcost) as totalrevenue

&#x09;from

&#x20;   	doctors d

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;where

&#x09;a.appointmentstatus = 'completed'

&#x09;group by

&#x20;   	d.doctorid,

&#x20;   	d.doctorname,

&#x09;d.specialization

&#x09;order by

&#x09;totalrevenue desc;



&#x20;**14. list patients who visited more than 2 different departments.**

&#x09;select

&#x20;   	p.patientname,

&#x20;   	count(distinct d.departmentid) as distinctdepartments

&#x09;from

&#x20;   	patients p

&#x09;join

&#x20;   	appointments a on p.patientid = a.patientid

&#x09;join

&#x20;   	doctors d on a.doctorid = d.doctorid

&#x09;group by

&#x20;   	p.patientid,

&#x20;   	p.patientname

&#x09;having

&#x09;count(distinct d.departmentid) > 2;



&#x20;**15. show appointments where treatment cost is greater than average treatment cost.**

&#x09;select

&#x20;   	appointmentid,

&#x20;   	appointmentdate,

&#x20;   	patientid,

&#x20;   	treatmentcost,

&#x20;   	appointmentstatus

&#x09;from

&#x09;appointments

&#x09;where

&#x20;   	treatmentcost > (select avg(treatmentcost) from appointments);



**16. display department-wise average treatment cost.**

&#x09;select

&#x20;   	dept.departmentname,

&#x20;   	round(avg(a.treatmentcost), 2) as averagecost

&#x09;from

&#x20;   	departments dept

&#x09;join

&#x20;   	doctors d on dept.departmentid = d.departmentid

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;group by

&#x20;   	dept.departmentid,

&#x20;   	dept.departmentname

&#x09;order by

&#x20;   	averagecost desc;



&#x20;**17. list doctors who handled appointments in every month from jan to june 2024.**

&#x09;select

&#x20;   	d.doctorname

&#x09;from

&#x20;   	doctors d

&#x09;join

&#x20;   	appointments a on d.doctorid = a.doctorid

&#x09;where

&#x20;   	a.appointmentdate between '2024-01-01' and '2024-06-30'

&#x09;group by

&#x20;   	d.doctorid,

&#x20;   	d.doctorname

&#x09;having

&#x09;count(distinct month(a.appointmentdate)) = 6;



**18. show patients who had both scheduled and completed appointments.**

&#x09;select

&#x09;p.patientname

&#x09;from

&#x09;patients p

&#x09;join

&#x09;appointments a on p.patientid = a.patientid

&#x09;where

&#x20;   	a.appointmentstatus in ('scheduled', 'completed')

&#x09;group by

&#x09;p.patientid, p.patientname

&#x09;having

&#x09;count(distinct a.appointmentstatus) = 2;



**19. display total completed appointments per department.**

&#x09;select

&#x20;   	dept.departmentname,

&#x09;count(a.appointmentid) as completedappointments

&#x09;from

&#x09;departments dept

&#x09;join

&#x09;doctors d on dept.departmentid = d.departmentid

&#x09;join

&#x09;appointments a on d.doctorid = a.doctorid

&#x09;where

&#x09;a.appointmentstatus = 'completed'

&#x09;group by

&#x20;   	dept.departmentid,

&#x09;dept.departmentname

&#x09;order by

&#x09;completedappointments desc;



**20. find doctors who never had a cancelled appointment.**

&#x20;       select

&#x20;   	doctorid,

&#x20;   	doctorname

&#x09;from

&#x09;doctors

&#x09;where

&#x09;doctorid not in (

&#x09;select doctorid

&#x20;       from appointments

&#x20;       where appointmentstatus = 'cancelled');

