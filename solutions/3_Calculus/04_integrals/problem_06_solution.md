# Problem 6: When Does a Logarithm Appear from an Integral?

## Question

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

---

## Solution

### 1. Comparing the Denominator and Its Derivative with the Numerator

Inspecting the rational integrand $\frac{2x}{x^2 + 5}$ (defined for all $x \in \mathbb{R}$ since $x^2 + 5 \ge 5 > 0$):
- **Candidate substitution (the denominator):**

$$
u = g(x) = x^2 + 5
$$

- **Derivative of the denominator:**

$$
g'(x) = (x^2 + 5)' = 2x \implies du = 2x\,dx
$$

Comparing $g'(x) = 2x$ with the numerator shows an **exact match**: the numerator is literally the derivative of the denominator ($\frac{g'(x)}{g(x)}$).

---

### 2. Computing the Integral via Substitution

Substituting $u = x^2 + 5$ and $du = 2x\,dx$:

$$
\begin{aligned}
\int\frac{2x}{x^2 + 5}\,dx &= \int\frac{1}{u}\,du \\
                           &= \ln|u| + C
\end{aligned}
$$

Returning to $x$ ($u = x^2 + 5$) and noting that $x^2 + 5 > 0$ for every real $x$ (so $|x^2 + 5| = x^2 + 5$, allowing absolute-value bars to be replaced by ordinary parentheses):

$$
\int\frac{2x}{x^2 + 5}\,dx = \ln(x^2 + 5) + C
$$

---

### 3. Explaining the Source of the Logarithm

Why does a rational function of polynomials integrate to a transcendental **natural logarithm**?

1. **The Exceptional Exponent $\alpha = -1$ in the Power Rule:**
   After substitution, $\frac{1}{u} = u^{-1}$ is a power function with exponent $\alpha = -1$. The standard power rule $\int u^{\alpha}\,du = \frac{u^{\alpha + 1}}{\alpha + 1} + C$ breaks down exclusively at $\alpha = -1$ because $\alpha + 1 = 0$ would divide by zero.
2. **Reversing Logarithmic Differentiation:**
   Recall that differentiating $\ln|u|$ produces $\frac{1}{u}$, and by the chain rule:

$$
\left(\ln|g(x)|\right)' = \frac{g'(x)}{g(x)}
$$

   Reading this identity in reverse gives the universal logarithmic integration pattern: whenever an integrand has the structure **"derivative of the denominator divided by the denominator"** ($\frac{g'(x)}{g(x)}$ to the **first** power in the denominator), its antiderivatives are $\ln|g(x)| + C$.

---

## Verification and Consistency Checks

### Verification by Differentiation

Differentiating $F(x) = \ln(x^2 + 5) + C$ via the chain rule:

$$
\begin{aligned}
F'(x) &= \frac{1}{x^2 + 5} \cdot (x^2 + 5)' + 0 \\
      &= \frac{2x}{x^2 + 5}
\end{aligned}
$$

reproducing the original integrand identically.

---

## Why This Exercise Matters

- **Instant Pattern Recognition $\int \frac{g'(x)}{g(x)}\,dx = \ln|g(x)| + C$:** Recognizing $g'$ sitting over $g$ lets you integrate fractions such as $\frac{2x}{x^2 + 5}$, $\tan x = \frac{\sin x}{\cos x}$, and $\frac{e^x}{e^x + 1}$ at sight.
