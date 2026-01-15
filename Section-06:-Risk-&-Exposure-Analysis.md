# ⚠️ Section 6: Risk & Exposure Analysis

**Domain:** Finance & Insurance  
**Difficulty:** Hard  
**Tables Used:** customers, policies, claims, payments

> This section focuses on **risk measurement, exposure analysis, and loss identification**, commonly used by **risk, actuarial, underwriting, and analytics teams**.

---

## Problem 1: High Sum Assured Policies
### Business Question
Identify policies with sum assured greater than 3,000,000.

```sql
SELECT policy_id, policy_type, sum_assured
FROM policies
WHERE sum_assured > 3000000;
```

---

## Problem 2: Exposure by Policy Type
### Business Question
Calculate total sum assured exposure for each policy type.

```sql
SELECT policy_type, SUM(sum_assured) AS total_exposure
FROM policies
GROUP BY policy_type;
```

---

## Problem 3: Exposure by State
### Business Question
Find total insurance exposure by customer state.

```sql
SELECT c.state, SUM(p.sum_assured) AS state_exposure
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
GROUP BY c.state;
```

---

## Problem 4: Claim-to-Premium Ratio (Risk Indicator)
### Business Question
Calculate claim-to-premium ratio for each policy.

```sql
SELECT p.policy_id,
       SUM(cl.claim_amount) / p.premium_amount AS claim_premium_ratio
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY p.policy_id, p.premium_amount;
```

---

## Problem 5: Loss-Making Policies
### Business Question
Identify policies where total claim amount exceeds total premium collected.

```sql
SELECT p.policy_id
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY p.policy_id
HAVING SUM(cl.claim_amount) > SUM(pay.amount);
```

---

## Problem 6: Customers with High Claim Frequency
### Business Question
Find customers who have filed more than one claim.

```sql
SELECT c.customer_id, c.full_name, COUNT(cl.claim_id) AS claim_count
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY c.customer_id, c.full_name
HAVING COUNT(cl.claim_id) > 1;
```

---

## Problem 7: Policies with Claims Soon After Purchase
### Business Question
Identify policies where a claim was filed within 90 days of policy start date.

```sql
SELECT cl.claim_id, p.policy_id
FROM claims cl
JOIN policies p ON cl.policy_id = p.policy_id
WHERE cl.claim_date <= p.start_date + INTERVAL '90' DAY;
```

---

## Problem 8: Customers with High Risk Profile
### Business Question
Identify customers with rejected KYC and at least one claim.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE c.kyc_status = 'REJECTED';
```

---

## Problem 9: Exposure vs Claims by Policy Type
### Business Question
Compare exposure and total claims for each policy type.

```sql
SELECT p.policy_type,
       SUM(p.sum_assured) AS total_exposure,
       SUM(cl.claim_amount) AS total_claims
FROM policies p
LEFT JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY p.policy_type;
```

---

## Problem 10: Unpaid Exposure Risk
### Business Question
Identify active policies with no successful premium payment.

```sql
SELECT p.policy_id, p.sum_assured
FROM policies p
LEFT JOIN payments pay ON p.policy_id = pay.policy_id AND pay.status = 'SUCCESS'
WHERE p.status = 'ACTIVE'
  AND pay.payment_id IS NULL;
```

---

## Problem 11: Customer Risk Flag
### Business Question
Flag customers as HIGH RISK if total claims exceed 500,000.

```sql
SELECT c.customer_id, c.full_name,
       CASE WHEN SUM(cl.claim_amount) > 500000 THEN 'HIGH RISK'
            ELSE 'LOW RISK'
       END AS risk_flag
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY c.customer_id, c.full_name;
```

---

## Problem 12: Region-wise Loss Ratio
### Business Question
Calculate loss ratio (claims / premium) for each state.

```sql
SELECT c.state,
       SUM(cl.claim_amount) / SUM(pay.amount) AS loss_ratio
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
JOIN payments pay ON p.policy_id = pay.policy_id
WHERE pay.status = 'SUCCESS'
GROUP BY c.state;
```

---

## ✅ Skills Covered in This Section
- Exposure calculation
- Risk identification & flagging
- Loss ratio analysis
- Fraud & underwriting signals
- Advanced business logic in SQL

---

📌 **Next Section:** Subqueries in Finance Use-Cases
