# Problem 2: Maximum Area of a Rectangle

## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

---

## Solution

### 1. Area as a Function of One Side Length

Let $x$ and $y$ denote the lengths of two adjacent sides of the rectangle.
- **Perimeter constraint:**

$$
2x + 2y = 40 \implies x + y = 20 \implies y = 20 - x
$$

- **Objective function (Area):** Substituting $y = 20 - x$ into $A = x y$ expresses the area as a function of the single variable $x$:

$$
A(x) = x(20 - x) = 20x - x^2
$$

---

### 2. Geometric Domain of $A(x)$

For a non-degenerate rectangle to exist geometrically, **both** side lengths $x$ and $y = 20 - x$ must be strictly positive:

$$
\begin{cases}
x > 0, \\
20 - x > 0 \iff x < 20.
\end{cases}
$$

Combining both inequalities yields the open interval domain:

$$
D_A = (0, 20)
$$

---

### 3. Finding the Dimensions That Maximize the Area

Differentiating $A(x) = 20x - x^2$ on $(0, 20)$:

$$
A'(x) = 20 - 2x = 2(10 - x)
$$

Setting $A'(x) = 0$ to find the critical point:

$$
2(10 - x) = 0 \iff x = 10 \in (0, 20)
$$

Computing the second side length $y = 20 - x$ and the corresponding area:

$$
y = 20 - 10 = 10, \qquad A(10) = 10 \cdot 10 = 100
$$

Thus, the optimal dimensions are **$10 \times 10$** (a square of side length $10$), giving a maximum area of **$100$**.

---

### 4. Justifying That $x = 10$ Gives the Global Maximum on $(0, 20)$

We can verify that $x = 10$ produces the **strict global maximum** on $(0, 20)$ in two complementary ways:

1. **First-Derivative Sign Test on the Entire Domain $(0, 20)$:**
   - For all $x \in (0, 10)$: $10 - x > 0 \implies A'(x) = 2(10 - x) > 0$, so $A(x)$ is **strictly increasing** on $(0, 10]$.
   - For all $x \in (10, 20)$: $10 - x < 0 \implies A'(x) = 2(10 - x) < 0$, so $A(x)$ is **strictly decreasing** on $[10, 20)$.
   Because $A(x)$ increases everywhere to the left of $10$ and decreases everywhere to the right of $10$, $A(10) = 100$ is not merely a local maximum—it is the **unique global maximum** across $(0, 20)$.

2. **Second-Derivative / Completing-the-Square Check:**
   - $A''(x) = -2 < 0$ everywhere (strictly concave graph $\cap$).
   - Completing the square gives $A(x) = 100 - (x - 10)^2 < 100$ for every $x \neq 10$.

---

## Verification and Consistency Checks

### Comparing Nearby Rectangles with Perimeter $40$

| Side $x$ | Side $y = 20 - x$ | Perimeter $2x + 2y$ | Area $A = xy$ |
| :--- | :--- | :--- | :--- |
| $1$ | $19$ | $40$ | $19$ |
| $5$ | $15$ | $40$ | $75$ |
| $9$ | $11$ | $40$ | $99$ |
| **$10$** | **$10$** | **$40$** | **$100$ (Maximum)** |
| $11$ | $9$ | $40$ | $99$ |

---

## Why This Exercise Matters

- **Four-Stage Optimization Blueprint:** Every constrained optimization problem follows this exact pipeline: (1) use the constraint ($2x + 2y = 40$) to eliminate a variable, (2) record the feasible domain $(0, 20)$, (3) solve $A'(x) = 0$, and (4) prove global optimality on the domain rather than assuming a critical point is a maximum.
