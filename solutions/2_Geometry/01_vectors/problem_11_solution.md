# Problem 11: Decomposition into Parallel and Perpendicular Components

## Question

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check

$$
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

---

## Solution

### 1. Computing the Parallel Component $u_{\parallel}$ (Orthogonal Projection)

The component of $u = (3, 4)$ parallel to the non-zero direction vector $v = (1, 2)$ is the orthogonal projection of $u$ onto $v$:

$$
u_{\parallel} = \mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v}\,v
$$

First compute the two dot products:

$$
u \cdot v = (3)(1) + (4)(2) = 3 + 8 = 11
$$

$$
v \cdot v = (1)^2 + (2)^2 = 1 + 4 = 5
$$

Substituting these scalars into the projection formula gives $u_{\parallel}$:

$$
\begin{aligned}
u_{\parallel} &= \frac{11}{5}(1, 2) \\
              &= \left(\frac{11}{5},\ \frac{22}{5}\right)
\end{aligned}
$$

Notice that $u_{\parallel} = \frac{11}{5}v$ is manifestly a scalar multiple of $v$, so it is parallel to $v$.

---

### 2. Computing the Perpendicular Component $u_{\perp}$

Subtracting the parallel component $u_{\parallel}$ from $u$ isolates the remaining component perpendicular to $v$:

$$
\begin{aligned}
u_{\perp} &= u - u_{\parallel} \\
          &= (3, 4) - \left(\frac{11}{5},\ \frac{22}{5}\right) \\
          &= \left(\frac{15}{5} - \frac{11}{5},\ \frac{20}{5} - \frac{22}{5}\right) \\
          &= \left(\frac{4}{5},\ -\frac{2}{5}\right)
\end{aligned}
$$

---

### 3. Performing Both Required Checks

#### Check 1: Vector Reconstruction ($u = u_{\parallel} + u_{\perp}$)

Adding the two computed components coordinate by coordinate:

$$
\begin{aligned}
u_{\parallel} + u_{\perp} &= \left(\frac{11}{5},\ \frac{22}{5}\right) + \left(\frac{4}{5},\ -\frac{2}{5}\right) \\
                          &= \left(\frac{11 + 4}{5},\ \frac{22 - 2}{5}\right) \\
                          &= \left(\frac{15}{5},\ \frac{20}{5}\right) \\
                          &= (3, 4) \\
                          &= u
\end{aligned}
$$

#### Check 2: Orthogonality to $v$ ($u_{\perp} \cdot v = 0$)

Computing the dot product of $u_{\perp} = \left(\frac{4}{5}, -\frac{2}{5}\right)$ with $v = (1, 2)$:

$$
\begin{aligned}
u_{\perp} \cdot v &= \left(\frac{4}{5}\right)(1) + \left(-\frac{2}{5}\right)(2) \\
                  &= \frac{4}{5} - \frac{4}{5} \\
                  &= 0
\end{aligned}
$$

---

### 4. Why These Are Two Independent Checks of Correctness

Neither check on its own is enough to guarantee that $(u_{\parallel}, u_{\perp})$ is the true orthogonal decomposition of $u$ along $v$:

1. **$u = u_{\parallel} + u_{\perp}$ Alone Does Not Guarantee Orthogonality:**
   Suppose we picked the wrong scalar multiple of $v$—for instance, $w_{\parallel} = 2v = (2, 4)$—and defined $w_{\perp} = u - w_{\parallel} = (1, 0)$. That faulty pair **still passes Check 1** ($w_{\parallel} + w_{\perp} = (2, 4) + (1, 0) = (3, 4) = u$), yet fails Check 2 ($w_{\perp} \cdot v = (1)(1) + (0)(2) = 1 \neq 0$). Thus Check 1 only verifies subtraction consistency, not the projection coefficient $\frac{11}{5}$.

2. **$u_{\perp} \cdot v = 0$ Alone Does Not Guarantee Reconstruction of $u$:**
   Suppose we made a scaling mistake in $u_{\perp}$—for instance, writing $\tilde{u}_{\perp} = (4, -2)$ (forgetting to divide by $5$) or $\tilde{u}_{\perp} = (0, 0)$. That faulty vector **still passes Check 2** ($(4, -2) \cdot (1, 2) = 4 - 4 = 0$), yet fails Check 1 ($u_{\parallel} + \tilde{u}_{\perp} = \left(\frac{31}{5}, \frac{12}{5}\right) \neq u$).

Together—given that $u_{\parallel}$ was constructed as a scalar multiple of $v$—the two conditions $u_{\parallel} + u_{\perp} = u$ and $u_{\perp} \cdot v = 0$ uniquely determine $u_{\parallel}$ and $u_{\perp}$, so passing **both** checks proves the result is $100\%$ error-free.

---

## Verification and Consistency Checks

### Pythagorean Length Identity ($\|u\|^2 = \|u_{\parallel}\|^2 + \|u_{\perp}\|^2$)

Because $u_{\parallel} \perp u_{\perp}$, their squared lengths must sum to $\|u\|^2$:

$$
\|u_{\parallel}\|^2 + \|u_{\perp}\|^2 = \left(\frac{121}{25} + \frac{484}{25}\right) + \left(\frac{16}{25} + \frac{4}{25}\right) = \frac{605 + 20}{25} = \frac{625}{25} = 25 = 3^2 + 4^2 = \|u\|^2
$$

---

## Why This Exercise Matters

- **Uniqueness of Orthogonal Decomposition:** Every vector $u$ splits in one and only one way as a sum of a piece along $v$ and a piece perpendicular to $v$—a foundational mechanism behind resolving forces on inclined planes, Gram–Schmidt orthogonalization, and least-squares approximations.
