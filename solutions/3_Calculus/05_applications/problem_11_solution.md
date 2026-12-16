# Problem 11: Volume of a Solid of Revolution

## Question

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

---

## Solution

### 1. Constructing the Volume Integral Using the Disk Method

As the planar region bounded by $y = \sqrt{x}$, the $x$-axis ($y = 0$), and the vertical line $x = 4$ revolves $360^\circ$ around the $x$-axis, it sweeps out a bullet-shaped solid (a circular paraboloid) extending from $x = 0$ to $x = 4$:

```text
                 y
                 ^
               2 +               . - * (4, 2)
                 |         . '     ( | ) <- Circular disk slice at position x:
         r = y   +     *           ( * )    radius r(x) = sqrt(x),
                 | . ' |           ( | )    area A(x) = pi * r(x)^2 = pi * x
               --*-----+-------------+-+----> x (axis of rotation)
                 0     x             4
                 | ' . |           ( | )
                 +     *           ( | )
              -2 +               ' - * (4, -2)
```

Using the **disk method** around the $x$-axis, the volume integral over $[0, 4]$ is:

$$
V = \int_{0}^{4} \pi \left(y(x)\right)^2\,dx = \int_{0}^{4} \pi \left(\sqrt{x}\right)^2\,dx = \pi \int_{0}^{4} x\,dx
$$

---

### 2. Computing the Exact Volume

For $x \in [0, 4]$, $(\sqrt{x})^2 = x$. Evaluating the definite integral:

$$
\begin{aligned}
V &= \pi \int_{0}^{4} x\,dx \\
  &= \pi \left[\frac{x^2}{2}\right]_{0}^{4} \\
  &= \pi \left(\frac{4^2}{2} - \frac{0^2}{2}\right) \\
  &= \pi \cdot \frac{16}{2} \\
  &= 8\pi \approx 25.1327
\end{aligned}
$$

Thus, the volume of the solid of revolution is **$8\pi$** cubic units.

---

### 3. Explaining Where the Factor $\pi y^2$ Comes From

The integrand $\pi y^2$ is not an arbitrary formula—it comes directly from slicing the 3D solid into thin circular cylinders perpendicular to the $x$-axis:

1. **Circular Cross-Sections Perpendicular to the $x$-Axis:**
   Fix any coordinate $x \in [0, 4]$. Before rotation, the vertical segment from $(x, 0)$ on the $x$-axis up to $(x, y)$ on the curve has length $r = y = \sqrt{x}$. When rotated around the $x$-axis, that vertical segment sweeps out a **flat circle** centered at $(x, 0)$ with **radius $r = y$**.
2. **Area of Each Circular Cross-Section Is $\pi r^2 = \pi y^2$:**
   By elementary plane geometry, a circle of radius $r = y$ has cross-sectional area:

$$
A(x) = \pi r^2 = \pi y^2
$$

3. **Volume of a Thin Cylindrical Disk Slice ($\Delta V \approx A(x)\,\Delta x$):**
   Slicing the solid between $x$ and $x + \Delta x$ gives a thin coin-like disk of face area $\pi y^2$ and thickness $\Delta x$, whose volume is approximately $(\mathrm{base\ area}) \times (\mathrm{thickness}) = \pi y^2\,\Delta x$. Summing all disks across $[0, 4]$ and passing to the limit $\Delta x \to 0$ produces the Riemann integral $\int_{0}^{4} \pi y^2\,dx$.

---

## Verification and Consistency Checks

### Bounding Cylinder Check

At $x = 4$, the maximum radius of the solid is $\sqrt{4} = 2$, so the entire paraboloid fits inside a right circular cylinder of radius $R = 2$ and length $L = 4$, whose volume is:

$$
V_{\mathrm{cylinder}} = \pi R^2 L = \pi(2^2)(4) = 16\pi
$$

Our computed volume $V = 8\pi$ is **exact half** of the enclosing cylinder's volume ($0 < 8\pi < 16\pi$), a classic theorem discovered by Archimedes for every paraboloid of revolution!

---

## Why This Exercise Matters

- **General Cross-Section Principle ($V = \int_a^b A(x)\,dx$):** Once you understand that $\pi y^2$ is simply the cross-sectional area $A(x)$ of a circular slice, you can immediately adapt the same principle to washers ($\pi(R^2 - r^2)$), squares ($s(x)^2$), or triangles.
