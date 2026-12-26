# Problem 10: Complete Function Analysis

## Question

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

---

## Solution

### 1. Domain and Symmetry

1. **Domain:** Since $x^2 + 1 \ge 1 > 0$ for every real number $x$, the denominator never vanishes:

$$
D_f = \mathbb{R} = (-\infty, \infty)
$$

   In particular, $f$ is continuous and infinitely differentiable everywhere on $\mathbb{R}$ and has **no vertical asymptotes**.

2. **Symmetry:** Testing $f(-x)$:

$$
f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x)
$$

   Thus $f$ is an **odd function**—its graph is symmetric with respect to the origin $(0, 0)$.

---

### 2. Zeros and Sign of $f(x)$

- **Zeros:** $f(x) = 0 \iff x = 0$, giving the single intercept $(0, 0)$.
- **Sign:** Since $x^2 + 1 > 0$, $f(x) < 0$ on $(-\infty, 0)$ and $f(x) > 0$ on $(0, \infty)$.

---

### 3. Limits at Infinity and Horizontal Asymptotes

Dividing numerator and denominator by $x^2$ for $x \neq 0$:

$$
\lim_{x\to\pm\infty}\frac{x}{x^2 + 1} = \lim_{x\to\pm\infty}\frac{\frac{1}{x}}{1 + \frac{1}{x^2}} = \frac{0}{1 + 0} = 0
$$

- As $x \to +\infty$, $f(x) \to 0^+$ (approaches $0$ from above).
- As $x \to -\infty$, $f(x) \to 0^-$ (approaches $0$ from below).
- **Horizontal asymptote:** $y = 0$ (the $x$-axis) in both directions; no oblique asymptote exists.

---

### 4. First Derivative, Monotonicity, and Extrema

Applying the quotient rule:

$$
\begin{aligned}
f'(x) &= \frac{1 \cdot (x^2 + 1) - x \cdot (2x)}{(x^2 + 1)^2} \\
      &= \frac{1 - x^2}{(x^2 + 1)^2} \\
      &= \frac{(1 - x)(1 + x)}{(x^2 + 1)^2}
\end{aligned}
$$

