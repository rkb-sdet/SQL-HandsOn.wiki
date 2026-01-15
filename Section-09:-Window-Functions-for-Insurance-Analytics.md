# 🪟 Section 9: Window Functions for Insurance Analytics

**Domain:** Finance & Insurance  
**Difficulty:** Hard (Interview Favorite ⭐)  
**Tables Used:** customers, policies, payments, claims, agents, branches

> Window functions allow you to perform **advanced analytics without collapsing rows**, heavily used in **MIS dashboards, actuarial analysis, and leadership reporting**.

---

## Problem 1: Rank Policies by Premium Within Each Policy Type
### Business Question
Rank policies based on premium amount within each policy type.

```sql
SELECT policy_id, policy_type, premium_amount,
       RANK() OVER (PARTITION BY policy_type ORDER BY premium_amount DESC) AS premium_rank
FROM policies;
```

---

## Problem 2: Top 3 Highest Premium Policies per Policy Type
### Business Question
Identify top 3 policies by premium for each policy type.

```sql
SELECT *
FROM (
    SELECT policy_id, policy_type, premium_amount,
           ROW_NUMBER() OVER (PARTITION BY policy_type ORDER BY premium_amount DESC) AS rn
    FROM policies
) t
WHERE rn <= 3;
```

---

## Problem 3: Running Total of Premium Collected Per Policy
### Business Question
Calculate cumulative premium collected over time for each policy.

```sql
SELECT policy_id, payment_date, amount,
       SUM(amount) OVER (PARTITION BY policy_id ORDER BY payment_date) AS running_premium
FROM payments
WHERE status = 'SUCCESS';
```

---

## Problem 4: Customer Premium Contribution Percentage
### Business Question
Calculate each customer’s premium contribution percentage to total company premium.

```sql
SELECT c.customer_id, c.full_name,
       SUM(pay.amount) AS customer_premium,
       SUM(pay.amount) * 100.0 / SUM(SUM(pay.amount)) OVER () AS contribution_pct
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY c.customer_id, c.full_name;
```

---

## Problem 5: Policy Age Ranking
### Business Question
Rank policies based on how long they have been active.

```sql
SELECT policy_id, start_date,
       RANK() OVER (ORDER BY start_date) AS policy_age_rank
FROM policies;
```

---

## Problem 6: Claims Rank by Amount per Policy
### Business Question
Rank claims by amount within each policy.

```sql
SELECT claim_id, policy_id, claim_amount,
       RANK() OVER (PARTITION BY policy_id ORDER BY claim_amount DESC) AS claim_rank
FROM claims;
```

---

## Problem 7: First Claim Date per Policy
### Business Question
Identify the first claim date for each policy.

```sql
SELECT DISTINCT policy_id,
       FIRST_VALUE(claim_date) OVER (PARTITION BY policy_id ORDER BY claim_date) AS first_claim_date
FROM claims;
```

---

## Problem 8: Previous Payment Comparison (Lag)
### Business Question
Compare each payment amount with the previous payment for the same policy.

```sql
SELECT policy_id, payment_date, amount,
       LAG(amount) OVER (PARTITION BY policy_id ORDER BY payment_date) AS prev_amount,
       amount - LAG(amount) OVER (PARTITION BY policy_id ORDER BY payment_date) AS diff
FROM payments
WHERE status = 'SUCCESS';
```

---

## Problem 9: Claim Amount Trend (Lead)
### Business Question
Compare claim amount with next claim for the same policy.

```sql
SELECT policy_id, claim_date, claim_amount,
       LEAD(claim_amount) OVER (PARTITION BY policy_id ORDER BY claim_date) AS next_claim
FROM claims;
```

---

## Problem 10: Agent Premium Ranking Across Company
### Business Question
Rank agents based on total premium collected.

```sql
SELECT a.agent_id, a.agent_name,
       SUM(pay.amount) AS total_premium,
       RANK() OVER (ORDER BY SUM(pay.amount) DESC) AS agent_rank
FROM agents a
JOIN policies p ON a.agent_id = p.agent_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY a.agent_id, a.agent_name;
```

---

## Problem 11: Branch-wise Premium Share
### Business Question
Calculate each branch’s share of total premium.

```sql
SELECT b.branch_id, b.branch_name,
       SUM(pay.amount) AS branch_premium,
       SUM(pay.amount) * 100.0 / SUM(SUM(pay.amount)) OVER () AS premium_share_pct
FROM branches b
JOIN agents a ON b.branch_id = a.branch_id
JOIN policies p ON a.agent_id = p.agent_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY b.branch_id, b.branch_name;
```

---

## Problem 12: Detect Sudden Claim Spike
### Business Question
Detect claims where amount is greater than previous claim by more than 100%.

```sql
SELECT policy_id, claim_date, claim_amount
FROM (
    SELECT policy_id, claim_date, claim_amount,
           LAG(claim_amount) OVER (PARTITION BY policy_id ORDER BY claim_date) AS prev_claim
    FROM claims
) t
WHERE claim_amount > 2 * prev_claim;
```

---

## ✅ Skills Covered in This Section
- RANK, DENSE_RANK, ROW_NUMBER
- Running totals & cumulative analytics
- Percentage contribution
- LAG / LEAD for trend analysis
- Advanced reporting logic

---

📌 **Next Section:** CTEs (WITH Clause) for Complex Insurance Queries
