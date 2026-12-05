# Problem 7: A Trigonometric Composition

## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

---

## Solution

### 1. Explicitly Identifying the Layers of the Composition

The function $f(x) = \sin(x^2 + 1)$ is the composition $f(x) = h(g(x))$ of two functions:
- **Outer function:**

$$
h(u) = \sin u, \qquad \mathrm{with\ derivative}\quad h'(u) = \cos u
$$

- **Inner function:**

$$
u = g(x) = x^2 + 1
$$

- **Derivative of the inner function:**

$$
g'(x) = (x^2 + 1)' = 2x
$$

---

### 2. Computing $f'(x)$ via the Chain Rule

Applying the chain rule $f'(x) = h'(g(x)) \cdot g'(x)$—evaluating the outer derivative $\cos u$ at the unchanged inner argument $u = x^2 + 1$ and multiplying by the inner derivative $2x$:

$$
\begin{aligned}
f'(x) &= \cos(x^2 + 1) \cdot (2x) \\
      &= 2x\cos(x^2 + 1)
\end{aligned}
$$

---

### 3. Determining $f'(0)$ and Its Sign

Substituting $x = 0$ into $f'(x) = 2x\cos(x^2 + 1)$:

$$
\begin{aligned}
f'(0) &= 2(0)\cos(0^2 + 1) \\
      &= 0 \cdot \cos(1) \\
      &= 0
\end{aligned}
$$

- **Sign of $f'(0)$:** Because $f'(0) = 0$, the value $f'(0)$ is **zero (neither positive nor negative)**.
- **Geometric Meaning:** At $(0, \sin 1)$, the tangent line to the graph is horizontal. Moreover, since $1$ radian lies in $\left(0, \frac{\pi}{2}\right)$ ($\frac{\pi}{2} \approx 1.5708$), we have $\cos(1) \approx 0.5403 > 0$; thus for small $x$ near $0$, $f'(x)$ changes sign from negative ($x < 0$) through $0$ ($x = 0$) to positive ($x > 0$), giving a local minimum at $x = 0$.

---

## Verification and Consistency Checks

### Even-Function Symmetry Check

Testing $f(-x)$:

$$
f(-x) = \sin\left((-x)^2 + 1\right) = \sin(x^2 + 1) = f(x)
$$

Because $f$ is an even function, its derivative $f'(x) = 2x\cos(x^2 + 1)$ must be an **odd function** ($f'(-x) = -f'(x)$), which immediately requires $f'(0) = -f'(0) \implies f'(0) = 0$. Notice that if one forgot the inner derivative factor $2x$ and falsely wrote $\cos(x^2 + 1)$, evaluating at $x = 0$ would give $\cos(1) \approx 0.54 \neq 0$, violating the symmetry of $f$!

---

## Why This Exercise Matters

- **Separating Argument from Multiplier:** In $2x\cos(x^2 + 1)$, the inner expression $x^2 + 1$ stays untouched inside $\cos(\cdot)$, while its derivative $2x$ multiplies the outside of the trigonometric function.
