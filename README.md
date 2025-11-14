## **1. Project Title**

  Coffee Sales Analysis 

<img width="622" height="360" alt="image" src="https://github.com/user-attachments/assets/704975ec-f11d-4890-94af-c4701d81da98" />


## **2. Objective**

The goal of this project is to analyze daily coffee shop sales data to uncover meaningful insights about customer behavior, drink popularity, time-based sales patterns, and revenue performance.
This includes understanding peak hours, payment preferences, top-selling coffee types, and identifying low-performing products.

## **3. Tools and Technologies Used**

   1. Microsoft Excel	Data cleaning and preprocessing
   2. PostgreSQL	SQL-based data analysis
   3. Power BI	Data visualization and interactive dashboard creation
      
## **4. Dataset Description**

Dataset Name: Coffee Sales Dataset

Columns Used:
Column	                  Description
date	               Date of the transaction
datetime	           Exact timestamp of order
cash_type	          Payment method (“Cash” or “Card”)
card	           Card ID for identifying repeat customers
money	                  Total bill amount
coffee_name         	Name of coffee purchased

## **5. Data Cleaning Process (Excel)**

1.Before importing the dataset into PostgreSQL, the following cleaning steps were performed:

2.Removed duplicate rows based on datetime.

3.Filled missing card IDs with “cash”.

4.Standardized text formatting (coffee names & payment types).

5.Converted datetime column into standard timestamp format.

6.Ensured money column was numeric.

7.Extracted additional features for analysis (Hour, Day, Month).

Verified data types for all columns.

## **6. Data Analysis Using PostgreSQL**
-- coffee analysis project 

-- step 1 create table 

    CREATE TABLE coffee 
    (	date date not null ,
    	datetime varchar (20),
    	cash_type varchar (6),
    	card varchar (20),
    	money int ,
    	coffee_name varchar (20)
    );

-- step 2 import data from csv file 

    select count(*) from coffee;

-- step 3 null values 

    update coffee 
    set card = 'No Card Used'
    where card is null 


-- Business Problems

--1.	Total Sales By Coffee Type
--2.	 Number Of Cups Sold By Coffee Type
--3.	Payment Method Preference
--4.	Daily Revenue Trend
--5.	Average Transaction Value
--6.	Top 5 Highest Earning Days
--7.	Most Used Card Ids
--8.	Coffee Type By Payment Mode
--9.	Revenue Split By Day
--10.	Hourly Sales Analysis
--11.	Total Transactions & Revenue Summary
--12.	Identify Low-Performing Drinks

--solution 

--1.	Find which coffee brings in the most revenue.

		select coffee_name ,sum(money) as total_sales 
		from coffee 
		group by coffee_name 
		order by total_sales desc ;

--2.	Identify which drink is most popular.

		 select coffee_name , count(*) as cups_sold 
		 from coffee 
		 group by coffee_name 
		 order by cups_sold desc;
		 
--3.	Compare card vs. cash transactions.

	select  cash_type,count(*) as total_transaction,sum(money)as total_sales 
	from coffee
	group by cash_type ;

--4.	Daily Revenue Trend

	select date , sum(money) as daily_sales
	from coffee 
	group by date
	order by date;
	
--5.	Measure how much customers spend on average.

		select round(avg(money),2) as  avg_customer_spend
		from coffee;
		
--6.	Top 5 Highest Earning Days

		select date , sum(money) as total_sales
		from coffee
		group by date 
		order by total_sales desc 
		limit 5;
	
--7.	Find which anonymous customers (card IDs) buy the most.

		SELECT card, COUNT(*) AS transactions, SUM(money) AS total_spent
		FROM coffee
		WHERE cash_type = 'card'
		GROUP BY card
		ORDER BY total_spent DESC
		LIMIT 5;

	 
--8.	Coffee Type By Payment Mode

		select coffee_name , cash_type, count(*)as total_orders
		from coffee
		group by coffee_name,cash_type

--9.	Revenue Split By Day

	SELECT 
	    TRIM(TO_CHAR(date, 'Day')) AS weekday,
	    SUM(money) AS total_sales
	FROM coffee
	GROUP BY weekday
	ORDER BY total_sales DESC;

--10.	Hourly Sales Analysis

    SELECT 
        EXTRACT(HOUR FROM TO_TIMESTAMP(datetime, 'YYYY-MM-DD HH24:MI:SS.MS')) AS hour_of_day,
        SUM(money) AS total_sales
    FROM coffee
    GROUP BY hour_of_day
    ORDER BY hour_of_day;

--11.	Total Transactions & Revenue Summary

    SELECT 
       COUNT(*) AS total_transactions, 
       SUM(money) AS total_revenue
    FROM coffee;

--12.	Identify Low-Performing Drinks

    SELECT coffee_name, SUM(money) AS total_sales
    FROM coffee
    GROUP BY coffee_name
    HAVING SUM(money) < (
        SELECT AVG(total_sales)
        FROM (
            SELECT SUM(money) AS total_sales
            FROM coffee
            GROUP BY coffee_name
        ) AS avg_sales
    );

## **7. Key Findings Summary**

1. Americano and Latte are the top-selling drinks in both volume and revenue.

2.More than 85% of customers pay using cards, indicating strong digital adoption.

3.Peak sales occur between 9 AM – 11 AM and 3 PM – 5 PM.

4.Revenue is highest mid-week, especially Tuesday–Thursday.

5.The morning period contributes the largest share of total sales.

6.A few drink types show low demand, indicating potential menu optimization.

7.Repeat customers were identified using frequently used card IDs.

8.Evening sales are significantly lower, suggesting promotional opportunities.

## **8. Conclusion**

This project demonstrates the full lifecycle of data analytics — from data cleaning in Excel, SQL-based deep analysis, and creating powerful visual insights using Power BI.
Key takeaways include coffee type performance, customer payment behavior, high-traffic hours, and daily/weekly trends.
