# 🧾 Section 3: Claims Analysis

**Domain:** Finance & Insurance  
**Difficulty:** Medium → Hard  
**Tables Used:** claims, policies, customers

> This section focuses on **claims behavior, loss analysis, and operational reporting**, which are critical for insurance risk, underwriting, and audit teams.

---

## Problem 1: All Insurance Claims
### Business Question
Fetch all insurance claims filed in the system.

```sql
SELECT *
FROM claims;
```

---

## Problem 2: Approved Claims
### Business Question
List all claims that were approved.

```sql
SELECT claim_id, policy_id, claim_amount, claim_date
FROM claims
WHERE claim_status = 'APPROVED';
```

---

## Problem 3: Rejected Claims
### Business Question
Identify claims that were rejected.

```sql
SELECT claim_id, policy_id, claim_amount
FROM claims
WHERE claim_status = 'REJECTED';
```

---

## Problem 4: Pending Claims
### Business Question
Find claims that are still pending.

```sql
SELECT claim_id, policy_id, claim_amount, claim_date
FROM claims
WHERE claim_status = 'PENDING';
```

---

## Problem 5: Total Claim Amount Paid
### Business Question
Calculate total claim amount paid for approved claims.

```sql
SELECT SUM(claim_amount) AS total_claims_paid
FROM claims
WHERE claim_status = 'APPROVED';
```

---

## Problem 6: Claim Count per Policy
### Business Question
Find number of claims filed for each policy.

```sql
SELECT policy_id, COUNT(*) AS total_claims
FROM claims
GROUP BY policy_id;
```

---

## Problem 7: High-Value Claims
### Business Question
List claims where claim amount exceeds 500,000.

```sql
SELECT claim_id, policy_id, claim_amount
FROM claims
WHERE claim_amount > 500000;
```

---

## Problem 8: Customers Who Filed Claims
### Business Question
Display customer names who have filed at least one claim.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id;
```

---

## Problem 9: Policies Without Any Claims
### Business Question
Identify policies for which no claims have been filed.

```sql
SELECT p.policy_id
FROM policies p
LEFT JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_id IS NULL;
```

---

## Problem 10: Average Claim Amount per Policy
### Business Question
Calculate average claim amount for each policy.

```sql
SELECT policy_id, AVG(claim_amount) AS avg_claim_amount
FROM claims
GROUP BY policy_id;
```

---

## Problem 11: Claims Filed Within Policy Period
### Business Question
Identify claims that were filed within the active policy period.

```sql
SELECT cl.claim_id, cl.policy_id
FROM claims cl
JOIN policies p ON cl.policy_id = p.policy_id
WHERE cl.claim_date BETWEEN p.start_date AND p.end_date;
```

---

## Problem 12: Claim Settlement Time
### Business Question
Calculate number of days taken to process approved claims.

```sql
SELECT claim_id,
       processed_date - claim_date AS processing_days
FROM claims
WHERE claim_status = 'APPROVED';
```

---

## Problem 13: Customers with Multiple Claims
### Business Question
Identify customers who have filed more than one claim.

```sql
SELECT c.customer_id, c.full_name, COUNT(cl.claim_id) AS total_claims
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY c.customer_id, c.full_name
HAVING COUNT(cl.claim_id) > 1;
```

---

## Problem 14: Claim Ratio per Policy
### Business Question
Calculate claim-to-premium ratio for each policy.

```sql
SELECT p.policy_id,
       SUM(cl.claim_amount) / p.premium_amount AS claim_ratio
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY p.policy_id, p.premium_amount;
```

---

## ✅ Skills Covered in This Section
- Claims approval & rejection analysis
- Loss and risk metrics
- Policy-level claim behavior
- Multi-table joins
- Business KPIs for insurance analytics

---

📌 **Next Section:** Agent, Branch & Sales Performance  
Focus on **agent productivity, branch-wise performance, and sales analytics**.
