# Problem 10: Definite Integral and Checking the Result

## Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2(x^2+1)\,dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

---

## Solution

### 1. Pre-Calculation Range Estimate Using Lower and Upper Bounds

On the interval $[0, 2]$, the function $f(x) = x^2 + 1$ is strictly increasing, taking its minimum at the left endpoint $f(0) = 0^2 + 1 = 1$ and its maximum at the right endpoint $f(2) = 2^2 + 1 = 5$:

$$
1 \le x^2 + 1 \le 5 \qquad \mathrm{for\ all}\ x \in [0, 2]
$$

By the **comparison (bounding) property of definite integrals**, if $m \le f(x) \le M$ on $[a, b]$ (with $a < b$), then integrating across $[a, b]$ preserves the inequalities:

$$
m(b - a) \le \int_{a}^{b} f(x)\,dx \le M(b - a)
$$

Substituting $a = 0$, $b = 2$ (interval width $b - a = 2$), $m = 1$, and $M = 5$:

$$
1 \cdot (2 - 0) \le \int_{0}^{2}(x^2 + 1)\,dx \le 5 \cdot (2 - 0)
$$

$$
2 \le \int_{0}^{2}(x^2 + 1)\,dx \le 10
$$

Geometrically, the region under $y = x^2 + 1$ over $[0, 2]$ completely contains the $2 \times 1$ lower rectangle (area $2$) and is completely contained inside the $2 \times 5$ upper rectangle (area $10$). Therefore, **before doing any calculus**, we know the exact answer must lie strictly inside $(2, 10)$.

---

### 2. Exact Computation of the Definite Integral

Finding an antiderivative $F(x) = \frac{1}{3}x^3 + x$ of $f(x) = x^2 + 1$ and applying the Fundamental Theorem of Calculus:

$$
\begin{aligned}
\int_{0}^{2}(x^2 + 1)\,dx &= \left[\frac{x^3}{3} + x\right]_{0}^{2} \\
                          &= \left(\frac{2^3}{3} + 2\right) - \left(\frac{0^3}{3} + 0\right) \\
                          &= \frac{8}{3} + \frac{6}{3} \\
                          &= \frac{14}{3}
\end{aligned}
$$

---

### 3. Comparison with the Estimate and Errors Detected by Bounding Checks

#### Comparison

Converting $\frac{14}{3}$ to decimal/mixed form gives $\frac{14}{3} = 4\frac{2}{3} \approx 4.6667$, which satisfies:

$$
2 < \frac{14}{3} \approx 4.67 < 10
$$

Indeed, because $y = x^2 + 1$ is convex ($\cup$), the area $\frac{14}{3} \approx 4.67$ lies slightly below the trapezoidal midpoint average $\frac{1 + 5}{2} \cdot 2 = 6$ and comfortably between $2$ and $10$.

#### What Errors This Bounding Check Detects—and What It Cannot Detect

The inequality $2 \le \int_{0}^{2}(x^2 + 1)\,dx \le 10$ (and, strictly, $2 < \int_{0}^{2}(x^2 + 1)\,dx < 10$ since $f$ is continuous and non-constant with $1 < x^2 + 1 < 5$ on $(0, 2)$) catches any computational mistake whose result falls **outside** the allowed interval:

1. **Sign and Limit-Order Errors ($F(a) - F(b)$ instead of $F(b) - F(a)$):**
   Subtracting in reverse order gives $-\frac{14}{3} < 0$, which lies outside $[2, 10]$ and violates the lower bound $\ge 2$ at once. Similarly, a sign slip on the linear term ($\left[\frac{x^3}{3} - x\right]_0^2 = \frac{8}{3} - 2 = \frac{2}{3} < 2$) immediately drops below the lower bound $2$.
2. **Power-Rule Coefficient Mistakes Pushing Outside the Bounds:**
   Multiplying by $3$ instead of dividing ($\left[3x^3 + x\right]_0^2 = 26$) exceeds the upper bound $10$ dramatically, and forgetting to divide $x^3$ by $3$ ($\left[x^3 + x\right]_0^2 = 8 + 2 = 10$) hits the upper rectangle bound $10$, which is impossible for a continuous integrand strictly below $5$ on $[0, 2)$.
3. **Gross Arithmetic, Exponent, or Decimal Slips:**
   Any order-of-magnitude or arithmetic error producing a number below $2$ or above $10$ is flagged immediately.

**Limitation of the Check (Errors Inside $[2, 10]$ Are Not Caught):**
Bounding provides a **necessary** condition for correctness, not a **sufficient** one: it rules out results outside $[2, 10]$, but it **cannot rule out every incorrect result that happens to fall inside $[2, 10]$**. For example, forgetting to integrate the constant term $+1$—writing $\left[\frac{1}{3}x^3 + 1\right]_0^2 = \left(\frac{8}{3} + 1\right) - (0 + 1) = \frac{8}{3} \approx 2.67$—produces an incorrect answer that still lies inside $[2, 10]$, so the bound check alone does **not** detect that error.

---

## Why This Exercise Matters

- **10-Second Sanity Habit (and Its Scope):** Bounding $m(b - a) \le \int_a^b f(x)\,dx \le M(b - a)$ takes almost no effort and acts as an immediate guardrail against errors that push a value outside $[m(b - a), M(b - a)]$ (such as reversed limits, sign flips, or wrong factors), while reminding us that subtler errors landing inside the interval still require careful step-by-step verification.
