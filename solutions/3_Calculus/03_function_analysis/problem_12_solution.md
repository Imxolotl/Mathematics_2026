# Problem 12: A Function with an Absolute Value

## Question

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

---

## Solution

### 1. Step 1: Analyzing and Sketching the Inner Parabola $p(x) = x^2 - 4$

Consider first the quadratic function inside the absolute value:

$$
p(x) = x^2 - 4 = (x - 2)(x + 2)
$$

- **Shape:** Upward-opening parabola symmetric across the $y$-axis, with vertex at $(0, -4)$.
- **Zeros ($x$-intercepts):** $x = -2$ and $x = 2$.
- **Sign:**
  - $p(x) \ge 0$ for $x \in (-\infty, -2] \cup [2, \infty)$.
  - $p(x) < 0$ for $x \in (-2, 2)$ (dipping down to $-4$ at $x = 0$).

```text
          y = x^2 - 4
               ^
       \       |       /
        \      |      /
  (-2,0) *-----+-----* (2,0) ---> x
          \    |    /
           \   |   /
            ' -*- ' (0,-4)
```

---

### 2. Step 2: Effect of the Absolute Value and Piecewise Formula

By definition of the absolute value ($|u| = u$ when $u \ge 0$, and $|u| = -u$ when $u < 0$):

$$
f(x) = |x^2 - 4| =
\begin{cases}
x^2 - 4, & x \le -2\ \mathrm{or}\ x \ge 2, \\
4 - x^2, & -2 < x < 2.
\end{cases}
$$

#### Geometric Effect on the Graph

1. **Where $x^2 - 4 \ge 0$ ($x \le -2$ and $x \ge 2$):** The graph is already on or above the $x$-axis, so $|x^2 - 4|$ leaves both outer parabolic arms **completely unchanged**.
2. **Where $x^2 - 4 < 0$ ($-2 < x < 2$):** Taking the absolute value negates the negative $y$-values, **reflecting (folding) the bottom U-shaped arc upward across the $x$-axis** into a downward-opening parabolic arch $y = 4 - x^2$ with peak $(0, 4)$!

```text
          y = |x^2 - 4|
               ^
       \       * (0,4) Local Max
        \   . ' ' .   /
         \ /   |   \ /
  (-2,0)  *----+----*  (2,0) ---> x
          ^         ^
    Sharp corners (non-differentiable global minima, y = 0)
```

---

### 3. Monotonicity, Extrema, and Non-Differentiable Points

Differentiating the smooth open pieces:
- On $(-\infty, -2)$: $f'(x) = 2x < -4 < 0$ (strictly decreasing).
- On $(-2, 0)$: $f'(x) = -2x > 0$ (strictly increasing).
- At $x = 0$: $f'(0) = 0$, giving a smooth **local maximum** $f(0) = 4$ at $(0, 4)$.
- On $(0, 2)$: $f'(x) = -2x < 0$ (strictly decreasing).
- On $(2, \infty)$: $f'(x) = 2x > 4 > 0$ (strictly increasing).

#### Points Where the Derivative Does Not Exist: $x = -2$ and $x = 2$

Checking the one-sided derivatives at the two folding points $x = -2$ and $x = 2$:
1. **At $x = 2$:**

$$
f'_-(2) = \lim_{x\to 2^-}(-2x) = -4, \qquad f'_+(2) = \lim_{x\to 2^+}(2x) = +4
$$

   Since $-4 \neq +4$, **$f'(2)$ does not exist**.
2. **At $x = -2$:**

$$
f'_-(-2) = \lim_{x\to -2^-}(2x) = -4, \qquad f'_+(-2) = \lim_{x\to -2^+}(-2x) = +4
$$

   Since $-4 \neq +4$, **$f'(-2)$ does not exist**.

#### Geometric Justification

The inner parabola $y = x^2 - 4$ crosses the $x$-axis at $x = -2$ and $x = 2$ **at a non-zero angle** (slopes $-4$ and $+4$, respectively, not horizontally). When the negative portion is folded upward across the $x$-axis like a crease in paper, the incoming slope $-4$ suddenly flips sign to $+4$ right at the $x$-axis! Because the left-hand tangent line (slope $-4$) and the right-hand tangent line (slope $+4$) meet at an angle instead of lining up, the graph has **sharp V-shaped corners** at $(-2, 0)$ and $(2, 0)$, so no single tangent line exists at either point.

*(Notice also that $(-2, 0)$ and $(2, 0)$ are the **global minima** of $f$, achieved precisely at the points where $f'$ does not exist!)*

---

## Verification and Consistency Checks

### Contrast with a Tangential Zero (e.g., $|x^2|$ vs. $|x^2 - 4|$)

Why does $|x^2 - 4|$ fail to be differentiable at $x = \pm 2$, whereas $|x^2| = x^2$ *is* differentiable at $x = 0$? Because at a root $x_0$ of $g(x)$, $|g(x)|$ flips the slope from $g'(x_0)$ to $-g'(x_0)$, which agree ($g'(x_0) = -g'(x_0)$) **if and only if $g'(x_0) = 0$**. Here $p'(\pm 2) = \pm 4 \neq 0$, guaranteeing sharp corners at both roots.

---

## Why This Exercise Matters

- **Why Critical Points Include Points Where $f'$ Does Not Exist:** Searching only $f'(x) = 0$ finds $x = 0$ (local max $4$) and completely misses the global minima at $x = -2$ and $x = 2$ where $f'$ is undefined!
