# Problem 14: A Piecewise-Defined Function

## Question

Let

$$
f(x)=
\begin{cases}
x+1, & -1\le x<1, \\
2, & 1\le x\le3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

---

## Solution

### 1. Sketch of the Graph and Choosing Where to Split the Integral

First examine the two pieces of $f(x)$ on $[-1, 3]$:
- On $[-1, 1)$: $f(x) = x + 1$ is a straight line rising from $(-1, 0)$ toward $(1, 2)$.
- On $[1, 3]$: $f(x) = 2$ is a horizontal segment at constant height $2$ from $(1, 2)$ to $(3, 2)$.
- Notice $\lim_{x\to 1^-} (x + 1) = 2 = f(1)$, so the two segments meet continuously at the corner $(1, 2)$.

```text
          y = f(x)
          ^
        2 +         *-----------* (3,2)
          |       / :           |
        1 +     *   :           |
          |   / |   : Rectangle |
          | /Tri|   :  2 x 2    |
    ------*-----+---+-----------+----> x
         -1     0   1           3
```

#### Where to Split the Integral

Because no single algebraic formula describes $f(x)$ across the entire interval $[-1, 3]$, we use the **interval-additivity property** of definite integrals and split at the transition point **$x = 1$**, where the formula changes from $x + 1$ to $2$:

$$
\int_{-1}^{3} f(x)\,dx = \int_{-1}^{1} f(x)\,dx + \int_{1}^{3} f(x)\,dx
$$

*(Note: Changing the value at the single endpoint $x = 1$ of $[-1, 1]$ does not affect a Riemann integral, so $\int_{-1}^{1} f(x)\,dx = \int_{-1}^{1}(x + 1)\,dx$.)*

---

### 2. Computing the Integral Analytically

#### 1. First Subinterval $[-1, 1]$

$$
\begin{aligned}
\int_{-1}^{1}(x + 1)\,dx &= \left[\frac{x^2}{2} + x\right]_{-1}^{1} \\
                         &= \left(\frac{1^2}{2} + 1\right) - \left(\frac{(-1)^2}{2} + (-1)\right) \\
                         &= \frac{3}{2} - \left(-\frac{1}{2}\right) \\
                         &= 2
\end{aligned}
$$

#### 2. Second Subinterval $[1, 3]$

$$
\begin{aligned}
\int_{1}^{3} 2\,dx &= \left[2x\right]_{1}^{3} \\
                   &= 2(3) - 2(1) \\
                   &= 6 - 2 \\
                   &= 4
\end{aligned}
$$

#### 3. Total Definite Integral

Adding the two pieces together:

$$
\int_{-1}^{3} f(x)\,dx = 2 + 4 = 6
$$

---

### 3. Geometric Area Verification

Because $f(x) \ge 0$ everywhere on $[-1, 3]$, $\int_{-1}^{3} f(x)\,dx$ equals the exact geometric area under the graph:

1. **Triangle + Rectangle Decomposition:**
   - Left piece on $[-1, 1]$: right triangle with base $1 - (-1) = 2$ and height $2$, so

$$
A_{\mathrm{triangle}} = \frac{1}{2}(2)(2) = 2
$$

   - Right piece on $[1, 3]$: rectangle with width $3 - 1 = 2$ and height $2$, so

$$
A_{\mathrm{rectangle}} = 2 \cdot 2 = 4
$$

   - Total area: $A = 2 + 4 = 6$.

2. **Single Right-Trapezoid Check:**
   Viewed as one trapezoid with bottom parallel base of length $3 - (-1) = 4$, top parallel base of length $3 - 1 = 2$, and height $2$:

$$
A_{\mathrm{trapezoid}} = \frac{b_1 + b_2}{2} \cdot h = \frac{4 + 2}{2} \cdot 2 = 6
$$

Both geometric decompositions match the analytical calculation $\int_{-1}^{3} f(x)\,dx = 6$.

---

## Why This Exercise Matters

- **Additivity Handles Piecewise Formulas Seamlessly:** Whenever an integrand is defined by cases (including absolute-value, step, or clipped functions), splitting $\int_a^b$ at the boundary points between pieces reduces the problem to standard integrals on each piece.
