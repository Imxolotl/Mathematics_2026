# Problem 13: A Recurrence Written in Matrix Form

## Question

Let

$$
F=
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix}.
$$

Compute $F^2$, $F^3$, $F^4$, and $F^5$. Compare the numbers obtained with the sequence

$$
0,1,1,2,3,5,8,\ldots
$$

and describe the relationship you observe. Then compute

$$
F
\begin{pmatrix}
a \\
b \\
\end{pmatrix}
$$

and explain how this multiplication performs one recurrence step: it creates the sum of two consecutive terms and keeps one of them for the next step.

---

## Solution

### 1. Computing Successive Powers $F^2$, $F^3$, $F^4$, and $F^5$

#### Computation of $F^2$

$$
\begin{aligned}
F^2 = F \cdot F &=
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 1 \cdot 1 & 1 \cdot 1 + 1 \cdot 0 \\
1 \cdot 1 + 0 \cdot 1 & 1 \cdot 1 + 0 \cdot 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 1 \\
1 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Computation of $F^3$

$$
\begin{aligned}
F^3 = F^2 \cdot F &=
\begin{pmatrix}
2 & 1 \\
1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 \cdot 1 + 1 \cdot 1 & 2 \cdot 1 + 1 \cdot 0 \\
1 \cdot 1 + 1 \cdot 1 & 1 \cdot 1 + 1 \cdot 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
3 & 2 \\
2 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Computation of $F^4$

$$
\begin{aligned}
F^4 = F^3 \cdot F &=
\begin{pmatrix}
3 & 2 \\
2 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
3 \cdot 1 + 2 \cdot 1 & 3 \cdot 1 + 2 \cdot 0 \\
2 \cdot 1 + 1 \cdot 1 & 2 \cdot 1 + 1 \cdot 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
5 & 3 \\
3 & 2 \\
\end{pmatrix}
\end{aligned}
$$

#### Computation of $F^5$

$$
\begin{aligned}
F^5 = F^4 \cdot F &=
\begin{pmatrix}
5 & 3 \\
3 & 2 \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
5 \cdot 1 + 3 \cdot 1 & 5 \cdot 1 + 3 \cdot 0 \\
3 \cdot 1 + 2 \cdot 1 & 3 \cdot 1 + 2 \cdot 0 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
8 & 5 \\
5 & 3 \\
\end{pmatrix}
\end{aligned}
$$

---

### 2. Comparison with the Fibonacci Sequence $0, 1, 1, 2, 3, 5, 8, \dots$

Label the terms of the Fibonacci sequence starting at index $0$:

$$
f_0 = 0,\quad f_1 = 1,\quad f_2 = 1,\quad f_3 = 2,\quad f_4 = 3,\quad f_5 = 5,\quad f_6 = 8,\ \dots
$$

where each term from $f_2$ onward is the sum of the two preceding terms ($f_{n+1} = f_n + f_{n-1}$). Comparing the entries of $F^1, F^2, F^3, F^4, F^5$ against these Fibonacci numbers:

| Matrix Power | Top Row $(f_{n+1}, f_n)$ | Bottom Row $(f_n, f_{n-1})$ |
| :--- | :--- | :--- |
| $F^1$ | $(f_2, f_1) = (1, 1)$ | $(f_1, f_0) = (1, 0)$ |
| $F^2$ | $(f_3, f_2) = (2, 1)$ | $(f_2, f_1) = (1, 1)$ |
| $F^3$ | $(f_4, f_3) = (3, 2)$ | $(f_3, f_2) = (2, 1)$ |
| $F^4$ | $(f_5, f_4) = (5, 3)$ | $(f_4, f_3) = (3, 2)$ |
| $F^5$ | $(f_6, f_5) = (8, 5)$ | $(f_5, f_4) = (5, 3)$ |

#### Observed Relationship

Every entry of $F^n$ is a Fibonacci number. Specifically, for every integer $n \ge 1$, $F^n$ is a symmetric matrix containing three consecutive Fibonacci numbers:

$$
F^n =
\begin{pmatrix}
f_{n+1} & f_n \\
f_n & f_{n-1} \\
\end{pmatrix}
$$

---

### 3. Action of $F$ on a Vector and the Recurrence Mechanism

Computing the matrix-vector product for an arbitrary column vector $(a, b)^T$:

$$
\begin{aligned}
F
\begin{pmatrix}
a \\
b \\
\end{pmatrix}
&=
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
a \\
b \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot a + 1 \cdot b \\
1 \cdot a + 0 \cdot b \\
\end{pmatrix} \\
&=
\begin{pmatrix}
a + b \\
a \\
\end{pmatrix}
\end{aligned}
$$

#### How Multiplication by $F$ Performs One Recurrence Step

Suppose the state vector $(a, b)^T = (f_n, f_{n-1})^T$ stores the two most recent consecutive terms of the Fibonacci sequence ($f_n$ on top, $f_{n-1}$ on the bottom). Multiplying by $F$ updates both slots simultaneously:
1. **First row $(1, 1)$ — Generating the Next Term:**
   Takes the dot product $1 \cdot a + 1 \cdot b = a + b = f_n + f_{n-1} = f_{n+1}$, creating the new Fibonacci term in the top position.
2. **Second row $(1, 0)$ — Shifting Memory for the Following Step:**
   Takes the dot product $1 \cdot a + 0 \cdot b = a = f_n$, discarding the oldest term $b = f_{n-1}$ and preserving $a = f_n$ in the bottom position so that the next multiplication by $F$ has both $f_{n+1}$ and $f_n$ available:

$$
F
\begin{pmatrix}
f_n \\
f_{n-1} \\
\end{pmatrix}
= \begin{pmatrix}
f_n + f_{n-1} \\
f_n \\
\end{pmatrix}
= \begin{pmatrix}
f_{n+1} \\
f_n \\
\end{pmatrix}
$$

Iterating $n$ times from the initial state $(f_1, f_0)^T = (1, 0)^T$ gives $(f_{n+1}, f_n)^T = F^n (1, 0)^T$.

---

## Verification and Consistency Checks

### Cassini's Identity via Determinants

Notice that $\det F = (1)(0) - (1)(1) = -1$. By the multiplicative property $\det(F^n) = (\det F)^n = (-1)^n$:
- For $F^4$ (entries $5, 3, 3, 2$): $\det(F^4) = 5 \cdot 2 - 3^2 = 10 - 9 = 1 = (-1)^4$.
- For $F^5$ (entries $8, 5, 5, 3$): $\det(F^5) = 8 \cdot 3 - 5^2 = 24 - 25 = -1 = (-1)^5$.

This confirms the arithmetic of our computed powers and proves Cassini's identity $f_{n+1} f_{n-1} - f_n^2 = (-1)^n$ in one line.

---

## Why This Exercise Matters

- **Converting Multi-Step Recurrences into Matrix Powers:** Any linear recurrence depending on two previous terms can be encoded as a $2 \times 2$ state-transition matrix acting on a two-component state vector.
- **Fast Computation via Repeated Squaring:** Writing Fibonacci generation as $F^n$ allows $f_n$ to be computed in $O(\log n)$ matrix multiplications (for example, $F^8 = ((F^2)^2)^2$) rather than $n$ sequential additions.
