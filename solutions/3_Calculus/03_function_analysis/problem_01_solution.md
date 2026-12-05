# Problem 1: A Cubic Polynomial

## Question

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

---

## Solution

### 1. Domain, Derivative, and Critical Points

The cubic polynomial $f(x) = x^3 - 3x^2 + 2$ is defined and differentiable on the entire real line $D_f = \mathbb{R}$. Differentiating term by term and factoring gives:

$$
\begin{aligned}
f'(x) &= 3x^2 - 6x \\
      &= 3x(x - 2)
\end{aligned}
$$

Setting $f'(x) = 0$ determines the critical points:

$$
3x(x - 2) = 0 \iff x = 0 \quad \mathrm{or} \quad x = 2
$$

Evaluating $f$ at both critical points gives their coordinates on the graph:
- At $x = 0$: $f(0) = 0^3 - 3(0)^2 + 2 = 2 \implies (0, 2)$
- At $x = 2$: $f(2) = 2^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2 \implies (2, -2)$

---

### 2. Sign Analysis of $f'(x)$, Monotonicity, and Local Extrema

The critical points $x = 0$ and $x = 2$ divide $\mathbb{R}$ into three open intervals: $(-\infty, 0)$, $(0, 2)$, and $(2, \infty)$. Testing the signs of the factors $3x$ and $(x - 2)$:

| Interval / Point | Sign of $3x$ | Sign of $x - 2$ | Sign of $f'(x) = 3x(x - 2)$ | Behavior of $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| $(-\infty, 0)$ | $-$ | $-$ | $+$ | Strictly increasing |
| $x = 0$ | $0$ | $-$ | $0$ | **Local maximum:** $f(0) = 2$ |
| $(0, 2)$ | $+$ | $-$ | $-$ | Strictly decreasing |
| $x = 2$ | $+$ | $0$ | $0$ | **Local minimum:** $f(2) = -2$ |
| $(2, \infty)$ | $+$ | $+$ | $+$ | Strictly increasing |

#### Summary of Monotonicity and Extrema

- **Strictly increasing** on $(-\infty, 0]$ and on $[2, \infty)$.
- **Strictly decreasing** on $[0, 2]$.
- **Local maximum** at $x = 0$ with value $f(0) = 2$ (since $f'$ changes sign from $+$ to $-$).
- **Local minimum** at $x = 2$ with value $f(2) = -2$ (since $f'$ changes sign from $-$ to $+$).
- *(No global maximum or global minimum exists on $\mathbb{R}$ because $\lim_{x\to -\infty} f(x) = -\infty$ and $\lim_{x\to +\infty} f(x) = +\infty$.)*

---

### 3. Additional Reference Points and Sketch of the Graph

Notice $f(1) = 1 - 3 + 2 = 0$, so factoring $(x - 1)$ out of $x^3 - 3x^2 + 2$ gives $(x - 1)(x^2 - 2x - 2) = 0$, showing three real $x$-intercepts at $x = 1 - \sqrt{3} \approx -0.73$, $x = 1$, and $x = 1 + \sqrt{3} \approx 2.73$.

#### Sketch of $f(x) = x^3 - 3x^2 + 2$

```text
               y
               ^
               | (0,2) Local Max
             2 * - - .                   /
              /|       \                /
             / |        \              /
        ----*--+---------*------------*----> x
      -0.73/ 0 |         1 \      2.73
          /    |            \       /
         /     |             ' * - '
               |            (2,-2) Local Min
```

---

## Verification and Consistency Checks

### Second-Derivative Test at the Critical Points

Computing $f''(x) = 6x - 6 = 6(x - 1)$:
- $f''(0) = -6 < 0 \implies$ concave down at $x = 0$, confirming a **local maximum** at $(0, 2)$.
- $f''(2) = +6 > 0 \implies$ concave up at $x = 2$, confirming a **local minimum** at $(2, -2)$.
- $f''(1) = 0 \implies (1, 0)$ is the inflection point halfway between $(0, 2)$ and $(2, -2)$.

---

## Why This Exercise Matters

- **S-Shaped Cubic Blueprint:** Whenever a cubic $f(x)$ with positive leading coefficient has two distinct critical points, it rises from $-\infty$ to a local maximum, falls to a local minimum, and rises again toward $+\infty$.
