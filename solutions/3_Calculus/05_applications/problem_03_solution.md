# Problem 3: A Box Made from Cardboard

## Question

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

---

## Solution

### 1. Building the Volume Function $V(x)$ from the Geometry

```text
      |<------------- 40 cm ------------->|
    --+-----+-----------------------+-----+--
      | x*x |                       | x*x |   ^
    --+-----+ - - - - - - - - - - - +-----+   |
      |     :                       :     |   |
      |     :    Base of box:       :     | 30 cm
      |     : (40 - 2x) x (30 - 2x) :     |   |
      |     :                       :     |   |
    --+-----+ - - - - - - - - - - - +-----+   |
      | x*x |                       | x*x |   v
    --+-----+-----------------------+-----+--
```

When a square of side length $x\,\mathrm{cm}$ is cut from **each** of the four corners and the four flaps are folded upright at $90^\circ$:
- **Height of the box:** $h = x$
- **Width of the base:** $w = 30 - 2x$ (since $x$ is removed from both ends of the $30\,\mathrm{cm}$ edge)
- **Length of the base:** $l = 40 - 2x$ (since $x$ is removed from both ends of the $40\,\mathrm{cm}$ edge)

Multiplying height, width, and length gives the volume $V(x)$ (in $\mathrm{cm}^3$):

$$
\begin{aligned}
V(x) &= x(30 - 2x)(40 - 2x) \\
     &= x\left(1200 - 140x + 4x^2\right) \\
     &= 4x^3 - 140x^2 + 1200x
\end{aligned}
$$

---

### 2. Determining the Physically Meaningful Domain

For a real three-dimensional open box with positive volume, all three dimensions must be strictly positive:

$$
\begin{cases}
x > 0, \\
30 - 2x > 0 \iff x < 15, \\
40 - 2x > 0 \iff x < 20.
\end{cases}
$$

The shorter side ($30\,\mathrm{cm}$) imposes the tighter upper bound $x < 15$ (cutting $15\,\mathrm{cm}$ from each corner consumes the entire $30\,\mathrm{cm}$ width). Intersecting all three conditions gives the physical domain:

$$
D_V = (0, 15) \quad [\mathrm{cm}]
$$

---

### 3. Differentiating $V(x)$ and Finding the Optimal Cut $x$

Differentiating $V(x) = 4x^3 - 140x^2 + 1200x$ on $(0, 15)$:

$$
\begin{aligned}
V'(x) &= 12x^2 - 280x + 1200 \\
      &= 4\left(3x^2 - 70x + 300\right)
\end{aligned}
$$

Setting $V'(x) = 0$ leads to the quadratic equation $3x^2 - 70x + 300 = 0$. Computing the discriminant:

$$
\Delta = (-70)^2 - 4(3)(300) = 4900 - 3600 = 1300 = 100 \cdot 13 \implies \sqrt{\Delta} = 10\sqrt{13}
$$

Applying the quadratic formula:

$$
x = \frac{70 \pm 10\sqrt{13}}{2 \cdot 3} = \frac{35 \pm 5\sqrt{13}}{3}
$$

Using $\sqrt{13} \approx 3.60555$, we check which root lies inside the physical domain $(0, 15)$:
1. $x_+ = \frac{35 + 5\sqrt{13}}{3} \approx \frac{35 + 18.0278}{3} \approx 17.68\,\mathrm{cm} \notin (0, 15)$ — **rejected** (would make the width $30 - 2x_+ \approx -5.35\,\mathrm{cm}$ negative!).
2. $x_- = \frac{35 - 5\sqrt{13}}{3} \approx \frac{35 - 18.0278}{3} \approx 5.66\,\mathrm{cm} \in (0, 15)$ — **unique feasible critical point**.

---

### 4. Justifying That $x = \frac{35 - 5\sqrt{13}}{3}$ Maximizes the Volume

Because $V'(x) = 4(3x^2 - 70x + 300)$ is an upward-opening parabola with roots $x_- \approx 5.66$ and $x_+ \approx 17.68 > 15$:
- On $(0, x_-)$: $V'(x) > 0$, so $V(x)$ is **strictly increasing**.
- On $(x_-, 15)$: $V'(x) < 0$, so $V(x)$ is **strictly decreasing** (and $\lim_{x\to 0^+} V(x) = \lim_{x\to 15^-} V(x) = 0$).

Therefore, the volume is **greatest** at:

$$
x = \frac{35 - 5\sqrt{13}}{3}\,\mathrm{cm} \approx 5.66\,\mathrm{cm}
$$

*(At this optimal cut, the box has dimensions approximately $5.66\,\mathrm{cm} \times 18.69\,\mathrm{cm} \times 28.69\,\mathrm{cm}$ and maximum volume $V_{\max} = \frac{1000(35 + 13\sqrt{13})}{27}\,\mathrm{cm}^3 \approx 3032.30\,\mathrm{cm}^3$.)*

---

## Verification and Consistency Checks

### Comparing Sample Cut Sizes in $(0, 15)$

| Cut Size $x\ [\mathrm{cm}]$ | Base $(30 - 2x) \times (40 - 2x)\ [\mathrm{cm}]$ | Volume $V(x)\ [\mathrm{cm}^3]$ |
| :--- | :--- | :--- |
| $1$ | $28 \times 38$ | $1064.00$ |
| $5$ | $20 \times 30$ | $3000.00$ |
| **$5.657$** ($\frac{35 - 5\sqrt{13}}{3}$) | **$18.685 \times 28.685$** | **$3032.30$ (Maximum)** |
| $6$ | $18 \times 28$ | $3024.00$ |
| $10$ | $10 \times 20$ | $2000.00$ |

---

## Why This Exercise Matters

- **Why the Physical Domain Rejects Spurious Algebraic Roots:** Algebraically, $V(x) = 4x^3 - 140x^2 + 1200x$ has a local minimum at $x_+ = \frac{35 + 5\sqrt{13}}{3} \approx 17.68 \in (15, 20)$, where the width factor $30 - 2x_+ \approx -5.35 < 0$ is negative while the length factor $40 - 2x_+ \approx +4.65 > 0$ remains positive, making their product (and the algebraic volume $V(x_+) \approx -439.7$) negative. Restricting upfront to the physical domain $D_V = (0, 15)$ immediately eliminates that unphysical root.
