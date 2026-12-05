# Problem 14: Closest Point on a Line

## Question

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

---

## Solution

### 1. Finding the Closest Point $Q$ on the Line via Orthogonal Projection

Let $L$ be the line passing through the origin $O = (0, 0)$ with direction vector $v = (1, 2)$, so every point on $L$ is a scalar multiple $t v$ ($t \in \mathbb{R}$).

Identifying points with their position vectors from the origin ($p = \overrightarrow{OP} = (4, 1)$), the point $Q$ on $L$ closest to $P$ is the foot of the perpendicular dropped from $P$ onto $L$—namely, the **orthogonal projection** of $p$ onto $v$:

$$
q = \mathrm{proj}_v\,p = \frac{p \cdot v}{v \cdot v}\,v
$$

Compute the required dot products:

$$
p \cdot v = (4)(1) + (1)(2) = 4 + 2 = 6
$$

$$
v \cdot v = (1)^2 + (2)^2 = 1 + 4 = 5
$$

Substitute into the projection formula:

$$
\begin{aligned}
q &= \frac{6}{5}(1, 2) \\
  &= \left(\frac{6}{5},\ \frac{12}{5}\right)
\end{aligned}
$$

Thus, the closest point on the line to $P = (4, 1)$ is:

$$
Q = \left(\frac{6}{5},\ \frac{12}{5}\right) = (1.2,\ 2.4)
$$

---

### 2. Computing the Distance from $P$ to the Line

The shortest distance $d(P, L)$ from $P$ to the line $L$ is the Euclidean length of the perpendicular segment $\overrightarrow{QP} = P - Q$:

$$
\begin{aligned}
\overrightarrow{QP} = P - Q &= (4, 1) - \left(\frac{6}{5},\ \frac{12}{5}\right) \\
                            &= \left(\frac{20 - 6}{5},\ \frac{5 - 12}{5}\right) \\
                            &= \left(\frac{14}{5},\ -\frac{7}{5}\right) \\
                            &= \frac{7}{5}(2, -1)
\end{aligned}
$$

Computing its length:

$$
\begin{aligned}
d(P, L) = \|\overrightarrow{QP}\| &= \frac{7}{5}\sqrt{2^2 + (-1)^2} \\
                                  &= \frac{7}{5}\sqrt{4 + 1} \\
                                  &= \frac{7\sqrt{5}}{5}
\end{aligned}
$$

(Equivalently, $d(P, L) = \frac{7}{\sqrt{5}} \approx 3.1305$.)

---

### 3. Verifying Perpendicularity to the Direction of the Line

The vector connecting the closest point $Q$ on the line to the external point $P$ is $\overrightarrow{QP} = \left(\frac{14}{5}, -\frac{7}{5}\right)$. Taking its dot product with the line's direction vector $v = (1, 2)$:

$$
\begin{aligned}
\overrightarrow{QP} \cdot v &= \left(\frac{14}{5}\right)(1) + \left(-\frac{7}{5}\right)(2) \\
                            &= \frac{14}{5} - \frac{14}{5} \\
                            &= 0
\end{aligned}
$$

Because $\overrightarrow{QP} \cdot v = 0$, the segment $QP$ is perpendicular to the line $L$.

#### Why Perpendicularity Proves $Q$ Minimizes Distance

For any other point $X = t v$ on the line $L$, the vectors $\overrightarrow{XQ}$ (along the line) and $\overrightarrow{QP}$ (perpendicular to the line) form a right triangle at $Q$. By the Pythagorean theorem:

$$
\|P - X\|^2 = \|Q - X\|^2 + \|P - Q\|^2 \ge \|P - Q\|^2
$$

with equality if and only if $X = Q$.

---

## Verification and Consistency Checks

### Check via the 2D Point-to-Line Distance Formula

The line through $(0, 0)$ with direction $v = (1, 2)$ has normal vector $n = (2, -1)$ and general equation $2x - y = 0$. Applying the 2D point-to-line distance formula to $P = (4, 1)$:

$$
d = \frac{|2(4) - 1(1)|}{\sqrt{2^2 + (-1)^2}} = \frac{|8 - 1|}{\sqrt{5}} = \frac{7}{\sqrt{5}} = \frac{7\sqrt{5}}{5}
$$

matching our vector projection calculation identically.

---

## Why This Exercise Matters

- **Dimension-Independent Method:** While the formula $\frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$ applies only to lines in $\mathbb{R}^2$, computing $Q = A + \mathrm{proj}_v\,\overrightarrow{AP}$ and $d = \|P - Q\|$ works identically for lines in $\mathbb{R}^2$, $\mathbb{R}^3$, and $\mathbb{R}^n$, and gives **both** the closest point $Q$ and the minimum distance $d$.
