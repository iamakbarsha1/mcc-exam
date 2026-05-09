# Q4: Gomory's Cutting Plane Method (Integer Simplex Method)

## Problem

```
Maximize Z = x1 + x2

Subject to:
    2x1 + 5x2 <= 16
    6x1 + 5x2 <= 30
    x1, x2 >= 0 and non-negative INTEGERS
```

---

## What is Gomory's Cutting Plane Method?

- Solve LP relaxation using **Simplex method**
- If solution not integer → add a **Gomory cut** (new constraint that cuts off fractional solution but keeps all integer solutions)
- Re-solve with the new constraint
- Repeat until all variables are integers

---

## Step 1: Convert to Standard Form (add slack variables)

```
Maximize Z = x1 + x2 + 0*s1 + 0*s2

Subject to:
    2x1 + 5x2 + s1       = 16
    6x1 + 5x2      + s2  = 30
    All variables >= 0
```

---

## Step 2: Solve LP Relaxation using Simplex Method

### Initial Simplex Tableau

| BV  | x1  | x2  | s1  | s2  | RHS |
| --- | --- | --- | --- | --- | --- |
| s1  | 2   | 5   | 1   | 0   | 16  |
| s2  | 6   | 5   | 0   | 1   | 30  |
| Z   | -1  | -1  | 0   | 0   | 0   |

**Pivot:** Most negative in Z-row = -1 (tie between x1, x2). Choose x1.
Ratio test: 16/2 = 8, 30/6 = 5. Min = 5 → s2 row is pivot row.
Pivot element = 6.

### Tableau after Iteration 1 (x1 enters, s2 leaves)

Divide pivot row by 6:
New s2 row → x1: 1, x2: 5/6, s1: 0, s2: 1/6, RHS: 5

Update s1 row: R1_new = R1_old - 2 \* (new pivot row)
s1 row: 2-2(1)=0, 5-2(5/6)=5-10/6=20/6=10/3, 1-0=1, 0-2(1/6)=-1/3, 16-2(5)=6

Update Z row: Z_new = Z_old + 1 \* (new pivot row) [since coefficient was -1]
Z row: -1+1=0, -1+5/6=-1/6, 0, 1/6, 0+5=5

| BV  | x1  | x2   | s1  | s2   | RHS |
| --- | --- | ---- | --- | ---- | --- |
| s1  | 0   | 10/3 | 1   | -1/3 | 6   |
| x1  | 1   | 5/6  | 0   | 1/6  | 5   |
| Z   | 0   | -1/6 | 0   | 1/6  | 5   |

Still negative in Z-row (-1/6 for x2). Continue.

**Pivot:** x2 column. Ratio: 6/(10/3) = 6*3/10 = 18/10 = 9/5, 5/(5/6) = 5*6/5 = 6. Min = 9/5 → s1 row.
Pivot element = 10/3.

### Tableau after Iteration 2 (x2 enters, s1 leaves)

Divide pivot row by 10/3 (multiply by 3/10):
New x2 row: 0, 1, 3/10, -1/10, 18/10 = 9/5

Update x1 row: R2_new = R2_old - (5/6) \* new x2 row
x1: 1-0=1, 5/6-5/6=0, 0-5/6(3/10)=0-15/60=-1/4, 1/6-5/6(-1/10)=1/6+5/60=1/6+1/12=3/12=1/4, 5-5/6(9/5)=5-9/6=5-3/2=7/2

Update Z row: Z_new = Z_old + (1/6) \* new x2 row
Z: 0, -1/6+1/6=0, 0+3/60=1/20, 1/6+(-1/10)(1/6)=1/6-1/60=10/60-1/60=9/60=3/20, 5+1/6(9/5)=5+9/30=5+3/10=53/10

| BV  | x1  | x2  | s1   | s2    | RHS   |
| --- | --- | --- | ---- | ----- | ----- |
| x2  | 0   | 1   | 3/10 | -1/10 | 9/5   |
| x1  | 1   | 0   | -1/4 | 1/4   | 7/2   |
| Z   | 0   | 0   | 1/20 | 3/20  | 53/10 |

All Z-row coefficients >= 0 → **Optimal LP solution reached!**

**LP Relaxation Solution: x1 = 7/2 = 3.5, x2 = 9/5 = 1.8, Z = 53/10 = 5.3**

Both fractional → need Gomory cuts.

---

## Step 3: Generate Gomory Cut

Pick the row with **largest fractional part**.

- x1 = 3.5 → fractional part f = 0.5
- x2 = 1.8 → fractional part f = 0.8

