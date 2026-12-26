# Problem 15: The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

---

## Solution

### 1. Choosing a Function, Point $x_0$, and Exact Value of $f'(x_0)$

We select the quadratic function from Problem 10:

$$
f(x) = x^2 - 3x + 1, \qquad x_0 = 2
$$

First compute $f(2)$ and the exact derivative $f'(2)$:
- Function value at $x_0 = 2$:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

- Derivative formula and exact slope at $x_0 = 2$:

$$
f'(x) = 2x - 3 \implies f'(2) = 2(2) - 3 = 1
$$

---

### 2. Computing the Difference Quotient for $h = 1$, $0.1$, and $0.01$

First let us evaluate $f(2 + h) - f(2)$ for each requested step size $h$:

#### 1. For $h = 1$ ($x_0 + h = 3$)

$$
f(3) = 3^2 - 3(3) + 1 = 9 - 9 + 1 = 1
$$

$$
\frac{f(2 + 1) - f(2)}{1} = \frac{1 - (-1)}{1} = \frac{2}{1} = 2
$$

#### 2. For $h = 0.1$ ($x_0 + h = 2.1$)

$$
f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.3 + 1 = -0.89
$$

$$
\frac{f(2 + 0.1) - f(2)}{0.1} = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1
$$

#### 3. For $h = 0.01$ ($x_0 + h = 2.01$)

$$
f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899
$$

$$
\frac{f(2 + 0.01) - f(2)}{0.01} = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01
$$

---

### 3. Comparison with $f'(2) = 1$

| Step Size $h$ | Secant Endpoint $2 + h$ | $f(2 + h)$ | Difference Quotient $\frac{f(2+h) - f(2)}{h}$ | Exact Derivative $f'(2)$ | Difference from $f'(2)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $3$ | $1$ | $2.00$ | $1.00$ | $1.00$ |
| $0.1$ | $2.1$ | $-0.89$ | $1.10$ | $1.00$ | $0.10$ |
| $0.01$ | $2.01$ | $-0.9899$ | $1.01$ | $1.00$ | $0.01$ |

As $h$ shrinks from $1$ to $0.1$ to $0.01$, the difference quotient values $2.00,\ 1.10,\ 1.01$ move steadily closer to the exact derivative $f'(2) = 1$, with the discrepancy shrinking in direct proportion to $h$.

---

### 4. Consistency with the Definition vs. Why Finite Computations Are Not a Proof

#### Why the Trend Is Consistent with the Definition of the Derivative

By definition,

$$
f'(x_0) = \lim_{h\to 0}\frac{f(x_0 + h) - f(x_0)}{h}
$$

Geometrically, $\frac{f(2 + h) - f(2)}{h}$ is the slope of the **secant line** joining $(2, -1)$ and $(2 + h, f(2 + h))$. Algebraically, for $f(x) = x^2 - 3x + 1$ and $h \neq 0$, this secant slope simplifies to $1 + h$. As the second point slides closer to $(2, -1)$ ($h \to 0$), the secant line rotates smoothly into the tangent line at $(2, -1)$, so its slope $1 + h$ approaches $f'(2) = 1$.

#### Why Three Values ($h = 1, 0.1, 0.01$) Do Not Replace a Limit Argument

1. **Only Positive $h > 0$ Was Tested (Blind to Corners):**
   Testing $h = 1, 0.1, 0.01 > 0$ probes only the **right-hand** approach $h \to 0^+$. For example, if $g(x) = |x - 2|$, the difference quotient at $x_0 = 2$ equals $+1$ for *all* $h = 1, 0.1, 0.01$, falsely suggesting $g'(2) = 1$, even though for $h < 0$ the quotient is $-1$ and $g'(2)$ **does not exist**!
2. **Infinitely Smaller Scales Remain Untested:**
   A limit requires $\frac{f(x_0 + h) - f(x_0)}{h}$ to stay arbitrarily close to $L$ for *every* non-zero $h$ in a full punctured interval $0 < |h| < \delta$, not just at three isolated decimal points. Consider, for instance, the continuous oscillatory function defined by $g(2) = 0$ and

   $$
   g(x) = (x - 2)\sin\!\left(\frac{\pi}{x - 2}\right) \qquad \text{for } x \neq 2.
   $$

   Its difference quotient at $x_0 = 2$ for any $h \neq 0$ is

   $$
   \frac{g(2 + h) - g(2)}{h} = \frac{h\sin(\pi / h) - 0}{h} = \sin\!\left(\frac{\pi}{h}\right).
   $$

   At $h = 1$, $0.1$, and $0.01$ (and indeed for every $h = 10^{-k}$ with $k \in \mathbb{N}$), this quotient evaluates to $\sin(\pi) = \sin(10\pi) = \sin(100\pi) = 0$, falsely suggesting $g'(2) = 0$. Yet as $h \to 0$, $\sin(\pi / h)$ oscillates endlessly between $-1$ and $+1$ (taking $+1$ at $h = \frac{1}{2n + 1/2}$ and $-1$ at $h = \frac{1}{2n - 1/2}$), so the limit does **not** exist and $g$ is not differentiable at $x_0 = 2$.
3. **Practical Numerical Check vs. Proof:**
   Finite-difference evaluations ($h = 0.01$) are an excellent numerical sanity check to catch gross sign, coefficient, or rule errors in hand-computed derivatives, whereas only an analytical limit argument proves that the derivative exists and determines its exact value.

---

## Why This Exercise Matters

- **Numerical Sanity Check (Not a Proof):** Whenever you differentiate a complicated function $f(x)$, evaluating $\frac{f(x_0 + h) - f(x_0)}{h}$ at a small step such as $h = 0.01$ provides a quick numerical sanity check against gross algebraic or sign slips—though it remains an approximation check rather than a proof of differentiability or exactness.
