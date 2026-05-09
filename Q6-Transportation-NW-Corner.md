# Q6: Transportation Problem — North West Corner Rule

## Problem

A company produces brake components at 3 production units: **Chennai (S1), Coimbatore (S2), Connor (S3)** and supplies to 3 destinations: **Bangalore (D1), Mysore (D2), Kitturu (D3)**.

### Cost Matrix (per unit transportation cost):

|                     | Bangalore (D1) | Mysore (D2) | Kitturu (D3) | **Supply** |
| ------------------- | -------------- | ----------- | ------------ | ---------- |
| **Chennai (S1)**    | 7              | 3           | 2            | **2**      |
| **Coimbatore (S2)** | 2              | 1           | 3            | **3**      |
| **Connor (S3)**     | 3              | 4           | 6            | **5**      |
| **Demand**          | **4**          | **1**       | **5**        | **10**     |

**Check:** Total Supply = 2 + 3 + 5 = 10 = Total Demand = 4 + 1 + 5 = 10 → **Balanced**

---

## What is North West Corner Rule?

A method to find **Initial Basic Feasible Solution (IBFS)** for transportation problems. Start from top-left (North-West) corner and allocate as much as possible, then move right or down.

**Rule:** Always start at cell (1,1) — the north-west corner. Allocate min(supply, demand). Then:

- If supply exhausted → move **down** (next row)
- If demand fulfilled → move **right** (next column)
- If both exhausted → move **diagonally** (down-right)

---

## Step-by-Step Solution

### Iteration 1: Start at S1-D1 (North West Corner)

Compare S1 supply (2) and D1 demand (4).
**Allocate min(2, 4) = 2 to S1-D1**

- S1 supply: 2 - 2 = **0** (exhausted → move down)
- D1 demand: 4 - 2 = **2** (remaining)

|        | D1        | D2  | D3  | Supply    |
| ------ | --------- | --- | --- | --------- |
| S1     | **7 [2]** | 3   | 2   | ~~2~~ → 0 |
| S2     | 2         | 1   | 3   | 3         |
| S3     | 3         | 4   | 6   | 5         |
| Demand | ~~4~~ → 2 | 1   | 5   |           |

---

### Iteration 2: Move to S2-D1

Compare S2 supply (3) and D1 remaining demand (2).
**Allocate min(3, 2) = 2 to S2-D1**

- S2 supply: 3 - 2 = **1** (remaining)
- D1 demand: 2 - 2 = **0** (fulfilled → move right)

|        | D1        | D2  | D3  | Supply    |
| ------ | --------- | --- | --- | --------- |
| S1     | 7 [2]     | 3   | 2   | 0         |
| S2     | **2 [2]** | 1   | 3   | ~~3~~ → 1 |
| S3     | 3         | 4   | 6   | 5         |
| Demand | ~~4~~ → 0 | 1   | 5   |           |

---

### Iteration 3: Move to S2-D2

Compare S2 remaining supply (1) and D2 demand (1).
**Allocate min(1, 1) = 1 to S2-D2**

- S2 supply: 1 - 1 = **0** (exhausted → move down)
- D2 demand: 1 - 1 = **0** (fulfilled → move right)
- Both exhausted → move diagonally to S3-D3

|        | D1    | D2        | D3  | Supply    |
| ------ | ----- | --------- | --- | --------- |
| S1     | 7 [2] | 3         | 2   | 0         |
| S2     | 2 [2] | **1 [1]** | 3   | ~~1~~ → 0 |
| S3     | 3     | 4         | 6   | 5         |
| Demand | 0     | ~~1~~ → 0 | 5   |           |

---

### Iteration 4: Move to S3-D2 (assign 0) then S3-D3

When both supply and demand exhaust simultaneously, assign **0** to next cell to maintain degeneracy handling. Move to S3-D3.

Actually per the book's approach: move to S3-D2, compare S3=5, D2=0 → allocate 0, then move to S3-D3.

**Allocate min(5, 5) = 5 to S3-D3**

|        | D1    | D2    | D3        | Supply    |
| ------ | ----- | ----- | --------- | --------- |
| S1     | 7 [2] | 3     | 2         | 0         |
| S2     | 2 [2] | 1 [1] | 3         | 0         |
| S3     | 3     | 4     | **6 [5]** | ~~5~~ → 0 |
| Demand | 0     | 0     | ~~5~~ → 0 |           |