Choose **x2 row** (largest fractional part = 0.8).

### Gomory Cut Formula

For a row: x_i = b_i - sum(a_ij \* x_j) for non-basic variables

x2 row: x2 + (3/10)s1 + (-1/10)s2 = 9/5

Rewrite: x2 = 9/5 - (3/10)s1 - (-1/10)s2 = 9/5 - (3/10)s1 + (1/10)s2

**Gomory cut rule:** For each coefficient, take the fractional part:

- f(b) = fractional part of 9/5 = fractional part of 1.8 = **0.8**
- f(3/10) = fractional part of 0.3 = **0.3**
- f(-1/10) = fractional part of -0.1 = 1 - 0.1 = **0.9** (for negative, f(a) = a - floor(a); floor(-0.1) = -1, so f = -0.1-(-1) = 0.9)

**Gomory constraint:**

```
f(a1)*s1 + f(a2)*s2 >= f(b)
0.3*s1 + 0.9*s2 >= 0.8
```

Convert to standard form (add surplus variable, then slack for simplex):

```
0.3*s1 + 0.9*s2 - s3 = 0.8     (s3 is a slack variable for the cut)
```

Multiply by 10/3 to clear fractions (optional, for cleaner numbers):

```
s1 + 3*s2 - (10/3)*s3 = 8/3
```

Or keep as: **0.3s1 + 0.9s2 - s3 = 0.8**

---

## Step 4: Add Gomory Cut to Tableau and Re-solve

Add new row to tableau:

| BV  | x1  | x2  | s1    | s2    | s3  | RHS   |
| --- | --- | --- | ----- | ----- | --- | ----- |
| x2  | 0   | 1   | 3/10  | -1/10 | 0   | 9/5   |
| x1  | 1   | 0   | -1/4  | 1/4   | 0   | 7/2   |
| s3  | 0   | 0   | -3/10 | -9/10 | 1   | -4/5  |
| Z   | 0   | 0   | 1/20  | 3/20  | 0   | 53/10 |

Note: The Gomory cut row is written as: -0.3s1 - 0.9s2 + s3 = -0.8 (multiplied by -1 for dual simplex form)

RHS is negative (-4/5) → use **Dual Simplex Method**.

**Dual Simplex:** Pick most negative RHS row (s3 row, RHS = -4/5).
Find pivot column: ratio of Z-row / |negative coefficients in s3 row|.

- s1: (1/20)/(3/10) = (1/20)\*(10/3) = 1/6
- s2: (3/20)/(9/10) = (3/20)\*(10/9) = 30/180 = 1/6

Tie → choose s2 (either works). Pivot element = -9/10.

### Dual Simplex Pivot

Divide s3 row by -9/10 (multiply by -10/9):
New row: 0, 0, (-3/10)(-10/9)=1/3, 1, (-10/9), (-4/5)(-10/9)=8/9

Update other rows:

x2 row: R1 + (1/10) \* new row
x2: 0, 1, 3/10+1/30=10/30=1/3, 0, -1/9, 9/5+8/90=162/90+8/90=170/90=17/9

Wait, let me redo this more carefully.

New s2 row (s2 enters basis, s3 leaves): Divide s3 row by (-9/10):

- x1: 0, x2: 0, s1: (−3/10)/(−9/10) = 1/3, s2: (−9/10)/(−9/10) = 1, s3: 1/(−9/10) = −10/9, RHS: (−4/5)/(−9/10) = 8/9

Update x2 row (has s2 coeff = -1/10): R_x2 = R_x2 - (-1/10) * new row = R_x2 + (1/10)*new row

- s1: 3/10 + 1/10(1/3) = 3/10 + 1/30 = 9/30 + 1/30 = 10/30 = 1/3
- s2: -1/10 + 1/10(1) = 0
- s3: 0 + 1/10(-10/9) = -1/9
- RHS: 9/5 + 1/10(8/9) = 9/5 + 8/90 = 162/90 + 8/90 = 170/90 = 17/9

Update x1 row (has s2 coeff = 1/4): R_x1 = R_x1 - (1/4)\*new row

- s1: -1/4 - 1/4(1/3) = -1/4 - 1/12 = -3/12 - 1/12 = -4/12 = -1/3
- s2: 1/4 - 1/4(1) = 0
- s3: 0 - 1/4(-10/9) = 10/36 = 5/18
- RHS: 7/2 - 1/4(8/9) = 7/2 - 8/36 = 7/2 - 2/9 = 63/18 - 4/18 = 59/18

