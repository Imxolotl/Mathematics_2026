# Problem 8: Choosing the Factors in Integration by Parts

## Question

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

---

## Solution

### 1. Justifying the Choice of Factors Before Calculating

In $\int x\cos x\,dx$, we have two possible ways to assign $u$ (to be differentiated) and $dv$ (to be integrated) in $\int u\,dv = uv - \int v\,du$:

1. **Convenient Choice ($u = x$, $dv = \cos x\,dx$):**
   - Differentiating $u = x$ reduces its polynomial degree from $1$ to $0$ ($du = 1\,dx$), **completely eliminating the algebraic factor $x$**.
   - Integrating $dv = \cos x\,dx$ gives $v = \sin x$, which is just as simple as $\cos x$.
   - The remaining integral $\int v\,du = \int \sin x\,dx$ is a basic one-line elementary integral!

2. **Unhelpful Opposite Choice ($u = \cos x$, $dv = x\,dx$):**
   - Differentiating $u = \cos x$ gives $du = -\sin x\,dx$ (still trigonometric, no simpler).
   - Integrating $dv = x\,dx$ **increases** the polynomial degree from $1$ to $2$, giving $v = \frac{1}{2}x^2$.
   - The new integral becomes $-\int \frac{1}{2}x^2(-\sin x)\,dx = \frac{1}{2}\int x^2\sin x\,dx$, which has a *higher* power of $x$ and is **harder** than the integral we started with!

Therefore, we always differentiate the polynomial factor $x$ so that its power drops to zero, while integrating the oscillating trigonometric factor $\cos x$.

---

### 2. Computing $\int x\cos x\,dx$

Set:

$$
u = x \implies du = dx
$$

$$
dv = \cos x\,dx \implies v = \sin x
$$

Applying $\int u\,dv = uv - \int v\,du$:

$$
\begin{aligned}
\int x\cos x\,dx &= x\sin x - \int \sin x\,dx \\
                 &= x\sin x - (-\cos x) + C \\
                 &= x\sin x + \cos x + C
\end{aligned}
$$

---

## Verification and Consistency Checks

### Verification by Product-Rule Differentiation

Differentiating $F(x) = x\sin x + \cos x + C$ (which we encountered in the forward direction in Calculus 02, Problem 6):

$$
\begin{aligned}
F'(x) &= (x)'\sin x + x(\sin x)' + (\cos x)' + 0 \\
      &= 1 \cdot \sin x + x\cos x - \sin x \\
      &= x\cos x
\end{aligned}
$$

The $\sin x$ and $-\sin x$ terms cancel, leaving $x\cos x$ identically.

---

## Why This Exercise Matters

- **Goal Criterion for Integration by Parts:** Always test mentally whether $\int v\,du$ is simpler than $\int u\,dv$. For any product of a polynomial with $\sin x$, $\cos x$, or $e^x$, differentiating the polynomial lowers its degree toward $0$, whereas integrating it moves in the wrong direction.
