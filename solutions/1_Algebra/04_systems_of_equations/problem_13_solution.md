# Problem 13: Does Every Equation Add New Information?

## Question

Consider the system

$$
x_1+x_2=10,\qquad x_2+x_3=8,\qquad x_1-x_3=2.
$$

Solve it and check whether all three equations are independently necessary to describe the solution set. If one follows from the others, show this by calculation.

---

## Solution

### 1. Solving the System by Gaussian Elimination

Write the three equations in standard order with all three unknowns $x_1, x_2, x_3$ aligned:

$$
\begin{cases}
x_1 + x_2 + 0x_3 = 10, \\
0x_1 + x_2 + x_3 = 8, \\
x_1 + 0x_2 - x_3 = 2.
\end{cases}
$$

The augmented matrix is:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
1 & 0 & -1 & \mid & 2 \\
\end{pmatrix}
$$

#### Step 1: Eliminate $x_1$ from Row 3 ($R_3 \leftarrow R_3 - R_1$)

Computing the new Row 3: $(1 - 1,\ 0 - 1,\ -1 - 0 \mid 2 - 10) = (0,\ -1,\ -1 \mid -8)$:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & -1 & -1 & \mid & -8 \\
\end{pmatrix}
$$

#### Step 2: Eliminate $x_2$ from Row 3 ($R_3 \leftarrow R_3 + R_2$)

Computing the new Row 3: $(0 + 0,\ -1 + 1,\ -1 + 1 \mid -8 + 8) = (0,\ 0,\ 0 \mid 0)$:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

#### Step 3: Parametric Solution

Row 3 has collapsed to $0 = 0$, leaving $2$ pivot variables ($x_1, x_2$) and $1$ free variable ($x_3$). Setting $x_3 = t \in \mathbb{R}$:
- From Row 2 ($x_2 + x_3 = 8$):

$$
x_2 = 8 - t
$$

- From Row 1 ($x_1 + x_2 = 10$):

$$
x_1 = 10 - x_2 = 10 - (8 - t) = 2 + t
$$

Thus the system has infinitely many solutions given by:

$$
\begin{pmatrix}
x_1 \\
x_2 \\
x_3 \\
\end{pmatrix}
= \begin{pmatrix}
2 + t \\
8 - t \\
t \\
\end{pmatrix}
= \begin{pmatrix}
2 \\
8 \\
0 \\
\end{pmatrix}
+ t
\begin{pmatrix}
1 \\
-1 \\
1 \\
\end{pmatrix}, \qquad t \in \mathbb{R}
$$

---

### 2. Are All Three Equations Independently Necessary?

**No.** All three equations are **not** independently necessary—one of the equations is **redundant** because it is a direct algebraic consequence of the other two.

#### Explicit Calculation Showing Redundancy

Subtract the second equation ($x_2 + x_3 = 8$) from the first equation ($x_1 + x_2 = 10$):

$$
\begin{aligned}
(x_1 + x_2) - (x_2 + x_3) &= 10 - 8 \\
x_1 + x_2 - x_2 - x_3 &= 2 \\
x_1 - x_3 &= 2
\end{aligned}
$$

This derived relation $x_1 - x_3 = 2$ is **identical** to the third equation! Therefore:
- Every triple $(x_1, x_2, x_3)$ that satisfies the first two equations ($x_1 + x_2 = 10$ and $x_2 + x_3 = 8$) **automatically** satisfies the third equation ($x_1 - x_3 = 2$).
- Dropping the third equation (or in fact dropping *any single one* of the three equations, since $\mathrm{Eq}_1 = \mathrm{Eq}_2 + \mathrm{Eq}_3$ and $\mathrm{Eq}_2 = \mathrm{Eq}_1 - \mathrm{Eq}_3$) leaves the exact same solution set. Only **two** of the three equations carry independent information.

---

## Verification and Consistency Checks

### Checking the Parametric Solution in All Three Original Equations

For any $t \in \mathbb{R}$, let $(x_1, x_2, x_3) = (2 + t, 8 - t, t)$:
1. $x_1 + x_2 = (2 + t) + (8 - t) = 10$
2. $x_2 + x_3 = (8 - t) + t = 8$
3. $x_1 - x_3 = (2 + t) - t = 2$

For example, at $t = 3$, $(x_1, x_2, x_3) = (5, 5, 3)$ gives $5 + 5 = 10$, $5 + 3 = 8$, and $5 - 3 = 2$.

---

## Why This Exercise Matters

- **Counting Equations Is Not Counting Constraints:** Having $3$ equations in $3$ unknowns does not guarantee a unique solution. What determines the dimension of the solution set is the **number of linearly independent equations** (the rank of $[A \mid b]$, here $2$), not the raw number of written equations.
- **Zero Row $(0\ \dots\ 0 \mid 0)$ as a Redundancy Detector:** Whenever Gaussian elimination turns an equation into $0 = 0$, it proves that the eliminated equation was a linear combination of the preceding equations.
