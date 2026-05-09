# Q1: Steps in Formulating a Linear Programming Problem (LPP)

## What is Linear Programming?

Linear Programming (LP) is a mathematical optimization technique used to find the **best outcome** (maximum profit or minimum cost) subject to a set of **linear constraints**. All relationships are linear (straight-line).

---

## Steps in Formulating an LPP

### Step 1: Identify the Decision Variables

- Determine the **unknowns** that need to be decided.
- Represent them as `x1, x2, x3, ...` (or `x, y, z`).
- These are the quantities you want to find.

> Example: How many units of Product A and Product B to produce?
> `x1` = units of Product A, `x2` = units of Product B

---

### Step 2: Identify the Objective Function

- Define what you want to **maximize** (profit, revenue) or **minimize** (cost, time).
- Express it as a **linear function** of decision variables.

> General Form:
> **Maximize** Z = c1*x1 + c2*x2 + ... + cn*xn
> or
> **Minimize** Z = c1*x1 + c2*x2 + ... + cn*xn

Where c1, c2... are the **coefficients** (profit/cost per unit).

---

### Step 3: Identify the Constraints

- List all **limitations/restrictions** on resources (labor, material, machine hours, budget).
- Express each constraint as a **linear inequality** or **equation**.

> General Form:
> a11*x1 + a12*x2 <= b1 (resource 1 limit)
> a21*x1 + a22*x2 <= b2 (resource 2 limit)

- Use `<=` for maximum availability constraints
- Use `>=` for minimum requirement constraints
- Use `=` for exact requirement constraints

---

### Step 4: Add Non-Negativity Restrictions

- Decision variables cannot be negative (can't produce negative units).

> x1 >= 0, x2 >= 0, ..., xn >= 0

---

### Step 5: Formulate the Complete Mathematical Model

- Combine all above into one complete LP model.

---

## Detailed Example: Product Mix Problem

### Problem Statement

A furniture company manufactures **Tables** and **Chairs**. Each table requires **4 hours of carpentry** and **2 hours of finishing**. Each chair requires **3 hours of carpentry** and **1 hour of finishing**. The company has **240 hours of carpentry** and **100 hours of finishing** available per week. Each table gives a profit of **Rs. 70** and each chair gives a profit of **Rs. 50**. How many tables and chairs should be produced to maximize profit?

### Step-by-Step Formulation

**Step 1: Decision Variables**

- Let `x1` = number of Tables produced per week
- Let `x2` = number of Chairs produced per week

**Step 2: Objective Function**

- Profit per table = Rs. 70, Profit per chair = Rs. 50
- **Maximize Z = 70x1 + 50x2**

**Step 3: Constraints**

| Resource        | Table (x1) | Chair (x2) | Available |
| --------------- | ---------- | ---------- | --------- |
| Carpentry (hrs) | 4          | 3          | 240       |
| Finishing (hrs) | 2          | 1          | 100       |

- Carpentry constraint: `4x1 + 3x2 <= 240`
- Finishing constraint: `2x1 + x2 <= 100`

**Step 4: Non-Negativity**

- `x1 >= 0, x2 >= 0`

**Step 5: Complete LP Model**

```
Maximize Z = 70x1 + 50x2

Subject to:
    4x1 + 3x2 <= 240   (Carpentry hours)
    2x1 +  x2 <= 100   (Finishing hours)
    x1 >= 0, x2 >= 0    (Non-negativity)
```

---

## Flowchart of LPP Formulation

```
+----------------------------------+
|  READ THE PROBLEM CAREFULLY      |
+----------------------------------+
              |
              v
+----------------------------------+
|  STEP 1: Identify Decision       |
|  Variables (x1, x2, ...)         |
+----------------------------------+
              |
              v
+----------------------------------+
|  STEP 2: Formulate Objective     |
|  Function (Max/Min Z = ...)      |
+----------------------------------+
              |
              v
+----------------------------------+
|  STEP 3: Identify & Write        |
|  Constraints as Linear           |
|  Inequalities (<=, >=, =)        |
+----------------------------------+
              |
              v
+----------------------------------+
|  STEP 4: Add Non-Negativity      |
|  Restrictions (xi >= 0)          |
+----------------------------------+
              |
              v
+----------------------------------+
|  STEP 5: Write Complete          |
|  Mathematical LP Model           |
+----------------------------------+
```

---

## Graphical Solution Method (for 2 variables)

After formulation, LP with 2 variables can be solved graphically:

1. **Plot each constraint** as a straight line on x1-x2 axes
2. **Shade the feasible region** (area satisfying ALL constraints)
3. **Identify corner points** (vertices) of feasible region
4. **Evaluate Z** at each corner point
5. **Optimal solution** = corner point giving max/min Z

### Graphical Solution for Our Example:

**Constraint lines:**

- 4x1 + 3x2 = 240 => when x1=0, x2=80; when x2=0, x1=60
- 2x1 + x2 = 100 => when x1=0, x2=100; when x2=0, x1=50

**Corner Points of Feasible Region:**

| Corner Point     | x1  | x2  | Z = 70x1 + 50x2          |
| ---------------- | --- | --- | ------------------------ |
| O (Origin)       | 0   | 0   | 0                        |
| A                | 50  | 0   | 3500                     |
| B (intersection) | 30  | 40  | 70(30)+50(40) = **4100** |
| C                | 0   | 80  | 4000                     |

**Finding intersection point B:**
Solve: 4x1 + 3x2 = 240 and 2x1 + x2 = 100

From eq2: x2 = 100 - 2x1
Substitute in eq1: 4x1 + 3(100 - 2x1) = 240
4x1 + 300 - 6x1 = 240
-2x1 = -60
x1 = 30, x2 = 100 - 60 = 40

**Optimal Solution: x1 = 30 tables, x2 = 40 chairs, Maximum Profit Z = Rs. 4100**

---

## Key Points to Remember for Exam

1. LPP has 3 components: **Decision Variables + Objective Function + Constraints**
2. All relationships must be **LINEAR** (no x^2, no xy, no sqrt)
3. Non-negativity is **always required** (unless stated otherwise)
4. For maximization: constraints usually `<=`
5. For minimization: constraints usually `>=`
6. Feasible region = set of ALL points satisfying ALL constraints
7. Optimal solution ALWAYS occurs at a **corner point** (vertex) of feasible region
8. If no feasible region exists = **Infeasible problem**
9. If feasible region is unbounded in optimization direction = **Unbounded solution**

---

## Other Common LPP Examples You Should Know

### Diet Problem (Minimization)

- Minimize cost of diet while meeting minimum nutritional requirements
- Constraints use `>=` (must meet MINIMUM requirements)

### Transportation Problem

- Minimize transportation cost from factories to warehouses
- Supply and demand constraints use `=`

### Assignment Problem

- Assign n jobs to n machines to minimize total cost
- Each job assigned to exactly one machine
