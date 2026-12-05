# Problem 9: A Logarithm and the Chain Rule

## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

---

## Solution

### 1. Domain Check and Computing the Derivative

First note that $x^2 \ge 0$ for all $x \in \mathbb{R}$, so the argument of the natural logarithm satisfies $x^2 + 1 \ge 1 > 0$ everywhere. Thus the domain of $f$ is all of $\mathbb{R} = (-\infty, \infty)$.

To differentiate $f(x) = \ln(x^2 + 1)$, apply the **chain rule** $\left(\ln u(x)\right)' = \frac{u'(x)}{u(x)}$ with:
- Outer function: $h(u) = \ln u$, with derivative $h'(u) = \frac{1}{u}$
- Inner function: $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$

Multiplying $h'(u(x))$ by $u'(x)$ gives:

$$
\begin{aligned}
f'(x) &= \frac{1}{x^2 + 1} \cdot (2x) \\
      &= \frac{2x}{x^2 + 1}
\end{aligned}
$$

---

### 2. Sign Analysis of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$

In the quotient $f'(x) = \frac{2x}{x^2 + 1}$, the denominator $x^2 + 1 \ge 1 > 0$ is **strictly positive for every real $x$**. Consequently, the sign of $f'(x)$ is determined entirely by the sign of the numerator $2x$:

1. **For $x < 0$:** $2x < 0$ and $x^2 + 1 > 0$, so $f'(x)$ is strictly negative:

$$
f'(x) < 0
$$

2. **For $x = 0$:** $2(0) = 0$ and $0^2 + 1 = 1$, so $f'(0)$ equals zero:

$$
f'(0) = \frac{0}{1} = 0
$$

3. **For $x > 0$:** $2x > 0$ and $x^2 + 1 > 0$, so $f'(x)$ is strictly positive:

$$
f'(x) > 0
$$

| Interval / Point | Sign of Numerator $2x$ | Sign of Denominator $x^2 + 1$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| $x < 0$ | $-$ | $+$ | $-$ | Strictly decreasing |
| $x = 0$ | $0$ | $+$ | $0$ | Horizontal tangent; global minimum $f(0) = 0$ |
| $x > 0$ | $+$ | $+$ | $+$ | Strictly increasing |

---

### 3. Qualitative Behavior of $f(x)$ Around Zero

1. **Symmetric Valley Centered at the Origin $(0, 0)$:**
   Because $f(-x) = \ln((-x)^2 + 1) = \ln(x^2 + 1) = f(x)$, the graph is symmetric across the $y$-axis.
2. **Approach from the Left ($x < 0$):**
   As $x$ increases toward $0$ from the left, $f'(x) < 0$, so $f(x)$ decreases smoothly toward $0$, with its downward slope gradually flattening out as $x \to 0^-$.
3. **Turning Point at $x = 0$:**
   At $x = 0$, $f(0) = \ln(0 + 1) = \ln 1 = 0$ and $f'(0) = 0$. Because $f'$ changes sign from negative to positive across $x = 0$, $f$ attains its **strict global minimum** of $0$ at $(0, 0)$, where the graph is tangent to the $x$-axis.
4. **Departure to the Right ($x > 0$):**
   For $x > 0$, $f'(x) > 0$, so $f(x)$ rises smoothly and symmetrically away from $0$. Near $x = 0$, using $\ln(1 + u) \approx u$ for small $u = x^2$, the graph closely resembles the upward-opening parabola $y = x^2$.

---

## Verification and Consistency Checks

### Numerical Values Around $x = 0$

- $f(-1) = \ln(2) \approx 0.6931$, with slope $f'(-1) = \frac{-2}{2} = -1 < 0$.
- $f(-0.1) = \ln(1.01) \approx 0.00995$, with slope $f'(-0.1) = \frac{-0.2}{1.01} \approx -0.198 < 0$.
- $f(0) = \ln(1) = 0$, with slope $f'(0) = 0$.
- $f(0.1) = \ln(1.01) \approx 0.00995$, with slope $f'(0.1) = \frac{0.2}{1.01} \approx +0.198 > 0$.
- $f(1) = \ln(2) \approx 0.6931$, with slope $f'(1) = \frac{2}{2} = +1 > 0$.

---

## Why This Exercise Matters

- **Logarithmic Derivative Pattern $\frac{u'}{u}$:** Differentiating $\ln(u(x))$ converts a transcendental logarithm into a rational expression $\frac{2x}{x^2+1}$ whose sign can be read off at a glance.
