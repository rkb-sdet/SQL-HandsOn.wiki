# 🪜 Section 7: Subqueries in Finance & Insurance Use-Cases

**Domain:** Finance & Insurance  
**Difficulty:** Hard  
**Tables Used:** customers, policies, payments, claims, agents

> This section focuses on **nested business logic using subqueries**, a critical skill for **interviews, analytics, and complex reporting** in finance & insurance.

---

## Problem 1: Customers Paying More Than Average Premium
### Business Question
Identify customers whose policy premium is higher than the average premium.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
WHERE p.premium_amount > (
    SELECT AVG(premium_amount)
    FROM policies
);
```

---

## Problem 2: Policies with Highest Premium
### Business Question
Find policy details having the maximum premium amount.

```sql
SELECT policy_id, policy_type, premium_amount
FROM policies
WHERE premium_amount = (
    SELECT MAX(premium_amount)
    FROM policies
);
```

---

## Problem 3: Customers with Premium Higher Than Their City Average
### Business Question
Find customers whose premium is higher than the average premium of their city.

```sql
SELECT DISTINCT c.customer_id, c.full_name, c.city
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
WHERE p.premium_amount > (
    SELECT AVG(p2.premium_amount)
    FROM policies p2
    JOIN customers c2 ON p2.customer_id = c2.customer_id
    WHERE c2.city = c.city
);
```

---

## Problem 4: Agents Selling Above Average Number of Policies
### Business Question
Identify agents who sold more policies than the average policies sold per agent.

```sql
SELECT a.agent_id, a.agent_name
FROM agents a
JOIN policies p ON a.agent_id = p.agent_id
GROUP BY a.agent_id, a.agent_name
HAVING COUNT(p.policy_id) > (
    SELECT AVG(policy_count)
    FROM (
        SELECT COUNT(*) AS policy_count
        FROM policies
        GROUP BY agent_id
    ) t
);
```

---

## Problem 5: Policies with Claims Greater Than Policy Average
### Business Question
Find policies where total claim amount is greater than the average claim amount across all policies.

```sql
SELECT policy_id
FROM claims
GROUP BY policy_id
HAVING SUM(claim_amount) > (
    SELECT AVG(total_claim)
    FROM (
        SELECT SUM(claim_amount) AS total_claim
        FROM claims
        GROUP BY policy_id
    ) x
);
```

---

## Problem 6: Customers with Highest Total Claim Amount
### Business Question
Identify customers who have the highest total claim amount.

```sql
SELECT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY c.customer_id, c.full_name
HAVING SUM(cl.claim_amount) = (
    SELECT MAX(total_claim)
    FROM (
        SELECT SUM(claim_amount) AS total_claim
        FROM claims
        GROUP BY policy_id
    ) y
);
```

---

## Problem 7: Policies Without Any Payments
### Business Question
Find policies that have no payment records.

```sql
SELECT policy_id
FROM policies
WHERE policy_id NOT IN (
    SELECT DISTINCT policy_id
    FROM payments
);
```

---

## Problem 8: Customers Who Never Filed a Claim
### Business Question
Identify customers who never filed any claim.

```sql
SELECT customer_id, full_name
FROM customers
WHERE customer_id NOT IN (
    SELECT DISTINCT p.customer_id
    FROM policies p
    JOIN claims cl ON p.policy_id = cl.policy_id
);
```

---

## Problem 9: Policies with Claims Above Policy-Type Average
### Business Question
Find policies whose claim amount is higher than the average claim amount for their policy type.

```sql
SELECT DISTINCT p.policy_id
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_amount > (
    SELECT AVG(cl2.claim_amount)
    FROM claims cl2
    JOIN policies p2 ON cl2.policy_id = p2.policy_id
    WHERE p2.policy_type = p.policy_type
);
```

---

## Problem 10: Agents with No Claims on Their Sold Policies
### Business Question
Identify agents whose sold policies have never resulted in a claim.

```sql
SELECT a.agent_id, a.agent_name
FROM agents a
WHERE a.agent_id NOT IN (
    SELECT DISTINCT p.agent_id
    FROM policies p
    JOIN claims cl ON p.policy_id = cl.policy_id
);
```

---

## Problem 11: Customers Paying Maximum Premium Per Policy Type
### Business Question
Find customers paying the maximum premium within each policy type.

```sql
SELECT DISTINCT c.customer_id, c.full_name, p.policy_type
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
WHERE p.premium_amount = (
    SELECT MAX(p2.premium_amount)
    FROM policies p2
    WHERE p2.policy_type = p.policy_type
);
```

---

## Problem 12: Policies with Premium Below Company Average But Claims Exist
### Business Question
Identify policies where premium is below company average but at least one claim exists.

```sql
SELECT DISTINCT p.policy_id
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE p.premium_amount < (
    SELECT AVG(premium_amount)
    FROM policies
);
```

---

## ✅ Skills Covered in This Section
- Scalar subqueries
- Correlated subqueries
- Subqueries in WHERE & HAVING
- Nested aggregation logic
- Interview-grade SQL problem solving

---

📌 **Next Section:** Set-Based Financial Analysis (UNION / INTERSECT / EXCEPT)
