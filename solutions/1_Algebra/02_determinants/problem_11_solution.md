# Problem 11: Shortening the Calculation with Row Operations

## Question

Compute

$$
\det
\begin{pmatrix}
1 & 2 & 3 \\
1 & 3 & 4 \\
1 & 4 & 6 \\
\end{pmatrix}
$$

by first performing row operations that create as many zeros as possible. State which operations do not change the determinant.

---

## Solution

### 1. Which Elementary Row Operations Do Not Change the Determinant

Recall how the three types of elementary row operations affect the determinant of a square matrix $A$:
1. **Row addition ($R_i \leftarrow R_i + c R_j$ with $i \neq j$):** Adding any scalar multiple of one row to a *different* row **leaves the determinant completely unchanged** ($\det A' = \det A$).
2. **Row swap ($R_i \leftrightarrow R_j$ with $i \neq j$):** Interchanging two rows **reverses the sign** of the determinant ($\det A' = -\det A$).
3. **Row scaling ($R_i \leftarrow c R_i$ with $c \neq 0$):** Multiplying a single row by $c$ **multiplies the determinant by $c$** ($\det A' = c\det A$).

Therefore, to simplify a determinant without altering its value, we use exclusively **row-addition operations** of the form $R_i \leftarrow R_i + c R_j$ ($i \neq j$).

---

### 2. Creating Zeros via Determinant-Preserving Row Operations

Let

$$
A =
\begin{pmatrix}
1 & 2 & 3 \\
1 & 3 & 4 \\
1 & 4 & 6 \\
\end{pmatrix}
$$

#### Step 1: Create Zeros Below the First Pivot ($a_{11} = 1$) in Column 1

Because all three entries in the first column equal $1$, subtracting Row 1 from Row 2 and from Row 3 introduces two zeros immediately:
- Operation 1: $R_2 \leftarrow R_2 - R_1$ (determinant unchanged):
  $(1 - 1,\ 3 - 2,\ 4 - 3) = (0,\ 1,\ 1)$
- Operation 2: $R_3 \leftarrow R_3 - R_1$ (determinant unchanged):
  $(1 - 1,\ 4 - 2,\ 6 - 3) = (0,\ 2,\ 3)$

Hence:

$$
\det A = \det
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 2 & 3 \\
\end{pmatrix}
$$

#### Step 2: Create a Zero Below the Second Pivot ($a_{22} = 1$) in Column 2

Apply the row-addition operation $R_3 \leftarrow R_3 - 2R_2$ (determinant unchanged):
- New Row 3: $(0 - 2(0),\ 2 - 2(1),\ 3 - 2(1)) = (0,\ 0,\ 1)$

This reduces the matrix to upper triangular form with three zeros below the main diagonal:

$$
\det A = \det
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & 1 \\
\end{pmatrix}
$$

---

### 3. Reading the Determinant from the Triangular Matrix

The determinant of an upper triangular matrix equals the product of its main diagonal entries:

$$
\begin{aligned}
\det A &= 1 \cdot 1 \cdot 1 \\
       &= 1
\end{aligned}
$$

*(Note: If one wished to create zeros above the diagonal as well, performing $R_2 \leftarrow R_2 - R_3$, $R_1 \leftarrow R_1 - 3R_3$, and $R_1 \leftarrow R_1 - 2R_2$ would reduce the matrix all the way to the identity matrix $I_3$ without changing the determinant, again giving $\det A = \det I_3 = 1$.)*

---

## Verification and Consistency Checks

### Independent Check via Sarrus' Rule

Expanding the original $3 \times 3$ matrix directly:
- **Downward diagonals:** $(1)(3)(6) + (2)(4)(1) + (3)(1)(4) = 18 + 8 + 12 = 38$
- **Upward diagonals:** $(3)(3)(1) + (1)(4)(4) + (2)(1)(6) = 9 + 16 + 12 = 37$

Subtracting upward from downward products gives:

$$
\det A = 38 - 37 = 1
$$

matching our row-reduction result while requiring larger intermediate products than the row-operation approach.

---

## Why This Exercise Matters

- **Invariance Under $R_i \leftarrow R_i + c R_j$:** Row replacement is the single most practical determinant tool because it introduces zeros without requiring any compensating sign or scalar factors.
- **Scalability:** Sarrus' rule works only for $3 \times 3$ matrices, whereas reducing to triangular form via $R_i \leftarrow R_i + c R_j$ scales efficiently to $4 \times 4$ and larger matrices.
