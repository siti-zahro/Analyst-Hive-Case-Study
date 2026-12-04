# :chart_with_upwards_trend:Analyst Hive: Study Case
5-day simulated analyst job at Goldcomb Goods by [Analyst Hive](analysthive.io/analyst-week).   
Started from exploring the [database](https://github.com/siti-zahro/Analyst-Hive-Study-Case/tree/main#floppy_diskdatabase),
then do the daily tasks provided: [day 1](https://github.com/siti-zahro/Analyst-Hive-Study-Case/tree/main#daily-tasks), 
[day 2](https://github.com/siti-zahro/Analyst-Hive-Study-Case/tree/main#day-2-defined-a-business-metric-before-measuring-it), 
[day 3](https://github.com/siti-zahro/Analyst-Hive-Study-Case/tree/main#day-3-caught-a-sata-quality-problem), 
[day 4](https://github.com/siti-zahro/Analyst-Hive-Study-Case/tree/main#day-4-reconciled-two-departments-conflicting-numbers), 
[day 5](https://github.com/siti-zahro/Analyst-Hive-Study-Case/blob/main/README.md#day-5-still-ongoing), and [summary](https://github.com/siti-zahro/Analyst-Hive-Study-Case/blob/main/README.md#hourglasssummary).

## 📌Scenario
I take role as a Junior Data Analyst at Goldcomb Goods Company, a fake online store.   
Goldcomb Goods doesn't exist. It's a simulation.   
But the messy data, the vague questions and the 8am tickets are what the job actually looks like.   
Five days. Five SQL tickets. One performance review. One ticket lands at 8am ET each morning, Monday to Friday.

### Meet The Team
<img width="985" height="279" alt="{F2837C29-86CD-4D66-A82F-408329F65643}" src="https://github.com/user-attachments/assets/58266119-9dd2-43cc-93c9-2cf62ba7bc19" />
<br><br>

**Hana,** <samp>`Founder`</samp>   
*"Welcome to Goldcomb! We started with three hives and a market stand. Really glad you're here to help us make sense of it all."*

**Dana,** <samp>`Analytics Manager`</samp>   
*"So happy you're joining! Your first ticket lands Monday at 8am. Don't overthink it, just dig in."*

**Marcus,** <samp>`VP of Sales`</samp>     
*"Welcome aboard!! More data firepower, love it. I'll have some numbers for you soon 📈"*

**Priya,** <samp>`Finance Lead`</samp>    
*"Welcome to the team. If you ever need a number checked twice, I'm your person."*

**Jordan,** <samp>`Customer Support Lead`</samp>    
*"Hi from Support! We talk to customers all day, so if you ever wonder what they're saying, just ask."*


## :floppy_disk:Database
Data Source: [Analyst Hive](analysthive.io/analyst-week)   

<img width="306" height="264" alt="{A3FC4F21-4FF6-44B8-BA3C-C6FEC2C87EFA}" src="https://github.com/user-attachments/assets/416747b4-e6f8-44d3-9f53-e453be234070" />
<br><br>
<img width="295" height="218" alt="{3680DA56-F9B0-4F4F-8C65-B725B3543176}" src="https://github.com/user-attachments/assets/3e4247fc-ed92-4b3e-b316-ab81af99e66a" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="293" height="179" alt="{27AE1AD6-CD72-41D7-AB0B-2834999D94B5}" src="https://github.com/user-attachments/assets/013292ce-a34c-421e-a2f7-b40cc206cf6b" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="293" height="231" alt="{CA27902F-3093-4468-8302-7DD61D672A56}" src="https://github.com/user-attachments/assets/4e8999bf-d8f7-44ef-b075-8476e6532fc6" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="293" height="180" alt="{AA7F235A-9228-423A-82A2-880BA3942FA6}" src="https://github.com/user-attachments/assets/3f48cd71-718d-4b42-8e93-c338c1dc3bc0" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="297" height="199" alt="{C9586590-CA99-4D0C-8CE9-1E31BB6AE39B}" src="https://github.com/user-attachments/assets/9bfc019d-4fb1-491e-9b1f-ed1ab13891cd" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img width="298" height="145" alt="{15503994-675E-4631-A73F-500F6155A422}" src="https://github.com/user-attachments/assets/3b25e559-3007-4c47-86a5-8b902b1edf42" />

## 🎯Daily Tasks
### 💡Day 1: Explored the new database
<img width="644" height="359" alt="{6712B6BD-6804-4882-8F42-4B3863F72D01}" src="https://github.com/user-attachments/assets/7f692fd9-62cb-4cfe-b698-97169253209d" />

#### My Query :tm:
```sql
  SELECT COUNT(customer_id) FROM customers
```
**Results:** 49478

### ☕Performance Review
**Senior analyst note**    
*"Before you count anything, look at a few rows first (SELECT * FROM customers LIMIT 10).   
You learn what one row means, and you start to notice what looks odd."*

---
### 💡Day 2: Defined a business metric before measuring it
<img width="651" height="331" alt="{41E0A6CD-DF6A-4B4A-BE0B-465091712C57}" src="https://github.com/user-attachments/assets/d4467811-2cc0-4ae5-b267-5f06b83f2650" />

### What do I do before counting again?
**Me:** Ask Dana how she defines active: over what time window, and should anyone be left out?   
**Dana:** Thank you for asking instead of guessing. I'll send you the exact definition as soon as you start the ticket.

#### My Query :tm:
```sql
select count(DISTINCT o.customer_id)
FROM customers c
JOIN orders o
ON c.customer_id=o.customer_id
WHERE status <> 'cancelled'
AND order_ts > '2025-10-01' AND order_ts < '2026-10-01'
AND is_test_account = 'false'
```
**Results:** 20100

### ☕performance review
**Senior analyst note**   
*"Undefined metrics cause more 'wrong' numbers than bad SQL does.   
Write the definition down (time window, who's excluded, which statuses count) and send it with the number,   
so the next person gets the same answer."*

---
### 💡Day 3: Caught a sata quality problem
<img width="647" height="330" alt="{8FE39CDC-C9E8-4BE4-9904-3D87BC362819}" src="https://github.com/user-attachments/assets/75497679-58c6-422b-ba83-ab65ae158b50" />

### Q1: Count the refunds
How many refunds were logged in September 2026? Just the number.

#### My Query :tm:
```sql
-- Look at a few refunds first, then count September's.
SELECT COUNT(Refund_id)
FROM refunds
WHERE refund_ts >= '2026-09-01' AND refund_ts <'2026-10-01'
```
**Results:** 221

### Q2:  Look for duplicates
An order is normally refunded once, at most. How many orders have more than one refund logged in September 2026?

#### My Query :tm:
```sql
-- Your count from the last step. Change it to find orders with more than one refund.
  -- Look at a few refunds first, then count September's.
WITH Y AS(SELECT COUNT(refund_id) AS refunded
FROM refunds
WHERE refund_ts >= '2026-09-01' AND refund_ts <'2026-10-01'
GROUP BY order_id)

  SELECT COUNT(*)
FROM Y
WHERE refunded>1
```
**Results:** 55

### Q3: Find the real culprit
Now the real question. With each refund counted once, which product is costing us the most in refund dollars in September? Dollars, not the number of refunds. Just send me the product.

#### My Query :tm:
```sql
-- September's refunds, each counted once.
-- Next: join to order_items and products, and add up the dollars per product.
WITH y as(SELECT DISTINCT order_id, amount
FROM refunds
WHERE refund_ts >= '2026-09-01'
  AND refund_ts < '2026-10-01'),

X AS(
  SELECT SUM(amount), product_name
  FROM(
  SELECT *, product_name
  FROM Y
  JOIN order_items oi ON y.order_id=oi.order_id
  JOIN products p ON oi.product_id=p.product_id
  )
  GROUP BY product_id, product_name
  ORDER BY SUM(amount) DESC
  LIMIT 1)

SELECT product_name
FROM X
```
**Results:** Drip-Free Glass Honey Dispenser

### ☕Performance Review
**Senior analyst note**   
*"When a number jumps, check the data before you blame the business.   
System migrations, duplicate loads and changed definitions cause more spikes than customers do.   
Then look at the reason column: 59 of the dispenser's refunds say "leaking lid". That's the story leadership needs."*

---
### 💡Day 4: Reconciled two departments conflicting numbers
<img width="646" height="312" alt="{591EA12A-46AA-459C-9C03-230AB63E0B51}" src="https://github.com/user-attachments/assets/703764b5-cff0-459b-b4d5-bce4f32c0670" />

### Before I dig in, what would I ask Marcus and Priya?
**You:** Can you each send me your spreadsheet?
**Dana:** Their spreadsheets are a mess. Rebuild both numbers from the raw data instead. The definitions are in the glossary.

### Q1: Marcus's number
Start with Marcus. Rebuild Gross Sales for September 2026 his team's way: every order placed, any status, with the month cut in Eastern time.

#### My Query :tm:
```sql
with eastern as(
  select order_id, order_ts - INTERVAL '4 HOUR' as tanggal
  FROM orders)

SELECT SUM(quantity*unit_price) as sales
from order_items oi
JOIN eastern e on oi.order_id=e.order_id
where tanggal >='2026-09-01' AND tanggal < '2026-10-01'
```
**Results:** 299482

### Q2: Priya's sales
Now Priya's side, starting with sales: September 2026 sales, leaving out cancelled orders, with the month cut in UTC (no time shift). Don't subtract refunds yet.

#### My Query :tm:
```sql
-- Your Marcus query. Change it to Priya's way: UTC months, no cancelled orders.
SELECT SUM(quantity*unit_price) as sales
  from order_items oi
  JOIN orders o on oi.order_id=o.order_id
  where order_ts >='2026-09-01' AND order_ts < '2026-10-01'
AND status != 'cancelled'
```
**Results:** 266789

### Q3: Subtract the refunds
Last step: subtract September's refunds, each counted once (remember Wednesday). Finance counts refunds by when they were logged (refund_ts in September), not by when the order was placed. That should land on Priya's number.

#### My Query :tm:
```sql
-- Your sales query from the last step, as a CTE (a named query you can use below).
-- Add September's refunds and subtract them.
WITH s AS (
  -- Your Marcus query. Change it to Priya's way: UTC months, no cancelled orders.
  SELECT SUM(quantity*unit_price) as sales
    from order_items oi
    JOIN orders o on oi.order_id=o.order_id
    where order_ts >='2026-09-01' AND order_ts < '2026-10-01'
    AND o.status <> 'cancelled'
),

y as(
  SELECT SUM(amount) AS refunded
  FROM (
    SELECT DISTINCT order_id, amount
    FROM refunds
    where refund_ts >='2026-09-01' AND refund_ts < '2026-10-01')
)
  
SELECT sales-refunded as refunded
FROM s, y
```

**Results:** 258721

### ☕Performance Review
**Senior analyst note**   
*"Here's the gap, step by step.   
About half is the time zone: Sales' Sept 30 evening flash sale counts as September in Eastern time but lands on Oct 1 in UTC. About a third is cancelled orders, which Finance leaves out. The rest is refunds, which Finance subtracts.   
Present it as a bridge from one number to the other, never as `who's wrong`."*

---
### 💡Day 5: Briefed leadership with three clear findings
<img width="814" height="361" alt="{EF45E895-C5C0-416A-94C5-8C5498A1A9D4}" src="https://github.com/user-attachments/assets/4d615667-12d1-4b2a-98e1-07e7633d85b7" />

### Q1: Sales by month
Sales for each month, June to September 2026, Priya's way: UTC months, no cancelled orders.   
One row per month, June first. Your Thursday query is in the editor to start from.   
New today: date_trunc turns a timestamp into its month. See Months under SQL for today, below the tables.

#### My Query :tm:
```sql
-- Your Thursday query (Priya's September sales), as a starting point.
-- Change it to show each month, June to September 2026, June first.
-- No time zone shift today: Priya cuts months in UTC.
  -- Your Marcus query. Change it to Priya's way: UTC months, no cancelled orders.
  SELECT SUM(quantity*unit_price) as sales,
    date_trunc('month', order_ts) as month
    from order_items oi
    JOIN orders o on oi.order_id=o.order_id
    where order_ts >='2026-06-01' AND order_ts < '2026-10-01'
  AND status != 'cancelled'
GROUP BY MONTH;
```
**Results:** 
|sales	| month|
|:---|:---|
| 235220.00	| 2026-06-01 00:00:00| 
| 238112.00	| 2026-07-01 00:00:00| 
| 248893.00	| 2026-08-01 00:00:00| 
| 266789.00	| 2026-09-01 00:00:00| 

### Q2: Refunds by month
Refund dollars for each month, June to September 2026 (the total amount refunded, not the number of refunds),   
each refund counted once. One row per month, June first.

#### My Query :tm:
```sql
-- Refunds per month. Count each refund once:
-- the duplicates were logged at different times, so compare the month, not the exact time.
SELECT SUM(amount) as refunded, MONTH
FROM(SELECT DISTINCT amount, order_id,
  DATE_TRUNC('month', refund_ts) as MONTH
FROM refunds
  )
  WHERE MONTH >= '2026-06-01' AND MONTH < '2026-10-01'
  GROUP BY MONTH 
  ORDER BY MONTH;
```
**Results:** 
| refunded	| MONTH |
|:---|:---|
| 3245.00	| 2026-06-01 00:00:00| 
| 4303.00	| 2026-07-01 00:00:00| 
| 4404.00	| 2026-08-01 00:00:00| 
| 8068.00	| 2026-09-01 00:00:00| 

### Q3: Net Revenue by month
Put them together: Net Revenue for each month = sales minus refunds, June first.   
Your last two queries are in the editor as CTEs.   
Extra credit (not graded): add the month-over-month change with LAG.

#### My Query :tm:
```sql
-- Your last two queries, as CTEs. Name the columns (AS month, AS sales, AS refunds),
-- then join them on month and subtract. No time zone shift: Priya cuts months in UTC.
WITH sales AS (
  -- Your Thursday query (Priya's September sales), as a starting point.
  -- Change it to show each month, June to September 2026, June first.
  -- No time zone shift today: Priya cuts months in UTC.
    -- Your Marcus query. Change it to Priya's way: UTC months, no cancelled orders.
    SELECT SUM(quantity*unit_price) as sales,
      date_trunc('month', order_ts) as month
      from order_items oi
      JOIN orders o on oi.order_id=o.order_id
      where order_ts >='2026-06-01' AND order_ts < '2026-10-01'
    AND status != 'cancelled'
  GROUP BY MONTH
),
refunded AS (
  -- Refunds per month. Count each refund once:
  -- the duplicates were logged at different times, so compare the month, not the exact time.
  SELECT SUM(amount) as refunded, MONTH
  FROM(SELECT DISTINCT amount, order_id,
    DATE_TRUNC('month', refund_ts) as MONTH
  FROM refunds
    )
    WHERE MONTH >= '2026-06-01' AND MONTH < '2026-10-01'
    GROUP BY MONTH 
    ORDER BY MONTH
)
  
SELECT sales-refunded as net_revenue,
  LAG(sales-refunded) OVER(ORDER BY s.MONTH) as changes
FROM sales s
JOIN refunded r ON r.month = s.month
  ORDER BY s.MONTH;
```
**Results:** 
| net_revenue	| changes| 
| :---|:--- | 
| 231975.00	| NULL| 
| 233809.00	| 231975.00| 
| 244489.00	| 233809.00| 
| 258721.00	| 244489.00| 

### ☕Performance Review
**Senior analyst note**  
*"A good summary leads with the number, says why it matters, and leaves out the work. Leadership doesn't need your SQL. They need to know what changed and what to do about it."*

## :hourglass:Summary
- Your three findings for Marcus
Your numbers check out. Now the part that matters most: what should leadership take away?
Write **three findings** from your whole week, not just today's ticket, a sentence or two each. Lead with the number, then say why it matters.
Your numbers and everything you found this week are on the right. Use them for your findings.   

1. Revenue Growth   
   Net revenue increased from $231,975 to $258,721, showing an overall growth of approximately 11.5%. This indicates a positive revenue trend throughout the reporting period.

2. Customer Activity   
   Monday recorded 49,478 customers, while Tuesday had 20,100 active customers. These figures provide insight into customer volume and engagement, which can help identify opportunities to improve customer retention.

3. Sales Performance and Refunds   
   Marcus generated $299,482 in revenue compared to Priya's $258,721, outperforming Priya by $40,761. Meanwhile, the Drip-Free Glass Honey Dispenser was identified as the main refund culprit, suggesting a need to investigate potential product quality or customer satisfaction issues.

---
### :love_letter:Overall Feedback
> You didn't just answer the questions.   
You checked whether they were the right questions, and whether the data could be trusted, before you sent a number.   
That habit is what separates analysts from people who can write SQL.
