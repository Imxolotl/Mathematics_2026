# Problem 14: Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2, & x\ge0, \\
ax, & x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

---

## Solution

### 1. Continuity of $f$ at $x = 0$

A function $f$ is continuous at $x = 0$ if and only if $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0)$. Computing all three quantities:
1. **Function value at $x = 0$** (from the $x \ge 0$ branch):

$$
f(0) = 0^2 = 0
$$

2. **Right-hand limit** ($x \to 0^+$, using $f(x) = x^2$):

$$
\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0
$$

3. **Left-hand limit** ($x \to 0^-$, using $f(x) = ax$):

$$
\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} (ax) = a \cdot 0 = 0
$$

Because $0 = 0 = 0$ holds regardless of the choice of $a$, **$f$ is continuous at $x = 0$ for every real number $a \in \mathbb{R}$**.

---

### 2. One-Sided Derivatives at $x = 0$

Using $f(0) = 0$, we compute the right-hand derivative $f'_+(0)$ and left-hand derivative $f'_-(0)$ directly from the limit definitions:

#### 1. Right-Hand Derivative ($h \to 0^+$, so $h > 0$ and $f(h) = h^2$)

$$
\begin{aligned}
f'_+(0) &= \lim_{h\to 0^+}\frac{f(0 + h) - f(0)}{h} \\
        &= \lim_{h\to 0^+}\frac{h^2 - 0}{h} \\
        &= \lim_{h\to 0^+} h \\
        &= 0
\end{aligned}
$$

#### 2. Left-Hand Derivative ($h \to 0^-$, so $h < 0$ and $f(h) = ah$)

$$
\begin{aligned}
f'_-(0) &= \lim_{h\to 0^-}\frac{f(0 + h) - f(0)}{h} \\
        &= \lim_{h\to 0^-}\frac{ah - 0}{h} \\
        &= \lim_{h\to 0^-} a \\
        &= a
\end{aligned}
$$

#### Summary of One-Sided Derivatives

- Both one-sided derivatives $f'_-(0) = a$ and $f'_+(0) = 0$ **exist as finite numbers for all $a \in \mathbb{R}$**.
- They **agree** ($f'_-(0) = f'_+(0)$) if and only if:

$$
a = 0
$$

---

### 3. Differentiability of $f$ at $x = 0$

By definition, the two-sided derivative $f'(0) = \lim_{h\to 0}\frac{f(h) - f(0)}{h}$ exists if and only if both one-sided derivatives exist, are finite, and are equal ($f'_-(0) = f'_+(0)$).

Therefore, $f$ is **differentiable at $x = 0$ if and only if $a = 0$**, in which case $f'(0) = 0$. For every $a \neq 0$, $f$ is **not differentiable** at $x = 0$.

---

### 4. Why Continuity Alone Is Not Sufficient for Differentiability

1. **Continuity Only Prevents Breaks (Jumps), Not Sharp Corners:**
   Continuity at $x = 0$ requires only that the two pieces meet at the **same point** $(0, 0)$. For every $a \in \mathbb{R}$, the half-line $y = ax$ ($x < 0$) terminates at $(0, 0)$, where the half-parabola $y = x^2$ ($x \ge 0$) begins, so you can draw the graph without lifting your pen.
2. **Differentiability Additionally Requires Matching Slopes (Smoothness):**
   For a unique tangent line to exist at $(0, 0)$, the two pieces must also meet with the **same incoming and outgoing slope**. Here the right-hand parabolic piece leaves $(0, 0)$ horizontally with slope $f'_+(0) = 0$, whereas the left-hand linear piece arrives at $(0, 0)$ with constant slope $f'_-(0) = a$. Whenever $a \neq 0$, the slope jumps abruptly from $a$ to $0$ at the origin, creating a sharp **corner** (kink) with two different one-sided tangent lines rather than one smooth tangent line.

---

## Verification and Consistency Checks

### Summary Table Across Parameter $a$

| Parameter Value | Continuous at $x = 0$? | $f'_-(0)$ | $f'_+(0)$ | Differentiable at $x = 0$? | Geometric Feature at $(0, 0)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $a = 0$ | Yes ($0 = 0$) | $0$ | $0$ | **Yes** ($f'(0) = 0$) | Smooth horizontal transition |
| $a \neq 0$ (e.g., $a = 1$ or $a = -1$) | Yes ($0 = 0$) | $a$ | $0$ | **No** ($a \neq 0$) | Sharp corner at $(0, 0)$ |

---

## Why This Exercise Matters

- **One-Way Implication ($\mathrm{Differentiable} \implies \mathrm{Continuous}$, Not Conversely):** Every differentiable function is continuous, but this entire family ($a \neq 0$) provides concrete counterexamples showing that a continuous function need not be differentiable.
