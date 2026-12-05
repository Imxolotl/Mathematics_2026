# Problem 12: A Parameter Revealed by a Row Operation

## Question

For

$$
A(t)=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & t \\
0 & 1 & 1 \\
\end{pmatrix}
$$

find the values of $t$ for which the matrix is not invertible.

Before computing the determinant, perform the operation

$$
R_2\leftarrow R_2-2R_1
$$

and use the resulting structure. At the end, explain what special thing happens to the rows for the value of the parameter you found.

---

## Solution

### 1. Performing the Row Operation $R_2 \leftarrow R_2 - 2R_1$

Adding $-2$ times Row 1 to Row 2 is an elementary row-addition operation, so it preserves the determinant for every $t \in \mathbb{R}$:

$$
\det B(t) = \det A(t)
$$

Computing the new second row entry by entry:

$$
(2 - 2(1),\ 4 - 2(2),\ t - 2(3)) = (0,\ 0,\ t - 6)
$$

Thus $A(t)$ transforms into the simplified matrix:

$$
B(t) =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 0 & t - 6 \\
0 & 1 & 1 \\
\end{pmatrix}
$$

---

### 2. Using the Resulting Structure to Compute $\det A(t)$ and Noninvertibility

Notice that the first two entries of Row 2 in $B(t)$ are both $0$. Swapping Row 2 and Row 3 ($R_2 \leftrightarrow R_3$) turns the matrix into an upper triangular matrix $U(t)$ and reverses the sign of the determinant:

$$
U(t) =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & t - 6 \\
\end{pmatrix}, \qquad \det B(t) = -\det U(t)
$$

Since $U(t)$ is upper triangular, its determinant is the product of its diagonal entries:

$$
\det U(t) = 1 \cdot 1 \cdot (t - 6) = t - 6
$$

Therefore, the determinant of $A(t)$ is:

$$
\det A(t) = -(t - 6) = 6 - t
$$

A square matrix is **not invertible** if and only if its determinant equals $0$:

$$
\det A(t) = 0 \iff 6 - t = 0 \iff t = 6
$$

Hence, $A(t)$ fails to be invertible for the unique parameter value:

$$
t = 6
$$

---

### 3. What Happens to the Rows When $t = 6$

1. **In the Row-Reduced Matrix $B(6)$:**
   Setting $t = 6$ makes $t - 6 = 0$, so the entire second row of $B(6)$ collapses into a **zero row**:

$$
B(6) =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 0 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
$$

2. **In the Original Matrix $A(6)$:**
   Substituting $t = 6$ back into $A(t)$ gives:

$$
A(6) =
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & 6 \\
0 & 1 & 1 \\
\end{pmatrix}
$$

   Comparing Row 1 and Row 2 directly:
   - Row 1: $r_1 = (1, 2, 3)$
   - Row 2: $r_2 = (2, 4, 6) = 2(1, 2, 3) = 2 r_1$

   For $t = 6$, the second row becomes an **exact scalar multiple** ($2$ times) of the first row. Because two rows are proportional, the rows of $A(6)$ are linearly dependent ($\mathrm{rank}\,A(6) = 2 < 3$), which immediately explains why $\det A(6) = 0$ and why $A(6)$ cannot be inverted.

---

## Verification and Consistency Checks

### Cofactor Expansion Along Column 1 of $B(t)$

Expanding $\det B(t)$ along its first column $(1, 0, 0)^T$ avoids even the row swap:

$$
\begin{aligned}
\det A(t) = \det B(t) &= 1 \cdot \det
\begin{pmatrix}
0 & t - 6 \\
1 & 1 \\
\end{pmatrix} \\
&= 1 \cdot \left(0 \cdot 1 - (t - 6) \cdot 1\right) \\
&= 6 - t
\end{aligned}
$$

confirming $\det A(t) = 6 - t$ and $\det A(6) = 0$.

---

## Why This Exercise Matters

- **Structural Shortcut Before Expansion:** Performing a single targeted row operation ($R_2 \leftarrow R_2 - 2R_1$) isolates the parameter $t$ inside one entry $t - 6$ alongside two zeros, exposing the singular value $t = 6$ by inspection.
- **Connection Between Zero Rows and Proportional Rows:** Obtaining a row of zeros after $R_2 \leftarrow R_2 - 2R_1$ is the exact algebraic signature that $R_2 = 2R_1$ in the original matrix.
