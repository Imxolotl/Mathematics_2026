# Problem 11: Derivative from the Definition

## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

---

## Solution

### 1. Computing $f'(x)$ Step by Step from the Limit Definition

Let $f(x) = x^2$. For any real $x$ and any non-zero increment $h \neq 0$, we form and simplify the **difference quotient**:

#### Step 1: Substitute $f(x + h) = (x + h)^2$ and $f(x) = x^2$

$$
\frac{f(x + h) - f(x)}{h} = \frac{(x + h)^2 - x^2}{h}
$$

#### Step 2: Expand $(x + h)^2$ and Cancel $x^2$

Using the binomial identity $(x + h)^2 = x^2 + 2xh + h^2$:

$$
\begin{aligned}
\frac{(x + h)^2 - x^2}{h} &= \frac{(x^2 + 2xh + h^2) - x^2}{h} \\
                          &= \frac{2xh + h^2}{h}
\end{aligned}
$$

#### Step 3: Factor Out $h$ and Cancel Common Factor $h$ (Valid Because $h \neq 0$)

Inside the limit $\lim_{h\to 0}$, $h$ approaches $0$ through values strictly different from $0$ ($h \neq 0$), so dividing numerator and denominator by $h$ is algebraically exact:

$$
\frac{2xh + h^2}{h} = \frac{h(2x + h)}{h} = 2x + h \qquad (h \neq 0)
$$

#### Step 4: Pass to the Limit as $h \to 0$

Now evaluate the limit of the simplified expression $2x + h$ as $h \to 0$ (holding $x$ fixed):

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}\frac{(x + h)^2 - x^2}{h} \\
      &= \lim_{h\to0}(2x + h) \\
      &= 2x + 0 \\
      &= 2x
\end{aligned}
$$

---

### 2. Comparison with the Power Rule and Role of the Limit

#### Comparison with the Power Rule

Applying the power rule $\left(x^n\right)' = n x^{n-1}$ with $n = 2$ gives:

$$
\left(x^2\right)' = 2x^{2-1} = 2x
$$

which is **identical** to the result obtained from the limit definition. In fact, expanding $(x + h)^n = x^n + n x^{n-1}h + \dots + h^n$ in the exact same way is *how* the power rule is proved in the first place!

#### Where the Limit Is Used in the Calculation

The limit $\lim_{h\to 0}$ plays **two distinct essential roles** in the derivation:
1. **Before taking the limit (allowing $h \neq 0$ cancellation):** Because a limit at $h = 0$ inspects only punctured neighborhoods $0 < |h| < \delta$, we are guaranteed $h \neq 0$, which legitimizes canceling $\frac{h}{h} = 1$ in Step 3 to remove the $\frac{0}{0}$ indeterminate form.
2. **At the final step (eliminating the secant error term $+h$):** For any finite $h \neq 0$, the secant line through $(x, x^2)$ and $(x + h, (x + h)^2)$ has slope $2x + h \neq 2x$. Passing to the limit as $h \to 0$ in Step 4 drives the quadratic remainder term $h$ to $0$, turning the secant slope $2x + h$ into the exact instantaneous tangent slope $2x$.

---

## Verification and Consistency Checks

### Geometric Check on Secant Slopes at $x = 3$

At $x = 3$, our formula predicts $f'(3) = 2(3) = 6$. Checking the secant slope $\frac{(3 + h)^2 - 9}{h} = 6 + h$:
- For $h = 0.1$: secant slope is $6.1$.
- For $h = -0.1$: secant slope is $5.9$.
- As $h \to 0$ from both sides, $6 + h \to 6 = f'(3)$.

---

## Why This Exercise Matters

- **Demystifying Differentiation Rules:** Differentiation shortcuts are not arbitrary axioms—each rule encapsulates an algebraic cancellation of $h$ followed by $\lim_{h\to 0}$.