Because $(x^2 + 1)^2 > 0$ everywhere, $f'(x) = 0 \iff x = -1$ or $x = 1$, and the sign of $f'(x)$ matches the downward quadratic $1 - x^2$:
- **Strictly decreasing** on $(-\infty, -1]$ and on $[1, \infty)$ ($f'(x) < 0$ for $|x| > 1$).
- **Strictly increasing** on $[-1, 1]$ ($f'(x) > 0$ for $-1 < x < 1$).
- **Local and global minimum:** at $x = -1$, $f(-1) = \frac{-1}{1 + 1} = -\frac{1}{2}$ (point $\left(-1, -\frac{1}{2}\right)$).
- **Local and global maximum:** at $x = 1$, $f(1) = \frac{1}{1 + 1} = \frac{1}{2}$ (point $\left(1, \frac{1}{2}\right)$).
- Thus the range of $f$ is $\left[-\frac{1}{2}, \frac{1}{2}\right]$.

---

### 5. Second Derivative, Convexity, and Inflection Points

Differentiating $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2}$ by the quotient and chain rules:

$$
\begin{aligned}
f''(x) &= \frac{(-2x)(x^2 + 1)^2 - (1 - x^2) \cdot 2(x^2 + 1)(2x)}{(x^2 + 1)^4} \\
       &= \frac{2x(x^2 + 1)\left[-(x^2 + 1) - 2(1 - x^2)\right]}{(x^2 + 1)^4} \\
       &= \frac{2x(x^2 - 3)}{(x^2 + 1)^3} \\
       &= \frac{2x\left(x - \sqrt{3}\right)\left(x + \sqrt{3}\right)}{(x^2 + 1)^3}
\end{aligned}
$$

Since $(x^2 + 1)^3 > 0$, $f''(x)$ vanishes and changes sign at **three inflection points**: $x = -\sqrt{3} \approx -1.732$, $x = 0$, and $x = \sqrt{3} \approx 1.732$:
- **Concave** ($f''(x) < 0$, $\cap$): on $\left(-\infty, -\sqrt{3}\right)$ and on $\left(0, \sqrt{3}\right)$.
- **Convex** ($f''(x) > 0$, $\cup$): on $\left(-\sqrt{3}, 0\right)$ and on $\left(\sqrt{3}, \infty\right)$.
- **Inflection point coordinates:** $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0, 0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ (since $f(\pm\sqrt{3}) = \frac{\pm\sqrt{3}}{3 + 1} = \pm\frac{\sqrt{3}}{4} \approx \pm 0.433$).

---

### 6. Combined Summary Table and Graph Sketch

| Interval / Point | $f(x)$ | $f'(x)$ | $f''(x)$ | Geometric Behavior |
| :--- | :--- | :--- | :--- | :--- |
| $(-\infty, -\sqrt{3})$ | $-$ | $-$ | $-$ | Decreasing from $0^-$, concave ($\cap$) |
| $x = -\sqrt{3}$ | $-\frac{\sqrt{3}}{4}$ | $-$ | $0$ | Inflection point $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$ |
| $(-\sqrt{3}, -1)$ | $-$ | $-$ | $+$ | Decreasing, convex ($\cup$) |
| $x = -1$ | $-\frac{1}{2}$ | $0$ | $+$ | **Global & local minimum** $\left(-1, -\frac{1}{2}\right)$ |
| $(-1, 0)$ | $-$ | $+$ | $+$ | Increasing, convex ($\cup$) |
| $x = 0$ | $0$ | $+1$ | $0$ | Zero & inflection point $(0, 0)$, slope $1$ |
| $(0, 1)$ | $+$ | $+$ | $-$ | Increasing, concave ($\cap$) |
| $x = 1$ | $\frac{1}{2}$ | $0$ | $-$ | **Global & local maximum** $\left(1, \frac{1}{2}\right)$ |
| $(1, \sqrt{3})$ | $+$ | $-$ | $-$ | Decreasing, concave ($\cap$) |
| $x = \sqrt{3}$ | $\frac{\sqrt{3}}{4}$ | $-$ | $0$ | Inflection point $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ |
| $(\sqrt{3}, \infty)$ | $+$ | $-$ | $+$ | Decreasing toward $0^+$, convex ($\cup$) |

```text
                                    y
                                    ^
                                    |     (1, 1/2) Global Max
                                    |       v
                               1/2 -+ - - - * . _
                                    |     /       o .     <- IP (sqrt(3), sqrt(3)/4)
                                    |   /             \ . _
                  -sqrt(3)  -1      | /                     ' - - - . _ _
    ------------------+-----+-------o-------+-----+-----------------------> x
      ' ' - - . _                 / |0      1   sqrt(3)
                  ' \           /   |  (0, 0) Zero & IP
                     'o . _   /     |
                      ^    '* - - - +- -1/2
                      |     ^       |
                      |     |       |
     (-sqrt(3), -sqrt(3)/4) (-1, -1/2) Global Min
               IP
```

- Left tail ($x \to -\infty$): approaches the horizontal asymptote $y = 0$ from **below** ($0^-$).
- `o` at $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$: left inflection point ($\cap \to \cup$).
- `*` at $\left(-1, -\frac{1}{2}\right)$ (to the left of the $y$-axis): global and local minimum.
- `o` at $(0, 0)$ (at the intersection of the axes): unique zero and central inflection point ($\cup \to \cap$) with slope $f'(0) = 1$.
- `*` at $\left(1, \frac{1}{2}\right)$ (to the right of the $y$-axis): global and local maximum.
- `o` at $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$: right inflection point ($\cap \to \cup$).
- Right tail ($x \to +\infty$): approaches the horizontal asymptote $y = 0$ from **above** ($0^+$).

---

## Why This Exercise Matters

- **Every Analytic Piece Interlocks:** Odd symmetry guarantees $f(-1) = -f(1)$ and an inflection at $(0, 0)$, while asymptotic flattening toward $y = 0$ forces the outer inflection points at $x = \pm\sqrt{3}$ beyond the extrema $x = \pm 1$.
