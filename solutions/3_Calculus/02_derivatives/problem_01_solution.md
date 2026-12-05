# Problem 1: Derivative of a Polynomial and the Slope of a Tangent Line

## Question

For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

---

## Solution

### 1. Computing the Derivative $f'(x)$

To differentiate the polynomial $f(x) = 3x^5 - 2x^3 + 7x - 4$, we use:
- the **sum and constant-multiple rules**, which allow us to differentiate term by term,
- the **power rule** $\left(x^n\right)' = n x^{n-1}$, and
- the **constant rule** $(c)' = 0$.

Differentiating each term separately:
- $\left(3x^5\right)' = 3 \cdot 5x^4 = 15x^4$
- $\left(-2x^3\right)' = -2 \cdot 3x^2 = -6x^2$
- $(7x)' = 7 \cdot 1 = 7$
- $(-4)' = 0$

Combining the terms gives the derivative:

$$
f'(x) = 15x^4 - 6x^2 + 7
$$

---

### 2. Evaluating $f'(0)$ and $f'(1)$ and Determining Their Signs

#### Evaluation at $x = 0$

Substituting $x = 0$ into $f'(x)$:

$$
\begin{aligned}
f'(0) &= 15(0)^4 - 6(0)^2 + 7 \\
      &= 0 - 0 + 7 \\
      &= 7
\end{aligned}
$$

- **Sign:** $f'(0) = 7 > 0$ (strictly positive).

#### Evaluation at $x = 1$

Substituting $x = 1$ into $f'(x)$:

$$
\begin{aligned}
f'(1) &= 15(1)^4 - 6(1)^2 + 7 \\
      &= 15 - 6 + 7 \\
      &= 16
\end{aligned}
$$

- **Sign:** $f'(1) = 16 > 0$ (strictly positive).

---

### 3. Geometric Interpretation of the Tangent Slopes

Geometrically, the value $f'(x_0)$ is the **slope** $m$ of the tangent line to the graph $y = f(x)$ at the point $(x_0, f(x_0))$:

1. **At $x = 0$ (point $(0, f(0)) = (0, -4)$):**
   Because $f'(0) = 7 > 0$, the tangent line at $(0, -4)$ has positive slope $m = 7$. Moving $1$ unit to the right along this tangent line raises its height by $7$ units, meaning the graph of $f$ is **rising steeply from left to right** (locally increasing) as it crosses the $y$-axis.

2. **At $x = 1$ (point $(1, f(1)) = (1, 4)$):**
   Because $f'(1) = 16 > 0$, the tangent line at $(1, 4)$ also slopes upward from left to right, and since $16 > 7$, it is **more than twice as steep** as the tangent line at $x = 0$. The function is increasing even more rapidly near $x = 1$ than near $x = 0$.

---

## Verification and Consistency Checks

### Global Positivity of $f'(x)$ by Completing the Square

Notice that we can rewrite $f'(x) = 15x^4 - 6x^2 + 7$ by completing the square in $x^2$:

$$
\begin{aligned}
f'(x) &= 15\left(x^4 - \frac{2}{5}x^2\right) + 7 \\
      &= 15\left(x^2 - \frac{1}{5}\right)^2 - \frac{3}{5} + 7 \\
      &= 15\left(x^2 - \frac{1}{5}\right)^2 + \frac{32}{5}
\end{aligned}
$$

Since $15\left(x^2 - \frac{1}{5}\right)^2 \ge 0$ for all $x \in \mathbb{R}$, we have $f'(x) \ge \frac{32}{5} = 6.4 > 0$ everywhere—confirming that both $f'(0) = 7$ and $f'(1) = 16$ exceed the global minimum slope $6.4$.

---

## Why This Exercise Matters

- **Derivative as Local Linear Approximation:** Near $x = 0$, the terms $3x^5$ and $-2x^3$ are negligible compared to $7x - 4$, which immediately explains why the tangent line at $x = 0$ is $y = 7x - 4$ with slope $f'(0) = 7$.
- **Sign vs. Magnitude of $f'(x_0)$:** The **sign** of $f'(x_0)$ tells whether the tangent rises ($+$) or falls ($-$), while the **magnitude** $|f'(x_0)|$ measures how steep the graph is ($16 > 7$).
