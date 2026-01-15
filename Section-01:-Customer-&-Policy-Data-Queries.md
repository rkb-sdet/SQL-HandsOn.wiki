# 🧩 Section 1: Customer & Policy Data Queries

**Domain:** Finance & Insurance  
**Difficulty:** Easy → Medium  
**Tables Used:** customers, policies

> This section focuses on **day-to-day operational queries** used by analysts and operations teams.  
> ❌ No theory  
> ✅ Only real business questions + SQL

---

## Problem 1: List All Customers
### Business Question
Fetch all customers registered in the system.

```sql
SELECT *
FROM customers;
```

---

## Problem 2: Customers with VERIFIED KYC
### Business Question
Find customers whose KYC status is VERIFIED.

```sql
SELECT customer_id, full_name, city, kyc_status
FROM customers
WHERE kyc_status = 'VERIFIED';
```

---

## Problem 3: Customers from Maharashtra
### Business Question
List customers who belong to Maharashtra state.

```sql
SELECT full_name, city, state
FROM customers
WHERE state = 'Maharashtra';
```

---

## Problem 4: Customers Above 40 Years of Age
### Business Question
Identify customers who are older than 40 years.

```sql
SELECT customer_id, full_name, dob
FROM customers
WHERE dob < DATE '1985-01-01';
```

---

## Problem 5: Active Policies
### Business Question
Fetch all currently ACTIVE insurance policies.

```sql
SELECT policy_id, policy_type, premium_amount, status
FROM policies
WHERE status = 'ACTIVE';
```

---

## Problem 6: Policies Expiring Before 2026
### Business Question
List policies that will expire before the year 2026.

```sql
SELECT policy_id, customer_id, end_date
FROM policies
WHERE end_date < DATE '2026-01-01';
```

---

## Problem 7: Customers with More Than One Policy
### Business Question
Identify customers who have purchased more than one policy.

```sql
SELECT customer_id, COUNT(policy_id) AS total_policies
FROM policies
GROUP BY customer_id
HAVING COUNT(policy_id) > 1;
```

---

## Problem 8: Highest Premium Policies
### Business Question
Display policies where premium amount is greater than 20,000.

```sql
SELECT policy_id, policy_type, premium_amount
FROM policies
WHERE premium_amount > 20000
ORDER BY premium_amount DESC;
```

---

## Problem 9: Customer Names with Their Policy Types
### Business Question
Show customer names along with their policy types.

```sql
SELECT c.full_name, p.policy_type
FROM customers c
JOIN policies p
ON c.customer_id = p.customer_id;
```

---

## Problem 10: Customers Without Any Policy
### Business Question
Find customers who have not purchased any policy.

```sql
SELECT c.customer_id, c.full_name
FROM customers c
LEFT JOIN policies p
ON c.customer_id = p.customer_id
WHERE p.policy_id IS NULL;
```

---

## Problem 11: Count of Policies per Policy Type
### Business Question
Find how many policies exist for each policy type.

```sql
SELECT policy_type, COUNT(*) AS total_policies
FROM policies
GROUP BY policy_type;
```

---

## Problem 12: Customers Registered After 2020
### Business Question
List customers who registered after 1st Jan 2020.

```sql
SELECT full_name, created_at
FROM customers
WHERE created_at > DATE '2020-01-01';
```

---

## ✅ Skills Covered in This Section
- Filtering customer & policy data
- Basic joins
- Aggregation with GROUP BY
- Business-driven conditions

---

📌 **Next Section:** Premium, Payments & Transactions  
This will introduce **financial calculations, missed payments, and revenue queries** using `payments` table.
