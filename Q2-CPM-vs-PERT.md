# Q2: CPM vs PERT — Differences and Construction Steps

## Overview

Both CPM and PERT are **project management techniques** used for planning, scheduling, and controlling projects. They use **network diagrams** to represent project activities.

| Full Form | CPM = Critical Path Method | PERT = Program Evaluation and Review Technique |
| --------- | -------------------------- | ---------------------------------------------- |
| Developed | 1957 by DuPont             | 1958 by US Navy (Polaris missile project)      |

---

## Key Differences: CPM vs PERT

| Feature               | CPM                                                 | PERT                                                       |
| --------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| **Nature of Project** | **Deterministic** (well-known activities)           | **Probabilistic** (uncertain activities)                   |
| **Time Estimates**    | **Single estimate** (one fixed duration)            | **Three estimates** (optimistic, most likely, pessimistic) |
| **Focus**             | **Activity-oriented** (focuses on activities)       | **Event-oriented** (focuses on milestones/events)          |
| **Application**       | Construction, maintenance, routine projects         | Research, development, new/uncertain projects              |
| **Activity Duration** | Known with certainty                                | Uncertain, uses probability distribution                   |
| **Cost Optimization** | Yes, includes **cost-time tradeoff** (crashing)     | No direct cost optimization                                |
| **Time Formula**      | Duration = fixed value                              | te = (to + 4tm + tp) / 6                                   |
| **Probability**       | No probability calculations                         | Uses probability to estimate completion time               |
| **Crashing**          | Supports crashing (reduce time by adding resources) | Does not support crashing                                  |
| **Suitable For**      | Repetitive, well-understood projects                | One-time, non-repetitive, R&D projects                     |
| **Example**           | Building construction, factory maintenance          | Space mission, drug development, software R&D              |

---

## PERT Time Estimation Formulas

PERT uses **3 time estimates** for each activity:

- **to** = Optimistic time (best case, everything goes perfectly)
- **tm** = Most Likely time (normal conditions)
- **tp** = Pessimistic time (worst case, everything goes wrong)

### Expected Time (te):

```
te = (to + 4*tm + tp) / 6
```

### Variance of activity:

```
Variance (sigma^2) = ((tp - to) / 6)^2
```

### Standard Deviation:

```
sigma = (tp - to) / 6
```

### Project Variance:

```
Project Variance = Sum of variances of all CRITICAL PATH activities
```

### Probability of completion by time T:

```
Z = (T - Te) / sqrt(Project Variance)

Where:
  T = Target/desired completion time
  Te = Expected project duration (from critical path)
```

Then look up Z in standard normal distribution table.

---

## Common Terminology (Both CPM & PERT)

| Term                  | Meaning                                                                     |
| --------------------- | --------------------------------------------------------------------------- |
| **Activity**          | A task that consumes time and resources (arrow in AOA diagram)              |
| **Event/Node**        | A point in time marking start/end of activity (circle in diagram)           |
| **Network**           | Diagram showing sequence and dependencies of activities                     |
| **Path**              | A route from start to end through the network                               |
| **Critical Path**     | Longest path through network = minimum project duration                     |
| **Critical Activity** | Activity on critical path (zero slack/float)                                |
| **Slack/Float**       | Extra time available for non-critical activities                            |
| **EST**               | Earliest Start Time                                                         |
| **EFT**               | Earliest Finish Time                                                        |
| **LST**               | Latest Start Time                                                           |
| **LFT**               | Latest Finish Time                                                          |
| **Dummy Activity**    | Activity with zero duration, used to show logical dependency (dashed arrow) |

---

## Steps in Constructing CPM Network

### Step 1: List All Activities and Dependencies

Create activity table with:

- Activity name/code
- Duration (single fixed estimate)
- Predecessor activities (which activities must finish before this starts)

**Example:**

| Activity | Description        | Duration (days) | Predecessor |
| -------- | ------------------ | --------------- | ----------- |
| A        | Site preparation   | 4               | -           |
| B        | Foundation         | 6               | A           |
| C        | Building frame     | 8               | B           |
| D        | Electrical work    | 5               | B           |
| E        | Plumbing           | 4               | B           |
| F        | Interior finishing | 7               | C, D        |
| G        | Exterior finishing | 6               | C           |
| H        | Landscaping        | 3               | E, F, G     |

### Step 2: Draw the Network Diagram

- Use **Activity on Arrow (AOA)** or **Activity on Node (AON)** representation
- AON is more common (activity = node/box, arrows = dependencies)
- Start node -> activities -> End node
- Add dummy activities if needed (AOA only)

```
Network Diagram (AON - Activity on Node):

                    +---+     +---+
               +--->| C |--+->| G |---+
               |    | 8 |  |  | 6 |   |
+---+   +---+  |    +---+  |  +---+   |   +---+
| A |-->| B |--+            |         +-->| H |
| 4 |   | 6 |  |    +---+  |  +---+   |   | 3 |
+---+   +---+  +--->| D |--+->| F |---+   +---+
               |    | 5 |     | 7 |   |
               |    +---+     +---+   |
               |    +---+             |
               +--->| E |-------------+
                    | 4 |
                    +---+
```

