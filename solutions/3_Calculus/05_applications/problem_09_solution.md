# Problem 9: Minimizing the Material Used for a Can

## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

---

## Solution

### 1. Writing the Volume Constraint

Let $r > 0$ denote the radius of the circular base and $h > 0$ denote the height of the closed cylinder. The fixed volume $V > 0$ equals base area $\pi r^2$ times height $h$:

$$
V = \pi r^2 h
$$

---

### 2. Eliminating the Height Variable $h$

Solving the volume constraint for $h$ in terms of the radius $r$ ($r > 0$):

$$
h = \frac{V}{\pi r^2}
$$

---

### 3. Surface Area as a Function of the Radius $r$

A **closed** cylindrical can consists of:
- two circular lids (top and bottom), each of area $\pi r^2$, contributing $2\pi r^2$, and
- one lateral cylindrical wall (unrolling into a rectangle of circumference $2\pi r$ and height $h$), contributing $2\pi r h$.

Thus total surface area is $S = 2\pi r^2 + 2\pi r h$. Substituting $h = \frac{V}{\pi r^2}$ eliminates $h$:

$$
\begin{aligned}
S(r) &= 2\pi r^2 + 2\pi r\left(\frac{V}{\pi r^2}\right) \\
     &= 2\pi r^2 + \frac{2V}{r}, \qquad r \in (0, \infty)
\end{aligned}
$$

*(Notice the trade-off on $(0, \infty)$: as $r \to 0^+$, the tall skinny needle requires infinite wall area $\frac{2V}{r} \to \infty$; as $r \to \infty$, the flat wide pancake requires infinite lid area $2\pi r^2 \to \infty$.)*

---

### 4. Differentiating $S(r)$ and Finding the Optimal Relation Between $h$ and $r$

Write $S(r) = 2\pi r^2 + 2V r^{-1}$ and differentiate with respect to $r$ on $(0, \infty)$:

$$
\begin{aligned}
S'(r) &= 4\pi r - 2V r^{-2} \\
      &= 4\pi r - \frac{2V}{r^2} \\
      &= \frac{4\pi r^3 - 2V}{r^2}
\end{aligned}
$$

Set $S'(r) = 0$ to locate the critical point:

$$
4\pi r^3 - 2V = 0 \iff 2\pi r^3 = V \iff r = \sqrt[3]{\frac{V}{2\pi}}
$$

#### Verification of Global Minimum

For $r > 0$, the denominator $r^2 > 0$:
- When $0 < r < \sqrt[3]{\frac{V}{2\pi}}$, we have $4\pi r^3 < 2V \implies S'(r) < 0$ ($S$ is strictly decreasing).
- When $r > \sqrt[3]{\frac{V}{2\pi}}$, we have $4\pi r^3 > 2V \implies S'(r) > 0$ ($S$ is strictly increasing).
(Also $S''(r) = 4\pi + \frac{4V}{r^3} > 0$ for all $r > 0$, confirming strict convexity.) Thus this critical point yields the **unique global minimum** of surface area.

#### Relation Between $h$ and $r$

Instead of substituting the cube root, replace $V$ in the optimality condition $2\pi r^3 = V$ directly using the original constraint $V = \pi r^2 h$:

$$
2\pi r^3 = \pi r^2 h
$$

Dividing both sides by $\pi r^2 > 0$ gives the remarkably clean relation:

$$
h = 2r
$$

---

### 5. Geometric Interpretation

Since $d = 2r$ is the **diameter** of the circular base, the optimal condition $h = 2r$ states that **the height of the cylinder equals its diameter** ($h = d$):
1. **Square Axial Cross-Section:** Slicing the optimal cylinder vertically through its central axis produces an exact **$2r \times 2r$ square**—just as a square maximizes area for a fixed perimeter in 2D, the "square-proportioned" cylinder minimizes surface area for a fixed volume among all closed cylinders!
2. **Area Allocation:** At $h = 2r$, the lateral wall area is $2\pi r(2r) = 4\pi r^2$ while the two lids together have area $2\pi r^2$ (one-third of the metal goes into the lids and two-thirds into the side wall).

---

## Why This Exercise Matters

- **Retaining Symbolic Parameters Until the End:** Keeping $V$ symbolic and substituting $V = \pi r^2 h$ back into $2\pi r^3 = V$ reveals the universal scale-free geometric law $h = 2r$, valid for *every* volume $V > 0$ from a $330\,\mathrm{mL}$ tin to an industrial storage tank.
