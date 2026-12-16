# Problem 13: An Integral Depending on the Upper Limit

## Question

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

---

## Solution

### 1. Determining an Explicit Formula for $F(x)$

In $F(x) = \int_{0}^{x}(t^2 + 1)\,dt$, $t$ is the dummy variable of integration while $x \in \mathbb{R}$ is the variable upper limit. Finding an antiderivative of $t^2 + 1$ with respect to $t$ (namely $\frac{1}{3}t^3 + t$) and evaluating from $t = 0$ to $t = x$:

$$
\begin{aligned}
F(x) &= \int_{0}^{x}(t^2 + 1)\,dt \\
     &= \left[\frac{t^3}{3} + t\right]_{t=0}^{t=x} \\
     &= \left(\frac{x^3}{3} + x\right) - \left(\frac{0^3}{3} + 0\right) \\
     &= \frac{x^3}{3} + x
\end{aligned}
$$

---

### 2. Computing $F'(x)$ and Comparing with the Integrand

Differentiating $F(x) = \frac{1}{3}x^3 + x$ with respect to $x$:

$$
\begin{aligned}
F'(x) &= \left(\frac{x^3}{3} + x\right)' \\
      &= \frac{1}{3}\left(3x^2\right) + 1 \\
      &= x^2 + 1
\end{aligned}
$$

#### Comparison with the Integrand

The integrand is $f(t) = t^2 + 1$, and our computed derivative is:

$$
F'(x) = x^2 + 1 = f(x)
$$

Differentiating the integral function $F(x) = \int_{0}^{x} f(t)\,dt$ with respect to its upper limit $x$ returns **the original integrand evaluated at $x$**! This is a concrete demonstration of the **First Fundamental Theorem of Calculus**:

$$
\frac{d}{dx}\int_{a}^{x} f(t)\,dt = f(x)
$$

---

### 3. Why the Height of the Curve Equals the Local Rate of Area Growth

For $x \ge 0$, $F(x)$ measures the area accumulated under the positive curve $y = f(t) = t^2 + 1$ from $t = 0$ up to a movable vertical wall at position $t = x$:

```text
          y = t^2 + 1
          ^
          |                  /
     f(x) + - - - - - - - - * .  <- Height at right edge is f(x) = x^2 + 1
          |                 |  |
          |  Accumulated    |  | <- Thin added strip of width dx:
          |   area F(x)     |  |    extra area dF approx f(x) * dx
        1 *                 |  |
          |                 |  |
        --+-----------------+--+----> t
          0                 x x+dx
```

Imagine sliding the right-hand boundary wall slightly rightward from $x$ to $x + h$ (for a very small positive step $h > 0$):
1. **Added Area Strip:** The newly swept-out area is $\Delta F = F(x + h) - F(x)$, a narrow vertical strip sitting over $[x, x + h]$.
2. **Rectangle Approximation:** Because $f$ is continuous, over a tiny width $h$ the top of the curve barely changes height from $f(x)$, so the thin strip is almost a rectangle of **width $h$** and **height $f(x)$**:

$$
\Delta F \approx (\mathrm{height}) \times (\mathrm{width}) = f(x) \cdot h
$$

3. **Dividing by Width $h$ Gives the Height $f(x)$:**
   Dividing the added area $\Delta F$ by the horizontal distance $h$ moved by the wall gives the rate of area increase per unit shift in $x$:

$$
\frac{F(x + h) - F(x)}{h} \approx f(x)
$$

   Where the curve is tall (large $f(x)$), sliding the wall by $h$ sweeps out a tall strip, so area grows rapidly; where the curve is low (small $f(x)$), sliding the wall by the same $h$ sweeps out a short strip, so area grows slowly. As $h \to 0$, the approximation becomes exact: $F'(x) = f(x)$.

---

## Verification and Consistency Checks

### Sanity Check with $x = 2$ (Linking to Problem 10)

At $x = 2$, our formula gives $F(2) = \frac{8}{3} + 2 = \frac{14}{3}$, matching Problem 10 identically, and the instantaneous rate at which area grows as the right endpoint passes $x = 2$ is $F'(2) = 2^2 + 1 = 5$, the exact height of the curve at $x = 2$.

---

## Why This Exercise Matters

- **Heart of Calculus:** The identity $\frac{d}{dx}\int_a^x f(t)\,dt = f(x)$ unites the two halves of calculus—tangent-line slopes (derivatives) and area accumulation (integrals)—showing they are exact inverse operations.
