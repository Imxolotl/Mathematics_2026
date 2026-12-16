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

#### Types of Computational Errors This Check Detects Immediately

1. **Sign and Limit-Order Errors ($F(a) - F(b)$ instead of $F(b) - F(a)$):**
   Subtracting in reverse order gives $-\frac{14}{3} < 0$, which violates the lower bound $\ge 2$ at once.
2. **Power-Rule Coefficient Mistakes:**
   Forgetting to divide $x^3$ by $3$ (writing $[x^3 + x]_0^2 = 8 + 2 = 10$) hits the upper rectangle bound $10$, which is impossible for a non-constant continuous curve strictly below $5$ on $[0, 2)$; multiplying by $3$ instead of dividing ($[3x^3 + x]_0^2 = 26$) exceeds $10$ dramatically.
3. **Forgetting to Integrate a Constant Term:**
   Leaving $+1$ unchanged instead of integrating to $+x$ gives $[\frac{1}{3}x^3 + 1]_0^2 = (\frac{8}{3} + 1) - (0 + 1) = \frac{8}{3}$ (or if combined with smaller intervals, can drop below $m(b - a)$).
4. **Gross Arithmetic or Decimal Slips:**
   Any order-of-magnitude slip outside $[2, 10]$ is flagged before turning in a calculation.

---

## Why This Exercise Matters

- **10-Second Sanity Habit:** Bounding $m(b - a) \le \int_a^b f(x)\,dx \le M(b - a)$ takes almost no effort and acts as an automatic guardrail against sign flips and forgotten constants in definite integrals.
