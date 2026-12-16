# Problem 9: Definite Integral and Geometric Area

## Question

Compute

$$
\int_{-1}^{2}x\,dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

---

## Solution

### 1. Computing the Definite Integral $\int_{-1}^{2} x\,dx$

An antiderivative of $f(x) = x$ is $F(x) = \frac{1}{2}x^2$. By the Fundamental Theorem of Calculus:

$$
\begin{aligned}
\int_{-1}^{2} x\,dx &= \left[\frac{x^2}{2}\right]_{-1}^{2} \\
                    &= \frac{2^2}{2} - \frac{(-1)^2}{2} \\
                    &= 2 - \frac{1}{2} \\
                    &= \frac{3}{2}
\end{aligned}
$$

---

### 2. Separately Computing the Geometric Areas Below and Above the $x$-Axis

The line $y = x$ crosses the $x$-axis at $x = 0$, splitting the interval $[-1, 2]$ into two subintervals where $f(x)$ has opposite signs:

```text
               y
               ^
             2 +           * (2,2)
               |         / |
               |       /   |  Area above x-axis: A_above = 2
               |     /  +  |
         -1    |   /       |
        --+----+--*--------+----> x
          | - / 0          2
    (-1,-1)* /
               |  Area below x-axis: A_below = 1/2
```

#### 1. Region Below the $x$-Axis: $x \in [-1, 0]$ (where $x \le 0$)

This region is a right triangle with horizontal base $1$ (from $-1$ to $0$) and vertical height $1$ (from $0$ down to $-1$). Its positive geometric area is:

$$
A_{\mathrm{below}} = \frac{1}{2} \cdot (\mathrm{base}) \cdot (\mathrm{height}) = \frac{1}{2}(1)(1) = \frac{1}{2}
$$

*(Equivalently, via calculus: $A_{\mathrm{below}} = \int_{-1}^{0} |x|\,dx = \int_{-1}^{0}(-x)\,dx = \left[-\frac{x^2}{2}\right]_{-1}^{0} = 0 - \left(-\frac{1}{2}\right) = \frac{1}{2}$.)*

#### 2. Region Above the $x$-Axis: $x \in [0, 2]$ (where $x \ge 0$)

This region is a right triangle with horizontal base $2$ (from $0$ to $2$) and vertical height $2$ (from $0$ up to $2$). Its geometric area is:

$$
A_{\mathrm{above}} = \frac{1}{2} \cdot (\mathrm{base}) \cdot (\mathrm{height}) = \frac{1}{2}(2)(2) = 2
$$

*(Equivalently, via calculus: $A_{\mathrm{above}} = \int_{0}^{2} x\,dx = \left[\frac{x^2}{2}\right]_{0}^{2} = 2 - 0 = 2$.)*

---

### 3. Difference Between the Definite Integral and Total Geometric Area

Comparing the combinations of $A_{\mathrm{above}} = 2$ and $A_{\mathrm{below}} = \frac{1}{2}$:

1. **Definite Integral = Signed (Net) Area:**

$$
\int_{-1}^{2} f(x)\,dx = A_{\mathrm{above}} - A_{\mathrm{below}} = 2 - \frac{1}{2} = \frac{3}{2} = 1.5
$$

   In a definite integral $\int_{a}^{b} f(x)\,dx$, Riemann-sum terms $f(x_i)\,\Delta x$ retain the **algebraic sign** of $f(x_i)$: regions where $f(x) > 0$ contribute positively, while regions where $f(x) < 0$ contribute **negatively** and partially cancel positive contributions.

2. **Total Geometric Area = Unsigned Area ($\int_{a}^{b} |f(x)|\,dx$):**

$$
A_{\mathrm{total}} = \int_{-1}^{2} |f(x)|\,dx = A_{\mathrm{above}} + A_{\mathrm{below}} = 2 + \frac{1}{2} = \frac{5}{2} = 2.5
$$

   Geometric area measures how much two-dimensional surface is enclosed between the curve and the $x$-axis, so every piece contributes a non-negative amount regardless of whether it sits above or below the $x$-axis.

---

## Why This Exercise Matters

- **Always Check for Sign Changes Before Computing Geometric Area:** Whenever a problem asks for the **area** bounded by $y = f(x)$ and the $x$-axis on $[a, b]$, you must first find the zeros of $f$ in $(a, b)$ and integrate $|f(x)|$ separately on positive and negative subintervals rather than blindly computing $F(b) - F(a)$.
