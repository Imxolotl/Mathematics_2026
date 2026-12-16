# Problem 5: The Same Substitution in a Different Context

## Question

Compute

$$
\int xe^{x^2}\,dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

---

## Solution

### 1. Structural Comparison with Problem 4

Compare the two integrals side by side:
- **Problem 4:** $\int 2x(x^2 + 1)^4\,dx$
- **Problem 5:** $\int x e^{x^2}\,dx$

#### What Looks Different on the Surface

- Problem 4 is purely algebraic (a polynomial $(x^2 + 1)^4$ raised to power $4$, with factor $2x$).
- Problem 5 is transcendental (an exponential function $e^{x^2}$, with factor $x$ lacking the constant $2$).

#### What Is Identical in Underlying Structure

Both integrands share the **exact same composite-times-inner-derivative pattern** $c \cdot g'(x) \cdot h(g(x))$:
1. Both contain a quadratic inner expression $u = g(x)$ of degree $2$ ($x^2 + 1$ in Problem 4; $x^2$ in Problem 5) whose derivative is $g'(x) = 2x$.
2. Both have the linear factor $x$ outside the outer function $h(u)$ ($h(u) = u^4$ vs. $h(u) = e^u$). Because $x = \frac{1}{2}(2x)$ differs from $g'(x) = 2x$ only by a **constant factor** $\frac{1}{2}$, the substitution $u = x^2$ absorbs $x\,dx = \frac{1}{2}\,du$ completely!

*(Note: Without the factor $x$ in front, the integral $\int e^{x^2}\,dx$ has no elementary antiderivative at all—it is the presence of $x \propto (x^2)'$ that makes elementary integration possible!)*

---

### 2. Computing the Integral via $u = x^2$

Let

$$
u = x^2 \implies du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du
$$

Substituting $x^2 = u$ and $x\,dx = \frac{1}{2}\,du$ into the integral:

$$
\begin{aligned}
\int x e^{x^2}\,dx &= \int e^{x^2} (x\,dx) \\
                   &= \int e^u \left(\frac{1}{2}\,du\right) \\
                   &= \frac{1}{2}\int e^u\,du \\
                   &= \frac{1}{2}e^u + C
\end{aligned}
$$

Returning to the original variable $x$ ($u = x^2$):

$$
\int x e^{x^2}\,dx = \frac{1}{2}e^{x^2} + C
$$

---

## Verification and Consistency Checks

### Verification by Chain-Rule Differentiation

Differentiating $F(x) = \frac{1}{2}e^{x^2} + C$:

$$
\begin{aligned}
F'(x) &= \frac{1}{2}\left(e^{x^2}\right)' + 0 \\
      &= \frac{1}{2} e^{x^2} \cdot (2x) \\
      &= x e^{x^2}
\end{aligned}
$$

The factor $2$ produced by differentiating $x^2$ cancels the prefactor $\frac{1}{2}$, recovering $x e^{x^2}$ identically.

---

## Why This Exercise Matters

- **Constants Can Always Be Adjusted, Variables Cannot:** Whenever the derivative $g'(x)$ of an inner expression $g(x)$ matches the outside factor *up to a non-zero constant multiple* ($x = \frac{1}{2} \cdot 2x$), substitution succeeds immediately by factoring out that constant.
