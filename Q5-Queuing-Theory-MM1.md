# Q5: Queuing Theory — M/M/1 Model (Single Server Queue)

## Problem

A self-service supermarket store employs **one cashier**. Customers arrive at an average of **9 customers every 5 minutes**. The cashier can serve **10 customers in 5 minutes**. Assuming **Poisson distribution** for arrival rate and **exponential distribution** for service time, find:

1. Average number of customers in the system (Ls)
2. Average number of customers in the queue / average queue length (Lq)
3. Average time a customer spends in the system (Ws)
4. Average time a customer waits before being served (Wq)

---

## What is M/M/1 Queue?

**M/M/1** notation means:

- **M** = Markovian (Poisson) arrivals
- **M** = Markovian (Exponential) service
- **1** = Single server

**Condition for stability:** lambda < mu (arrival rate < service rate)

---

## Given Data

- Arrival rate: 9 customers per 5 minutes
- Service rate: 10 customers per 5 minutes

**Convert to per-minute rates:**

```
lambda (arrival rate) = 9/5 = 1.8 customers/minute
mu (service rate) = 10/5 = 2 customers/minute
```

**Check stability:** lambda (1.8) < mu (2) ✓ System is stable.

**Traffic intensity (rho):**

```
rho = lambda/mu = 1.8/2 = 0.9
```

---

## Solution

### 1. Average Number of Customers in the System (Ls)

```
Ls = rho / (1 - rho) = 0.9 / 0.1 = 9
```

---

### 2. Average Number of Customers in the Queue (Lq)

```
Lq = Ls - rho = 9 - 0.9 = 8.1
```

---

### 3. Average Time a Customer Spends in the System (Ws)

```
Ws = Ls / lambda = 9 / 1.8 = 5 minutes
```

---

### 4. Average Time a Customer Waits Before Being Served (Wq)

```
Wq = Ws - 1/mu = 5 - 1/2 = 5 - 0.5 = 4.5 minutes
```

---

## Summary Table

| S.No | Measure                        | Formula                  | Calculation | Result            |
| ---- | ------------------------------ | ------------------------ | ----------- | ----------------- |
| 1    | Avg customers in system (Ls)   | lambda/(mu-lambda)       | 1.8/(2-1.8) | **9 customers**   |
| 2    | Avg customers in queue (Lq)    | lambda^2/[mu(mu-lambda)] | 3.24/0.4    | **8.1 customers** |
| 3    | Avg time in system (Ws)        | 1/(mu-lambda)            | 1/0.2       | **5 minutes**     |
| 4    | Avg waiting time in queue (Wq) | lambda/[mu(mu-lambda)]   | 1.8/0.4     | **4.5 minutes**   |

---

## All M/M/1 Formulas (Quick Reference)

| Symbol | Name                            | Formula                  | Alternative   |
| ------ | ------------------------------- | ------------------------ | ------------- |
| lambda | Arrival rate                    | Given                    |               |
| mu     | Service rate                    | Given                    |               |
| rho    | Traffic intensity / Utilization | lambda/mu                |               |
| P0     | Probability system is empty     | 1 - rho                  | 1 - lambda/mu |
| Pn     | Probability of n customers      | (1-rho)\*rho^n           |               |
| Ls     | Avg # in system                 | lambda/(mu-lambda)       | rho/(1-rho)   |
| Lq     | Avg # in queue                  | lambda^2/[mu(mu-lambda)] | rho^2/(1-rho) |
| Ws     | Avg time in system              | 1/(mu-lambda)            | Ls/lambda     |
| Wq     | Avg wait in queue               | lambda/[mu(mu-lambda)]   | Lq/lambda     |

### Little's Law (connects L and W):

```
Ls = lambda * Ws
Lq = lambda * Wq
```

### Relationship between system and queue:

```
Ls = Lq + rho        (or Lq + lambda/mu)
Ws = Wq + 1/mu       (queue wait + service time)
```

---

## Interpretation of Results

- **Ls = 9:** On average, 9 customers are in the store (waiting + being served)
- **Lq = 8.1:** On average, 8.1 customers are waiting in line
- **Ws = 5 min:** A customer spends 5 minutes total (waiting + service)
- **Wq = 4.5 min:** A customer waits 4.5 minutes before reaching cashier
- **Service time = 0.5 min** (1/mu = 1/2 = 0.5 min per customer)

Note: High values because rho = 0.9 (system 90% utilized). Small change in arrival/service rate causes big impact when rho is close to 1.

---

## Common Exam Variations

### If asked: "Probability that there are more than n customers"

```
P(N > n) = rho^(n+1)
```

### If asked: "Probability that a customer has to wait"

```
P(wait) = rho = lambda/mu
```

In our example: P(wait) = 0.9 = 90%

### If asked: "Probability of exactly n customers in system"

```
Pn = (1 - rho) * rho^n
```

Example: P(3 customers) = (1-0.9) _ 0.9^3 = 0.1 _ 0.729 = 0.0729 = 7.29%
