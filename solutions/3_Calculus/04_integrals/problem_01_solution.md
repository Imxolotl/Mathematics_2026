# Problem 1: Antiderivative and Verification

## Question

For

$$
f(x)=3x^2-4x+5
$$

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

---

## Solution

### 1. Finding One Particular Antiderivative $F_0(x)$

An **antiderivative** of $f(x) = 3x^2 - 4x + 5$ on $\mathbb{R}$ is any differentiable function $F(x)$ satisfying $F'(x) = f(x)$. Reversing the power rule term by term using $\left(\frac{x^{n+1}}{n+1}\right)' = x^n$:
- For $3x^2$: an antiderivative is $3 \cdot \frac{x^3}{3} = x^3$ (since $\left(x^3\right)' = 3x^2$).
- For $-4x$: an antiderivative is $-4 \cdot \frac{x^2}{2} = -2x^2$ (since $\left(-2x^2\right)' = -4x$).
- For $5$: an antiderivative is $5x$ (since $(5x)' = 5$).

Summing these three pieces gives one simple antiderivative (corresponding to constant term $0$):

$$
F_0(x) = x^3 - 2x^2 + 5x
$$

---

### 2. Writing the Entire Family of Antiderivatives (Indefinite Integral)

Adding an arbitrary real constant $C \in \mathbb{R}$ to $F_0(x)$ produces the complete family of all antiderivatives of $f(x)$ on $\mathbb{R}$, denoted by the indefinite integral:

$$
\int (3x^2 - 4x + 5)\,dx = x^3 - 2x^2 + 5x + C, \qquad C \in \mathbb{R}
$$

---

### 3. Verification by Differentiation

Differentiating $F(x) = x^3 - 2x^2 + 5x + C$ with respect to $x$ for any constant $C \in \mathbb{R}$:

$$
\begin{aligned}
F'(x) &= \left(x^3 - 2x^2 + 5x + C\right)' \\
      &= 3x^2 - 2(2x) + 5(1) + 0 \\
      &= 3x^2 - 4x + 5 \\
      &= f(x)
\end{aligned}
$$

Since $F'(x) = f(x)$ holds for every $x \in \mathbb{R}$ and every constant $C \in \mathbb{R}$, the formula is verified.

---

### 4. Meaning of the Constant of Integration $C$

1. **Algebraic Meaning (Loss of Constant Information Under Differentiation):**
   Because the derivative of any constant is zero ($(C)' = 0$), differentiation erases constant terms—for example, $x^3 - 2x^2 + 5x$, $x^3 - 2x^2 + 5x + 7$, and $x^3 - 2x^2 + 5x - 100$ all have the **exact same derivative** $3x^2 - 4x + 5$. Conversely, by a corollary of the Mean Value Theorem on the connected interval $\mathbb{R}$, any two functions sharing the same derivative on $\mathbb{R}$ can differ *only* by a constant $C$. Thus $+C$ ensures that **no antiderivative is omitted**.
2. **Geometric Meaning (Family of Parallel Vertical Translates):**
   Changing $C$ shifts the graph $y = F_0(x)$ vertically upward ($C > 0$) or downward ($C < 0$) without tilting it. At any fixed horizontal coordinate $x = x_0$, every curve in the family $y = x^3 - 2x^2 + 5x + C$ has the **exact same tangent slope** $f(x_0) = 3x_0^2 - 4x_0 + 5$.

---

## Why This Exercise Matters

- **Indefinite Integral = Set of Functions, Not One Function:** Writing $+C$ distinguishes the entire family of antiderivatives from a single member $F_0(x)$—until an initial condition (such as $F(0) = y_0$) picks out one unique curve from the family.
