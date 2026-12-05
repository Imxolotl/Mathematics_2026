# Problem 3: The Product Rule — Why Is It Needed?

## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

---

## Solution

### 1. Computing the Derivative Using the Product Rule

The function $f(x) = (x^2 + 1)e^x$ is the **product** of two differentiable functions of $x$:
- First factor: $u(x) = x^2 + 1$, with derivative $u'(x) = 2x$
- Second factor: $v(x) = e^x$, with derivative $v'(x) = e^x$

By the **product rule**

$$
(u \cdot v)' = u' v + u v'
$$

we differentiate one factor at a time while keeping the other factor unchanged, and add the two contributions:

$$
\begin{aligned}
f'(x) &= \left(x^2 + 1\right)' e^x + \left(x^2 + 1\right)\left(e^x\right)' \\
      &= 2x e^x + (x^2 + 1)e^x
\end{aligned}
$$

Factoring out the common exponential factor $e^x$ (and noticing $x^2 + 2x + 1 = (x + 1)^2$):

$$
\begin{aligned}
f'(x) &= (x^2 + 2x + 1)e^x \\
      &= (x + 1)^2 e^x
\end{aligned}
$$

---

### 2. Comparison with the Incorrect Formula $(2x)e^x$ and Identifying the Missing Term

Comparing the true derivative $f'(x) = 2x e^x + (x^2 + 1)e^x$ with the naive guess $g(x) = (2x)e^x$:

1. **Where the Mistake Comes From:**
   Because $(x^2 + 1)' = 2x$ and $(e^x)' = e^x$, the expression $(2x)e^x$ is actually $\left(x^2 + 1\right)' \cdot \left(e^x\right)' = u'(x) v'(x)$ (or equivalently, treating $e^x$ as if it were a constant multiple rather than a varying function of $x$). Unlike sums ($(u + v)' = u' + v'$), **the derivative of a product is not the product of the derivatives**.

2. **Which Term Is Missing:**
   Subtracting the incorrect guess from the true derivative isolates the exact missing term:

$$
f'(x) - 2x e^x = (x^2 + 1)e^x = u(x) v'(x)
$$

   The missing term is **$(x^2 + 1)e^x$**, which represents the rate of change produced when $e^x$ grows at rate $(e^x)' = e^x$ while scaled by the current value of the first factor $u(x) = x^2 + 1$.

3. **Geometric Analogy (Expanding Rectangle Area):**
   Imagine a rectangle with width $u(x)$ and height $v(x)$, hence area $A(x) = u(x)v(x)$. When $x$ increases slightly by $\Delta x$, the area gains **two** thin strips:
   - a vertical strip of area $\Delta u \cdot v \approx u'(x)v(x)\,\Delta x = 2x e^x\,\Delta x$, and
   - a horizontal strip of area $u \cdot \Delta v \approx u(x)v'(x)\,\Delta x = (x^2 + 1)e^x\,\Delta x$.
   Writing only $(2x)e^x$ throws away the entire horizontal strip $(x^2 + 1)e^x$!

---

## Verification and Consistency Checks

### Concrete Test at $x = 0$ Exposes the Error Immediately

Evaluate $f(x) = (x^2 + 1)e^x$ near $x = 0$:
- At $x = 0$: $f(0) = (0 + 1)e^0 = 1$.
- At $x = 0.1$: $f(0.1) = (1.01)e^{0.1} \approx 1.01 \times 1.10517 = 1.11622$, so the difference quotient is

$$
\frac{f(0.1) - f(0)}{0.1} \approx \frac{1.11622 - 1}{0.1} = 1.1622
$$

Now compare the two formulas at $x = 0$:
- **Incorrect formula:** $(2 \cdot 0)e^0 = 0$ (claims a horizontal tangent at $x = 0$, contradicting the clear upward slope $\approx 1$!).
- **Correct product rule:** $f'(0) = (0 + 1)^2 e^0 = 1$, matching the observed behavior $(1 + O(x^2))(1 + x + \dots) \approx 1 + x$ near $x = 0$.

---

## Why This Exercise Matters

- **Why $e^x$ Can Disguise the Mistake:** Because $(e^x)' = e^x$, writing $(2x)e^x$ looks deceptively like $u'v$, making it easy to forget that $e^x$ has not yet had its own turn to be differentiated in the second term $u v' = (x^2 + 1)e^x$.
