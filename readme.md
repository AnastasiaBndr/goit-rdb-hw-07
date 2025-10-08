use mydb;

-- 1 --

SELECT id,
	date,
	day(date) as day,
	month(date) as month,
	YEAR(date) AS year
FROM orders;

-- 2 --

SELECT id,
	date,
	date_add(date, interval 1 day) as result
FROM mydb.orders;

-- 3 --

SELECT id,
	date,
	UNIX_TIMESTAMP(date) as timestamp
FROM mydb.orders;

-- 4 --

SELECT count(date) as amount 
FROM mydb.orders
where date between '1996-07-10 00:00:00' and '1996-10-08 00:00:00';

-- 5 --

SELECT id,date, JSON_OBJECT('id',id,'date',date) as JSON
FROM mydb.orders

