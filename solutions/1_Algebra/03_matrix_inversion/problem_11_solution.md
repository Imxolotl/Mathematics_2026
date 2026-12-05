# Problem 11: Parameter and Invertibility

## Question

For

$$
A(t)=
\begin{pmatrix}
1 & t \\
t & 1 \\
\end{pmatrix}
$$

find all $t$ for which the matrix is invertible, and then give a formula for $A(t)^{-1}$. Explain what happens to this formula at the excluded values.

---

## Solution

### 1. Determinant Condition for Invertibility

A $2 \times 2$ matrix $A(t)$ is invertible if and only if its determinant is non-zero ($\det A(t) \neq 0$). Computing the determinant of $A(t)$:

$$
\begin{aligned}
\det A(t) &= (1)(1) - (t)(t) \\
          &= 1 - t^2 \\
          &= (1 - t)(1 + t)
\end{aligned}
$$

Setting $\det A(t) \neq 0$:

$$
(1 - t)(1 + t) \neq 0 \iff t \neq 1 \quad \mathrm{and} \quad t \neq -1
$$

Therefore, $A(t)$ is invertible for all real numbers $t$ except $1$ and $-1$:

$$
t \in \mathbb{R} \setminus \{-1, 1\}
$$

---

### 2. Explicit Formula for $A(t)^{-1}$

Recall that for any invertible $2 \times 2$ matrix $M$ with entries $a, b, c, d$:

$$
M =
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}, \qquad M^{-1} = \frac{1}{ad - bc}
\begin{pmatrix}
d & -b \\
-c & a \\
\end{pmatrix}
$$

Applying this formula to $A(t)$ (where $a = 1$, $b = t$, $c = t$, $d = 1$) for $t \neq \pm 1$:

$$
A(t)^{-1} = \frac{1}{1 - t^2}
\begin{pmatrix}
1 & -t \\
-t & 1 \\
\end{pmatrix}
= \begin{pmatrix}
\frac{1}{1 - t^2} & -\frac{t}{1 - t^2} \\
-\frac{t}{1 - t^2} & \frac{1}{1 - t^2} \\
\end{pmatrix}
$$

---

### 3. What Happens at the Excluded Values $t = 1$ and $t = -1$

1. **Breakdown of the Formula (Division by Zero):**
   At $t = 1$ and $t = -1$, we have $t^2 = 1$, so the denominator $1 - t^2$ in the prefactor $\frac{1}{1 - t^2}$ equals **zero**, while the matrix entries $1$ and $\mp 1$ remain non-zero. Every entry in the formula for $A(t)^{-1}$ involves an undefined division by zero ($\frac{1}{0}$ or $\frac{\mp 1}{0}$), and as $t \to \pm 1$, the entries diverge in magnitude toward $\infty$.

2. **Collapse of Matrix Structure (Linearly Dependent Rows):**
   Inspecting $A(t)$ directly at the two excluded values reveals why no inverse matrix can exist:
   - **At $t = 1$:**

$$
A(1) =
\begin{pmatrix}
1 & 1 \\
1 & 1 \\
\end{pmatrix}
$$

     Row 2 equals Row 1 ($r_2 = r_1$). Every output $A(1)(x, y)^T = (x + y, x + y)^T$ lies on the line $y_1 = y_2$.
   - **At $t = -1$:**

$$
A(-1) =
\begin{pmatrix}
1 & -1 \\
-1 & 1 \\
\end{pmatrix}
$$

     Row 2 is the negative of Row 1 ($r_2 = -r_1$). Every output $A(-1)(x, y)^T = (x - y, -(x - y))^T$ lies on the line $y_2 = -y_1$.

   In both cases, $A(\pm 1)$ crushes the entire 2D plane onto a 1D line (for instance, at $t = 1$, every vector of the form $(s, -s)^T$ maps to $(0, 0)^T$), making the transformation irreversible.

---

## Verification and Consistency Checks

### Direct Multiplication Check for $t \neq \pm 1$

Multiplying $A(t)$ by $A(t)^{-1}$:

$$
\begin{aligned}
A(t) A(t)^{-1} &=
\begin{pmatrix}
1 & t \\
t & 1 \\
\end{pmatrix}
\left[
\frac{1}{1 - t^2}
\begin{pmatrix}
1 & -t \\
-t & 1 \\
\end{pmatrix}
\right] \\
&= \frac{1}{1 - t^2}
\begin{pmatrix}
1 - t^2 & -t + t \\
t - t & -t^2 + 1 \\
\end{pmatrix} \\
&= \frac{1}{1 - t^2}
\begin{pmatrix}
1 - t^2 & 0 \\
0 & 1 - t^2 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
= I_2
\end{aligned}
$$

Note that the final cancellation $\frac{1 - t^2}{1 - t^2} = 1$ is valid **if and only if** $1 - t^2 \neq 0$, i.e., $t \neq \pm 1$.

---

## Why This Exercise Matters

- **Algebraic Singularities Mirror Geometric Collapse:** Poles (zeros of the denominator $\det A(t) = 1 - t^2$) in the rational formula for $A(t)^{-1}$ correspond one-to-one with parameter values where the rows and columns of $A(t)$ become collinear.
