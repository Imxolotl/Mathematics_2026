# Problem 6: Product Rule and Trigonometry

## Question

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

---

## Solution

### 1. Computing and Simplifying the Derivative

By the sum rule, we differentiate the two terms $x\sin x$ and $\cos x$ separately:

1. **First term $x\sin x$ (Product Rule):**
   Using $(u v)' = u' v + u v'$ with $u(x) = x$ ($u'(x) = 1$) and $v(x) = \sin x$ ($v'(x) = \cos x$):

$$
\begin{aligned}
(x\sin x)' &= (x)'\sin x + x(\sin x)' \\
           &= 1 \cdot \sin x + x\cos x \\
           &= \sin x + x\cos x
\end{aligned}
$$

2. **Second term $\cos x$ (Trigonometric Rule):**

$$
(\cos x)' = -\sin x
$$

3. **Combining and Simplifying:**
   Adding the two derivatives cancels $\sin x$ and $-\sin x$ identically:

$$
\begin{aligned}
f'(x) &= (\sin x + x\cos x) + (-\sin x) \\
      &= x\cos x
\end{aligned}
$$

---

### 2. Computing $f'(0)$ and Interpreting the Tangent Line Direction

#### Value of $f'(0)$

Substituting $x = 0$ into $f'(x) = x\cos x$:

$$
f'(0) = 0 \cdot \cos 0 = 0 \cdot 1 = 0
$$

#### Geometric Interpretation at $x = 0$

First find the point on the graph at $x = 0$:

$$
f(0) = 0 \cdot \sin 0 + \cos 0 = 0 + 1 = 1
$$

Because the slope of the tangent line at $(0, 1)$ is $f'(0) = 0$, the tangent line is **horizontal** (parallel to the $x$-axis), with equation $y = 1$. At $x = 0$, the graph momentarily stops falling and turns smoothly upward.

---

## Verification and Consistency Checks

### Symmetry and Small-$x$ Expansion Check

1. **Even Symmetry:** Notice that $f(-x) = (-x)\sin(-x) + \cos(-x) = (-x)(-\sin x) + \cos x = x\sin x + \cos x = f(x)$. Every differentiable even function is symmetric across the $y$-axis and therefore **must** have a horizontal tangent ($f'(0) = 0$) at $x = 0$.
2. **Behavior Near $x = 0$:** Using $\sin x \approx x$ and $\cos x \approx 1 - \frac{1}{2}x^2$ for small $x$:

$$
f(x) \approx x(x) + \left(1 - \frac{1}{2}x^2\right) = 1 + \frac{1}{2}x^2
$$

Differentiating $1 + \frac{1}{2}x^2$ gives $x$, which matches $f'(x) = x\cos x \approx x$ near $x = 0$ and confirms a local minimum at $(0, 1)$ with horizontal tangent $y = 1$.

---

## Why This Exercise Matters

- **Algebraic Simplification After Differentiating:** Applying the product rule to $x\sin x$ temporarily creates $\sin x + x\cos x$, which cancels cleanly against $(\cos x)' = -\sin x$ to reveal the concise derivative $f'(x) = x\cos x$ (an identity that later reappears in reverse when integrating $x\cos x$ by parts!).
