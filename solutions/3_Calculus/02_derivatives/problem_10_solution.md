# Problem 10: The Tangent Line as an Application of the Derivative

## Question

For

$$
f(x)=x^2-3x+1
$$

find the equation of the tangent line at the point with $x=2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

---

## Solution

### 1. Finding the Point of Tangency $(x_0, y_0)$

Evaluate the function $f(x) = x^2 - 3x + 1$ at $x_0 = 2$:

$$
\begin{aligned}
y_0 = f(2) &= 2^2 - 3(2) + 1 \\
           &= 4 - 6 + 1 \\
           &= -1
\end{aligned}
$$

Thus, the **point of tangency** on the parabola is:

$$
P_0 = (2, -1)
$$

---

### 2. Computing the Derivative and the Slope $f'(2)$

Differentiate $f(x) = x^2 - 3x + 1$ using the power, constant-multiple, and sum rules:

$$
f'(x) = 2x - 3
$$

Evaluating $f'(x)$ at $x_0 = 2$ gives the slope $m$ of the tangent line:

$$
\begin{aligned}
m = f'(2) &= 2(2) - 3 \\
          &= 4 - 3 \\
          &= 1
\end{aligned}
$$

---

### 3. Writing the Equation of the Tangent Line

The point-slope equation of the tangent line to $y = f(x)$ at $(x_0, f(x_0))$ is:

$$
y - f(x_0) = f'(x_0)(x - x_0)
$$

Substituting $x_0 = 2$, $f(2) = -1$, and $f'(2) = 1$:

$$
y - (-1) = 1(x - 2)
$$

Simplifying to slope-intercept form:

$$
\begin{aligned}
y + 1 &= x - 2 \\
y &= x - 3
\end{aligned}
$$

Thus, the equation of the tangent line is:

$$
y = x - 3
$$

---

### 4. Verifying That the Point of Tangency Lies on the Tangent Line

Substitute the coordinates of $P_0 = (2, -1)$ into the tangent line equation $y = x - 3$:
- Left-hand side: $y = -1$
- Right-hand side: $x - 3 = 2 - 3 = -1$

Since $-1 = -1$, the point $(2, -1)$ lies on the line $y = x - 3$.

---

## Verification and Consistency Checks

### Algebraic Double-Root Tangency Check

For a parabola $y = f(x)$ and a non-vertical line $y = L(x)$, the line is **tangent** to the parabola at $x = 2$ if and only if the difference $f(x) - L(x)$ has a double root at $x = 2$ (touching without crossing). Computing the difference between $f(x) = x^2 - 3x + 1$ and $L(x) = x - 3$:

$$
\begin{aligned}
f(x) - L(x) &= (x^2 - 3x + 1) - (x - 3) \\
            &= x^2 - 4x + 4 \\
            &= (x - 2)^2
\end{aligned}
$$

Because $(x - 2)^2 = 0$ solely at $x = 2$ (with multiplicity $2$) and $(x - 2)^2 > 0$ for all $x \neq 2$, the line $y = x - 3$ touches the parabola at the single point $(2, -1)$ and lies strictly below the upward-opening parabola everywhere else—providing an independent algebraic proof of tangency.

---

## Why This Exercise Matters

- **Three-Ingredient Recipe for Any Tangent Line:** Finding a tangent line at $x = x_0$ always consists of three clean steps: (1) height $y_0 = f(x_0)$, (2) slope $m = f'(x_0)$, and (3) point-slope assembly $y = y_0 + m(x - x_0)$.
