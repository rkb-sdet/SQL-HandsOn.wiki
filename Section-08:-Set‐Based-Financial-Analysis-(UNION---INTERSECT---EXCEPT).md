# 🔀 Section 8: Set-Based Financial Analysis (UNION / INTERSECT / EXCEPT)

**Domain:** Finance & Insurance  
**Difficulty:** Medium → Hard  
**Tables Used:** customers, policies, claims, payments, agents

> This section focuses on **set operations**, widely used in **audit, reconciliation, migration checks, and comparative reporting**.

---

## Problem 1: Customers with Policies OR Claims
### Business Question
Get all customers who either have at least one policy or have filed a claim.

```sql
SELECT customer_id FROM policies
UNION
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 2: Customers with Both Policies AND Claims
### Business Question
Identify customers who have policies and have also filed claims.

```sql
SELECT customer_id FROM policies
INTERSECT
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 3: Customers with Policies but No Claims
### Business Question
Find customers who have policies but never filed any claim.

```sql
SELECT customer_id FROM policies
EXCEPT
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 4: Policies with Payments OR Claims
### Business Question
List policies that have either premium payments or claims.

```sql
SELECT policy_id FROM payments
UNION
SELECT policy_id FROM claims;
```

---

## Problem 5: Policies with Both Payments AND Claims
### Business Question
Identify policies that have both premium payments and claims.

```sql
SELECT policy_id FROM payments
INTERSECT
SELECT policy_id FROM claims;
```

---

## Problem 6: Paid Policies Without Claims
### Business Question
Find policies that have payments but no claims.

```sql
SELECT policy_id FROM payments
EXCEPT
SELECT policy_id FROM claims;
```

---

## Problem 7: Agents with Sales OR Claims Experience
### Business Question
Identify agents who sold policies or whose policies resulted in claims.

```sql
SELECT agent_id FROM policies
UNION
SELECT p.agent_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 8: Agents with Sales AND Claims
### Business Question
Find agents whose sold policies have resulted in claims.

```sql
SELECT agent_id FROM policies
INTERSECT
SELECT p.agent_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 9: Agents with Sales but No Claims
### Business Question
Identify agents whose sold policies never resulted in claims.

```sql
SELECT agent_id FROM policies
EXCEPT
SELECT p.agent_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 10: Customers Paying Premium OR Filing Claims
### Business Question
List customers who either paid premium or filed claims.

```sql
SELECT p.customer_id FROM payments pay
JOIN policies p ON pay.policy_id = p.policy_id
UNION
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 11: Customers Paying Premium AND Filing Claims
### Business Question
Identify customers who both paid premium and filed claims.

```sql
SELECT p.customer_id FROM payments pay
JOIN policies p ON pay.policy_id = p.policy_id
INTERSECT
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## Problem 12: Customers Who Paid But Never Claimed
### Business Question
Find customers who paid premium but never filed claims.

```sql
SELECT p.customer_id FROM payments pay
JOIN policies p ON pay.policy_id = p.policy_id
EXCEPT
SELECT p.customer_id
FROM claims c
JOIN policies p ON c.policy_id = p.policy_id;
```

---

## ✅ Skills Covered in This Section
- UNION vs UNION ALL
- INTERSECT logic
- EXCEPT for exclusions
- Reconciliation-style SQL
- Audit & migration validation queries

---

📌 **Next Section:** Window Functions for Insurance Analytics
