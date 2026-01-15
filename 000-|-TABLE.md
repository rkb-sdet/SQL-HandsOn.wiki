# 🏦 Finance & Insurance SQL – Master Practice Dataset

This document defines a **single reusable database schema** for **all practice levels (easy → advanced)** across the course.

✅ Designed for **finance & insurance domain**  
✅ Supports **customers, policies, premiums, claims, agents, branches, payments, fraud & audit use-cases**  
✅ Use these tables **unchanged** throughout all sections

---

## 1️⃣ customers
```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    dob DATE,
    gender CHAR(1),
    city VARCHAR(50),
    state VARCHAR(50),
    kyc_status VARCHAR(20), -- VERIFIED / PENDING / REJECTED
    created_at DATE
);
```

```sql
INSERT INTO customers VALUES
(1,'Amit Sharma','1985-04-12','M','Delhi','Delhi','VERIFIED','2019-01-10'),
(2,'Neha Verma','1992-09-23','F','Mumbai','Maharashtra','VERIFIED','2020-03-18'),
(3,'Rohit Mehta','1978-11-02','M','Pune','Maharashtra','PENDING','2018-07-25'),
(4,'Kavita Iyer','1989-06-15','F','Chennai','Tamil Nadu','VERIFIED','2021-02-01'),
(5,'Suresh Rao','1968-01-08','M','Bangalore','Karnataka','REJECTED','2017-05-12');
```

---

## 2️⃣ branches
```sql
CREATE TABLE branches (
    branch_id INT PRIMARY KEY,
    branch_name VARCHAR(50),
    city VARCHAR(50),
    state VARCHAR(50)
);
```

```sql
INSERT INTO branches VALUES
(101,'Delhi Central','Delhi','Delhi'),
(102,'Mumbai South','Mumbai','Maharashtra'),
(103,'Pune East','Pune','Maharashtra'),
(104,'Chennai Main','Chennai','Tamil Nadu');
```

---

## 3️⃣ agents
```sql
CREATE TABLE agents (
    agent_id INT PRIMARY KEY,
    agent_name VARCHAR(100),
    branch_id INT,
    join_date DATE,
    status VARCHAR(20), -- ACTIVE / INACTIVE
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id)
);
```

```sql
INSERT INTO agents VALUES
(201,'Rahul Khanna',101,'2018-01-10','ACTIVE'),
(202,'Priya Nair',102,'2019-06-15','ACTIVE'),
(203,'Ankit Jain',103,'2020-08-20','INACTIVE'),
(204,'Meena Das',104,'2021-04-12','ACTIVE');
```

---

## 4️⃣ policies
```sql
CREATE TABLE policies (
    policy_id INT PRIMARY KEY,
    customer_id INT,
    agent_id INT,
    policy_type VARCHAR(50), -- LIFE / HEALTH / MOTOR / HOME
    sum_assured DECIMAL(12,2),
    premium_amount DECIMAL(10,2),
    start_date DATE,
    end_date DATE,
    status VARCHAR(20), -- ACTIVE / EXPIRED / CANCELLED
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (agent_id) REFERENCES agents(agent_id)
);
```

```sql
INSERT INTO policies VALUES
(301,1,201,'LIFE',5000000,25000,'2019-02-01','2039-02-01','ACTIVE'),
(302,2,202,'HEALTH',1000000,18000,'2020-04-10','2025-04-10','ACTIVE'),
(303,3,201,'MOTOR',800000,12000,'2018-09-01','2019-09-01','EXPIRED'),
(304,4,204,'HOME',3000000,22000,'2021-03-01','2041-03-01','ACTIVE'),
(305,5,202,'LIFE',2000000,30000,'2017-06-01','2037-06-01','ACTIVE');
```

---

## 5️⃣ payments
```sql
CREATE TABLE payments (
    payment_id INT PRIMARY KEY,
    policy_id INT,
    payment_date DATE,
    amount DECIMAL(10,2),
    payment_mode VARCHAR(30), -- UPI / CARD / NETBANKING
    status VARCHAR(20), -- SUCCESS / FAILED
    FOREIGN KEY (policy_id) REFERENCES policies(policy_id)
);
```

```sql
INSERT INTO payments VALUES
(401,301,'2024-01-01',25000,'UPI','SUCCESS'),
(402,302,'2024-01-05',18000,'CARD','SUCCESS'),
(403,305,'2024-01-10',30000,'NETBANKING','FAILED'),
(404,301,'2023-01-01',25000,'UPI','SUCCESS'),
(405,304,'2024-01-15',22000,'CARD','SUCCESS');
```

---

## 6️⃣ claims
```sql
CREATE TABLE claims (
    claim_id INT PRIMARY KEY,
    policy_id INT,
    claim_date DATE,
    claim_amount DECIMAL(12,2),
    claim_status VARCHAR(20), -- APPROVED / REJECTED / PENDING
    processed_date DATE,
    FOREIGN KEY (policy_id) REFERENCES policies(policy_id)
);
```

```sql
INSERT INTO claims VALUES
(501,302,'2022-08-10',150000,'APPROVED','2022-08-25'),
(502,303,'2019-02-15',400000,'REJECTED','2019-03-01'),
(503,305,'2021-06-20',800000,'PENDING',NULL),
(504,302,'2023-11-12',200000,'APPROVED','2023-12-01');
```

---

## 7️⃣ audit_logs
```sql
CREATE TABLE audit_logs (
    audit_id INT PRIMARY KEY,
    entity_name VARCHAR(50),
    entity_id INT,
    action VARCHAR(20), -- INSERT / UPDATE / DELETE
    action_date DATE
);
```

```sql
INSERT INTO audit_logs VALUES
(601,'POLICY',301,'UPDATE','2024-01-01'),
(602,'CLAIM',501,'INSERT','2022-08-10'),
(603,'PAYMENT',403,'INSERT','2024-01-10');
```

---

## 🎯 Coverage Across Difficulty Levels

| Level | Supported Scenarios |
|------|--------------------|
| Easy | SELECT, WHERE, ORDER BY, DISTINCT |
| Medium | JOINS, GROUP BY, HAVING |
| Hard | Subqueries, Window Functions |
| Advanced | Fraud detection, audit, analytics |

---

## ✅ This Dataset Will Be Used For
- Customer & policy analytics
- Premium & payment tracking
- Claims & fraud detection
- Agent & branch performance
- Interview-level SQL problems

---

📌 **Next step**: Using this schema, we will start with **Section 1: Customer & Policy Queries (Easy → Medium)** and build up progressively without changing tables.
