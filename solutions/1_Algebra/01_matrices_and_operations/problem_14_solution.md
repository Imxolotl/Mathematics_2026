# Problem 14: Rotation Matrices

## Question

The matrix for a rotation through an angle $\theta$ is

$$
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta \\
\end{pmatrix}.
$$

Compute $R(\alpha)R(\beta)$ and, using the angle-sum formulas for sine and cosine, show that

$$
R(\alpha)R(\beta)=R(\alpha+\beta).
$$

Explain the result geometrically.

---

## Solution

### 1. Computing the Matrix Product $R(\alpha)R(\beta)$

Write out the $2 \times 2$ rotation matrices for angles $\alpha$ and $\beta$:

$$
R(\alpha) =
\begin{pmatrix}
\cos\alpha & -\sin\alpha \\
\sin\alpha & \cos\alpha \\
\end{pmatrix}, \qquad R(\beta) =
\begin{pmatrix}
\cos\beta & -\sin\beta \\
\sin\beta & \cos\beta \\
\end{pmatrix}
$$

Multiplying $R(\alpha)$ by $R(\beta)$ row by column:
- **Entry $(1,1)$:** $(\cos\alpha)(\cos\beta) + (-\sin\alpha)(\sin\beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta$
- **Entry $(1,2)$:** $(\cos\alpha)(-\sin\beta) + (-\sin\alpha)(\cos\beta) = -(\sin\alpha\cos\beta + \cos\alpha\sin\beta)$
- **Entry $(2,1)$:** $(\sin\alpha)(\cos\beta) + (\cos\alpha)(\sin\beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta$
- **Entry $(2,2)$:** $(\sin\alpha)(-\sin\beta) + (\cos\alpha)(\cos\beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta$

Assembling all four entries into a single matrix gives:

$$
R(\alpha)R(\beta) =
\begin{pmatrix}
\cos\alpha\cos\beta - \sin\alpha\sin\beta & -(\sin\alpha\cos\beta + \cos\alpha\sin\beta) \\
\sin\alpha\cos\beta + \cos\alpha\sin\beta & \cos\alpha\cos\beta - \sin\alpha\sin\beta \\
\end{pmatrix}
$$

---

### 2. Applying the Angle-Sum Trigonometric Identities

Recall the trigonometric addition formulas for cosine and sine:

$$
\cos(\alpha + \beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta
$$

$$
\sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta
$$

Substituting these two identities directly into the four entries of $R(\alpha)R(\beta)$ yields:

$$
R(\alpha)R(\beta) =
\begin{pmatrix}
\cos(\alpha + \beta) & -\sin(\alpha + \beta) \\
\sin(\alpha + \beta) & \cos(\alpha + \beta) \\
\end{pmatrix}
$$

By the definition of $R(\theta)$ evaluated at $\theta = \alpha + \beta$, the right-hand side is $R(\alpha + \beta)$. Therefore:

$$
R(\alpha)R(\beta) = R(\alpha + \beta)
$$

---

### 3. Geometric Explanation

1. **Matrix Multiplication Represents Composition of Linear Transformations:**
   When the product $R(\alpha)R(\beta)$ acts on any vector $x \in \mathbb{R}^2$, associativity gives

$$
\left(R(\alpha)R(\beta)\right)x = R(\alpha)\left(R(\beta)x\right)
$$

   First, $R(\beta)$ rotates the vector $x$ counterclockwise around the origin by angle $\beta$. Second, $R(\alpha)$ takes that rotated vector and rotates it counterclockwise around the origin by an additional angle $\alpha$.
2. **Angles of Successive Planar Rotations Add:**
   Performing a counterclockwise rotation through angle $\beta$ followed by a counterclockwise rotation through angle $\alpha$ about the same center $(0, 0)$ leaves every vector's length unchanged and increases its polar angle by $\beta + \alpha = \alpha + \beta$. Thus, the composite transformation is a single counterclockwise rotation through $\alpha + \beta$, represented by $R(\alpha + \beta)$.
3. **Commutativity of 2D Rotations:**
   Because real addition is commutative ($\alpha + \beta = \beta + \alpha$), planar rotations about the origin commute with one another:

$$
R(\alpha)R(\beta) = R(\alpha + \beta) = R(\beta + \alpha) = R(\beta)R(\alpha)
$$

---

## Verification and Consistency Checks

### Check 1: Special Case $\alpha = \beta = \frac{\pi}{2}$ ($90^\circ + 90^\circ = 180^\circ$)

For $\theta = \frac{\pi}{2}$, we have $\cos\frac{\pi}{2} = 0$ and $\sin\frac{\pi}{2} = 1$:

$$
R\left(\frac{\pi}{2}\right)R\left(\frac{\pi}{2}\right) =
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}
= \begin{pmatrix}
-1 & 0 \\
0 & -1 \\
\end{pmatrix}
= \begin{pmatrix}
\cos\pi & -\sin\pi \\
\sin\pi & \cos\pi \\
\end{pmatrix}
= R(\pi)
$$

Two $90^\circ$ counterclockwise rotations produce a $180^\circ$ half-turn $-I$, as expected.

### Check 2: Inverse of a Rotation ($\beta = -\alpha$)

Setting $\beta = -\alpha$ gives:

$$
R(\alpha)R(-\alpha) = R(\alpha - \alpha) = R(0) =
\begin{pmatrix}
\cos 0 & -\sin 0 \\
\sin 0 & \cos 0 \\
\end{pmatrix}
= \begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
= I
$$

confirming geometrically that rotating by $-\alpha$ undoes a rotation by $\alpha$ ($R(\alpha)^{-1} = R(-\alpha) = R(\alpha)^T$).

---

## Why This Exercise Matters

- **Algebra-Geometry Harmony:** The definition of row-by-column matrix multiplication is designed precisely so that multiplying transformation matrices corresponds to composing geometric transformations; here it encodes the angle-addition formulas automatically.
- **Immediate Corollaries:** From $R(\alpha)R(\beta) = R(\alpha + \beta)$, induction immediately gives De Moivre's rotation power formula $(R(\theta))^n = R(n\theta)$ for all integers $n$.
