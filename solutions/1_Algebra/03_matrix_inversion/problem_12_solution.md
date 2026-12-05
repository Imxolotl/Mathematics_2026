# Problem 12: Finding Inverses Without Starting from Scratch

## Question

It is known that

$$
A^{-1}=
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}.
$$

Without finding $A$, compute $(3A)^{-1}$, $(A^T)^{-1}$, and $(A^2)^{-1}$. Justify each result using the appropriate property.

---

## Solution

### 1. Computing $(3A)^{-1}$

#### Property Used: Inverse of a Non-Zero Scalar Multiple

For any invertible matrix $A$ and any non-zero scalar $c \neq 0$, multiplying $A$ by $c$ multiplies its inverse by the reciprocal $\frac{1}{c}$:

$$
(cA)^{-1} = \frac{1}{c} A^{-1}
$$

**Justification from the definition:** Multiplying $cA$ by $\frac{1}{c}A^{-1}$ gives $(cA)\left(\frac{1}{c}A^{-1}\right) = \left(c \cdot \frac{1}{c}\right)(A A^{-1}) = 1 \cdot I = I$ (and similarly in reverse order).

#### Calculation for $c = 3$

$$
\begin{aligned}
(3A)^{-1} &= \frac{1}{3} A^{-1} \\
&= \frac{1}{3}
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
\frac{2}{3} & -\frac{1}{3} \\
-1 & \frac{2}{3} \\
\end{pmatrix}
\end{aligned}
$$

---

### 2. Computing $(A^T)^{-1}$

#### Property Used: Commutativity of Inversion and Transposition

For any invertible matrix $A$, the inverse of the transpose equals the transpose of the inverse:

$$
\left(A^T\right)^{-1} = \left(A^{-1}\right)^T
$$

**Justification from the definition:** Using the product-transpose identity $(XY)^T = Y^T X^T$, we have $A^T \left(A^{-1}\right)^T = \left(A^{-1} A\right)^T = I^T = I$ and $\left(A^{-1}\right)^T A^T = \left(A A^{-1}\right)^T = I^T = I$.

#### Calculation

Transposing the given matrix $A^{-1}$ swaps its off-diagonal entries $-1$ and $-3$:

$$
\left(A^T\right)^{-1} = \left(A^{-1}\right)^T =
\begin{pmatrix}
2 & -3 \\
-1 & 2 \\
\end{pmatrix}
$$

---

### 3. Computing $(A^2)^{-1}$

#### Property Used: Inverse of a Matrix Power (Product Rule)

For any invertible matrices $X$ and $Y$, $(XY)^{-1} = Y^{-1} X^{-1}$. Setting $X = A$ and $Y = A$ gives:

$$
\left(A^2\right)^{-1} = (A A)^{-1} = A^{-1} A^{-1} = \left(A^{-1}\right)^2
$$

**Justification from the definition:** $(A^2)\left(A^{-1}\right)^2 = A (A A^{-1}) A^{-1} = A I A^{-1} = A A^{-1} = I$.

#### Calculation

Squaring the known matrix $A^{-1}$:

$$
\begin{aligned}
\left(A^2\right)^{-1} = \left(A^{-1}\right)^2 &=
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
(2)(2) + (-1)(-3) & (2)(-1) + (-1)(2) \\
(-3)(2) + (2)(-3) & (-3)(-1) + (2)(2) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
4 + 3 & -2 - 2 \\
-6 - 6 & 3 + 4 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
7 & -4 \\
-12 & 7 \\
\end{pmatrix}
\end{aligned}
$$

---

## Verification and Consistency Checks

### Determinant Consistency Check (Without Finding $A$)

From the given matrix $A^{-1}$, we have $\det\left(A^{-1}\right) = (2)(2) - (-1)(-3) = 4 - 3 = 1$. Checking our three results against determinant laws for $2 \times 2$ matrices:
1. $\det\left((3A)^{-1}\right) = \left(\frac{2}{3}\right)\left(\frac{2}{3}\right) - \left(-\frac{1}{3}\right)(-1) = \frac{4}{9} - \frac{3}{9} = \frac{1}{9} = \frac{1}{3^2}\det\left(A^{-1}\right)$.
2. $\det\left((A^T)^{-1}\right) = (2)(2) - (-3)(-1) = 4 - 3 = 1 = \det\left(A^{-1}\right)$.
3. $\det\left((A^2)^{-1}\right) = (7)(7) - (-4)(-12) = 49 - 48 = 1 = \left(\det A^{-1}\right)^2$.

All three determinants match the theoretical identities.

---

## Why This Exercise Matters

- **Algebraic Efficiency:** Inverting $A^{-1}$ back to $A$, transforming $A$ into $3A$, $A^T$, or $A^2$, and then inverting a second time would triple the workload (and for larger $n \times n$ matrices would require multiple full Gauss–Jordan eliminations). Applying $(cA)^{-1} = c^{-1}A^{-1}$, $(A^T)^{-1} = (A^{-1})^T$, and $(A^k)^{-1} = (A^{-1})^k$ produces each answer in a single direct operation.
