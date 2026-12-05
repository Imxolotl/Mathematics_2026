# Problem 5: The Chain Rule as Working Through Layers

## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

---

## Solution

### 1. Identifying the Inner and Outer Functions

To evaluate $f(x) = (3x^2 - 2x + 1)^5$ at a number $x$, we perform two operations in sequence:
1. **Inner function $u = g(x)$:** First compute the quadratic polynomial inside the parentheses:

$$
u = g(x) = 3x^2 - 2x + 1
$$

2. **Outer function $y = h(u)$:** Next raise that intermediate result $u$ to the $5$-th power:

$$
y = h(u) = u^5
$$

Thus $f$ is the composite function $f(x) = h(g(x))$.

---

### 2. Differentiating Each Layer Separately

1. **Derivative of the outer function with respect to its own input $u$:**

$$
h'(u) = \frac{dy}{du} = 5u^4
$$

   Evaluated at $u = g(x) = 3x^2 - 2x + 1$, this becomes:

$$
h'(g(x)) = 5(3x^2 - 2x + 1)^4
$$

2. **Derivative of the inner function with respect to $x$:**

$$
g'(x) = \frac{du}{dx} = 6x - 2
$$

---

### 3. Combining the Layers via the Chain Rule

According to the **chain rule**, the derivative of $f(x) = h(g(x))$ is the product of the outer derivative (evaluated at the unchanged inner expression) and the inner derivative:

$$
\begin{aligned}
f'(x) &= h'(g(x)) \cdot g'(x) \\
      &= 5(3x^2 - 2x + 1)^4 (6x - 2)
\end{aligned}
$$

Factoring $2$ out of $(6x - 2) = 2(3x - 1)$ gives a clean factored form:

$$
f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4
$$

---

### 4. Explaining the Origin of the Additional Factor $(6x - 2)$

Why isn't the derivative simply $5(3x^2 - 2x + 1)^4$?

1. **Multiplying Rates of Change (Leibniz Sensitivity Picture):**
   When $x$ changes by a tiny amount $\Delta x$, the inner expression $u = 3x^2 - 2x + 1$ does **not** change by $\Delta x$; instead, it changes by approximately

$$
\Delta u \approx g'(x)\,\Delta x = (6x - 2)\,\Delta x
$$

   In turn, the outer $5$-th power responds to $\Delta u$ by changing $y = u^5$ by approximately

$$
\Delta y \approx h'(u)\,\Delta u = 5u^4\,\Delta u
$$

   Substituting $\Delta u$ into $\Delta y$ and dividing by $\Delta x$ shows how the rates multiply:

$$
\frac{\Delta y}{\Delta x} = \frac{\Delta y}{\Delta u} \cdot \frac{\Delta u}{\Delta x} \longrightarrow \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = 5u^4 \cdot (6x - 2)
$$

2. **Concrete Consequence at $x = \frac{1}{3}$:**
   At $x = \frac{1}{3}$, the inner quadratic $u = 3x^2 - 2x + 1$ has its vertex (minimum), so $u$ is momentarily stationary ($g'\left(\frac{1}{3}\right) = 6\left(\frac{1}{3}\right) - 2 = 0$). Because the inner input $u$ is momentarily not changing at $x = \frac{1}{3}$, the output $u^5$ cannot change either—giving $f'\left(\frac{1}{3}\right) = 0$. Without the inner factor $(6x - 2)$, the incomplete expression $5(3x^2 - 2x + 1)^4$ at $x = \frac{1}{3}$ would give $5\left(\frac{2}{3}\right)^4 = \frac{80}{81} \neq 0$, completely missing the horizontal tangent!

---

## Verification and Consistency Checks

### Checking the Leading Term and Constant/Linear Term

- **Leading power of $x$:** Expanding $(3x^2 - 2x + 1)^5$ starts with $(3x^2)^5 = 243x^{10}$, whose derivative starts with $2430 x^9$. In our formula $10(3x - 1)(3x^2 - 2x + 1)^4$, the leading term is $10(3x)(3x^2)^4 = 30x \cdot 81x^8 = 2430 x^9$.
- **Value at $x = 0$:** Near $x = 0$, $f(x) = (1 - 2x + 3x^2)^5 = 1 + 5(-2x) + O(x^2) = 1 - 10x + O(x^2)$, so $f'(0) = -10$. Our formula gives $f'(0) = 10(0 - 1)(0 - 0 + 1)^4 = -10$.

---

## Why This Exercise Matters

- **Avoiding Brute-Force Expansion:** Expanding $(3x^2 - 2x + 1)^5$ into an $11$-term degree-$10$ polynomial would be tedious and error-prone, whereas the chain rule produces the factored derivative in two lines.
