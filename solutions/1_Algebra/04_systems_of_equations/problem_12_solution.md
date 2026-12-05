# Problem 12: Homogeneous System

## Question

Solve

$$
\begin{cases}
x+2y-z=0, \\
2x+4y-2z=0, \\
x-y+2z=0.
\end{cases}
$$

Give all solutions in parametric form and explain why $(0,0,0)$ always satisfies a homogeneous system.

---

## Solution

### 1. Why $(0, 0, 0)$ Always Satisfies Any Homogeneous System

A linear system $Ax = 0$ is called **homogeneous** because every equation has constant term $0$ on the right-hand side:

$$
a_{i1}x_1 + a_{i2}x_2 + \dots + a_{in}x_n = 0 \qquad (i = 1, \dots, m)
$$

Substituting the zero vector $(x_1, x_2, \dots, x_n) = (0, 0, \dots, 0)$ makes every product $a_{ij} \cdot 0 = 0$, so every left-hand side evaluates to $0 + 0 + \dots + 0 = 0$ regardless of the coefficients $a_{ij}$ (in matrix notation, $A \cdot 0 = 0$).

Consequently:
- A homogeneous system is **never inconsistent**—it always possesses at least the **trivial solution** $(0, 0, 0)$.
- Geometrically in $\mathbb{R}^3$, every homogeneous equation $a x + b y + c z = 0$ describes a plane passing through the origin $(0, 0, 0)$, so the origin automatically belongs to their intersection.

---

### 2. Gaussian Elimination on the Augmented Matrix $[A \mid 0]$

Write the augmented matrix of the system:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
2 & 4 & -2 & \mid & 0 \\
1 & -1 & 2 & \mid & 0 \\
\end{pmatrix}
$$

#### Step 1: Eliminate $x$ from Rows 2 and 3

Apply $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - R_1$:
- New Row 2: $(2 - 2(1),\ 4 - 2(2),\ -2 - 2(-1) \mid 0) = (0,\ 0,\ 0 \mid 0)$ (because Row 2 was $2 \cdot R_1$)
- New Row 3: $(1 - 1,\ -1 - 2,\ 2 - (-1) \mid 0) = (0,\ -3,\ 3 \mid 0)$

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
0 & -3 & 3 & \mid & 0 \\
\end{pmatrix}
$$

#### Step 2: Reorder and Normalize Row 2

Swap Row 2 and Row 3 ($R_2 \leftrightarrow R_3$) to move the zero row to the bottom, and divide the new Row 2 by $-3$ ($R_2 \leftarrow -\frac{1}{3}R_2$):

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 1 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

---

### 3. Parametric Form of All Solutions

In the row echelon form above:
- There are $2$ pivot columns (corresponding to $x$ and $y$) and $3$ unknowns in total.
- Therefore, there is $3 - 2 = 1$ **free variable**, namely $z$.

Let $z = t$, where $t \in \mathbb{R}$ is an arbitrary real parameter:
1. From Row 2 ($y - z = 0$):

$$
y = z = t
$$

2. From Row 1 ($x + 2y - z = 0$):

$$
\begin{aligned}
x &= -2y + z \\
  &= -2t + t \\
  &= -t
\end{aligned}
$$

Thus, the complete solution set in parametric vector form is:

$$
\begin{pmatrix}
x \\
y \\
z \\
\end{pmatrix}
= \begin{pmatrix}
-t \\
t \\
t \\
\end{pmatrix}
= t
\begin{pmatrix}
-1 \\
1 \\
1 \\
\end{pmatrix}, \qquad t \in \mathbb{R}
$$

Geometrically, the solution set is a straight line passing through the origin $(0, 0, 0)$ (recovered at $t = 0$) in the direction $(-1, 1, 1)$.

---

## Verification and Consistency Checks

### Substituting $(x, y, z) = (-t, t, t)$ into All Three Equations

- **Equation 1:** $x + 2y - z = (-t) + 2(t) - t = 0$
- **Equation 2:** $2x + 4y - 2z = 2(-t) + 4(t) - 2(t) = 0$
- **Equation 3:** $x - y + 2z = (-t) - t + 2(t) = 0$

Every equation vanishes identically for all $t \in \mathbb{R}$.

---

## Why This Exercise Matters

- **Dichotomy for Homogeneous Systems:** Because $(0, 0, 0)$ is always a solution, a homogeneous system $Ax = 0$ has only **two** possibilities instead of three: either the unique trivial solution $x = 0$ (no free variables) or infinitely many solutions forming a line/plane through the origin (at least one free variable).
