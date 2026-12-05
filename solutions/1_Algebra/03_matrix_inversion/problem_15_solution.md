# Problem 15: Two Methods for Solving the Same System

## Question

For

$$
A=
\begin{pmatrix}
2 & 1 \\
1 & 3 \\
\end{pmatrix},\qquad b=
\begin{pmatrix}
7 \\
8 \\
\end{pmatrix}
$$

solve $Ax=b$ in two ways:

1. using $A^{-1}b$,
2. using Gaussian elimination.

Compare both solutions, the number of essential steps, and state which method was simpler in this example.

---

## Solution

### 1. Method 1: Solving via the Matrix Inverse ($x = A^{-1}b$)

#### Step 1: Compute $\det A$

$$
\det A = (2)(3) - (1)(1) = 6 - 1 = 5 \neq 0
$$

Since $\det A = 5 \neq 0$, $A$ is invertible and $Ax = b$ has a unique solution.

#### Step 2: Write $A^{-1}$ Using the $2 \times 2$ Formula

Swapping the diagonal entries $2$ and $3$, negating the off-diagonal entries $1$ and $1$, and dividing by $\det A = 5$:

$$
A^{-1} = \frac{1}{5}
\begin{pmatrix}
3 & -1 \\
-1 & 2 \\
\end{pmatrix}
$$

#### Step 3: Multiply $A^{-1}$ by $b$

$$
\begin{aligned}
x = A^{-1}b &= \frac{1}{5}
\begin{pmatrix}
3 & -1 \\
-1 & 2 \\
\end{pmatrix}
\begin{pmatrix}
7 \\
8 \\
\end{pmatrix} \\
&= \frac{1}{5}
\begin{pmatrix}
3(7) + (-1)(8) \\
(-1)(7) + 2(8) \\
\end{pmatrix} \\
&= \frac{1}{5}
\begin{pmatrix}
21 - 8 \\
-7 + 16 \\
\end{pmatrix} \\
&= \frac{1}{5}
\begin{pmatrix}
13 \\
9 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
\frac{13}{5} \\
\frac{9}{5} \\
\end{pmatrix}
\end{aligned}
$$

---

### 2. Method 2: Solving via Gaussian Elimination

Set up the augmented matrix $[A \mid b]$ for the linear system

$$
\begin{cases}
2x_1 + x_2 = 7, \\
x_1 + 3x_2 = 8.
\end{cases}
$$

Writing $[A \mid b]$ explicitly:

$$
\begin{pmatrix}
2 & 1 & \mid & 7 \\
1 & 3 & \mid & 8 \\
\end{pmatrix}
$$

#### Step 1: Swap Rows ($R_1 \leftrightarrow R_2$) to Place Pivot $1$ in the Top-Left Corner

Swapping avoids fractions during forward elimination:

$$
\begin{pmatrix}
1 & 3 & \mid & 8 \\
2 & 1 & \mid & 7 \\
\end{pmatrix}
$$

#### Step 2: Eliminate $x_1$ from Row 2 ($R_2 \leftarrow R_2 - 2R_1$)

Computing the new Row 2: $(2 - 2(1),\ 1 - 2(3) \mid 7 - 2(8)) = (0,\ -5 \mid -9)$:

$$
\begin{pmatrix}
1 & 3 & \mid & 8 \\
0 & -5 & \mid & -9 \\
\end{pmatrix}
$$

#### Step 3: Back-Substitution

From Row 2:

$$
-5x_2 = -9 \implies x_2 = \frac{-9}{-5} = \frac{9}{5}
$$

Substituting $x_2 = \frac{9}{5}$ into Row 1 ($x_1 + 3x_2 = 8$):

$$
\begin{aligned}
x_1 &= 8 - 3\left(\frac{9}{5}\right) \\
    &= \frac{40}{5} - \frac{27}{5} \\
    &= \frac{13}{5}
\end{aligned}
$$

Thus Gaussian elimination gives the identical solution vector:

$$
x =
\begin{pmatrix}
\frac{13}{5} \\
\frac{9}{5} \\
\end{pmatrix}
$$

---

### 3. Comparison of the Two Methods

| Criterion | Method 1: $x = A^{-1}b$ | Method 2: Gaussian Elimination |
| :--- | :--- | :--- |
| **Essential steps** | 3 steps: (1) $\det A$, (2) $2\times 2$ adjugate, (3) product $A^{-1}b$ | 3 steps: (1) swap rows, (2) 1 elimination op, (3) back-substitution |
| **Fraction handling** | Factor $\frac{1}{5}$ stays factored out until the very end | Fraction $\frac{9}{5}$ appears before back-substituting for $x_1$ |
| **Reusability for new $b$** | High: once $A^{-1}$ is known, each new $b$ takes 1 multiplication | Low: right-hand side operations must be repeated for new $b$ |
| **Scaling to $3\times 3$ and larger** | Expensive: finding $A^{-1}$ requires full Gauss–Jordan on $n$ RHS columns | Efficient: eliminates on a single RHS column $b$ ($\approx 3\times$ less work) |

#### Which Method Was Simpler in This Example?

- **For this specific $2 \times 2$ system**, both methods take essentially the same small amount of work, and **Method 1 ($A^{-1}b$) is slightly cleaner** for hand arithmetic because the ready-made $2 \times 2$ inverse formula lets us keep the factor $\frac{1}{5}$ outside the matrix and work entirely with integers ($21 - 8 = 13$ and $-7 + 16 = 9$) until the final step.
- **However, for $3 \times 3$ or larger systems with a single right-hand side $b$**, no one-step inverse formula exists, so **Gaussian elimination is substantially simpler and faster** than computing $A^{-1}$ first.

---

## Verification and Consistency Checks

### Substituting $x = \left(\frac{13}{5}, \frac{9}{5}\right)^T$ into $Ax = b$

- **First equation ($2x_1 + x_2 = 7$):**

$$
2\left(\frac{13}{5}\right) + \frac{9}{5} = \frac{26 + 9}{5} = \frac{35}{5} = 7
$$

- **Second equation ($x_1 + 3x_2 = 8$):**

$$
\frac{13}{5} + 3\left(\frac{9}{5}\right) = \frac{13 + 27}{5} = \frac{40}{5} = 8
$$

Both equations hold identically.

---

## Why This Exercise Matters

- **Context-Aware Method Selection:** Knowing both $x = A^{-1}b$ and Gaussian elimination allows you to pick the $2 \times 2$ inverse formula when $n = 2$ (or when many right-hand sides share the same $A$), while preferring Gaussian elimination for single systems of size $3 \times 3$ and higher.
