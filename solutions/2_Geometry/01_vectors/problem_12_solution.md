# Problem 12: A Normal Vector to a Plane

## Question

Given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

---

## Solution

### 1. Constructing Two Vectors Lying in the Plane

Using $A = (1, 0, 2)$ as the common initial point, the displacement vectors from $A$ to $B = (2, 1, 0)$ and from $A$ to $C = (0, 3, 1)$ both lie inside the plane determined by $A, B, C$:

#### First In-Plane Vector $\overrightarrow{AB}$

$$
\begin{aligned}
\overrightarrow{AB} &= B - A \\
                    &= (2 - 1,\ 1 - 0,\ 0 - 2) \\
                    &= (1, 1, -2)
\end{aligned}
$$

#### Second In-Plane Vector $\overrightarrow{AC}$

$$
\begin{aligned}
\overrightarrow{AC} &= C - A \\
                    &= (0 - 1,\ 3 - 0,\ 1 - 2) \\
                    &= (-1, 3, -1)
\end{aligned}
$$

Since $(1, 1, -2)$ and $(-1, 3, -1)$ are not scalar multiples of one another, the points $A, B, C$ are not collinear and uniquely determine a plane in $\mathbb{R}^3$.

---

### 2. Finding a Normal Vector via the Cross Product

In $\mathbb{R}^3$, the cross product $n = \overrightarrow{AB} \times \overrightarrow{AC}$ produces a non-zero vector perpendicular to both $\overrightarrow{AB}$ and $\overrightarrow{AC}$, and therefore perpendicular (normal) to the entire plane containing $A, B, C$.

For $\overrightarrow{AB} = (1, 1, -2)$ and $\overrightarrow{AC} = (-1, 3, -1)$, we compute each component of $n = \overrightarrow{AB} \times \overrightarrow{AC}$:
- **First ($x$) component:**

$$
(1)(-1) - (-2)(3) = -1 + 6 = 5
$$

- **Second ($y$) component:**

$$
(-2)(-1) - (1)(-1) = 2 + 1 = 3
$$

- **Third ($z$) component:**

$$
(1)(3) - (1)(-1) = 3 + 1 = 4
$$

Thus, a normal vector to the plane is:

$$
n = \overrightarrow{AB} \times \overrightarrow{AC} = (5, 3, 4)
$$

*(Any non-zero scalar multiple $\lambda(5, 3, 4)$ with $\lambda \neq 0$ is also a valid normal vector to the same plane.)*

---

### 3. Checking Perpendicularity Using Dot Products

Two vectors are perpendicular if and only if their dot product equals $0$.

#### Check 1: Orthogonality to $\overrightarrow{AB} = (1, 1, -2)$

$$
\begin{aligned}
n \cdot \overrightarrow{AB} &= (5)(1) + (3)(1) + (4)(-2) \\
                             &= 5 + 3 - 8 \\
                             &= 0
\end{aligned}
$$

#### Check 2: Orthogonality to $\overrightarrow{AC} = (-1, 3, -1)$

$$
\begin{aligned}
n \cdot \overrightarrow{AC} &= (5)(-1) + (3)(3) + (4)(-1) \\
                             &= -5 + 9 - 4 \\
                             &= 0
\end{aligned}
$$

Both dot products equal $0$, confirming that $n = (5, 3, 4)$ is perpendicular to both spanning directions and hence perpendicular to every vector in the plane.

---

## Verification and Consistency Checks

### Orthogonality to the Third Side $\overrightarrow{BC}$ of Triangle $ABC$

The third side of triangle $ABC$ is $\overrightarrow{BC} = C - B = (0 - 2, 3 - 1, 1 - 0) = (-2, 2, 1)$ (which equals $\overrightarrow{AC} - \overrightarrow{AB}$). Checking its dot product with $n = (5, 3, 4)$:

$$
n \cdot \overrightarrow{BC} = (5)(-2) + (3)(2) + (4)(1) = -10 + 6 + 4 = 0
$$

This provides an additional check confirming that $n$ is normal to the plane of $A, B, C$.

---

## Why This Exercise Matters

- **Standard Recipe for Plane Construction:** Given three non-collinear points $A, B, C$ in $\mathbb{R}^3$, forming $\overrightarrow{AB}$, forming $\overrightarrow{AC}$, and taking $n = \overrightarrow{AB} \times \overrightarrow{AC}$ is the direct gateway to writing the plane equation $n \cdot (X - A) = 0$ (here $5x + 3y + 4z = 13$).
- **Built-In Error Detection:** Cross products involve six products and three subtractions, making sign errors common; checking $n \cdot \overrightarrow{AB} = 0$ and $n \cdot \overrightarrow{AC} = 0$ takes seconds and catches any sign mistake immediately.
