# Problem 15: Associativity of Multiplication and Different Calculation Paths

## Question

Given

$$
A=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix},\quad B=
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix},\quad C=
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix}.
$$

Compute $(AB)C$ and $A(BC)$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

---

## Solution

### 1. Dimension Check Before Multiplying

The sizes of the three matrices are:
- $A$: $2 \times 3$
- $B$: $3 \times 2$
- $C$: $2 \times 2$

In the chain $A_{2\times 3} B_{3\times 2} C_{2\times 2}$, adjacent inner dimensions match ($3 = 3$ and $2 = 2$), so both parenthesizations $(AB)C$ and $A(BC)$ are well-defined and produce a $2 \times 2$ matrix.

---

### 2. Path 1: Computing $(AB)C$

#### Step 1: Compute $AB$ ($2 \times 3$ times $3 \times 2 \to 2 \times 2$)

$$
\begin{aligned}
AB &=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1(1) + 2(2) + 0(-1) & 1(0) + 2(1) + 0(3) \\
0(1) + 1(2) + 1(-1) & 0(0) + 1(1) + 1(3) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
5 & 2 \\
1 & 4 \\
\end{pmatrix}
\end{aligned}
$$

#### Step 2: Multiply $AB$ on the Right by $C$ ($2 \times 2$ times $2 \times 2 \to 2 \times 2$)

$$
\begin{aligned}
(AB)C &=
\begin{pmatrix}
5 & 2 \\
1 & 4 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
5(2) + 2(0) & 5(1) + 2(-1) \\
1(2) + 4(0) & 1(1) + 4(-1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}
\end{aligned}
$$

---

### 3. Path 2: Computing $A(BC)$

#### Step 1: Compute $BC$ ($3 \times 2$ times $2 \times 2 \to 3 \times 2$)

$$
\begin{aligned}
BC &=
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1(2) + 0(0) & 1(1) + 0(-1) \\
2(2) + 1(0) & 2(1) + 1(-1) \\
-1(2) + 3(0) & -1(1) + 3(-1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 1 \\
4 & 1 \\
-2 & -4 \\
\end{pmatrix}
\end{aligned}
$$

#### Step 2: Multiply $A$ on the Left by $BC$ ($2 \times 3$ times $3 \times 2 \to 2 \times 2$)

$$
\begin{aligned}
A(BC) &=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
4 & 1 \\
-2 & -4 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1(2) + 2(4) + 0(-2) & 1(1) + 2(1) + 0(-4) \\
0(2) + 1(4) + 1(-2) & 0(1) + 1(1) + 1(-4) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}
\end{aligned}
$$

---

### 4. Comparison of Results and Operation Counts

#### 1. Comparison of Final Matrices

Both calculation paths yield the exact same $2 \times 2$ matrix:

$$
(AB)C = A(BC) =
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}
$$

#### 2. Comparison of the Number of Intermediate Scalar Operations

In general, multiplying an $m \times n$ matrix by an $n \times p$ matrix forms $mp$ entries, each requiring $n$ scalar multiplications and $n - 1$ scalar additions, for a total of $mnp$ multiplications and $m(n - 1)p$ additions.

| Calculation Path | Step 1 Operations | Step 2 Operations | Intermediate Matrix Size | Total Multiplications | Total Additions | Total Arithmetic Ops |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Path 1: $(AB)C$** | $AB$: $2 \cdot 3 \cdot 2 = 12$ mults, $8$ adds | $(AB)C$: $2 \cdot 2 \cdot 2 = 8$ mults, $4$ adds | $2 \times 2$ ($4$ entries) | $12 + 8 = 20$ | $8 + 4 = 12$ | $32$ |
| **Path 2: $A(BC)$** | $BC$: $3 \cdot 2 \cdot 2 = 12$ mults, $6$ adds | $A(BC)$: $2 \cdot 3 \cdot 2 = 12$ mults, $8$ adds | $3 \times 2$ ($6$ entries) | $12 + 12 = 24$ | $6 + 8 = 14$ | $38$ |

Path 1 ($(AB)C$) is slightly more economical here ($32$ scalar operations vs. $38$), because multiplying $A_{2\times 3}$ and $B_{3\times 2}$ first collapses the larger inner dimension $3$ immediately, producing a smaller $2 \times 2$ intermediate matrix instead of the $3 \times 2$ intermediate matrix $BC$.

---

### 5. Meaning of Associativity in This Example

1. **Freedom of Grouping (Not Reordering):**
   Associativity guarantees that while we **cannot** change the left-to-right order of the factors ($A$, then $B$, then $C$), we **can** group adjacent pairs in either order—computing $AB$ first or $BC$ first—without changing the final product $ABC$.
2. **Equivalence of Composite Linear Maps:**
   Viewing $C: \mathbb{R}^2 \to \mathbb{R}^2$, $B: \mathbb{R}^2 \to \mathbb{R}^3$, and $A: \mathbb{R}^3 \to \mathbb{R}^2$ as linear transformations, $(AB)C$ composes $A \circ B$ first and precedes it with $C$, whereas $A(BC)$ composes $B \circ C$ first and follows it with $A$. Both map every input vector $x \in \mathbb{R}^2$ through $C$, then $B$, then $A$ to the identical output vector.

---

## Why This Exercise Matters

- **Unambiguous Product Notation $ABC$:** Because $(AB)C = A(BC)$ holds universally, parentheses can be omitted in products $ABC$.
- **Computational Efficiency by Smart Parenthesization:** Associativity lets us choose whichever grouping minimizes arithmetic cost. For instance, when computing $A B x$ for a column vector $x_{2\times 1}$, computing $A(Bx)$ is dramatically faster than computing $(AB)x$ for large matrices.
