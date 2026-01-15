# 💰 Section 2: Premium, Payments & Transactions

**Domain:** Finance & Insurance  
**Difficulty:** Easy → Medium  
**Tables Used:** payments, policies, customers

> This section focuses on **premium collection, payment behavior, and revenue tracking**, which are core to finance & insurance operations.

---

## Problem 1: All Successful Payments
### Business Question
Fetch all premium payments that were successful.

```sql
SELECT payment_id, policy_id, amount, payment_date
FROM payments
WHERE status = 'SUCCESS';
```

---

## Problem 2: Failed Premium Payments
### Business Question
Identify premium payments that failed.

```sql
SELECT payment_id, policy_id, amount, payment_mode
FROM payments
WHERE status = 'FAILED';
```

---

## Problem 3: Total Premium Collected
### Business Question
Calculate the total premium amount successfully collected.

```sql
SELECT SUM(amount) AS total_premium_collected
FROM payments
WHERE status = 'SUCCESS';
```

---

## Problem 4: Premium Collected per Policy
### Business Question
Find total premium collected for each policy.

```sql
SELECT policy_id, SUM(amount) AS total_collected
FROM payments
WHERE status = 'SUCCESS'
GROUP BY policy_id;
```

---

## Problem 5: Policies with No Successful Payments
### Business Question
Identify policies for which no successful payment has been made.

```sql
SELECT p.policy_id
FROM policies p
LEFT JOIN payments pay
ON p.policy_id = pay.policy_id AND pay.status = 'SUCCESS'
WHERE pay.payment_id IS NULL;
```

---

## Problem 6: Latest Payment per Policy
### Business Question
Fetch the most recent payment date for each policy.

```sql
SELECT policy_id, MAX(payment_date) AS latest_payment_date
FROM payments
GROUP BY policy_id;
```

---

## Problem 7: Customers with High Premium Payments
### Business Question
Find customers who have paid more than 25,000 as a single premium.

```sql
SELECT DISTINCT c.full_name, pay.amount
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.amount > 25000 AND pay.status = 'SUCCESS';
```

---

## Problem 8: Monthly Premium Collection (2024)
### Business Question
Calculate total premium collected month-wise for year 2024.

```sql
SELECT EXTRACT(MONTH FROM payment_date) AS month,
       SUM(amount) AS monthly_collection
FROM payments
WHERE status = 'SUCCESS'
  AND EXTRACT(YEAR FROM payment_date) = 2024
GROUP BY EXTRACT(MONTH FROM payment_date)
ORDER BY month;
```

---

## Problem 9: Payment Mode Usage Count
### Business Question
Find how many payments were made using each payment mode.

```sql
SELECT payment_mode, COUNT(*) AS usage_count
FROM payments
GROUP BY payment_mode;
```

---

## Problem 10: Customers with Missed Payments
### Business Question
Identify customers who have at least one failed premium payment.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'FAILED';
```

---

## Problem 11: Average Premium Amount Paid
### Business Question
Calculate average premium amount for successful payments.

```sql
SELECT AVG(amount) AS avg_premium_amount
FROM payments
WHERE status = 'SUCCESS';
```

---

## Problem 12: Premium Collection by Policy Type
### Business Question
Find total premium collected for each policy type.

```sql
SELECT p.policy_type, SUM(pay.amount) AS total_premium
FROM policies p
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY p.policy_type;
```

---

## ✅ Skills Covered in This Section
- Payment success vs failure analysis
- Revenue aggregation
- Monthly financial reporting
- Customer payment behavior
- Multi-table joins

---

📌 **Next Section:** Claims Analysis  
Focus on **claims approval, rejection, loss analysis, and claim ratios** using `claims` table.