Update Z row (has s2 coeff = 3/20): Z = Z - (3/20)\*new row

- s1: 1/20 - 3/20(1/3) = 1/20 - 1/20 = 0
- s2: 3/20 - 3/20 = 0
- s3: 0 - 3/20(-10/9) = 30/180 = 1/6
- RHS: 53/10 - 3/20(8/9) = 53/10 - 24/180 = 53/10 - 2/15 = 159/30 - 4/30 = 155/30 = 31/6

| BV  | x1  | x2  | s1   | s2  | s3    | RHS           |
| --- | --- | --- | ---- | --- | ----- | ------------- |
| x2  | 0   | 1   | 1/3  | 0   | -1/9  | 17/9 ≈ 1.889  |
| x1  | 1   | 0   | -1/3 | 0   | 5/18  | 59/18 ≈ 3.278 |
| s2  | 0   | 0   | 1/3  | 1   | -10/9 | 8/9 ≈ 0.889   |
| Z   | 0   | 0   | 0    | 0   | 1/6   | 31/6 ≈ 5.167  |

All Z-row >= 0, all RHS >= 0 → optimal for this iteration.

**Current solution: x1 = 59/18 ≈ 3.278, x2 = 17/9 ≈ 1.889, Z = 31/6 ≈ 5.167**

Still fractional → need another Gomory cut.

---

## Step 5: Second Gomory Cut

Fractional parts:

- x1 = 59/18: 59/18 = 3 + 5/18, f = 5/18 ≈ 0.278
- x2 = 17/9: 17/9 = 1 + 8/9, f = 8/9 ≈ 0.889

Choose x2 row (largest fractional part).

x2 row: x2 + (1/3)s1 + 0\*s2 + (-1/9)s3 = 17/9

Fractional parts:

- f(17/9) = 8/9
- f(1/3) = 1/3
- f(0) = 0
- f(-1/9) = -1/9 - floor(-1/9) = -1/9 - (-1) = 8/9

Gomory cut: **(1/3)s1 + 0\*s2 + (8/9)s3 >= 8/9**

Add slack s4: (1/3)s1 + (8/9)s3 - s4 = 8/9

In dual simplex form: -(1/3)s1 - (8/9)s3 + s4 = -8/9

New tableau row: s4 | 0 | 0 | -1/3 | 0 | -8/9 | 1 | -8/9

Apply dual simplex: most negative RHS = -8/9 (s4 row).
Ratios: s1: 0/(1/3) = 0, s3: (1/6)/(8/9) = 9/48 = 3/16

Pivot on s1 column (ratio = 0 is smallest... but Z-row coeff for s1 = 0, so ratio = 0/|(-1/3)| = 0).

Actually, for dual simplex ratio test: look at negative entries in pivot row: s1 = -1/3, s3 = -8/9.
Ratio = Z-row coeff / |pivot row coeff|:

- s1: 0/|(-1/3)| = 0/(1/3) = 0
- s3: (1/6)/|(−8/9)| = (1/6)/(8/9) = 9/48 = 3/16

Minimum ratio = 0 → pivot on s1. Pivot element = -1/3.

Divide s4 row by -1/3 (multiply by -3):
New row: 0, 0, 1, 0, 8/3, -3, 8/3

Update other rows (subtract appropriate multiples):

x2 row (s1 coeff = 1/3): R_x2 = R_x2 - (1/3)\*new row

- s1: 1/3 - 1/3 = 0, s3: -1/9 - 1/3(8/3) = -1/9 - 8/9 = -1, s4: 0-1/3(-3) = 1
- RHS: 17/9 - 1/3(8/3) = 17/9 - 8/9 = 9/9 = 1

x1 row (s1 coeff = -1/3): R_x1 = R_x1 - (-1/3)*new row = R_x1 + (1/3)*new row

- s1: -1/3+1/3 = 0, s3: 5/18+1/3(8/3) = 5/18+8/9 = 5/18+16/18 = 21/18 = 7/6, s4: 0+1/3(-3) = -1
- RHS: 59/18 + 1/3(8/3) = 59/18 + 8/9 = 59/18 + 16/18 = 75/18 = 25/6

Hmm, 25/6 ≈ 4.167... not integer. Let me continue.

s2 row (s1 coeff = 1/3): R_s2 = R_s2 - (1/3)\*new row

- s1: 1/3-1/3=0, s3: -10/9-8/9=-18/9=-2, s4: 0-(-1) = 1
- RHS: 8/9 - 8/9 = 0

Z row (s1 coeff = 0): unchanged.

