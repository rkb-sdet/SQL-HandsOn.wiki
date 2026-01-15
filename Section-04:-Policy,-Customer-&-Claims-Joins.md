# 🔗 Section 4: Policy, Customer & Claims Joins

**Domain:** Finance & Insurance  
**Difficulty:** Medium → Hard  
**Tables Used:** customers, policies, claims

> This section focuses on **relational integrity, multi-table joins, and operational data quality checks** commonly used in insurance systems.

---

## Problem 1: Customer–Policy–Claim Mapping
### Business Question
Show customer name, policy ID, and claim ID for all claims.

```sql
SELECT c.full_name, p.policy_id, cl.claim_id
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id;
```

---

## Problem 2: Policies with Approved Claims
### Business Question
List policies that have at least one approved claim.

```sql
SELECT DISTINCT p.policy_id
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_status = 'APPROVED';
```

---

## Problem 3: Customers with Active Policies but No Claims
### Business Question
Find customers who have active policies but have never filed a claim.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id AND p.status = 'ACTIVE'
LEFT JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_id IS NULL;
```

---

## Problem 4: Claims with Customer Details
### Business Question
Fetch claim details along with customer name and city.

```sql
SELECT cl.claim_id, cl.claim_amount, c.full_name, c.city
FROM claims cl
JOIN policies p ON cl.policy_id = p.policy_id
JOIN customers c ON p.customer_id = c.customer_id;
```

---

## Problem 5: Policies with Multiple Claims
### Business Question
Identify policies that have more than one claim.

```sql
SELECT p.policy_id, COUNT(cl.claim_id) AS claim_count
FROM policies p
JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY p.policy_id
HAVING COUNT(cl.claim_id) > 1;
```

---

## Problem 6: Customers with Rejected Claims
### Business Question
List customers who have at least one rejected claim.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_status = 'REJECTED';
```

---

## Problem 7: Active Policies Without Claims
### Business Question
Find active policies for which no claim has been filed.

```sql
SELECT p.policy_id
FROM policies p
LEFT JOIN claims cl ON p.policy_id = cl.policy_id
WHERE p.status = 'ACTIVE'
  AND cl.claim_id IS NULL;
```

---

## Problem 8: Claim Count per Customer
### Business Question
Calculate total number of claims filed by each customer.

```sql
SELECT c.customer_id, c.full_name, COUNT(cl.claim_id) AS total_claims
FROM customers c
LEFT JOIN policies p ON c.customer_id = p.customer_id
LEFT JOIN claims cl ON p.policy_id = cl.policy_id
GROUP BY c.customer_id, c.full_name;
```

---

## Problem 9: Customers with Claims Exceeding Policy Premium
### Business Question
Identify customers whose claim amount exceeded their policy premium.

```sql
SELECT DISTINCT c.customer_id, c.full_name
FROM customers c
JOIN policies p ON c.customer_id = p.customer_id
JOIN claims cl ON p.policy_id = cl.policy_id
WHERE cl.claim_amount > p.premium_amount;
```

---

## Problem 10: Claims on Expired Policies
### Business Question
Find claims that were filed against expired policies.

```sql
SELECT cl.claim_id, p.policy_id
FROM claims cl
JOIN policies p ON cl.policy_id = p.policy_id
WHERE p.status = 'EXPIRED';
```

---

## Problem 11: Customers with Both Active and Expired Policies
### Business Question
Identify customers who have both active and expired policies.

```sql
SELECT customer_id
FROM policies
GROUP BY customer_id
HAVING SUM(CASE WHEN status = 'ACTIVE' THEN 1 ELSE 0 END) > 0
   AND SUM(CASE WHEN status = 'EXPIRED' THEN 1 ELSE 0 END) > 0;
```

---

## Problem 12: Claims Without Customer KYC Verified
### Business Question
Find claims filed by customers whose KYC is not VERIFIED.

```sql
SELECT cl.claim_id, c.full_name, c.kyc_status
FROM claims cl
JOIN policies p ON cl.policy_id = p.policy_id
JOIN customers c ON p.customer_id = c.customer_id
WHERE c.kyc_status <> 'VERIFIED';
```

---

## ✅ Skills Covered in This Section
- Multi-table joins (INNER / LEFT)
- Detecting missing or orphan records
- Data integrity & audit checks
- Cross-entity business logic

---

📌 **Next Section:** Agent, Branch & Sales Performance
