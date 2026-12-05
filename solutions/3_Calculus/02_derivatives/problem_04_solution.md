# Problem 4: A Quotient and Domain Control

## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

---

## Solution

### 1. Determining the Domain of $f$

Both the numerator $u(x) = x^2 + 1$ and the denominator $v(x) = x - 1$ are polynomials defined for all real numbers. A rational function is defined wherever its denominator is non-zero:

$$
x - 1 \neq 0 \iff x \neq 1
$$

Therefore, the domain of $f$ is:

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, \infty)
$$

---

### 2. Computing and Simplifying the Derivative via the Quotient Rule

For $x \neq 1$, apply the **quotient rule**:

$$
\left(\frac{u}{v}\right)' = \frac{u' v - u v'}{v^2}
$$

with:
- $u(x) = x^2 + 1 \implies u'(x) = 2x$
- $v(x) = x - 1 \implies v'(x) = 1$

Substituting into the quotient rule and simplifying the numerator:

$$
\begin{aligned}
f'(x) &= \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2} \\
      &= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x - 1)^2}, \qquad x \neq 1
\end{aligned}
$$

*(Note: The roots of the numerator $x^2 - 2x - 1 = 0$ are $x = 1 \pm \sqrt{2}$, neither of which equals $1$, so no factor cancels with $x - 1$.)*

---

### 3. Why the Restriction $x \neq 1$ Remains Essential

Keeping track of $x \neq 1$ is critical for three interconnected mathematical reasons:

1. **Both $f(1)$ and $f'(1)$ Are Undefined:**
   At $x = 1$, the original function has a vertical asymptote ($\frac{2}{x - 1} \to \pm\infty$), and the derivative's denominator $(x - 1)^2$ vanishes ($\frac{-2}{0}$). Neither a point on the graph nor a tangent slope exists at $x = 1$.

2. **$x = 1$ Must Not Be Mistaken for a Critical Point / Extremum:**
   When searching for extrema, points where $f'$ does not exist can be local extrema *only if they belong to the domain $D_f$*. Because $1 \notin D_f$, $x = 1$ is a discontinuity/asymptote, never an extremum.

3. **Monotonicity Does Not Bridge Across $x = 1$:**
   Notice that between the roots $1 - \sqrt{2} \approx -0.414$ and $1 + \sqrt{2} \approx 2.414$, the numerator $x^2 - 2x - 1$ is negative while $(x - 1)^2 > 0$ (for $x \neq 1$), so $f'(x) < 0$. However, it would be **false** to say "$f$ is decreasing on $(1 - \sqrt{2},\ 1 + \sqrt{2})$"! In reality:
   - for $x = 0.9 < 1$, $f(0.9) = \frac{1.81}{-0.1} = -18.1$,
   - for $x = 1.1 > 1$, $f(1.1) = \frac{2.21}{0.1} = +22.1 > -18.1$.
   Because of the vertical asymptote at $x = 1$, $f$ decreases separately on $(1 - \sqrt{2},\ 1)$ and on $(1,\ 1 + \sqrt{2})$, jumping from $-\infty$ to $+\infty$ across the gap $x = 1$.

---

## Verification and Consistency Checks

### Independent Check by Algebraic Division Before Differentiating

Rewriting $x^2 + 1 = (x^2 - 1) + 2 = (x - 1)(x + 1) + 2$ for $x \neq 1$:

$$
f(x) = \frac{(x - 1)(x + 1) + 2}{x - 1} = x + 1 + 2(x - 1)^{-1}
$$

Differentiating term by term using the power rule for $x \neq 1$:

$$
\begin{aligned}
f'(x) &= 1 + 2(-1)(x - 1)^{-2} \\
      &= 1 - \frac{2}{(x - 1)^2} \\
      &= \frac{(x - 1)^2 - 2}{(x - 1)^2} \\
      &= \frac{x^2 - 2x + 1 - 2}{(x - 1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x - 1)^2}
\end{aligned}
$$

This confirms our quotient-rule computation identically.

---

## Why This Exercise Matters

- **Sign Care in the Quotient Rule:** The minus sign in $u'v - uv'$ applies to the **entire** product $uv' = x^2 + 1$, giving $-(x^2 + 1) = -x^2 - 1$ (forgetting parentheses around $x^2 + 1$ is the most frequent quotient-rule error).
- **Domain Splits Control Global Behavior:** A derivative formula is only meaningful on connected intervals inside $D_f$; gaps like $x \neq 1$ split monotonicity into separate branches.
