# Problem 14: A System of Equations and the Determinant

## Question

Consider the system $Ax=b$, where

$$
A=
\begin{pmatrix}
1 & 2 \\
k & 4 \\
\end{pmatrix}.
$$

For which values of $k$ does the system have exactly one solution for every $b$? For the remaining value, give an example of a right-hand side $b$ for which the system has infinitely many solutions, and an example for which it has no solution.

---

## Solution

### 1. Condition for a Unique Solution for Every $b \in \mathbb{R}^2$

A square linear system $Ax = b$ has **exactly one solution for every right-hand side vector $b$** if and only if the coefficient matrix $A$ is invertible (in which case the unique solution is $x = A^{-1}b$). In turn, $A$ is invertible if and only if $\det A \neq 0$.

Computing the determinant of $A$:

$$
\begin{aligned}
\det A &= \det
\begin{pmatrix}
1 & 2 \\
k & 4 \\
\end{pmatrix} \\
&= (1)(4) - (2)(k) \\
&= 4 - 2k
\end{aligned}
$$

Setting $\det A \neq 0$:

$$
4 - 2k \neq 0 \iff 2k \neq 4 \iff k \neq 2
$$

Therefore, the system $Ax = b$ has **exactly one solution for every $b \in \mathbb{R}^2$** whenever:

$$
k \neq 2
$$

---

### 2. Analyzing the Remaining Singular Case ($k = 2$)

When $k = 2$, we have $\det A = 0$ and the coefficient matrix becomes:

$$
A =
\begin{pmatrix}
1 & 2 \\
2 & 4 \\
\end{pmatrix}
$$

For a right-hand side vector $b = (b_1, b_2)^T$, the system $Ax = b$ is:

$$
\begin{cases}
x_1 + 2x_2 = b_1, \\
2x_1 + 4x_2 = b_2.
\end{cases}
$$

Notice that the left-hand side of the second equation is **exact twice** the left-hand side of the first equation: $2(x_1 + 2x_2) = 2x_1 + 4x_2$. Applying the row operation $R_2 \leftarrow R_2 - 2R_1$ to the augmented matrix gives:

$$
\begin{pmatrix}
1 & 2 & \mid & b_1 \\
0 & 0 & \mid & b_2 - 2b_1 \\
\end{pmatrix}
$$

Thus, when $k = 2$:
- Consistency requires $b_2 - 2b_1 = 0$, i.e., $b_2 = 2b_1$ (the system then reduces to one single line equation $x_1 + 2x_2 = b_1$ with one free variable, giving **infinitely many solutions**).
- Whenever $b_2 \neq 2b_1$, the second row reads $0 = b_2 - 2b_1 \neq 0$, a contradiction giving **no solution**.

---

### 3. Concrete Examples for $k = 2$

#### 1. Example of $b$ Giving Infinitely Many Solutions

Choose any vector $b$ with $b_2 = 2b_1$, for example:

$$
b =
\begin{pmatrix}
3 \\
6 \\
\end{pmatrix}
$$

The system becomes:

$$
\begin{cases}
x_1 + 2x_2 = 3, \\
2x_1 + 4x_2 = 6.
\end{cases}
$$

Dividing the second equation by $2$ reproduces $x_1 + 2x_2 = 3$. Setting the free parameter $x_2 = t \in \mathbb{R}$ gives $x_1 = 3 - 2t$, yielding infinitely many solutions:

$$
\begin{pmatrix}
x_1 \\
x_2 \\
\end{pmatrix}
= \begin{pmatrix}
3 - 2t \\
t \\
\end{pmatrix}, \qquad t \in \mathbb{R}
$$

#### 2. Example of $b$ Giving No Solution

Choose any vector $b$ with $b_2 \neq 2b_1$, for example:

$$
b =
\begin{pmatrix}
3 \\
5 \\
\end{pmatrix}
$$

The system becomes:

$$
\begin{cases}
x_1 + 2x_2 = 3, \\
2x_1 + 4x_2 = 5.
\end{cases}
$$

Multiplying the first equation by $2$ requires $2x_1 + 4x_2 = 6$, which directly contradicts the second equation $2x_1 + 4x_2 = 5$ (subtracting gives $0 = -1$). Geometrically, $x_1 + 2x_2 = 3$ and $2x_1 + 4x_2 = 5$ are two parallel, distinct lines in $\mathbb{R}^2$, so they never intersect.

---

## Verification and Consistency Checks

### Summary Classification for $Ax = b$

| Parameter $k$ | Determinant $\det A = 4 - 2k$ | Condition on $b = (b_1, b_2)^T$ | Number of Solutions | Geometric Meaning in $\mathbb{R}^2$ |
| :--- | :--- | :--- | :--- | :--- |
| $k \neq 2$ | $\det A \neq 0$ | Any $b \in \mathbb{R}^2$ | Exactly $1$ | Two lines with different slopes intersecting at one point |
| $k = 2$ | $\det A = 0$ | $b_2 = 2b_1$ (e.g., $b = (3, 6)^T$) | Infinitely many | Two coincident (identical) lines |
| $k = 2$ | $\det A = 0$ | $b_2 \neq 2b_1$ (e.g., $b = (3, 5)^T$) | $0$ (none) | Two parallel, distinct lines |

---

## Why This Exercise Matters

- **What $\det A = 0$ Does and Does Not Say:** While $\det A \neq 0$ guarantees a unique solution for every $b$, $\det A = 0$ does **not** automatically mean "no solution"—it splits into either infinitely many solutions or no solution depending on whether $b$ satisfies the compatibility relation.
