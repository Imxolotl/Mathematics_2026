# Problem 4: Area Between Curves

## Question

Find the area of the region bounded by the graphs

$$
y=x
$$

and

$$
y=x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

---

## Solution

### 1. Finding the Intersection Points

A point $(x, y)$ lies on both graphs $y = x$ and $y = x^2$ if and only if its $x$-coordinate satisfies:

$$
x^2 = x
$$

Moving $x$ to the left-hand side and factoring (never divide by $x$, which would lose the root $x = 0$!):

$$
\begin{aligned}
x^2 - x &= 0 \\
x(x - 1) &= 0
\end{aligned}
$$

Thus $x = 0$ or $x = 1$, giving the two intersection points $(0, 0)$ and $(1, 1)$. Consequently, the bounded region lies over the closed horizontal interval $[0, 1]$.

---

### 2. Justifying Which Function Is Greater on $[0, 1]$

Consider the difference between the line $f(x) = x$ and the parabola $g(x) = x^2$ on the open interval $(0, 1)$:

$$
f(x) - g(x) = x - x^2 = x(1 - x)
$$

For every $x \in (0, 1)$:
- the first factor satisfies $x > 0$, and
- the second factor satisfies $1 - x > 0$ (since $x < 1$).

Multiplying two positive numbers gives $x(1 - x) > 0$, which proves:

$$
x > x^2 \qquad \mathrm{for\ all}\ x \in (0, 1)
$$

*(For example, at the midpoint $x = \frac{1}{2}$, the line has height $\frac{1}{2} = 0.5$ while the parabola has height $\left(\frac{1}{2}\right)^2 = \frac{1}{4} = 0.25 < 0.5$.)* Therefore, **$y = x$ is the upper boundary** and **$y = x^2$ is the lower boundary** throughout $[0, 1]$.

```text
          y
          ^
        1 +           * (1,1)
          |         / /
      1/2 +       *  /  <- Upper curve: y = x
          |     / : /
      1/4 +   /   */    <- Lower curve: y = x^2
          | /   . '
        --*---'-------+----> x
          0  1/2      1
```

---

### 3. Computing the Area Between the Curves

For two continuous functions satisfying $f(x) \ge g(x)$ on $[a, b]$, the area of the region between them is $\int_{a}^{b}\left(f(x) - g(x)\right)\,dx$. With $a = 0$, $b = 1$, $f(x) = x$, and $g(x) = x^2$:

$$
\begin{aligned}
A &= \int_{0}^{1}\left(x - x^2\right)\,dx \\
  &= \left[\frac{x^2}{2} - \frac{x^3}{3}\right]_{0}^{1} \\
  &= \left(\frac{1^2}{2} - \frac{1^3}{3}\right) - (0 - 0) \\
  &= \frac{3}{6} - \frac{2}{6} \\
  &= \frac{1}{6}
\end{aligned}
$$

Thus, the area of the enclosed region is **$\frac{1}{6}$**.

---

## Verification and Consistency Checks

### Geometric Sanity Bound

The enclosed sliver sits entirely inside the right triangle under $y = x$ on $[0, 1]$, whose area is $\frac{1}{2}(1)(1) = \frac{1}{2}$. Specifically, the area under the parabola $y = x^2$ on $[0, 1]$ is $\int_0^1 x^2\,dx = \frac{1}{3}$, and subtracting that lower region from the triangle gives $\frac{1}{2} - \frac{1}{3} = \frac{1}{6} > 0$, confirming both positivity and exact geometric consistency.

---

## Why This Exercise Matters

- **Order Matters in $\int (y_{\mathrm{top}} - y_{\mathrm{bottom}})\,dx$:** Had we subtracted in the wrong order ($x^2 - x$), we would have obtained $-\frac{1}{6} < 0$. Checking $x(1 - x) > 0$ on $(0, 1)$ first ensures the integrand represents positive vertical slice lengths everywhere.
