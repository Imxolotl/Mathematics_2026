# Problem 13: Do Four Points Lie in One Plane?

## Question

Given

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

---

## Solution

### 1. Constructing $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Since $A = (0, 0, 0)$ is the origin, subtracting $A$ leaves the coordinates of $B$ and $C$ unchanged:

$$
\overrightarrow{AB} = B - A = (1 - 0,\ 2 - 0,\ 0 - 0) = (1, 2, 0)
$$

$$
\overrightarrow{AC} = C - A = (0 - 0,\ 1 - 0,\ 1 - 0) = (0, 1, 1)
$$

---

### 2. Finding the Normal Vector $n = \overrightarrow{AB} \times \overrightarrow{AC}$

Computing the cross product of $\overrightarrow{AB} = (1, 2, 0)$ and $\overrightarrow{AC} = (0, 1, 1)$ component by component:
- **First ($x$) component:** $(2)(1) - (0)(1) = 2 - 0 = 2$
- **Second ($y$) component:** $(0)(0) - (1)(1) = 0 - 1 = -1$
- **Third ($z$) component:** $(1)(1) - (2)(0) = 1 - 0 = 1$

Thus:

$$
n = \overrightarrow{AB} \times \overrightarrow{AC} = (2, -1, 1)
$$

*(Quick check: $n \cdot \overrightarrow{AB} = 2(1) + (-1)(2) + 1(0) = 0$ and $n \cdot \overrightarrow{AC} = 2(0) + (-1)(1) + 1(1) = 0$. Since $n \neq (0, 0, 0)$, the points $A, B, C$ are non-collinear and determine a unique plane $\Pi$.)*

---

### 3. Constructing $\overrightarrow{AD}$ and Testing $\overrightarrow{AD} \cdot n = 0$

Construct the displacement vector from $A = (0, 0, 0)$ to $D = (2, 5, 1)$:

$$
\overrightarrow{AD} = D - A = (2 - 0,\ 5 - 0,\ 1 - 0) = (2, 5, 1)
$$

Now compute the dot product $\overrightarrow{AD} \cdot n$:

$$
\begin{aligned}
\overrightarrow{AD} \cdot n &= (2, 5, 1) \cdot (2, -1, 1) \\
                            &= (2)(2) + (5)(-1) + (1)(1) \\
                            &= 4 - 5 + 1 \\
                            &= 0
\end{aligned}
$$

So $\overrightarrow{AD} \cdot n = 0$ holds identically.

---

### 4. Decision on Coplanarity and Justification of the Criterion

#### Decision

**Yes:** the point $D = (2, 5, 1)$ **lies in the plane** $\Pi$ determined by $A, B, C$ (all four points $A, B, C, D$ are coplanar).

#### Geometric Justification of the Criterion

1. Because $n = \overrightarrow{AB} \times \overrightarrow{AC} \neq 0$, the vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$ span a unique plane $\Pi$ passing through $A$, and $n$ is perpendicular to $\Pi$.
2. In $\mathbb{R}^3$, the plane $\Pi$ through $A$ with normal $n$ consists **precisely** of all points $X$ whose displacement vector $\overrightarrow{AX}$ from $A$ is perpendicular to $n$:

$$
X \in \Pi \iff \overrightarrow{AX} \perp n \iff \overrightarrow{AX} \cdot n = 0
$$

3. Because $\overrightarrow{AD} \cdot n = 0$, the vector $\overrightarrow{AD}$ has zero component in the normal direction perpendicular to $\Pi$, forcing $\overrightarrow{AD}$ to lie entirely within $\Pi$ and placing $D$ on the plane $\Pi$. (Geometrically, $|\overrightarrow{AD} \cdot (\overrightarrow{AB} \times \overrightarrow{AC})| = 0$ also means the parallelepiped spanned by $\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}$ is completely flat, having volume $0$.)

---

## Verification and Consistency Checks

### Explicit In-Plane Linear Combination Check

If $D$ lies in the plane through $A$ spanned by $\overrightarrow{AB} = (1, 2, 0)$ and $\overrightarrow{AC} = (0, 1, 1)$, then $\overrightarrow{AD} = (2, 5, 1)$ must be expressible as $\alpha\overrightarrow{AB} + \beta\overrightarrow{AC}$. Comparing the $x$-coordinate gives $\alpha = 2$ and the $z$-coordinate gives $\beta = 1$; checking the middle $y$-coordinate:

$$
2\overrightarrow{AB} + 1\overrightarrow{AC} = 2(1, 2, 0) + 1(0, 1, 1) = (2, 4, 0) + (0, 1, 1) = (2, 5, 1) = \overrightarrow{AD}
$$

This explicitly expresses $D = A + 2\overrightarrow{AB} + \overrightarrow{AC}$, independently confirming coplanarity.

---

## Why This Exercise Matters

- **Coplanarity Test via Cross and Dot Products:** Testing $\overrightarrow{AD} \cdot (\overrightarrow{AB} \times \overrightarrow{AC}) = 0$ decides whether four points in $\mathbb{R}^3$ are coplanar using only basic cross and dot products, without needing to solve a $3 \times 2$ linear system first.
