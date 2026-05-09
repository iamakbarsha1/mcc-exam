# Q3: Branch and Bound Technique — Integer Linear Programming

## Problem

```
Maximize Z = 3x1 + 5x2

Subject to:
    2x1 + 4x2 <= 25
    x1 <= 8
    2x2 <= 10
    x1, x2 >= 0 and INTEGER
```

---

## What is Branch and Bound?

Branch and Bound is a method to solve **Integer Linear Programming (ILP)** problems where decision variables must take **integer (whole number) values**. It works by:

1. Solving the **LP relaxation** (ignore integer requirement)
2. If solution already integer → done
3. If not → **branch** on a fractional variable (create two subproblems)
4. Use **bounds** to prune subproblems that can't improve

---

## Step-by-Step Solution

### Step 0: Solve LP Relaxation (ignore integer constraint)

Solve the continuous LP first. From constraints:

- 2x1 + 4x2 <= 25
- x1 <= 8
- 2x2 <= 10 → x2 <= 5

Let's find the optimal continuous solution. Since coefficient of x2 in objective (5) is larger, maximize x2 first.

From constraint 3: x2 <= 5, so set x2 = 5.
From constraint 1: 2x1 + 4(5) <= 25 → 2x1 <= 5 → x1 <= 2.5
From constraint 2: x1 <= 8 (not binding)

So x1 = 2.5, x2 = 5 → **Z = 3(2.5) + 5(5) = 7.5 + 25 = 32.5**

**LP Relaxation Solution: x1 = 2.5, x2 = 5, Z = 32.5**

x1 = 2.5 is NOT integer → need to branch.

---

### Step 1: Branch on x1 (fractional variable)

x1 = 2.5, so create two subproblems:

- **Subproblem 1 (SP1):** Add constraint x1 <= 2 (floor of 2.5)
- **Subproblem 2 (SP2):** Add constraint x1 >= 3 (ceil of 2.5)

```
                    LP Relaxation
                  x1=2.5, x2=5
                    Z = 32.5
                   /          \
                  /            \
          x1 <= 2            x1 >= 3
          (SP1)              (SP2)
```

---

### Step 2: Solve Subproblem 1 (SP1): x1 <= 2

```
Maximize Z = 3x1 + 5x2
Subject to:
    2x1 + 4x2 <= 25
    x1 <= 8
    2x2 <= 10
    x1 <= 2        ← new constraint
    x1, x2 >= 0
```

Maximize x2 first: x2 = 5 (from constraint 3)
From constraint 1: 2x1 + 20 <= 25 → x1 <= 2.5
With x1 <= 2: x1 = 2

**SP1 Solution: x1 = 2, x2 = 5, Z = 3(2) + 5(5) = 6 + 25 = 31**

Both x1 = 2 and x2 = 5 are **INTEGER**!

**Z = 31** becomes our **current best (incumbent) = 31**

---

### Step 3: Solve Subproblem 2 (SP2): x1 >= 3

```
Maximize Z = 3x1 + 5x2
Subject to:
    2x1 + 4x2 <= 25
    x1 <= 8
    2x2 <= 10
    x1 >= 3        ← new constraint
    x1, x2 >= 0
```

Maximize x2 first: x2 = 5
From constraint 1: 2x1 + 20 <= 25 → x1 <= 2.5
But x1 >= 3 required!

Contradiction: x1 must be both <= 2.5 AND >= 3. **INFEASIBLE!**

So we try reducing x2.

Let x1 = 3: 2(3) + 4x2 <= 25 → 4x2 <= 19 → x2 <= 4.75
Also x2 <= 5 (constraint 3), so x2 = 4.75

**SP2 Solution: x1 = 3, x2 = 4.75, Z = 3(3) + 5(4.75) = 9 + 23.75 = 32.75**

x2 = 4.75 is NOT integer. But Z = 32.75 > incumbent (31), so worth branching further.

```
                    LP Relaxation
                  x1=2.5, x2=5
                    Z = 32.5
                   /          \
                  /            \
          x1 <= 2            x1 >= 3
       x1=2, x2=5         x1=3, x2=4.75
       Z = 31 *            Z = 32.75
       (INTEGER!)          (branch further)
                           /          \
                          /            \
                    x2 <= 4          x2 >= 5
                    (SP3)            (SP4)
```

---

### Step 4: Branch on x2 from SP2

**Subproblem 3 (SP3):** SP2 + x2 <= 4

x1 >= 3, x2 <= 4
From constraint 1: 2x1 + 4(4) <= 25 → 2x1 <= 9 → x1 <= 4.5
Maximize: x1 = 4.5, x2 = 4

**SP3: x1 = 4.5, x2 = 4, Z = 3(4.5) + 5(4) = 13.5 + 20 = 33.5**

x1 = 4.5 not integer → branch further (since 33.5 > 31)

**Subproblem 4 (SP4):** SP2 + x2 >= 5

x1 >= 3, x2 >= 5
From constraint 3: x2 <= 5, so x2 = 5
From constraint 1: 2x1 + 20 <= 25 → x1 <= 2.5
But x1 >= 3 required → **INFEASIBLE! (Pruned)**

---

### Step 5: Branch on x1 from SP3

SP3 has x1 = 4.5 (fractional), x2 = 4

**Subproblem 5 (SP5):** SP3 + x1 <= 4