### Step 3: Forward Pass (Calculate EST and EFT)

Move **left to right** through network.

**Rules:**

- EST of first activity = 0
- **EFT = EST + Duration**
- EST of successor = **Maximum EFT** of all predecessors

| Activity | Duration | EST                | EFT = EST + Duration |
| -------- | -------- | ------------------ | -------------------- |
| A        | 4        | 0                  | 0 + 4 = **4**        |
| B        | 6        | 4                  | 4 + 6 = **10**       |
| C        | 8        | 10                 | 10 + 8 = **18**      |
| D        | 5        | 10                 | 10 + 5 = **15**      |
| E        | 4        | 10                 | 10 + 4 = **14**      |
| F        | 7        | max(18,15) = 18    | 18 + 7 = **25**      |
| G        | 6        | 18                 | 18 + 6 = **24**      |
| H        | 3        | max(14,25,24) = 25 | 25 + 3 = **28**      |

**Project Duration = 28 days** (EFT of last activity)

### Step 4: Backward Pass (Calculate LFT and LST)

Move **right to left** through network.

**Rules:**

- LFT of last activity = Project Duration
- **LST = LFT - Duration**
- LFT of predecessor = **Minimum LST** of all successors

| Activity | Duration | LFT                | LST = LFT - Duration |
| -------- | -------- | ------------------ | -------------------- |
| H        | 3        | 28                 | 28 - 3 = **25**      |
| G        | 6        | 25                 | 25 - 6 = **19**      |
| F        | 7        | 25                 | 25 - 7 = **18**      |
| E        | 4        | 25                 | 25 - 4 = **21**      |
| D        | 5        | 18                 | 18 - 5 = **13**      |
| C        | 8        | min(19,18) = 18    | 18 - 8 = **10**      |
| B        | 6        | min(10,13,21) = 10 | 10 - 6 = **4**       |
| A        | 4        | 4                  | 4 - 4 = **0**        |

### Step 5: Calculate Slack/Float and Identify Critical Path

**Total Float = LST - EST = LFT - EFT**

| Activity | EST | EFT | LST | LFT | Float | Critical? |
| -------- | --- | --- | --- | --- | ----- | --------- |
| A        | 0   | 4   | 0   | 4   | **0** | YES       |
| B        | 4   | 10  | 4   | 10  | **0** | YES       |
| C        | 10  | 18  | 10  | 18  | **0** | YES       |
| D        | 10  | 15  | 13  | 18  | 3     | No        |
| E        | 10  | 14  | 21  | 25  | 11    | No        |
| F        | 18  | 25  | 18  | 25  | **0** | YES       |
| G        | 18  | 24  | 19  | 25  | 1     | No        |
| H        | 25  | 28  | 25  | 28  | **0** | YES       |

### Step 6: Critical Path

**Critical Path = A -> B -> C -> F -> H**
**Project Duration = 28 days**

Critical activities have **ZERO float**. Any delay in critical activity = delay in entire project.

```
Critical Path (highlighted with *):

  *A(4)* --> *B(6)* --> *C(8)* --> *F(7)* --> *H(3)*
                         |
  Total: 4 + 6 + 8 + 7 + 3 = 28 days
```

---

## Steps in Constructing PERT Network

### Step 1: List Activities with Three Time Estimates

| Activity | Predecessor | to (Optimistic) | tm (Most Likely) | tp (Pessimistic) |
| -------- | ----------- | --------------- | ---------------- | ---------------- |
| A        | -           | 2               | 4                | 6                |
| B        | A           | 3               | 5                | 9                |
| C        | A           | 4               | 6                | 10               |
| D        | B           | 1               | 3                | 5                |
| E        | C           | 2               | 4                | 8                |
| F        | D, E        | 3               | 6                | 9                |

### Step 2: Calculate Expected Time (te) for Each Activity

Formula: **te = (to + 4\*tm + tp) / 6**

| Activity | to  | tm  | tp  | te = (to+4tm+tp)/6     |
| -------- | --- | --- | --- | ---------------------- |
| A        | 2   | 4   | 6   | (2+16+6)/6 = **4.00**  |
| B        | 3   | 5   | 9   | (3+20+9)/6 = **5.33**  |
| C        | 4   | 6   | 10  | (4+24+10)/6 = **6.33** |
| D        | 1   | 3   | 5   | (1+12+5)/6 = **3.00**  |
| E        | 2   | 4   | 8   | (2+16+8)/6 = **4.33**  |
| F        | 3   | 6   | 9   | (3+24+9)/6 = **6.00**  |

### Step 3: Draw Network Diagram (same as CPM)

