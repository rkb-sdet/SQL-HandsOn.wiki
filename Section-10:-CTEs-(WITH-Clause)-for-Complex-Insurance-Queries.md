# 🧩 Section 10: CTEs (WITH Clause) for Complex Insurance Queries

**Domain:** Finance & Insurance  
**Difficulty:** Advanced / Pro Level  
**Tables Used:** customers, policies, payments, claims, agents, branches

> CTEs (Common Table Expressions) are used to **break complex business logic into readable, maintainable blocks**. This section reflects **real production SQL**.

---

## Problem 1: Customer-wise Total Premium and Total Claims
### Business Question
Get total premium paid and total claim amount for each customer.

```sql
WITH premium_cte AS (
    SELECT p.customer_id, SUM(pay.amount) AS total_premium
    FROM policies p
    JOIN payments pay ON p.policy_id = pay.policy_id
    WHERE pay.status = 'SUCCESS'
    GROUP BY p.customer_id
),
claim_cte AS (
    SELECT p.customer_id, SUM(c.claim_amount) AS total_claim
    FROM policies p
    JOIN claims c ON p.policy_id = c.policy_id
    GROUP BY p.customer_id
)
SELECT c.customer_id, c.full_name,
       COALESCE(pr.total_premium, 0) AS total_premium,
       COALESCE(cl.total_claim, 0) AS total_claim
FROM customers c
LEFT JOIN premium_cte pr ON c.customer_id = pr.customer_id
LEFT JOIN claim_cte cl ON c.customer_id = cl.customer_id;
```

---

## Problem 2: Loss Ratio by Policy
### Business Question
Calculate loss ratio (claims / premium) for each policy.

```sql
WITH premium_cte AS (
    SELECT policy_id, SUM(amount) AS total_premium
    FROM payments
    WHERE status = 'SUCCESS'
    GROUP BY policy_id
),
claim_cte AS (
    SELECT policy_id, SUM(claim_amount) AS total_claim
    FROM claims
    GROUP BY policy_id
)
SELECT p.policy_id,
       cl.total_claim / pr.total_premium AS loss_ratio
FROM policies p
JOIN premium_cte pr ON p.policy_id = pr.policy_id
LEFT JOIN claim_cte cl ON p.policy_id = cl.policy_id;
```

---

## Problem 3: Identify Loss-Making Customers
### Business Question
Find customers whose total claims exceed total premium paid.

```sql
WITH customer_financials AS (
    SELECT c.customer_id,
           SUM(pay.amount) AS total_premium,
           SUM(cl.claim_amount) AS total_claim
    FROM customers c
    JOIN policies p ON c.customer_id = p.customer_id
    LEFT JOIN payments pay ON p.policy_id = pay.policy_id AND pay.status = 'SUCCESS'
    LEFT JOIN claims cl ON p.policy_id = cl.policy_id
    GROUP BY c.customer_id
)
SELECT customer_id
FROM customer_financials
WHERE total_claim > total_premium;
```

---

## Problem 4: Agent-wise Business with Risk Flag
### Business Question
Calculate agent premium, claims, and risk flag.

```sql
WITH agent_business AS (
    SELECT a.agent_id,
           SUM(pay.amount) AS total_premium,
           SUM(cl.claim_amount) AS total_claim
    FROM agents a
    JOIN policies p ON a.agent_id = p.agent_id
    LEFT JOIN payments pay ON p.policy_id = pay.policy_id AND pay.status = 'SUCCESS'
    LEFT JOIN claims cl ON p.policy_id = cl.policy_id
    GROUP BY a.agent_id
)
SELECT agent_id, total_premium, total_claim,
       CASE WHEN total_claim > total_premium THEN 'HIGH RISK'
            ELSE 'LOW RISK' END AS risk_flag
FROM agent_business;
```

---

## Problem 5: Branch-wise Loss Ratio
### Business Question
Calculate loss ratio for each branch.

