# Problem 15: Comparing Directions Using the Cosine of the Angle

## Question

Given

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
$$

For each pair, compute

$$
\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Order the pairs by increasing angle between the vectors. Explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

---

## Solution

### 1. Computing the Lengths of $a$, $b$, and $c$

First compute the Euclidean norm $\|w\| = \sqrt{w_1^2 + w_2^2 + w_3^2}$ of each vector:
- For $a = (1, 2, 1)$:

$$
\|a\| = \sqrt{1^2 + 2^2 + 1^2} = \sqrt{1 + 4 + 1} = \sqrt{6}
$$

- For $b = (2, 4, 2)$:

$$
\|b\| = \sqrt{2^2 + 4^2 + 2^2} = \sqrt{4 + 16 + 4} = \sqrt{24} = 2\sqrt{6}
$$

- For $c = (2, 0, 3)$:

$$
\|c\| = \sqrt{2^2 + 0^2 + 3^2} = \sqrt{4 + 0 + 9} = \sqrt{13}
$$

---

### 2. Computing $\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|}$ for Each Pair

#### 1. Pair $(a, b)$

$$
a \cdot b = (1)(2) + (2)(4) + (1)(2) = 2 + 8 + 2 = 12
$$

$$
\cos\theta_{ab} = \frac{a \cdot b}{\|a\|\,\|b\|} = \frac{12}{\sqrt{6} \cdot 2\sqrt{6}} = \frac{12}{2 \cdot 6} = \frac{12}{12} = 1
$$

#### 2. Pair $(a, c)$

$$
a \cdot c = (1)(2) + (2)(0) + (1)(3) = 2 + 0 + 3 = 5
$$

$$
\cos\theta_{ac} = \frac{a \cdot c}{\|a\|\,\|c\|} = \frac{5}{\sqrt{6}\,\sqrt{13}} = \frac{5}{\sqrt{78}} = \frac{5\sqrt{78}}{78} \approx 0.5661
$$

#### 3. Pair $(b, c)$

$$
b \cdot c = (2)(2) + (4)(0) + (2)(3) = 4 + 0 + 6 = 10
$$

$$
\cos\theta_{bc} = \frac{b \cdot c}{\|b\|\,\|c\|} = \frac{10}{2\sqrt{6}\,\sqrt{13}} = \frac{10}{2\sqrt{78}} = \frac{5}{\sqrt{78}} = \frac{5\sqrt{78}}{78} \approx 0.5661
$$

---

### 3. Ordering the Pairs by Increasing Angle

The angle $\theta$ between two non-zero vectors lies in the interval $[0, \pi]$ ($0^\circ$ to $180^\circ$). On $[0, \pi]$, the function $\theta \mapsto \cos\theta$ is **strictly decreasing**: larger cosines correspond to smaller angles.

Comparing the three cosines:

$$
\cos\theta_{ab} = 1 > \cos\theta_{ac} = \cos\theta_{bc} = \frac{5}{\sqrt{78}}
$$

Taking $\arccos$ gives the angles:
- $\theta_{ab} = \arccos(1) = 0$ ($0^\circ$)
- $\theta_{ac} = \theta_{bc} = \arccos\left(\frac{5}{\sqrt{78}}\right) \approx 0.9691\,\mathrm{rad} \approx 55.52^\circ$

Therefore, ordered by **increasing angle**:
1. **Smallest angle:** the pair $(a, b)$, with $\theta_{ab} = 0$.
2. **Tied for larger angle:** the pairs $(a, c)$ and $(b, c)$, which form the **exact same angle** $\theta_{ac} = \theta_{bc} = \arccos\left(\frac{5}{\sqrt{78}}\right)$.

---

### 4. Why $\frac{a \cdot b}{\|a\|\,\|b\|} = 1$ Even Though $\|a\| \neq \|b\|$

Notice that $b = (2, 4, 2) = 2(1, 2, 1) = 2a$ is a **positive scalar multiple** of $a$: $b$ is twice as long as $a$ ($\|b\| = 2\sqrt{6} = 2\|a\|$), yet points in the **exact same direction and orientation** ($\theta_{ab} = 0$, $\cos 0 = 1$).

Algebraically, we can rewrite the normalized dot product as the dot product of the **unit vectors** $\hat{a} = \frac{a}{\|a\|}$ and $\hat{b} = \frac{b}{\|b\|}$:

$$
\frac{a \cdot b}{\|a\|\,\|b\|} = \left(\frac{a}{\|a\|}\right) \cdot \left(\frac{b}{\|b\|}\right)
$$

When $b = \lambda a$ with any positive scalar $\lambda > 0$ (here $\lambda = 2$), normalizing $b$ cancels $\lambda$ completely:

$$
\frac{b}{\|b\|} = \frac{\lambda a}{\|\lambda a\|} = \frac{\lambda a}{\lambda \|a\|} = \frac{a}{\|a\|}
$$

Thus both $a$ and $b$ normalize to the identical unit vector $\hat{e} = \frac{1}{\sqrt{6}}(1, 2, 1)$, so $\hat{a} \cdot \hat{b} = \hat{e} \cdot \hat{e} = \|\hat{e}\|^2 = 1$ (and for the same reason, $\hat{b} \cdot \hat{c} = \hat{a} \cdot \hat{c} = \frac{5}{\sqrt{78}}$, explaining why $(a, c)$ and $(b, c)$ have equal angles).

---

## Verification and Consistency Checks

### Cauchy–Schwarz Inequality Check

For every pair of vectors, the Cauchy–Schwarz inequality requires $-1 \le \frac{u \cdot v}{\|u\|\,\|v\|} \le 1$, with $+1$ achieved **if and only if** one vector is a positive scalar multiple of the other. Indeed:
- $\frac{5}{\sqrt{78}} \in (-1, 1)$ since $5^2 = 25 < 78$, confirming acute non-zero angles for $(a, c)$ and $(b, c)$.
- $\frac{a \cdot b}{\|a\|\,\|b\|} = 1$ matches $b = 2a$ ($2 > 0$).

---

## Why This Exercise Matters

- **Scale Invariance of Cosine Similarity:** Dividing $u \cdot v$ by $\|u\|\,\|v\|$ strips away vector magnitudes completely and measures pure directional alignment—the geometric principle behind cosine similarity in geometry, physics, and data science.
