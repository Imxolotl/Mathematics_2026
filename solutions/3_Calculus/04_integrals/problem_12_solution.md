# Problem 12: Symmetry, Sign, and Absolute Value

## Question

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

---

## Solution

### 1. Pre-Calculation Predictions from Symmetry and Sketches

Both integrals are taken over the **symmetric interval $[-2, 2]$** centered at the origin $x = 0$:

#### 1. Prediction for $\int_{-2}^{2} x\,dx$ (Odd Function)

The integrand $f(x) = x$ is an **odd function** ($f(-x) = -f(x)$):

```text
          y = x on [-2, 2]
               ^
             2 +         * (2,2)
               |       / |
               |     / +2|
        -2     |   /     |
        --+----+--*------+----> x
          |-2 / 0        2
          | /
    (-2,-2)*
```

- On $[-2, 0]$, the line lies below the $x$-axis, forming a right triangle of base $2$ and height $2$ with **negative** signed contribution $-\frac{1}{2}(2)(2) = -2$.
- On $[0, 2]$, the line lies above the $x$-axis, forming a congruent right triangle with **positive** signed contribution $+\frac{1}{2}(2)(2) = +2$.
- **Prediction:** Exact cancellation $-2 + 2 = 0$.

#### 2. Prediction for $\int_{-2}^{2} |x|\,dx$ (Even Non-Negative Function)

The integrand $g(x) = |x|$ is an **even function** ($g(-x) = g(x) \ge 0$):

```text
         y = |x| on [-2, 2]
               ^
    (-2,2)*    2    * (2,2)
          |\   +   /|
          |  \ | /  |
          |+2 \|/ +2|
        --+----*----+----> x
         -2    0    2
```

- Folding the negative left branch upward across the $x$-axis places **both** congruent $2 \times 2$ right triangles above the $x$-axis, each with positive area $\frac{1}{2}(2)(2) = 2$.
- **Prediction:** Reinforcement $2 + 2 = 4$.

---

### 2. Carrying Out the Exact Calculations

#### 1. First Integral: $\int_{-2}^{2} x\,dx$

$$
\begin{aligned}
\int_{-2}^{2} x\,dx &= \left[\frac{x^2}{2}\right]_{-2}^{2} \\
                    &= \frac{2^2}{2} - \frac{(-2)^2}{2} \\
                    &= 2 - 2 \\
                    &= 0
\end{aligned}
$$

#### 2. Second Integral: $\int_{-2}^{2} |x|\,dx$

Because $|x| = -x$ for $x < 0$ and $|x| = x$ for $x \ge 0$, we split the integral at the corner $x = 0$:

$$
\begin{aligned}
\int_{-2}^{2} |x|\,dx &= \int_{-2}^{0}(-x)\,dx + \int_{0}^{2} x\,dx \\
                      &= \left[-\frac{x^2}{2}\right]_{-2}^{0} + \left[\frac{x^2}{2}\right]_{0}^{2} \\
                      &= \left(0 - (-2)\right) + (2 - 0) \\
                      &= 2 + 2 \\
                      &= 4
\end{aligned}
$$

Both calculations confirm our geometric predictions ($0$ and $4$).

---

### 3. Explaining the Difference

1. **Cancellation vs. Doubling on Symmetric Intervals $[-a, a]$:**
   - For any integrable **odd function** ($f(-x) = -f(x)$), opposite sides of $0$ have equal magnitudes and opposite signs, so $\int_{-a}^{a} f(x)\,dx = 0$.
   - For any integrable **even function** ($g(-x) = g(x)$), opposite sides of $0$ are mirror images with identical signs, so $\int_{-a}^{a} g(x)\,dx = 2\int_{0}^{a} g(x)\,dx$.
2. **Net Displacement vs. Total Area:**
   $\int_{-2}^{2} x\,dx = 0$ measures **net signed accumulation** (equal negative and positive halves cancel), whereas $\int_{-2}^{2} |x|\,dx = 4$ removes the minus sign on $[-2, 0]$ so that both halves measure positive geometric area.

---

## Why This Exercise Matters

- **Symmetry Shortcuts Save Work and Prevent Errors:** Recognizing an odd integrand on $[-a, a]$ gives $0$ instantaneously without antiderivatives, and recognizing an even integrand lets you integrate on $[0, a]$ (where $x = 0$ makes evaluation effortless) and double the result!