```
          +---+     +---+
     +--->| B |---->| D |---+
     |    |5.33|    |3.00|   |
+----+    +---+     +---+   |   +----+
| A  |                      +-->| F  |
|4.00|                      |   |6.00|
+----+    +---+     +---+   |   +----+
     |    | C  |--->| E |---+
     +--->|6.33|    |4.33|
          +---+     +---+
```

### Step 4: Forward Pass and Backward Pass (same as CPM, using te values)

**Forward Pass:**

| Activity | te   | EST                       | EFT   |
| -------- | ---- | ------------------------- | ----- |
| A        | 4.00 | 0                         | 4.00  |
| B        | 5.33 | 4.00                      | 9.33  |
| C        | 6.33 | 4.00                      | 10.33 |
| D        | 3.00 | 9.33                      | 12.33 |
| E        | 4.33 | 10.33                     | 14.66 |
| F        | 6.00 | max(12.33, 14.66) = 14.66 | 20.66 |

**Expected Project Duration (Te) = 20.66 days**

**Backward Pass:**

| Activity | te   | LFT   | LST   | Float |
| -------- | ---- | ----- | ----- | ----- |
| F        | 6.00 | 20.66 | 14.66 | **0** |
| E        | 4.33 | 14.66 | 10.33 | **0** |
| D        | 3.00 | 14.66 | 11.66 | 2.33  |
| C        | 6.33 | 10.33 | 4.00  | **0** |
| B        | 5.33 | 11.66 | 6.33  | 2.33  |
| A        | 4.00 | 4.00  | 0     | **0** |

### Step 5: Identify Critical Path

**Critical Path: A -> C -> E -> F** (all zero float activities)
**Expected Duration = 4.00 + 6.33 + 4.33 + 6.00 = 20.66 days**

### Step 6: Calculate Variance of Critical Path Activities

Formula: **Variance = ((tp - to) / 6)^2**

| Critical Activity | to  | tp  | Variance = ((tp-to)/6)^2             |
| ----------------- | --- | --- | ------------------------------------ |
| A                 | 2   | 6   | ((6-2)/6)^2 = (0.667)^2 = **0.444**  |
| C                 | 4   | 10  | ((10-4)/6)^2 = (1.000)^2 = **1.000** |
| E                 | 2   | 8   | ((8-2)/6)^2 = (1.000)^2 = **1.000**  |
| F                 | 3   | 9   | ((9-3)/6)^2 = (1.000)^2 = **1.000**  |

**Project Variance = 0.444 + 1.000 + 1.000 + 1.000 = 3.444**
**Project Standard Deviation = sqrt(3.444) = 1.856 days**

### Step 7: Probability Calculation (PERT Specialty)

**Q: What is the probability of completing the project in 23 days?**

```
Z = (T - Te) / sigma
Z = (23 - 20.66) / 1.856
Z = 2.34 / 1.856
Z = 1.26
```

From Z-table: P(Z <= 1.26) = **0.8962 = 89.62%**

There is an **89.62% probability** of completing the project within 23 days.

---

## Summary Comparison Diagram

```
+==========================================+
|           PROJECT MANAGEMENT             |
+==========================================+
          |                    |
    +-----+-----+      +------+------+
    |    CPM     |      |    PERT     |
    +-----+-----+      +------+------+
          |                    |
  Deterministic          Probabilistic
  Single time est.       3 time estimates
  Known activities       Uncertain activities
  Activity-oriented      Event-oriented
  Cost optimization      Probability analysis
  Construction/Mfg       R&D/New projects
  Fixed duration         te=(to+4tm+tp)/6
  No probability         Uses Z-score
  Supports crashing      No crashing
```

---

## Key Formulas Quick Reference

| Formula              | Expression                                   |
| -------------------- | -------------------------------------------- |
| Expected time (PERT) | te = (to + 4tm + tp) / 6                     |
| Variance (PERT)      | sigma^2 = ((tp - to) / 6)^2                  |
| Std Deviation        | sigma = (tp - to) / 6                        |
| Project Variance     | Sum of variances on critical path            |
| Z-score              | Z = (T - Te) / sqrt(Project Variance)        |
| EFT                  | EST + Duration                               |
| LST                  | LFT - Duration                               |
| Total Float          | LST - EST or LFT - EFT                       |
| Free Float           | EST(successor) - EFT(current)                |
| Critical Path        | Longest path = all activities with Float = 0 |

---

## Exam Tips

1. **Always draw the network diagram** — gets marks even if calculation wrong
2. **Show forward and backward pass tables** clearly
3. **Critical path = longest duration path** (not shortest!)
4. **Float = 0 means critical** — any delay = project delay
5. In PERT: always compute te first, THEN do forward/backward pass
6. For probability questions: compute Z, then use normal distribution table
7. **Dummy activities** needed when two activities share same start AND end nodes (AOA only)
8. CPM questions often ask for **crashing** — reduce critical path activities first
