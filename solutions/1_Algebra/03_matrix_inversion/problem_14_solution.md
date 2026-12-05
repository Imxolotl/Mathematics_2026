# Problem 14: A Matrix That Is Its Own Inverse

## Question

Assume that a square matrix $A$ satisfies

$$
A^2=I.
$$

Show that

$$
A^{-1}=A.
$$

Then give an example of a $2\times2$ matrix different from $I$ and $-I$ that satisfies this condition, and verify it by multiplication.

---

## Solution

### 1. Proof That $A^2 = I$ Implies $A^{-1} = A$

Recall the **definition of the inverse matrix**: for an $n \times n$ matrix $A$, a matrix $B$ of the same size is the inverse of $A$ (written $B = A^{-1}$) if and only if

$$
AB = I \qquad \mathrm{and} \qquad BA = I
$$

By hypothesis, $A$ satisfies $A^2 = I$. Writing the square $A^2$ explicitly as the product $A \cdot A$:

$$
A \cdot A = I
$$

Compare this equation directly with the definition $AB = I$ and $BA = I$ by choosing the candidate matrix $B = A$:
1. Left product: $AB = A \cdot A = A^2 = I$.
2. Right product: $BA = A \cdot A = A^2 = I$.

Because $B = A$ satisfies both conditions of the definition of the inverse, $A$ is invertible, and by the uniqueness of the matrix inverse:

$$
A^{-1} = A
$$

*(Such a matrix, satisfying $A^2 = I$, is called an **involutory matrix** or an **involution**.)*

---

### 2. Constructing a Non-Trivial $2 \times 2$ Example ($A \neq I$ and $A \neq -I$)

Geometrically, any **reflection** across a line through the origin in $\mathbb{R}^2$ undoes itself when applied twice (reflecting a point across a mirror twice returns it to its starting position), while not being $I$ or $-I$.

Choosing the reflection across the $x$-axis (which keeps $x$ fixed and reverses the sign of $y$) gives the $2 \times 2$ matrix:

$$
A =
\begin{pmatrix}
1 & 0 \\
0 & -1 \\
\end{pmatrix}
$$

Clearly:
- $A \neq I$ because the $(2,2)$ entry of $A$ is $-1 \neq 1$.
- $A \neq -I$ because the $(1,1)$ entry of $A$ is $1 \neq -1$.

---

### 3. Verification by Matrix Multiplication

Computing $A^2 = A \cdot A$ entry by entry:

$$
\begin{aligned}
A^2 = A \cdot A &=
\begin{pmatrix}
1 & 0 \\
0 & -1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 0 \\
0 & -1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
(1)(1) + (0)(0) & (1)(0) + (0)(-1) \\
(0)(1) + (-1)(0) & (0)(0) + (-1)(-1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix} \\
&= I_2
\end{aligned}
$$

Thus $A^2 = I_2$, confirming that $A^{-1} = A$.

---

## Verification and Consistency Checks

### A Second Non-Diagonal Example (Coordinate Swap / Reflection Across $y = x$)

Another simple non-diagonal $2 \times 2$ example different from $\pm I$ is the permutation matrix that swaps $x$ and $y$:

$$
P =
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}
$$

Multiplying $P$ by itself verifies $P^2 = I_2$:

$$
P^2 =
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}
= \begin{pmatrix}
0 \cdot 0 + 1 \cdot 1 & 0 \cdot 1 + 1 \cdot 0 \\
1 \cdot 0 + 0 \cdot 1 & 1 \cdot 1 + 0 \cdot 0 \\
\end{pmatrix}
= \begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
= I_2
$$

Notice also that for any matrix with $A^2 = I$, taking determinants gives $(\det A)^2 = \det I = 1$, so $\det A \in \{-1, 1\}$; indeed, both $A$ and $P$ above are reflections and have determinant $-1$.

---

## Why This Exercise Matters

- **Power of Using Definitions Directly:** Instead of introducing entries or computing determinants, rewriting $A^2 = I$ as $A \cdot A = I$ proves invertibility and identifies $A^{-1} = A$ in one line from the definition of the inverse.
- **Matrix Polynomials vs. Real Polynomials:** For real numbers, $x^2 = 1$ has only two solutions ($x = 1$ and $x = -1$), whereas for $2 \times 2$ matrices, $A^2 = I$ has infinitely many solutions beyond $I$ and $-I$ (including every reflection and every $2 \times 2$ matrix with trace $0$ and determinant $-1$, i.e., diagonal entries $a, -a$ and off-diagonal entries $b, c$ satisfying $a^2 + bc = 1$).
