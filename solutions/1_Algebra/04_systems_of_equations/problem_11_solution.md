# Problem 11: A Parameter in a System of Three Equations

## Question

Analyze the number of solutions depending on $t$:

$$
\begin{cases}
x+y+z=1, \\
x+ty+z=2, \\
x+y+tz=3.
\end{cases}
$$

Use elimination and separately analyze the parameter values for which a standard calculation step ceases to be valid.

---

## Solution

### 1. Setting Up the Augmented Matrix and Forward Elimination

Write the linear system in augmented matrix form $[A(t) \mid b]$:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
1 & t & 1 & \mid & 2 \\
1 & 1 & t & \mid & 3 \\
\end{pmatrix}
$$

Eliminate $x$ from Row 2 and Row 3 using the operations $R_2 \leftarrow R_2 - R_1$ and $R_3 \leftarrow R_3 - R_1$. Because these operations only subtract $1$ times Row 1 (no division by any expression involving $t$), they are valid for **every real value of $t \in \mathbb{R}$**:
- New Row 2: $(1 - 1,\ t - 1,\ 1 - 1 \mid 2 - 1) = (0,\ t - 1,\ 0 \mid 1)$
- New Row 3: $(1 - 1,\ 1 - 1,\ t - 1 \mid 3 - 1) = (0,\ 0,\ t - 1 \mid 2)$

The augmented matrix is already in upper triangular (row echelon) form:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & t - 1 & 0 & \mid & 1 \\
0 & 0 & t - 1 & \mid & 2 \\
\end{pmatrix}
$$

In equation form, this reduced system reads:

$$
\begin{cases}
x + y + z = 1, \\
(t - 1)y = 1, \\
(t - 1)z = 2.
\end{cases}
$$

---

### 2. Identifying Where the Standard Step Ceases to Be Valid

To solve the second and third equations for $y$ and $z$, the standard back-substitution step divides both equations by the coefficient $t - 1$. Division by $t - 1$ is valid **if and only if** $t - 1 \neq 0$, i.e., $t \neq 1$.

At $t = 1$, we have $t - 1 = 0$, so dividing by $t - 1$ would divide by zero and is invalid. We therefore split the analysis into two exhaustive cases: $t \neq 1$ and $t = 1$.

---

### 3. Case-by-Case Analysis

#### Case 1: $t \neq 1$ — Exactly One Solution

When $t \neq 1$, we have $t - 1 \neq 0$, so all three columns have non-zero pivots ($1$, $t - 1$, and $t - 1$). Dividing Row 3 and Row 2 by $t - 1$ gives:

$$
z = \frac{2}{t - 1}, \qquad y = \frac{1}{t - 1}
$$

Substituting $y$ and $z$ into the first equation $x + y + z = 1$:

$$
\begin{aligned}
x &= 1 - y - z \\
  &= 1 - \frac{1}{t - 1} - \frac{2}{t - 1} \\
  &= 1 - \frac{3}{t - 1} \\
  &= \frac{(t - 1) - 3}{t - 1} \\
  &= \frac{t - 4}{t - 1}
\end{aligned}
$$

Thus, for every $t \neq 1$, the system has **exactly one unique solution**:

$$
(x, y, z) = \left(\frac{t - 4}{t - 1},\ \frac{1}{t - 1},\ \frac{2}{t - 1}\right)
$$

#### Case 2: $t = 1$ — No Solution (Inconsistent System)

Substituting $t = 1$ directly into the row echelon matrix before any division gives:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & 0 & 0 & \mid & 1 \\
0 & 0 & 0 & \mid & 2 \\
\end{pmatrix}
$$

Row 2 translates to the impossible equation $0 = 1$ (and Row 3 translates to $0 = 2$). Indeed, substituting $t = 1$ into the original system yields three parallel, distinct planes:

$$
\begin{cases}
x + y + z = 1, \\
x + y + z = 2, \\
x + y + z = 3,
\end{cases}
$$

since the quantity $x + y + z$ cannot simultaneously equal $1$, $2$, and $3$. Hence, for $t = 1$, the system has **no solution**.

*(Note: Because no value of $t$ simultaneously makes $t - 1 = 0$ and the right-hand sides $1$ and $2$ equal to $0$, the case of infinitely many solutions never occurs for this system.)*

---

## Verification and Consistency Checks

### Direct Substitution of the Formula for $t \neq 1$

Checking $(x, y, z) = \left(\frac{t - 4}{t - 1}, \frac{1}{t - 1}, \frac{2}{t - 1}\right)$ in all three original equations:
1. **Equation 1:**

$$
x + y + z = \frac{(t - 4) + 1 + 2}{t - 1} = \frac{t - 1}{t - 1} = 1
$$

2. **Equation 2:**

$$
x + ty + z = \frac{(t - 4) + t + 2}{t - 1} = \frac{2t - 2}{t - 1} = \frac{2(t - 1)}{t - 1} = 2
$$

3. **Equation 3:**

$$
x + y + tz = \frac{(t - 4) + 1 + 2t}{t - 1} = \frac{3t - 3}{t - 1} = \frac{3(t - 1)}{t - 1} = 3
$$

### Summary Classification Table

| Parameter Value | Reduced System | Number of Solutions |
| :--- | :--- | :--- |
| $t \neq 1$ | Three non-zero pivots $1,\ t-1,\ t-1$ | **Exactly $1$ solution** |
| $t = 1$ | Contradictory rows $0 = 1$ and $0 = 2$ | **$0$ solutions** (inconsistent) |

---

## Why This Exercise Matters

- **Never Divide by a Parameter Expression Without Case Splitting:** Dividing by $t - 1$ blindly hides the singular case $t = 1$; inspecting $t - 1 = 0$ separately ensures no parameter value is overlooked.