```sql
WITH branch_premium AS (
    SELECT b.branch_id, SUM(pay.amount) AS total_premium
    FROM branches b
    JOIN agents a ON b.branch_id = a.branch_id
    JOIN policies p ON a.agent_id = p.agent_id
    JOIN payments pay ON p.policy_id = pay.policy_id
    WHERE pay.status = 'SUCCESS'
    GROUP BY b.branch_id
),
branch_claims AS (
    SELECT b.branch_id, SUM(c.claim_amount) AS total_claim
    FROM branches b
    JOIN agents a ON b.branch_id = a.branch_id
    JOIN policies p ON a.agent_id = p.agent_id
    JOIN claims c ON p.policy_id = c.policy_id
    GROUP BY b.branch_id
)
SELECT bp.branch_id,
       bc.total_claim / bp.total_premium AS loss_ratio
FROM branch_premium bp
JOIN branch_claims bc ON bp.branch_id = bc.branch_id;
```

---

## Problem 6: Customers with Multiple Policies and Claims
### Business Question
Find customers who have more than one policy and at least one claim.

```sql
WITH multi_policy_customers AS (
    SELECT customer_id
    FROM policies
    GROUP BY customer_id
    HAVING COUNT(policy_id) > 1
)
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN multi_policy_customers mp ON c.customer_id = mp.customer_id
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id;
```

---

## Problem 7: Policy Lifecycle Summary
### Business Question
Create a lifecycle summary for each policy.

```sql
WITH policy_payments AS (
    SELECT policy_id, COUNT(*) AS payment_count
    FROM payments
    WHERE status = 'SUCCESS'
    GROUP BY policy_id
),
policy_claims AS (
    SELECT policy_id, COUNT(*) AS claim_count
    FROM claims
    GROUP BY policy_id
)
SELECT p.policy_id,
       COALESCE(pp.payment_count, 0) AS total_payments,
       COALESCE(pc.claim_count, 0) AS total_claims
FROM policies p
LEFT JOIN policy_payments pp ON p.policy_id = pp.policy_id
LEFT JOIN policy_claims pc ON p.policy_id = pc.policy_id;
```

---

## Problem 8: High Exposure, Low Premium Policies
### Business Question
Identify policies with high sum assured but low premium compared to average.

```sql
WITH avg_premium AS (
    SELECT AVG(premium_amount) AS avg_premium
    FROM policies
)
SELECT policy_id, sum_assured, premium_amount
FROM policies
WHERE sum_assured > 3000000
  AND premium_amount < (SELECT avg_premium FROM avg_premium);
```

---

## Problem 9: Repeat Claim Customers
### Business Question
Find customers who filed more than one claim.

```sql
WITH claim_counts AS (
    SELECT p.customer_id, COUNT(c.claim_id) AS claim_count
    FROM policies p
    JOIN claims c ON p.policy_id = c.policy_id
    GROUP BY p.customer_id
)
SELECT c.customer_id, c.full_name
FROM customers c
JOIN claim_counts cc ON c.customer_id = cc.customer_id
WHERE cc.claim_count > 1;
```

---

## Problem 10: Portfolio Health Summary
### Business Question
Create portfolio-level KPIs.

```sql
WITH portfolio AS (
    SELECT SUM(pay.amount) AS total_premium,
           SUM(cl.claim_amount) AS total_claim
    FROM policies p
    LEFT JOIN payments pay ON p.policy_id = pay.policy_id AND pay.status = 'SUCCESS'
    LEFT JOIN claims cl ON p.policy_id = cl.policy_id
)
SELECT total_premium, total_claim,
       total_claim / total_premium AS portfolio_loss_ratio
FROM portfolio;
```

---

## ✅ Skills Covered in This Section
- Multi-CTE query design
- Financial & risk modeling
- Readable production SQL
- Portfolio-level analytics
- Interview & on-job SQL mastery

---

🎯 **You have now completed the SQL Hands-On Journey (Zero → Pro)**