# Problem 2: A Parabola from the Perspective of the Derivative

## Question

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

---

## Solution

### 1. Method 1: Finding the Minimum Using the Derivative

The quadratic function $f(x) = x^2 - 4x + 1$ is defined and differentiable for all $x \in \mathbb{R}$. Compute its first derivative:

$$
f'(x) = 2x - 4 = 2(x - 2)
$$

Set $f'(x) = 0$ to find the critical point:

$$
2(x - 2) = 0 \iff x = 2
$$

Check the sign of $f'(x)$ on both sides of $x = 2$:
- For $x < 2$: $f'(x) = 2(x - 2) < 0$, so $f$ is **strictly decreasing** on $(-\infty, 2]$.
- For $x > 2$: $f'(x) = 2(x - 2) > 0$, so $f$ is **strictly increasing** on $[2, \infty)$.

Because $f$ decreases everywhere to the left of $2$ and increases everywhere to the right of $2$, $f$ attains its **strict global (and local) minimum** at $x = 2$, with minimum value:

$$
\begin{aligned}
f(2) &= 2^2 - 4(2) + 1 \\
     &= 4 - 8 + 1 \\
     &= -3
\end{aligned}
$$

Thus the minimum point is $(2, -3)$.

---

### 2. Method 2: Vertex Form by Completing the Square

Grouping $x^2 - 4x$ and completing the square by adding and subtracting $\left(\frac{-4}{2}\right)^2 = 4$:

$$
\begin{aligned}
f(x) &= (x^2 - 4x + 4) - 4 + 1 \\
     &= (x - 2)^2 - 3
\end{aligned}
$$

Because $(x - 2)^2 \ge 0$ for every real number $x$, we immediately obtain the global lower bound:

$$
f(x) = (x - 2)^2 - 3 \ge 0 - 3 = -3
$$

with equality $(x - 2)^2 = 0$ **if and only if** $x = 2$. Thus the vertex of the upward-opening parabola is $(2, -3)$, giving the exact same minimum value $-3$ at $x = 2$.

---

### 3. Why Both Approaches Lead to the Exact Same Point

Consider any upward-opening quadratic written in general vertex form $f(x) = a(x - h)^2 + k$ with $a > 0$:

1. **Algebraic Identity Between Completing the Square and Differentiating:**
   Differentiating $f(x) = a(x - h)^2 + k$ by the chain rule gives:

$$
f'(x) = 2a(x - h)
$$

   The constant vertical shift $+k$ disappears upon differentiation, and $f'(x) = 0$ holds **if and only if $x = h$**—the exact value where the non-negative square $(x - h)^2$ equals zero!

2. **Geometric Equivalence (Axis of Symmetry vs. Horizontal Tangent):**
   - Completing the square locates the **axis of symmetry** $x = h$, about which the parabola takes equal heights $f(h - \delta) = f(h + \delta) = k + a\delta^2 \ge k$.
   - Calculus locates the unique point where the **tangent line is horizontal** ($f'(x) = 0$). Because a smooth symmetric U-shaped curve must turn horizontally right at its bottom-most point of symmetry, both perspectives inevitably single out the vertex $(2, -3)$.

---

## Verification and Consistency Checks

### General Vertex Formula Check

For $f(x) = ax^2 + bx + c$ ($a \neq 0$), solving $f'(x) = 2ax + b = 0$ gives $x = -\frac{b}{2a}$, which is the classic vertex formula! With $a = 1, b = -4$, $-\frac{-4}{2(1)} = 2$, confirming $(2, -3)$.

---

## Why This Exercise Matters

- **Bridging Algebra to General Optimization:** Completing the square works only for quadratic polynomials, whereas setting $f'(x) = 0$ and checking the sign change of $f'(x)$ generalizes immediately to cubics, rationals, exponentials, and logarithms where no "vertex form" exists.
