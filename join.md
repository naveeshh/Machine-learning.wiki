select * from employee;
insert into employee (employeeid,firstname,lastname,city) values (1,'sai','naveesh','vizag');
insert into employee (employeeid,firstname,lastname,city) values (2,'krishna','rupesh','vizag');
insert into employee (employeeid,firstname,lastname,city) values (3,'rama','mohan','jang');
insert into employee (employeeid,firstname,lastname,city) values (4,'n','subha','krish');
insert into employee (employeeid,firstname,lastname,city) values (5,'r','sohil','gana');
insert into employee (employeeid,firstname,lastname,city) values (6,'u','ramesh','spotift');
insert into employee (employeeid,firstname,lastname,city) values (7,'a','vamsi','vamaka');
insert into employee (employeeid,firstname,lastname,city) values (8,'s','ganesh','araku');
insert into employee (employeeid,firstname,lastname,city) values (9,'d','vikas','vizs');
insert into employee (employeeid,firstname,lastname,city) values (10,'m','sudheer','vizag');

create table orders (
	order_id serial not null,
	ampount int not null,
	employeeid int

);
insert into orders (ampount,employeeid) values (2000,2);
insert into orders (ampount,employeeid) values (4000,2);
insert into orders (ampount,employeeid) values (5000,1);
insert into orders (ampount,employeeid) values (6000,2);
insert into orders (ampount,employeeid) values (7000,5);
insert into orders (ampount,employeeid) values (8000,2);
insert into orders (ampount,employeeid) values (9000,5);
insert into orders (ampount,employeeid) values (20300,5);
insert into orders (ampount,employeeid) values (20040,2);
insert into orders (ampount,employeeid) values (2001,1);
insert into orders (ampount,employeeid) values (2045,10);
insert into orders (ampount,employeeid) values (2003,4);
insert into orders (ampount,employeeid) values (2078,6);


# leftjoin

select * from orders;
select a.firstname,b.count from employee a left join (select count(order_id),employeeid from orders group by employeeid
) b on a.employeeid=b.employeeid;
select count(order_id),employeeid from orders group by employeeid;