x1 <= 4, x2 <= 4, x1 >= 3
From constraint 1: 2(4) + 4x2 <= 25 → 4x2 <= 17 → x2 <= 4.25
With x2 <= 4: x2 = 4, x1 = 4

**SP5: x1 = 4, x2 = 4, Z = 3(4) + 5(4) = 12 + 20 = 32** (INTEGER!)

Update incumbent: **32 > 31**, so new best = **32**

**Subproblem 6 (SP6):** SP3 + x1 >= 5

x1 >= 5, x2 <= 4
From constraint 1: 2(5) + 4x2 <= 25 → 4x2 <= 15 → x2 <= 3.75
Maximize: x1 as large as possible.

Actually, maximize Z = 3x1 + 5x2. With x2 <= 3.75:
From constraint 1: 2x1 <= 25 - 4x2. Maximize x2 first: x2 = 3.75
Then x1 <= (25-15)/2 = 5, also x1 <= 8, so x1 = 5.

**SP6: x1 = 5, x2 = 3.75, Z = 15 + 18.75 = 33.75**

x2 not integer. Z = 33.75 > 32, branch further.

---

### Step 6: Branch on x2 from SP6

**Subproblem 7 (SP7):** SP6 + x2 <= 3

x1 >= 5, x2 <= 3
From constraint 1: 2x1 + 12 <= 25 → x1 <= 6.5, also x1 <= 8
Maximize: x2 = 3, x1 = 6.5

**SP7: x1 = 6.5, x2 = 3, Z = 19.5 + 15 = 34.5** → x1 fractional, branch more

**Subproblem 8 (SP8):** SP6 + x2 >= 4

x1 >= 5, x2 >= 4, x2 <= 4 → x2 = 4
From constraint 1: 2x1 + 16 <= 25 → x1 <= 4.5
But x1 >= 5 → **INFEASIBLE!**

---

### Step 7: Branch on x1 from SP7

**SP9:** SP7 + x1 <= 6: x1 = 6, x2 = 3
Check: 2(6)+4(3) = 24 <= 25. Valid.
**Z = 18 + 15 = 33** (INTEGER!)

Update incumbent: 33 > 32, new best = **33**

**SP10:** SP7 + x1 >= 7: x1 >= 7, x2 <= 3
From constraint 1: 2(7)+4x2 <= 25 → 4x2 <= 11 → x2 <= 2.75
x1 = 7, x2 = 2.75, Z = 21 + 13.75 = 34.75 → branch further

---

### Step 8: Branch on x2 from SP10

**SP11:** SP10 + x2 <= 2: x1 >= 7, x2 <= 2
From constraint 1: 2x1 + 8 <= 25 → x1 <= 8.5, with x1 <= 8 → x1 = 8
**Z = 24 + 10 = 34** (INTEGER!)

Update incumbent: **34 > 33**, new best = **34**

**SP12:** SP10 + x2 >= 3: x1 >= 7, x2 >= 3
From constraint 1: 2(7)+4(3) = 26 > 25. Try x1=7: 14+12=26 > 25 → **INFEASIBLE**

---

### Step 9: Check remaining nodes

All remaining nodes either pruned (infeasible) or have upper bound <= 34. No more branching needed.

---

## OPTIMAL SOLUTION

```
x1 = 8, x2 = 2
Z = 3(8) + 5(2) = 24 + 10 = 34
```

**Verify constraints:**

- 2(8) + 4(2) = 16 + 8 = 24 <= 25 ✓
- 8 <= 8 ✓
- 2(2) = 4 <= 10 ✓
- x1 = 8, x2 = 2 (both non-negative integers) ✓

---

## Complete Branch and Bound Tree

```
                          Node 0 (LP Relaxation)
                        x1=2.5, x2=5, Z=32.5
                        /                    \
                x1<=2                      x1>=3
                /                              \
        Node 1                              Node 2
    x1=2, x2=5                         x1=3, x2=4.75
    Z=31 (INTEGER)                      Z=32.75
                                        /          \
                                  x2<=4           x2>=5
                                  /                    \
                            Node 3                  Node 4
                        x1=4.5, x2=4              INFEASIBLE
                          Z=33.5
                        /          \
                  x1<=4           x1>=5
                  /                    \
            Node 5                  Node 6
        x1=4, x2=4             x1=5, x2=3.75
        Z=32 (INT)               Z=33.75
                                /          \
                          x2<=3           x2>=4
                          /                    \
                    Node 7                  Node 8
                x1=6.5, x2=3              INFEASIBLE
                  Z=34.5
                /          \
          x1<=6           x1>=7
          /                    \
    Node 9                  Node 10
x1=6, x2=3             x1=7, x2=2.75
Z=33 (INT)                Z=34.75
                        /          \
                  x2<=2           x2>=3
                  /                    \
            Node 11               Node 12
        x1=8, x2=2              INFEASIBLE
        Z=34 (INT) ★
        OPTIMAL!
```

---

## Key Concepts for Exam

1. **LP Relaxation** = solve LP ignoring integer constraint → gives upper bound
2. **Branching** = split fractional variable into floor and ceil subproblems
3. **Bounding** = upper bound from LP relaxation, lower bound from best integer solution found
4. **Pruning** = discard node if:
   - **Infeasible** (no solution exists)
   - **Bounded** (upper bound <= current best integer solution)
   - **Integer** (solution already all integers — update incumbent if better)
5. **Incumbent** = best integer solution found so far
6. Always branch on **most fractional** variable (closest to 0.5) for efficiency
