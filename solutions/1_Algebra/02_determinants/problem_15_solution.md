# Problem 15: Combining Determinant Properties

## Question

Let $A$ and $B$ be invertible $2\times2$ matrices with

$$
\det A=-2,\qquad \det B=3.
$$

Without finding the entries of the matrices, compute

$$
\det\left(B^{-1}A^TB\right).
$$

State the determinant properties you use in order and explain why the factors involving $B$ eventually cancel.

---

## Solution

### 1. Step-by-Step Calculation Listing Each Property in Order

We evaluate $\det\left(B^{-1} A^T B\right)$ using three fundamental determinant properties in sequence:

#### Step 1: Multiplicativity of the Determinant

For any square matrices $X, Y, Z$ of the same size, the determinant of a product equals the product of the determinants ($\det(XYZ) = (\det X)(\det Y)(\det Z)$):

$$
\det\left(B^{-1} A^T B\right) = \det\left(B^{-1}\right) \cdot \det\left(A^T\right) \cdot \det(B)
$$

#### Step 2: Determinant of an Inverse Matrix

Since $B$ is invertible ($\det B = 3 \neq 0$), the determinant of its inverse is the reciprocal of $\det B$, namely $\det\left(B^{-1}\right) = \frac{1}{\det B}$:

$$
\det\left(B^{-1} A^T B\right) = \frac{1}{\det B} \cdot \det\left(A^T\right) \cdot \det(B)
$$

#### Step 3: Determinant of a Transpose

Transposing a square matrix leaves its determinant unchanged, namely $\det\left(A^T\right) = \det A$:

$$
\det\left(B^{-1} A^T B\right) = \frac{1}{\det B} \cdot \left(\det A\right) \cdot \det(B)
$$

#### Step 4: Commutativity of Real Numbers and Substitution

Substituting $\det A = -2$ and $\det B = 3$ (or canceling $\frac{1}{\det B}$ with $\det B$ directly):

$$
\begin{aligned}
\det\left(B^{-1} A^T B\right) &= \frac{1}{3} \cdot (-2) \cdot 3 \\
&= \left(\frac{1}{3} \cdot 3\right) \cdot (-2) \\
&= 1 \cdot (-2) \\
&= -2
\end{aligned}
$$

---

### 2. Why the Factors Involving $B$ Cancel Despite Noncommutativity of Matrices

Inside the matrix product $B^{-1} A^T B$, one **cannot** cancel $B^{-1}$ and $B$ directly to claim $B^{-1} A^T B = A^T$, because matrix multiplication is generally noncommutative ($A^T B \neq B A^T$, so moving $B$ past $A^T$ changes the matrix).

However, once we apply the determinant property $\det\left(B^{-1} A^T B\right) = \det\left(B^{-1}\right) \det\left(A^T\right) \det(B)$, each factor is no longer a $2 \times 2$ matrix—it is an **ordinary real scalar** ($\frac{1}{3}$, $-2$, and $3$). Because multiplication of real numbers **is commutative** and associative, we can freely rearrange the scalar factors:

$$
\det\left(B^{-1}\right) \cdot \det\left(A^T\right) \cdot \det(B) = \left(\det\left(B^{-1}\right) \cdot \det(B)\right) \cdot \det\left(A^T\right) = \det\left(B^{-1}B\right) \cdot \det A = 1 \cdot \det A
$$

Since $\det B = 3 \neq 0$, its multiplicative inverse $\frac{1}{\det B} = \frac{1}{3}$ cancels $\det B = 3$ identically, making the answer completely independent of $B$.

---

## Verification and Consistency Checks

### Concrete Matrix Check

Choose two explicit $2 \times 2$ matrices satisfying $\det A = -2$ and $\det B = 3$, for instance:

$$
A =
\begin{pmatrix}
1 & 2 \\
2 & 2 \\
\end{pmatrix}
\quad (\det A = 2 - 4 = -2), \qquad B =
\begin{pmatrix}
3 & 1 \\
0 & 1 \\
\end{pmatrix}
\quad (\det B = 3 - 0 = 3)
$$

Here $A^T = A$, and the inverse of $B$ is

$$
B^{-1} = \frac{1}{3}
\begin{pmatrix}
1 & -1 \\
0 & 3 \\
\end{pmatrix}
$$

Computing $B^{-1} A^T B$ explicitly:

$$
\begin{aligned}
B^{-1} A^T B &= \frac{1}{3}
\begin{pmatrix}
1 & -1 \\
0 & 3 \\
\end{pmatrix}
\begin{pmatrix}
1 & 2 \\
2 & 2 \\
\end{pmatrix}
\begin{pmatrix}
3 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&= \frac{1}{3}
\begin{pmatrix}
-1 & 0 \\
6 & 6 \\
\end{pmatrix}
\begin{pmatrix}
3 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&= \frac{1}{3}
\begin{pmatrix}
-3 & -1 \\
18 & 12 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
-1 & -\frac{1}{3} \\
6 & 4 \\
\end{pmatrix}
\end{aligned}
$$

Notice that $B^{-1} A^T B \neq A^T$, yet its determinant is:

$$
\det\left(B^{-1} A^T B\right) = (-1)(4) - \left(-\frac{1}{3}\right)(6) = -4 + 2 = -2
$$

confirming both the value $-2$ and why cancellation happens at the scalar determinant level rather than the matrix level.

---

## Why This Exercise Matters

- **Similarity Invariance of the Determinant:** For any invertible matrix $B$ and any square matrix $M$, $\det\left(B^{-1} M B\right) = \det M$. Geometrically, $B^{-1} M B$ represents the same linear transformation as $M$ expressed in a different basis, so its signed area/volume scaling factor ($\det$) does not depend on the choice of basis $B$.
