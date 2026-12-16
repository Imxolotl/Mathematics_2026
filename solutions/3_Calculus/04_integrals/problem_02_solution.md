# Problem 2: Powers, Roots, and the Domain

## Question

Compute

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

---

## Solution

### 1. Determining the Domain of the Original Integrand

Let the integrand be

$$
f(x) = 2\sqrt{x} + \frac{3}{x^2} - x^{1/3}
$$

Checking the domain restriction of each term:
1. $2\sqrt{x}$ requires $x \ge 0$.
2. $\frac{3}{x^2}$ requires a non-zero denominator: $x^2 \neq 0 \iff x \neq 0$.
3. $x^{1/3} = \sqrt[3]{x}$ is defined for all real $x$ (and in particular for $x > 0$).

Intersecting $x \ge 0$ and $x \neq 0$ gives the domain of the integrand:

$$
D_f = (0, \infty)
$$

*(Note: Because $(0, \infty)$ is a single connected interval, all antiderivatives on $(0, \infty)$ differ by a single constant $C \in \mathbb{R}$.)*

---

### 2. Rewriting All Terms as Powers and Integrating

On $(0, \infty)$, rewrite $\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$:

$$
f(x) = 2x^{1/2} + 3x^{-2} - x^{1/3}
$$

Since none of the exponents $\frac{1}{2}$, $-2$, or $\frac{1}{3}$ equals $-1$, the power rule for integration

$$
\int x^{\alpha}\,dx = \frac{x^{\alpha + 1}}{\alpha + 1} + C \qquad (\alpha \neq -1)
$$

applies directly to each term:
- **First term ($\alpha = \frac{1}{2}$, so $\alpha + 1 = \frac{3}{2}$):**

$$
\int 2x^{1/2}\,dx = 2 \cdot \frac{x^{3/2}}{\frac{3}{2}} = 2 \cdot \frac{2}{3}x^{3/2} = \frac{4}{3}x^{3/2}
$$

- **Second term ($\alpha = -2$, so $\alpha + 1 = -1$):**

$$
\int 3x^{-2}\,dx = 3 \cdot \frac{x^{-1}}{-1} = -3x^{-1} = -\frac{3}{x}
$$

- **Third term ($\alpha = \frac{1}{3}$, so $\alpha + 1 = \frac{4}{3}$):**

$$
\int \left(-x^{1/3}\right)\,dx = -\frac{x^{4/3}}{\frac{4}{3}} = -\frac{3}{4}x^{4/3}
$$

Combining all three terms gives the indefinite integral on $(0, \infty)$:

$$
\int\left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right)\,dx = \frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C, \qquad x > 0
$$

---

### 3. Verification by Differentiation

Differentiating $F(x) = \frac{4}{3}x^{3/2} - 3x^{-1} - \frac{3}{4}x^{4/3} + C$ on $(0, \infty)$ using $\left(x^\beta\right)' = \beta x^{\beta - 1}$:

$$
\begin{aligned}
F'(x) &= \frac{4}{3} \cdot \frac{3}{2}x^{3/2 - 1} - 3(-1)x^{-1 - 1} - \frac{3}{4} \cdot \frac{4}{3}x^{4/3 - 1} + 0 \\
      &= 2x^{1/2} + 3x^{-2} - x^{1/3} \\
      &= 2\sqrt{x} + \frac{3}{x^2} - x^{1/3}
\end{aligned}
$$

Every coefficient and exponent matches the original integrand identically.

---

## Why This Exercise Matters

- **Sign Trap with Negative Exponents:** When integrating $\frac{3}{x^2} = 3x^{-2}$, adding $1$ to the exponent $-2$ gives $-2 + 1 = -1$ (not $-3$!), producing $-\frac{3}{x}$. Differentiating the answer immediately catches any $-2 \pm 1$ arithmetic slip.