---

## Final Allocation (Initial Basic Feasible Solution)

|            | D1        | D2        | D3        | Supply |
| ---------- | --------- | --------- | --------- | ------ |
| **S1**     | 7 **(2)** | 3         | 2         | 2      |
| **S2**     | 2 **(2)** | 1 **(1)** | 3         | 3      |
| **S3**     | 3         | 4         | 6 **(5)** | 5      |
| **Demand** | 4         | 1         | 5         | 10     |

---

## Total Transportation Cost

```
Cost = (7 x 2) + (2 x 2) + (1 x 1) + (6 x 5)
     = 14 + 4 + 1 + 30
     = 49
```

**Minimum Total Transportation Cost (Initial) = Rs. 49**

---

## Degeneracy Check

For a valid basic feasible solution:

- **Number of allocated cells** must equal **m + n - 1**
- m = number of rows (sources) = 3
- n = number of columns (destinations) = 3
- m + n - 1 = 3 + 3 - 1 = **5**

**Allocated cells = 4** (S1-D1, S2-D1, S2-D2, S3-D3)

**4 < 5 → DEGENERATE SOLUTION!**

To resolve degeneracy: assign a very small value **epsilon (ε)** to an unoccupied cell (usually S3-D2 based on the path we took) to make allocated cells = 5.

---

## Flowchart: North West Corner Method

```
START
  |
  v
Begin at cell (1,1) - North West Corner
  |
  v
Allocate min(Supply_i, Demand_j) to cell (i,j)
  |
  v
Update remaining Supply and Demand
  |
  v
+-- Supply_i exhausted? --+-- Demand_j fulfilled? --+
|                          |                          |
| YES: Move DOWN           | YES: Move RIGHT          | BOTH: Move DIAGONAL
| (i+1, j)                | (i, j+1)                | (i+1, j+1)
|                          |                          |
+----------+---------------+---------+----------------+
           |                         |
           v                         v
     All supply and demand met?
           |
     YES   |   NO → Go back to allocate step
           v
     DONE! Calculate total cost
```

---

## Other Methods to Find IBFS (Know These for Exam)

### 1. Least Cost Method (Matrix Minima Method)

- Select cell with **minimum cost** in entire table
- Allocate max possible
- Cross out row/column, repeat
- Generally gives **better initial solution** than NW Corner

### 2. Vogel's Approximation Method (VAM)

- Calculate **penalty** for each row and column (difference between 2 smallest costs)
- Select row/column with **highest penalty**
- Allocate to minimum cost cell in that row/column
- Repeat until done
- **Best initial solution** among the three methods

### Comparison:

| Method     | Quality of Solution       | Complexity   |
| ---------- | ------------------------- | ------------ |
| NW Corner  | Worst (ignores costs)     | Simplest     |
| Least Cost | Better                    | Moderate     |
| VAM        | Best (closest to optimal) | Most complex |

---

## Optimality Test (After IBFS)

After finding IBFS, test optimality using:

### MODI Method (Modified Distribution Method) / UV Method

1. For allocated cells: **u_i + v_j = c_ij**
2. Set u1 = 0, solve for all u_i and v_j
3. For unallocated cells: calculate **delta_ij = u_i + v_j - c_ij**
4. If all delta_ij <= 0 → **OPTIMAL**
5. If any delta_ij > 0 → NOT optimal, enter that cell

### Stepping Stone Method

- Trace closed loop from empty cell through allocated cells
- Calculate improvement index
- If all >= 0 → optimal

---

## Key Points for Exam

1. **Balanced problem:** Total Supply = Total Demand (if not, add dummy row/column with cost 0)
2. **NW Corner ignores costs** — only gives starting point
3. **Number of allocations must = m + n - 1** for non-degenerate solution
4. **Degeneracy:** Add epsilon (ε) to make allocations = m + n - 1
5. NW Corner → IBFS → then MODI/Stepping Stone → Optimal solution
6. **Always verify:** Sum of row allocations = Supply, Sum of column allocations = Demand
