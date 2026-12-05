# Problem 12: Formula for a Matrix Power

## Question

Let

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}.
$$

Compute $A^2$, $A^3$, and $A^4$, and use them to formulate a conjecture for $A^n$. Then do not stop after checking one more case: assume the formula is true for $n$, multiply by $A$, and explain why you obtain exactly the formula for $n+1$.

---

## Solution

### 1. Computing $A^2$, $A^3$, and $A^4$

#### Computation of $A^2$

$$
\begin{aligned}
A^2 = A \cdot A &=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 1 \cdot 0 & 1 \cdot 1 + 1 \cdot 1 \\
0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Computation of $A^3$

Using $A^3 = A^2 \cdot A$:

$$
\begin{aligned}
A^3 &=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 2 \cdot 0 & 1 \cdot 1 + 2 \cdot 1 \\
0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & 3 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Computation of $A^4$

Using $A^4 = A^3 \cdot A$:

$$
\begin{aligned}
A^4 &=
\begin{pmatrix}
1 & 3 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 3 \cdot 0 & 1 \cdot 1 + 3 \cdot 1 \\
0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & 4 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

---

### 2. Formulating the Conjecture for $A^n$

Comparing $A^1, A^2, A^3, A^4$:
- Both diagonal entries remain equal to $1$.
- The $(2,1)$ entry remains equal to $0$.
- The $(1,2)$ entry equals the exponent ($1, 2, 3, 4$).

Therefore, for every positive integer $n \ge 1$, we conjecture the general formula:

$$
A^n =
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}
$$

---

### 3. Inductive Proof for All Positive Integers $n \ge 1$

#### Base Step ($n = 1$)

For $n = 1$, the formula gives

$$
A^1 =
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
= A
$$

which holds immediately.

#### Inductive Hypothesis and Inductive Step ($n \implies n + 1$)

Assume that the formula holds for a given positive integer $n \ge 1$:

$$
A^n =
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}
$$

To find $A^{n+1}$, multiply $A^n$ by $A$ using the recursive definition $A^{n+1} = A^n A$:

$$
\begin{aligned}
A^{n+1} &= A^n A \\
&=
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + n \cdot 0 & 1 \cdot 1 + n \cdot 1 \\
0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & n + 1 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Why Multiplication by $A$ Produces the Exact Formula for $n + 1$

Examining how the two columns of $A$ act on $A^n$:
- Multiplying $A^n$ by the first column $(1, 0)^T$ of $A$ copies the first column $(1, 0)^T$ of $A^n$ unchanged.
- Multiplying $A^n$ by the second column $(1, 1)^T$ of $A$ adds the two columns of $A^n$ together: $(1, 0)^T + (n, 1)^T = (n + 1, 1)^T$, incrementing the upper-right entry from $n$ to $n + 1$ while keeping the bottom-right entry at $1$.

By the Principle of Mathematical Induction, the formula for $A^n$ holds for every integer $n \ge 1$.

---

## Verification and Consistency Checks

### Geometric Check via Horizontal Shear Composition

The matrix $A$ acts on any planar vector $(x, y)^T$ as a unit horizontal shear:

$$
A
\begin{pmatrix}
x \\
y \\
\end{pmatrix}
= \begin{pmatrix}
x + y \\
y \\
\end{pmatrix}
$$

Each application keeps the height $y$ unchanged and shifts the horizontal coordinate rightward by $y$. Applying the same unit horizontal shear $n$ times shifts $x$ by $y + y + \dots + y = ny$, mapping $(x, y)^T$ to $(x + ny, y)^T$, which is the exact action of $A^n$.

### Binomial Decomposition Check

Writing $A = I + N$ where

$$
N =
\begin{pmatrix}
0 & 1 \\
0 & 0 \\
\end{pmatrix}
$$

satisfies $N^2 = 0$, all powers $N^k$ for $k \ge 2$ vanish:

$$
A^n = (I + N)^n = I + nN + 0 =
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
+
\begin{pmatrix}
0 & n \\
0 & 0 \\
\end{pmatrix}
= \begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}
$$

---

## Why This Exercise Matters

- **From Pattern Recognition to Mathematical Induction:** Checking $A^2, A^3, A^4$ reveals the candidate formula, while the inductive step $A^{n+1} = A^n A$ guarantees its truth for all infinitely many $n \ge 1$.
- **Additive Behavior in Upper-Right Entries:** Even though $A^n$ is a multiplicative power of $A$, the shear parameter $n$ adds ($A^m A^n = A^{m+n}$ corresponds to $m + n$ in the $(1,2)$ position).
