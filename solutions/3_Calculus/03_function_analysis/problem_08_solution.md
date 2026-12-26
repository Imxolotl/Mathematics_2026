# Problem 8: The Second Derivative

## Question

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

---

## Solution

### 1. Domain, Symmetry, and Intercepts

The quartic polynomial $f(x) = x^4 - 4x^2 = x^2(x^2 - 4) = x^2(x - 2)(x + 2)$ has domain $D_f = \mathbb{R}$, is an **even function** ($f(-x) = f(x)$, symmetric across the $y$-axis), and crosses or touches the $x$-axis at $x = -2$, $x = 0$ (double root), and $x = 2$.

---

### 2. First Derivative and Local Extrema

Differentiating $f(x) = x^4 - 4x^2$ and factoring completely:

$$
\begin{aligned}
f'(x) &= 4x^3 - 8x \\
      &= 4x(x^2 - 2) \\
      &= 4x\left(x - \sqrt{2}\right)\left(x + \sqrt{2}\right)
\end{aligned}
$$

The critical points ($f'(x) = 0$) are $x = -\sqrt{2} \approx -1.414$, $x = 0$, and $x = \sqrt{2} \approx 1.414$. Because $f'(x)$ is a cubic with positive leading coefficient $4$ and three simple roots, its sign alternates across the roots ($-\ ,\ +\ ,\ -\ ,\ +$):
- On $(-\infty, -\sqrt{2})$: $f'(x) < 0$ (decreasing)
- On $(-\sqrt{2}, 0)$: $f'(x) > 0$ (increasing)
- On $(0, \sqrt{2})$: $f'(x) < 0$ (decreasing)
- On $(\sqrt{2}, \infty)$: $f'(x) > 0$ (increasing)

Evaluating $f$ at the three critical points gives all **local extrema**:
- **Local (and global) minima** at $x = -\sqrt{2}$ and $x = \sqrt{2}$:

$$
f\left(\pm\sqrt{2}\right) = \left(\pm\sqrt{2}\right)^4 - 4\left(\pm\sqrt{2}\right)^2 = 4 - 8 = -4 \implies \left(-\sqrt{2}, -4\right)\ \mathrm{and}\ \left(\sqrt{2}, -4\right)
$$

- **Local maximum** at $x = 0$:

$$
f(0) = 0^4 - 4(0)^2 = 0 \implies (0, 0)
$$

---

### 3. Second Derivative, Convexity/Concavity, and Inflection Points

Differentiating $f'(x) = 4x^3 - 8x$ gives the second derivative:

$$
\begin{aligned}
f''(x) &= 12x^2 - 8 \\
       &= 4(3x^2 - 2) \\
       &= 12\left(x - \frac{\sqrt{6}}{3}\right)\left(x + \frac{\sqrt{6}}{3}\right)
\end{aligned}
$$

where $\sqrt{\frac{2}{3}} = \frac{\sqrt{6}}{3} \approx 0.8165$. Setting $f''(x) = 0$ gives $x = -\frac{\sqrt{6}}{3}$ and $x = \frac{\sqrt{6}}{3}$.

#### Sign Chart for $f''(x)$ (Curvature)

| Interval / Point | Sign of $f''(x) = 4(3x^2 - 2)$ | Curvature of $f$ |
| :--- | :--- | :--- |
| $\left(-\infty,\ -\frac{\sqrt{6}}{3}\right)$ | $+$ | **Convex** (concave up, $\cup$) |
| $x = -\frac{\sqrt{6}}{3}$ | $0$ (sign changes $+ \to -$) | **Inflection point:** $\left(-\frac{\sqrt{6}}{3},\ -\frac{20}{9}\right)$ |
| $\left(-\frac{\sqrt{6}}{3},\ \frac{\sqrt{6}}{3}\right)$ | $-$ | **Concave** (concave down, $\cap$) |
| $x = \frac{\sqrt{6}}{3}$ | $0$ (sign changes $- \to +$) | **Inflection point:** $\left(\frac{\sqrt{6}}{3},\ -\frac{20}{9}\right)$ |
| $\left(\frac{\sqrt{6}}{3},\ \infty\right)$ | $+$ | **Convex** (concave up, $\cup$) |

Computing the $y$-coordinate at both inflection points ($x^2 = \frac{2}{3}$):

$$
f\left(\pm\frac{\sqrt{6}}{3}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9} \approx -2.222
$$

---

### 4. Sketch of the Graph Marking All Identified Features

```text
                                  y
                                  ^
           \                      |                      /
            \               (0,0) |                     /
      (-2,0) \          Local Max |                    / (2,0)
    ----------*-------------------*-------------------*----------> x
               \              . - | - .              /
                \           /     |     \           /
   IP1:          \  IP1-> o       +       o <-IP2  /          IP2:
   (-sqrt(6)/3,   \     /         | -20/9   \     /    (sqrt(6)/3,
      -20/9)       \   /          |          \   /        -20/9)
                    \ /           |           \ /
                     * - - - - - -+- - - - - - *
                     ^           -4            ^
               (-sqrt(2), -4)            (sqrt(2), -4)
              Local & Global Min        Local & Global Min
```

- `*` at $(-2, 0)$ and $(2, 0)$: outer $x$-intercepts.
- `*` at $(0, 0)$ (at the intersection of the $x$- and $y$-axes): central local maximum (concave-down arch).
- `o` at $\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ and $\left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$: inflection points lying strictly **between** the central maximum $(0, 0)$ and the respective minima $(\pm\sqrt{2}, -4)$, where curvature switches between $\cup$ and $\cap$.
- `*` at $\left(-\sqrt{2}, -4\right)$ and $\left(\sqrt{2}, -4\right)$: two distinct symmetric local and global minima forming the W-shaped graph's two bottom valleys at height $y = -4$.

---

## Verification and Consistency Checks

### Second-Derivative Check of the Local Extrema

- $f''(0) = -8 < 0 \implies$ concave at $x = 0$, confirming $(0, 0)$ is a **local maximum**.
- $f''\left(\pm\sqrt{2}\right) = 12(2) - 8 = +16 > 0 \implies$ convex at $x = \pm\sqrt{2}$, confirming $(\pm\sqrt{2}, -4)$ are **local minima**.
- Notice $0 < \frac{\sqrt{6}}{3} \approx 0.82 < \sqrt{2} \approx 1.41 < 2$, so each inflection point sits naturally between the central maximum $(0, 0)$ and the outer minimum $(\pm\sqrt{2}, -4)$.

---

## Why This Exercise Matters

- **First vs. Second Derivative Roles:** While $f'$ determines whether the graph goes up or down (extrema at $f' = 0$), $f''$ determines whether the tangent slope is increasing ($\cup$, convex) or decreasing ($\cap$, concave), pinpointing inflection points where $f''$ changes sign.
