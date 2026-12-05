# Problem 2: Powers, Roots, and the Domain

## Question

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

---

## Solution

### 1. Rewriting the Function Using Power Notation

Using the exponent identities $\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$, every term of $f(x)$ becomes a power of the form $c x^{\alpha}$:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

---

### 2. Determining the Domain of $f$

To find the domain $D_f$, we enforce the domain requirement of every term simultaneously:
1. The square root $2\sqrt{x} = 2x^{1/2}$ requires $x \ge 0$.
2. The rational term $-\frac{3}{x^2}$ requires a non-zero denominator: $x^2 \neq 0 \iff x \neq 0$.
3. The fractional power $x^{3/2} = (\sqrt{x})^3$ requires $x \ge 0$.

Intersecting the conditions $x \ge 0$ and $x \neq 0$ excludes $0$ and all negative numbers, leaving strictly positive real numbers:

$$
D_f = (0, \infty)
$$

---

### 3. Computing the Derivative $f'(x)$

Because $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$ is written in pure power form on $(0, \infty)$, the general power rule $\left(x^{\alpha}\right)' = \alpha x^{\alpha - 1}$ applies directly to each term:
- First term: $\left(2x^{1/2}\right)' = 2 \cdot \frac{1}{2} x^{1/2 - 1} = x^{-1/2}$
- Second term: $\left(-3x^{-2}\right)' = -3 \cdot (-2) x^{-2 - 1} = 6x^{-3}$
- Third term: $\left(x^{3/2}\right)' = \frac{3}{2} x^{3/2 - 1} = \frac{3}{2}x^{1/2}$

Combining these terms gives $f'(x)$ in power form and in radical/fraction form:

$$
\begin{aligned}
f'(x) &= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
      &= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
\end{aligned}
$$

---

### 4. Comparing the Domain of $f$ with the Domain of $f'$

Inspecting each term of $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$:
- $\frac{1}{\sqrt{x}}$ requires $x > 0$ (both inside a square root and in a denominator).
- $\frac{6}{x^3}$ requires $x \neq 0$.
- $\frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Intersecting $x > 0$, $x \neq 0$, and $x \ge 0$ gives the domain of the derivative:

$$
D_{f'} = (0, \infty)
$$

#### Comparison and Explanation

Here the two domains are **identical**:

$$
D_f = D_{f'} = (0, \infty)
$$

- Notice an important subtlety: if the function had been $g(x) = 2\sqrt{x} + x^{3/2}$ alone (without $-\frac{3}{x^2}$), its domain would be $[0, \infty)$, whereas $g'(x) = \frac{1}{\sqrt{x}} + \frac{3}{2}\sqrt{x}$ would lose the endpoint $x = 0$ and shrink to $(0, \infty)$ because the tangent to $\sqrt{x}$ becomes vertical at $x = 0$.
- In our function $f(x)$, the point $x = 0$ was **already excluded** from $D_f$ by the fraction $-\frac{3}{x^2}$, and on the open interval $(0, \infty)$ every power $x^{\alpha}$ is smooth and differentiable everywhere.

---

## Verification and Consistency Checks

### Monotonicity Sign Check on $(0, \infty)$

For every $x \in (0, \infty)$, all three terms $\frac{1}{\sqrt{x}} > 0$, $\frac{6}{x^3} > 0$, and $\frac{3}{2}\sqrt{x} > 0$ are strictly positive, so $f'(x) > 0$ on $(0, \infty)$. Let us check that $f(x)$ indeed increases between $x = 1$ and $x = 4$:
- $f(1) = 2(1) - \frac{3}{1} + 1 = 0$
- $f(4) = 2(2) - \frac{3}{16} + 8 = 12 - \frac{3}{16} = \frac{189}{16} = 11.8125 > 0$

This agrees with $f'(x) > 0$ throughout $(0, \infty)$.

---

## Why This Exercise Matters

- **Algebraic Preparation Saves Effort:** Rewriting $\frac{3}{x^2}$ as $3x^{-2}$ avoids an unnecessary quotient rule calculation, and rewriting $\sqrt{x}$ as $x^{1/2}$ reduces root differentiation to the single rule $(x^\alpha)' = \alpha x^{\alpha-1}$.
- **Tracking Boundary Points:** Differentiating fractional powers $x^\alpha$ with $0 < \alpha < 1$ moves $x$ into the denominator ($x^{\alpha-1} = \frac{1}{x^{1-\alpha}}$), so domain conditions must always be checked both before and after differentiation.