| BV  | x1  | x2  | s1  | s2  | s3  | s4  | RHS  |
| --- | --- | --- | --- | --- | --- | --- | ---- |
| x2  | 0   | 1   | 0   | 0   | -1  | 1   | 1    |
| x1  | 1   | 0   | 0   | 0   | 7/6 | -1  | 25/6 |
| s2  | 0   | 0   | 0   | 1   | -2  | 1   | 0    |
| s1  | 0   | 0   | 1   | 0   | 8/3 | -3  | 8/3  |
| Z   | 0   | 0   | 0   | 0   | 1/6 | 0   | 31/6 |

x2 = 1 (INTEGER!), x1 = 25/6 ≈ 4.167 (NOT integer).

Need another cut on x1 row.

---

## Step 6: Third Gomory Cut (on x1 row)

x1 row: x1 + (7/6)s3 + (-1)s4 = 25/6

f(25/6) = 25/6 - 4 = 1/6
f(7/6) = 7/6 - 1 = 1/6
f(-1) = -1 - (-1) = 0

Gomory cut: (1/6)s3 + 0\*s4 >= 1/6 → s3 >= 1

Add slack: s3 - s5 = 1 → in dual form: -s3 + s5 = -1

New row for s5: 0, 0, 0, 0, -1, 0, 1, -1

Dual simplex: pivot row = s5 (RHS = -1), negative entry: s3 = -1.
Ratio: (1/6)/1 = 1/6. Pivot on s3.

Divide by -1: new row = 0, 0, 0, 0, 1, 0, -1, 1

Update:

- x2: s3=-1, so R_x2 + 1\*(new) → s3: -1+1=0, s5: 1+(-1)=0, RHS: 1+1=2
- x1: s3=7/6, so R_x1 - 7/6\*(new) → s3: 0, s5: -1-7/6(-1)=-1+7/6=1/6, RHS: 25/6-7/6=18/6=3
- s2: s3=-2, so R_s2 + 2\*(new) → s3: 0, s5: 1+2(-1)=-1, RHS: 0+2=2
- s1: s3=8/3, so R_s1 - 8/3\*(new) → s3: 0, s5: -3-8/3(-1)=-3+8/3=-1/3, RHS: 8/3-8/3=0
- Z: s3=1/6, so Z - 1/6\*(new) → s3: 0, s5: 0-1/6(-1)=1/6, RHS: 31/6-1/6=30/6=5

| BV  | x1  | x2  | s1  | s2  | s3  | s4  | s5   | RHS   |
| --- | --- | --- | --- | --- | --- | --- | ---- | ----- |
| x2  | 0   | 1   | 0   | 0   | 0   | 1   | 0    | **2** |
| x1  | 1   | 0   | 0   | 0   | 0   | -1  | 1/6  | **3** |
| s2  | 0   | 0   | 0   | 1   | 0   | 1   | -1   | 2     |
| s1  | 0   | 0   | 1   | 0   | 0   | -3  | -1/3 | 0     |
| s3  | 0   | 0   | 0   | 0   | 1   | 0   | -1   | 1     |
| Z   | 0   | 0   | 0   | 0   | 0   | 0   | 1/6  | **5** |

All RHS >= 0, all Z-row >= 0 → OPTIMAL!

---

## OPTIMAL INTEGER SOLUTION

```
x1 = 3, x2 = 2, Z = 3 + 2 = 5
```

**Verify:**

- 2(3) + 5(2) = 6 + 10 = 16 <= 16 ✓
- 6(3) + 5(2) = 18 + 10 = 28 <= 30 ✓
- x1 = 3, x2 = 2 (both non-negative integers) ✓

---

## Summary of Gomory's Method

```
Step 1: Solve LP relaxation using Simplex
          ↓
Step 2: Check if solution is all integer
          ↓ (No)
Step 3: Pick row with largest fractional part
          ↓
Step 4: Generate Gomory cut constraint
        f(a_j) * x_j >= f(b_i) for all non-basic variables
          ↓
Step 5: Add cut to tableau, solve using Dual Simplex
          ↓
Step 6: Repeat from Step 2 until all integers
```

## Key Formulas

- **Fractional part** f(a):
  - If a >= 0: f(a) = a - floor(a). Example: f(7/3) = 7/3 - 2 = 1/3
  - If a < 0: f(a) = a - floor(a). Example: f(-1/3) = -1/3 - (-1) = 2/3

- **Gomory cut:** Sum of f(a_ij) \* x_j >= f(b_i) for all non-basic j

- After adding cut with surplus variable → use **Dual Simplex** to restore feasibility
