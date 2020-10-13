




Difference between DELETE and TRUNCATE statements
There is a slight difference b/w delete and truncate statement. The DELETE statement only deletes the rows from the table based on the condition defined by WHERE clause or delete all the rows from the table when condition is not specified.

But it does not free the space containing by the table.

The TRUNCATE statement: it is used to delete all the rows from the table and free the containing space.

***************************



Difference b/w DROP and TRUNCATE statements
When you use the drop statement it deletes the table's row together with the table's definition so all the relationships of that table with other tables will no longer be valid.

When you drop a table:

Table structure will be dropped
Relationship will be dropped
Integrity constraints will be dropped
Access privileges will also be dropped
On the other hand when we TRUNCATE a table, the table structure remains the same, so you will not face any of the above problems.
The rollback process is not possible after truncate table statement. Once you truncate a table you cannot use a flashback table statement to retrieve the content of the table.

********************************

SELECT COUNT(*) FROM TALE_NAME;  ------> it gives the total no of rows in a table
       COUNT(COLUMN_NAME)
       COUNT(DISTINT COLUMN_NAME) ------>it gives only distint names
********************
	   
TOP

SELECT TOP 2 * FROM TABLE_NAME;   ------>IT GIVES THE TOP ROWS FROMTHE TABLE	   
*********************************

LAST 

SELECT LAST(COLUMN_NAME) AS LAST_NAME FROM TABLE_NAME;  -------> GIVES THE LAST ROW OF THE TABLE(only name of that row)
SELECT COLUMN_NAME FROM TABLE_NAME ORDER_BY COLUMN_NAME DESC LIMIT 1;


************************************
RANDOM


SELECT column FROM table ORDER BY RAND( ) LIMIT 1
*********************************

IN

SELECT COLUMN_NAME FROM TABLE_NAME WHERE COLUMN_NAME IN (VALUE1,VALUE2,.....) 

*******************
INSERT

**INSERT INTO TABLE_NAME(COLUMN_NAME) VALUES(VALUE1,VALUE2....);
** INSERT INTO TABLE_NAME(ID,NAME) SELECT 1,'NAVE' UNION ALL
                                       SELECT 2,'RUPE' UNION ALL  ----->MULTIPLE ROWS ARE INSERTED ATA A TIME



Select ltrim(columnname) from tablename  ----->removes the left white spaces of that column



***********************************************************************************


create table employ1(
	emp_id int primary key,
	emp_name varchar,
	emp_sal int,
	emp_department varchar,
	address_id int

);
insert into employ1(emp_id,emp_name,emp_sal,emp_department,address_id) values 
(1,'Ravi',10000,'HR',1),
(2,'Rupesh',20000,'Dev',4),
(3,'Raju',30000,'HR',2),
(4,'Navesh',40000,'Test',null);
create table adress(
	address_id int,
	st_name varchar,
	block_name varchar,
	pincode int
);
insert into adress(address_id,st_name,block_name,pincode) values 
(1,'rnsh','bsh',1234),
(2,'rusl','bud',7797),
(3,'bash','lad',3627);

select a.emp_id,a.emp_name,a.emp_department,a.address_id 
from employ1 a join adress b on a.address_id=b.address_id;

select a.emp_id,a.emp_name,a.emp_department,a.address_id,b.st_name,b.block_name 
from employ1 a left join adress b on a.address_id=b.address_id;

select a.emp_id,a.emp_name,a.emp_department,a.address_id,b.st_name,b.block_name 
from employ1 a full join adress b on a.address_id=b.address_id;

select emp_department,sum(emp_sal) from employ1 group by emp_department;

select count(emp_department) as no_emp, emp_department from employ1 group by emp_department;

select max(emp_sal),emp_department from employ1 group by emp_department;

select a.emp_name,a.emp_department from employ1 a join (select max(emp_sal),emp_department from employ1 group by emp_department) b
on a.emp_department=b.emp_department;

************************************************************************************************


									   

