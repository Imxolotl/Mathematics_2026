# Problem 6: Average Value of a Function

## Question

Compute the average value of the function

$$
f(x)=x^2
$$

on the interval $[0,3]$.

Find a point $c\in[0,3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

---

## Solution

### 1. Computing the Average Value of $f(x) = x^2$ on $[0, 3]$

The **average value** $f_{\mathrm{avg}}$ of a continuous function $f$ on a closed interval $[a, b]$ is defined by dividing the definite integral over $[a, b]$ by the interval length $b - a$:

$$
f_{\mathrm{avg}} = \frac{1}{b - a}\int_{a}^{b} f(x)\,dx
$$

With $a = 0$, $b = 3$ ($b - a = 3$), and $f(x) = x^2$:

$$
\begin{aligned}
f_{\mathrm{avg}} &= \frac{1}{3 - 0}\int_{0}^{3} x^2\,dx \\
                 &= \frac{1}{3}\left[\frac{x^3}{3}\right]_{0}^{3} \\
                 &= \frac{1}{3}\left(\frac{3^3}{3} - 0\right) \\
                 &= \frac{1}{3} \cdot 9 \\
                 &= 3
\end{aligned}
$$

Thus, the average value of $f(x) = x^2$ on $[0, 3]$ is **$3$**.

---

### 2. Finding $c \in [0, 3]$ Such That $f(c) = f_{\mathrm{avg}}$

Set $f(c) = 3$:

$$
c^2 = 3 \implies c = \pm\sqrt{3}
$$

Requiring $c \in [0, 3]$ selects the positive root:

$$
c = \sqrt{3} \approx 1.732 \in [0, 3]
$$

*(The existence of at least one such point $c \in [a, b]$ for every continuous function is guaranteed by the **Mean Value Theorem for Integrals**.)*

---

### 3. Geometric Interpretation (Equal-Area Leveling Principle)

Rewriting $f_{\mathrm{avg}} = \frac{1}{b - a}\int_{a}^{b} f(x)\,dx = f(c)$ in product form gives:

$$
\int_{0}^{3} x^2\,dx = f(c) \cdot (3 - 0) = 3 \cdot 3 = 9
$$

```text
          y
          ^
        9 +                     * (3,9)
          |                    /|
          |          Excess   / |
          |          above   /  |
        3 +---------*-------/---+   <- Horizontal average line y = f_avg = 3
          | Deficit :     / :   |      passes through (sqrt(3), 3)
          | below   :   /   :   |
        --*---------+-------+---+----> x
          0       sqrt(3)       3
```

Geometrically:
1. **Equal-Area Rectangle:** The area under the curved parabola $y = x^2$ on $[0, 3]$ (which equals $9$) is **exact equal to the area of the rectangle** of base width $3$ and constant height $f_{\mathrm{avg}} = f(\sqrt{3}) = 3$ ($3 \times 3 = 9$).
2. **Water-Leveling Picture:** If the region under $y = x^2$ inside a container from $x = 0$ to $x = 3$ were made of water and allowed to settle flat, the water surface would level out at height $y = 3$—the excess area above $y = 3$ on $[\sqrt{3}, 3]$ exactly fills the missing area below $y = 3$ on $[0, \sqrt{3}]$!

---

## Verification and Consistency Checks

### Comparison with the Midpoint Linear Average

Notice that the average of the endpoint heights $f(0) = 0$ and $f(3) = 9$ would be $\frac{0 + 9}{2} = 4.5$, whereas the true integral average is $3 < 4.5$. That makes complete geometric sense: because $y = x^2$ is strictly convex ($\cup$), the curve sags below the straight secant line joining $(0, 0)$ and $(3, 9)$, so its average height ($3$) must be strictly less than the straight line's average height ($4.5$), and is reached slightly past the midpoint $1.5$ at $c = \sqrt{3} \approx 1.732$.

---

## Why This Exercise Matters

- **Continuous Generalization of Arithmetic Mean:** Dividing $\int_a^b f(x)\,dx$ by $b - a$ generalizes the average of $N$ numbers $\frac{1}{N}\sum_{i=1}^{N} y_i$ to a continuum of values over $[a, b]$.
