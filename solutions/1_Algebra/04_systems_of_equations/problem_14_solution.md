# Problem 14: A Small Change in the Right-Hand Side

## Question

Compare the systems

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3
\end{cases}
$$

and

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3.1.
\end{cases}
$$

Check the consistency of each system and explain why a small change in one number can change the type of the system.

---

## Solution

### 1. Consistency Analysis of the First System

Write the augmented matrix of the first system:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & -1 & \mid & 1 \\
3 & 0 & \mid & 3 \\
\end{pmatrix}
$$

Apply $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - 3R_1$:
- New Row 2: $(2 - 2,\ -1 - 2 \mid 1 - 4) = (0,\ -3 \mid -3)$
- New Row 3: $(3 - 3,\ 0 - 3 \mid 3 - 6) = (0,\ -3 \mid -3)$

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -3 & \mid & -3 \\
0 & -3 & \mid & -3 \\
\end{pmatrix}
$$

Next, apply $R_3 \leftarrow R_3 - R_2$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -3 & \mid & -3 \\
0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

- **Consistency and Solution:** There is no contradictory row (Row 3 is $0 = 0$). From Row 2, $-3y = -3 \implies y = 1$; from Row 1, $x = 2 - 1 = 1$.
- The first system is **consistent** and has **exactly one solution**: $(x, y) = (1, 1)$.

---

### 2. Consistency Analysis of the Second System

Write the augmented matrix of the second system (where only the third right-hand entry changed from $3$ to $3.1$):

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & -1 & \mid & 1 \\
3 & 0 & \mid & 3.1 \\
\end{pmatrix}
$$

Apply the exact same elimination steps $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - 3R_1$:
- New Row 2: $(0,\ -3 \mid -3)$
- New Row 3: $(3 - 3,\ 0 - 3 \mid 3.1 - 6) = (0,\ -3 \mid -2.9)$

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -3 & \mid & -3 \\
0 & -3 & \mid & -2.9 \\
\end{pmatrix}
$$

Now apply $R_3 \leftarrow R_3 - R_2$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -3 & \mid & -3 \\
0 & 0 & \mid & 0.1 \\
\end{pmatrix}
$$

- **Consistency:** Row 3 translates to the equation $0x + 0y = 0.1$, i.e., $0 = 0.1$, which is false.
- Therefore, the second system is **inconsistent** (**no solution**).

---

### 3. Why a Small Change in One Number Changes the Type of the System

#### 1. Algebraic Reason (Overdetermined Compatibility Condition)

Both systems have **3 equations in only 2 unknowns** ($x$ and $y$). Notice that the left-hand side of the third equation is the exact sum of the left-hand sides of the first two equations:

$$
(x + y) + (2x - y) = 3x
$$

Therefore, the first two equations **already force** the value of $3x$ to be $2 + 1 = 3$ (giving the unique candidate $(x, y) = (1, 1)$). No freedom remains for the third right-hand side $b_3$:
- If $b_3 = 3$ (exact match), the third equation is satisfied by $(1, 1)$ and the system is consistent.
- If $b_3$ is perturbed by **any** non-zero amount $\varepsilon \neq 0$ (even $\varepsilon = 0.1$ or $\varepsilon = 10^{-9}$), we simultaneously demand $3x = 3$ and $3x = 3 + \varepsilon$, creating an immediate contradiction $0 = \varepsilon$.

#### 2. Geometric Reason (Three Lines Meeting at One Point in $\mathbb{R}^2$)

In the $xy$-plane:
- The first two equations $x + y = 2$ and $2x - y = 1$ represent two non-parallel lines that intersect at the single point $P = (1, 1)$.
- In System 1, the third line $3x = 3$ ($x = 1$) passes directly through that exact intersection point $(1, 1)$ (three concurrent lines).
- In System 2, changing $3$ to $3.1$ shifts the vertical line slightly to the right to $x = \frac{3.1}{3} = \frac{31}{30} \approx 1.0333$. Even a tiny shift moves the third line off the point $(1, 1)$, so no single point lies on all three lines at once!

---

## Verification and Consistency Checks

### Direct Substitution Check at $(x, y) = (1, 1)$

| Equation | System 1 ($b_3 = 3$) at $(1,1)$ | System 2 ($b_3 = 3.1$) at $(1,1)$ |
| :--- | :--- | :--- |
| $x + y = 2$ | $1 + 1 = 2$ (holds) | $1 + 1 = 2$ (holds) |
| $2x - y = 1$ | $2(1) - 1 = 1$ (holds) | $2(1) - 1 = 1$ (holds) |
| Third equation | $3(1) = 3$ (holds) | $3(1) = 3 \neq 3.1$ (fails by $0.1$) |

---

## Why This Exercise Matters

- **Fragility of Overdetermined Exact Systems:** When there are more equations than unknowns, exact solvability is an exceptional coincidence requiring the right-hand side vector $b$ to satisfy strict compatibility equations; in real measurements with rounding or sensor noise (like $3.1$ instead of $3$), overdetermined systems typically have no exact solution (motivating least-squares approximation).
