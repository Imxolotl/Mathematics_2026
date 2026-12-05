# Problem 5: An Exponential Function with a Maximum

## Question

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

---

## Solution

### 1. Domain and First Derivative

Both $x$ and $e^{-x}$ are defined and differentiable for all real numbers, so $D_f = \mathbb{R}$. Applying the product rule together with the chain rule $(e^{-x})' = -e^{-x}$:

$$
\begin{aligned}
f'(x) &= (x)' e^{-x} + x\left(e^{-x}\right)' \\
      &= 1 \cdot e^{-x} + x\left(-e^{-x}\right) \\
      &= (1 - x)e^{-x}
\end{aligned}
$$

---

### 2. Monotonicity and Extrema

Because the exponential factor $e^{-x}$ is **strictly positive for every $x \in \mathbb{R}$** ($e^{-x} > 0$), the sign of $f'(x)$ is determined solely by the linear factor $(1 - x)$:

1. **Critical point:**

$$
f'(x) = 0 \iff 1 - x = 0 \iff x = 1
$$

2. **Sign of $f'(x)$ and monotonicity:**
   - For $x < 1$: $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing** on $(-\infty, 1]$.
   - For $x > 1$: $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing** on $[1, \infty)$.

3. **Maximum:**
   Because $f$ increases on $(-\infty, 1]$ and decreases on $[1, \infty)$, $f$ attains both a **local maximum and its strict global maximum** at $x = 1$, with value:

$$
f(1) = 1 \cdot e^{-1} = \frac{1}{e} \approx 0.3679
$$

*(There is no local or global minimum: as $x \to -\infty$, $x \to -\infty$ and $e^{-x} \to +\infty$, so $\lim_{x\to -\infty} x e^{-x} = -\infty$.)*

---

### 3. Behavior as $x \to \infty$ and Its Effect on the Right-Hand Shape

#### Evaluating $\lim_{x\to\infty} x e^{-x}$

Rewriting $x e^{-x} = \frac{x}{e^x}$ shows an $\frac{\infty}{\infty}$ competition between linear growth $x$ in the numerator and exponential growth $e^x$ in the denominator. For $x > 0$, the Maclaurin bound $e^x > 1 + x + \frac{1}{2}x^2 > \frac{1}{2}x^2$ gives:

$$
0 < \frac{x}{e^x} < \frac{x}{\frac{1}{2}x^2} = \frac{2}{x}
$$

Since $\lim_{x\to\infty}\frac{2}{x} = 0$, the Squeeze Theorem yields:

$$
\lim_{x\to\infty} x e^{-x} = 0
$$

so **$y = 0$ is a horizontal asymptote as $x \to +\infty$**.

#### How This Limit Shapes the Right-Hand Side of the Graph

Knowing only that $f$ is decreasing for $x > 1$ leaves open *how* $f(x)$ decreases—a decreasing curve could plunge indefinitely to $-\infty$ (like a downward parabola $1 - (x - 1)^2$) or level off toward a finite floor. The limit $\lim_{x\to\infty} f(x) = 0$, combined with $f(x) = x e^{-x} > 0$ for all $x > 0$, dictates three key geometric features on $[1, \infty)$:
1. **No Second Crossing of the $x$-Axis:** After passing $(0, 0)$ and peaking at $\left(1, \frac{1}{e}\right)$, the graph stays strictly above the $x$-axis forever.
2. **Asymptotic Flattening Toward $y = 0$:** As $x \to \infty$, both the height $f(x) \to 0^+$ and the slope $f'(x) = (1 - x)e^{-x} \to 0^-$, so the curve approaches the positive $x$-axis tangentially from above.
3. **Forced Change of Curvature (Inflection Point):** To transition from curving downward over the rounded peak at $x = 1$ (concave down) to flattening horizontally above $y = 0$ (concave up), the graph must bend back at an inflection point—indeed, $f''(x) = (x - 2)e^{-x} = 0$ at $x = 2$, $\left(2, \frac{2}{e^2}\right)$.

---

## Verification and Consistency Checks

### Table of Key Points on $y = x e^{-x}$

| $x$ | $-1$ | $0$ | $1$ (Global Max) | $2$ (Inflection) | $5$ | $10$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $f(x) = xe^{-x}$ | $-e \approx -2.718$ | $0$ | $\frac{1}{e} \approx 0.368$ | $\frac{2}{e^2} \approx 0.271$ | $\frac{5}{e^5} \approx 0.034$ | $\frac{10}{e^{10}} \approx 0.00045$ |

---

## Why This Exercise Matters

- **Derivatives Alone Don't Draw Tails:** Combining $f'(x) < 0$ on $(1, \infty)$ with $\lim_{x\to\infty} f(x) = 0$ distinguishes bounded asymptotic decay from unbounded descent to $-\infty$.
