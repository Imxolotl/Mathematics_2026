# Problem 13: Determinant by Elimination

## Question

Compute the determinant

$$
A=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 5 & 7 \\
1 & 0 & 2 \\
\end{pmatrix}
$$

using elimination. Record the effect of every row operation used on the value of the determinant.

---

## Solution

### 1. Step-by-Step Gaussian Elimination to Upper Triangular Form

We reduce $A$ to an upper triangular matrix $U$ while tracking how each elementary row operation affects the determinant.

Starting matrix:

$$
A =
\begin{pmatrix}
1 & 2 & 3 \\
2 & 5 & 7 \\
1 & 0 & 2 \\
\end{pmatrix}
$$

#### Step 1: Eliminate Entry $(2,1)$ Using $R_2 \leftarrow R_2 - 2R_1$

- **Row calculation:** $(2 - 2(1),\ 5 - 2(2),\ 7 - 2(3)) = (0,\ 1,\ 1)$
- **Effect on determinant:** Adding a scalar multiple of Row 1 to Row 2 **does not change the determinant** ($\det A_1 = \det A$).

$$
A_1 =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
1 & 0 & 2 \\
\end{pmatrix}, \qquad \det A = \det A_1
$$

#### Step 2: Eliminate Entry $(3,1)$ Using $R_3 \leftarrow R_3 - R_1$

- **Row calculation:** $(1 - 1(1),\ 0 - 1(2),\ 2 - 1(3)) = (0,\ -2,\ -1)$
- **Effect on determinant:** Adding a scalar multiple of Row 1 to Row 3 **does not change the determinant** ($\det A_2 = \det A_1$).

$$
A_2 =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & -2 & -1 \\
\end{pmatrix}, \qquad \det A = \det A_2
$$

#### Step 3: Eliminate Entry $(3,2)$ Using $R_3 \leftarrow R_3 + 2R_2$

- **Row calculation:** $(0 + 2(0),\ -2 + 2(1),\ -1 + 2(1)) = (0,\ 0,\ 1)$
- **Effect on determinant:** Adding a scalar multiple of Row 2 to Row 3 **does not change the determinant** ($\det U = \det A_2$).

$$
U =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & 1 \\
\end{pmatrix}, \qquad \det A = \det U
$$

---

### 2. Computing $\det A$ from the Upper Triangular Matrix $U$

Summary of determinant tracking across all steps:

| Step | Row Operation | Determinant Multiplier | Relation |
| :--- | :--- | :--- | :--- |
| $A \to A_1$ | $R_2 \leftarrow R_2 - 2R_1$ | $\times 1$ (unchanged) | $\det A_1 = \det A$ |
| $A_1 \to A_2$ | $R_3 \leftarrow R_3 - R_1$ | $\times 1$ (unchanged) | $\det A_2 = \det A_1$ |
| $A_2 \to U$ | $R_3 \leftarrow R_3 + 2R_2$ | $\times 1$ (unchanged) | $\det U = \det A_2$ |

Because no row swaps or row scalings were performed, $\det A$ equals $\det U$ directly. Since $U$ is upper triangular, its determinant is the product of its main diagonal entries:

$$
\begin{aligned}
\det A = \det U &= (1)(1)(1) \\
&= 1
\end{aligned}
$$

---

## Verification and Consistency Checks

### Cofactor Expansion Along Row 3 of $A$

Because Row 3 of the original matrix $A$ is $(1, 0, 2)$ (which already contains a zero), cofactor expansion along Row 3 provides a fast independent check:

$$
\begin{aligned}
\det A &= (+1) \cdot \det
\begin{pmatrix}
2 & 3 \\
5 & 7 \\
\end{pmatrix}
- (0) \cdot \det
\begin{pmatrix}
1 & 3 \\
2 & 7 \\
\end{pmatrix}
+ (+2) \cdot \det
\begin{pmatrix}
1 & 2 \\
2 & 5 \\
\end{pmatrix} \\
&= 1(14 - 15) + 0 + 2(5 - 4) \\
&= -1 + 2 \\
&= 1
\end{aligned}
$$

This matches the elimination result $\det A = 1$.

---

## Why This Exercise Matters

- **Bookkeeping Discipline:** Explicitly recording the determinant effect at every step prevents sign mistakes (if a swap $R_i \leftrightarrow R_j$ is used) and scaling errors (if a row is multiplied by a constant $c$ to clear fractions).
- **Direct Link to Pivot Products:** When Gaussian elimination uses only row additions $R_i \leftarrow R_i + c R_j$, the determinant of $A$ is simply the product of the pivots on the diagonal of $U$.
