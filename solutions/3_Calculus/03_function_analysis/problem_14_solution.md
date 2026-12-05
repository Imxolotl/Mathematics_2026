# Problem 14: Reconstructing Information from the Derivative

## Question

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

---

## Solution

### 1. Monotonicity and Locations of Extrema Directly from $f'(x) = (x - 1)(x + 2)$

Even without an explicit formula for $f(x)$, the factored derivative $f'(x) = (x - 1)(x + 2)$ gives complete information about slopes and turning points on $\mathbb{R}$:

1. **Critical points ($f'(x) = 0$):**

$$
(x - 1)(x + 2) = 0 \iff x = -2 \quad \mathrm{or} \quad x = 1
$$

2. **Sign chart of $f'(x)$ and monotonicity:**

| Interval / Point | Sign of $x - 1$ | Sign of $x + 2$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| $(-\infty, -2)$ | $-$ | $-$ | $+$ | Strictly increasing |
| $x = -2$ | $-$ | $0$ | $0$ | **Local maximum** at $x = -2$ |
| $(-2, 1)$ | $-$ | $+$ | $-$ | Strictly decreasing |
| $x = 1$ | $0$ | $+$ | $0$ | **Local minimum** at $x = 1$ |
| $(1, \infty)$ | $+$ | $+$ | $+$ | Strictly increasing |

*(In addition, $f''(x) = (x^2 + x - 2)' = 2x + 1 = 0$ at $x = -\frac{1}{2}$, so $f$ is concave on $\left(-\infty, -\frac{1}{2}\right)$, convex on $\left(-\frac{1}{2}, \infty\right)$, and has its inflection point halfway between $-2$ and $1$ at $x = -\frac{1}{2}$.)*

---

### 2. Qualitative Sketch of a Possible Function $f(x)$

Note that knowing $f'(x)$ determines $f(x)$ **up to an arbitrary vertical shift $+C$** (since $(f(x) + C)' = f'(x)$). Thus any qualitative sketch has a local maximum above $x = -2$, falls through an inflection point at $x = -0.5$ to a local minimum above/below $x = 1$, and rises to $+\infty$:

```text
                  y (vertical level shifted by arbitrary constant C)
                  ^
        * (-2, f(-2)) Local Max               /
      / :   \                                /
     /  :    \                              /
    /   :     o (-0.5, f(-0.5))            /
   /    :      \        |                 /
  ------+-------+-------+-------+--------+-----> x
       -2     -0.5      0       1
                        |    ' -*- ' (1, f(1)) Local Min
```

---

### 3. Verifying $g'(x) = (x - 1)(x + 2)$ and Comparing with the Qualitative Sketch

#### Step 1: Differentiate $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$

Applying the power rule term by term and factoring the resulting quadratic:

$$
\begin{aligned}
g'(x) &= \frac{1}{3}\left(3x^2\right) + \frac{1}{2}(2x) - 2(1) \\
      &= x^2 + x - 2 \\
      &= (x - 1)(x + 2)
\end{aligned}
$$

This confirms $g'(x) = (x - 1)(x + 2)$.

#### Step 2: Compute Key Points of $g(x)$

- **Anchor point at $x = 0$:** $g(0) = 0$ (fixes the vertical shift constant to $C = 0$, so the graph passes through the origin $(0, 0)$ with slope $g'(0) = -2$).
- **Local maximum at $x = -2$:**

$$
g(-2) = \frac{(-2)^3}{3} + \frac{(-2)^2}{2} - 2(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3} \approx 3.333
$$

- **Local minimum at $x = 1$:**

$$
g(1) = \frac{1^3}{3} + \frac{1^2}{2} - 2(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6} \approx -1.167
$$

- **Inflection point at $x = -\frac{1}{2}$:**

$$
g\left(-\frac{1}{2}\right) = -\frac{1}{24} + \frac{1}{8} + 1 = \frac{13}{12} \approx 1.083
$$

#### Comparison Between $g(x)$ and the Qualitative Sketch

1. **What Matches Identically (Fixed by $f'$):**
   - Increasing/decreasing intervals $(-\infty, -2]$, $[-2, 1]$, and $[1, \infty)$.
   - Exact $x$-coordinates of the local maximum ($x = -2$), inflection point ($x = -0.5$), and local minimum ($x = 1$).
   - Even the **vertical drop** from the local maximum to the local minimum, $g(-2) - g(1) = \frac{10}{3} - \left(-\frac{7}{6}\right) = \frac{27}{6} = \frac{9}{2} = 4.5$, is identical for *every* function $f(x) = g(x) + C$ sharing this derivative!
2. **What $g(x)$ Adds Beyond $f'(x)$ Alone:**
   - Having the explicit formula $g(x)$ fixes the vertical constant $C = g(0) = 0$, pinning down the exact $y$-heights ($\frac{10}{3} > 0$ at $x = -2$ and $-\frac{7}{6} < 0$ at $x = 1$) and the $x$-intercepts ($x = 0$ and $x = \frac{-3 \pm \sqrt{105}}{4}$).

---

## Why This Exercise Matters

- **Preview of Antiderivatives and $+C$:** Reconstructing $f$ from $f'$ demonstrates visually why every derivative determines a whole vertical family of parallel curves $g(x) + C$ sharing identical slopes, monotonicity, and curvature.
