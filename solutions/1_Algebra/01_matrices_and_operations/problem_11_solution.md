# Problem 11: When Do Matrices Commute?

## Question

Given

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix},\qquad B=
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}.
$$

Find the conditions on $a,b,c,d$ under which $AB=BA$. Describe the general form of all such matrices $B$.

---

## Solution

### 1. Computing the Two Matrix Products $AB$ and $BA$

#### Product $AB$

Multiplying $A$ on the left by $B$ on the right:

$$
\begin{aligned}
AB &=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot a + 1 \cdot c & 1 \cdot b + 1 \cdot d \\
0 \cdot a + 1 \cdot c & 0 \cdot b + 1 \cdot d \\
\end{pmatrix} \\
&=
\begin{pmatrix}
a + c & b + d \\
c & d \\
\end{pmatrix}
\end{aligned}
$$

#### Product $BA$

Multiplying $B$ on the left by $A$ on the right:

$$
\begin{aligned}
BA &=
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
a \cdot 1 + b \cdot 0 & a \cdot 1 + b \cdot 1 \\
c \cdot 1 + d \cdot 0 & c \cdot 1 + d \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
a & a + b \\
c & c + d \\
\end{pmatrix}
\end{aligned}
$$

---

### 2. Equating Corresponding Entries of $AB$ and $BA$

Two $2 \times 2$ matrices are equal if and only if all four corresponding entries match:

$$
\begin{pmatrix}
a + c & b + d \\
c & d \\
\end{pmatrix}
= \begin{pmatrix}
a & a + b \\
c & c + d \\
\end{pmatrix}
$$

Comparing entry by entry yields a system of four linear equations:

$$
\begin{cases}
a + c = a, & \mathrm{entry}\ (1,1), \\
b + d = a + b, & \mathrm{entry}\ (1,2), \\
c = c, & \mathrm{entry}\ (2,1), \\
d = c + d, & \mathrm{entry}\ (2,2).
\end{cases}
$$

Solving each condition:
1. From entry $(1,1)$, subtracting $a$ from both sides gives:

$$
c = 0
$$

2. From entry $(1,2)$, subtracting $b$ from both sides gives:

$$
d = a
$$

3. Entry $(2,1)$ is the identity $c = c$, which imposes no additional restriction.
4. Entry $(2,2)$ gives $c = 0$, repeating the condition from entry $(1,1)$.

Therefore, the necessary and sufficient conditions on $a, b, c, d$ for $AB = BA$ are:

$$
c = 0 \qquad \mathrm{and} \qquad d = a
$$

while $a \in \mathbb{R}$ and $b \in \mathbb{R}$ can be chosen arbitrarily.

---

### 3. General Form of All Matrices $B$ Commuting with $A$

Substituting $c = 0$ and $d = a$ into $B$ gives the complete family of matrices that commute with $A$:

$$
B =
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix}, \qquad a, b \in \mathbb{R}
$$

#### Structural Description

1. **Upper Triangular with Equal Diagonal Entries:**
   Every matrix $B$ commuting with $A$ is upper triangular ($b_{21} = 0$) and has identical entries along the main diagonal ($b_{11} = b_{22} = a$), while the superdiagonal entry $b_{12} = b$ is completely free.
2. **Two-Parameter Linear Combination of $I$ and $N$ (or $I$ and $A$):**
   Decomposing $B$ by separating the parameters $a$ and $b$:

$$
B = a
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
+ b
\begin{pmatrix}
0 & 1 \\
0 & 0 \\
\end{pmatrix}
= a I + b N
$$

   Since $N = A - I$, this is also equivalent to saying $B = (a - b)I + bA$: every matrix commuting with $A$ is a linear polynomial in $A$ itself.

---

## Verification and Consistency Checks

### Direct Multiplication Check for the General Solution $B$

Computing both products explicitly for arbitrary $a, b \in \mathbb{R}$:

$$
AB =
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix}
= \begin{pmatrix}
a & a + b \\
0 & a \\
\end{pmatrix}
$$

$$
BA =
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
= \begin{pmatrix}
a & a + b \\
0 & a \\
\end{pmatrix}
$$

Both products give the identical matrix for every choice of $a, b \in \mathbb{R}$.

---

## Why This Exercise Matters

- **Noncommutativity Is Generic, Commutativity Is Selective:** Out of the four-dimensional space of all $2 \times 2$ matrices (four free entries $a, b, c, d$), only a two-dimensional subspace ($c = 0, d = a$) commutes with the shear matrix $A$.
- **Polynomials in $A$ Always Commute with $A$:** Because $I$ and $A$ commute with $A$, any linear combination $\alpha I + \beta A$ automatically commutes with $A$; this exercise shows that for this shear matrix $A$, no other $2 \times 2$ matrices do.
