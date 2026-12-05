# Problem 4: A Function with Two Vertical Asymptotes

## Question

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

---

## Solution

### 1. Domain and Symmetry

Factoring the denominator gives $x^2 - 1 = (x - 1)(x + 1)$, which vanishes at $x = -1$ and $x = 1$. Removing these two points splits the domain into **three disjoint open intervals**:

$$
D_f = \mathbb{R} \setminus \{-1, 1\} = (-\infty, -1) \cup (-1, 1) \cup (1, \infty)
$$

Notice also that $f(-x) = \frac{1}{(-x)^2 - 1} = \frac{1}{x^2 - 1} = f(x)$, so $f$ is an **even function** (symmetric across the $y$-axis), with no zeros since the numerator $1$ is never $0$.

---

### 2. Sign of $f(x)$ on Each Interval

Because the numerator is $1 > 0$, the sign of $f(x)$ matches the sign of $x^2 - 1 = (x + 1)(x - 1)$:
- On $(-\infty, -1)$: $x^2 > 1 \implies x^2 - 1 > 0 \implies f(x) > 0$.
- On $(-1, 1)$: $x^2 < 1 \implies x^2 - 1 < 0 \implies f(x) < 0$.
- On $(1, \infty)$: $x^2 > 1 \implies x^2 - 1 > 0 \implies f(x) > 0$.

---

### 3. Vertical and Horizontal Asymptotes

1. **Near $x = -1$:** Using the signs established above:

$$
\lim_{x\to -1^-}\frac{1}{x^2 - 1} = +\infty, \qquad \lim_{x\to -1^+}\frac{1}{x^2 - 1} = -\infty
$$

   Hence **$x = -1$ is a vertical asymptote**.

2. **Near $x = 1$:**

$$
\lim_{x\to 1^-}\frac{1}{x^2 - 1} = -\infty, \qquad \lim_{x\to 1^+}\frac{1}{x^2 - 1} = +\infty
$$

   Hence **$x = 1$ is a vertical asymptote**.

3. **At $\pm\infty$:**

$$
\lim_{x\to\pm\infty}\frac{1}{x^2 - 1} = 0
$$

   Hence **$y = 0$ (the $x$-axis) is a horizontal asymptote** at both $-\infty$ and $+\infty$.

---

### 4. Derivative, Monotonicity, and Extrema

Writing $f(x) = (x^2 - 1)^{-1}$ and applying the chain rule on $D_f$:

$$
\begin{aligned}
f'(x) &= -(x^2 - 1)^{-2} \cdot (2x) \\
      &= -\frac{2x}{(x^2 - 1)^2}
\end{aligned}
$$

Since $(x^2 - 1)^2 > 0$ for all $x \neq \pm 1$, the sign of $f'(x)$ is the sign of $-2x$, with a single critical point at $x = 0 \in (-1, 1)$:

| Interval / Point | Sign of $f(x)$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :--- | :--- | :--- |
| $(-\infty, -1)$ | $+$ | $+$ | Strictly increasing from $0^+$ to $+\infty$ |
| $x = -1$ | undefined | undefined | Vertical asymptote $x = -1$ |
| $(-1, 0)$ | $-$ | $+$ | Strictly increasing from $-\infty$ to $-1$ |
| $x = 0$ | $-$ | $0$ | **Local maximum:** $f(0) = -1$ |
| $(0, 1)$ | $-$ | $-$ | Strictly decreasing from $-1$ to $-\infty$ |
| $x = 1$ | undefined | undefined | Vertical asymptote $x = 1$ |
| $(1, \infty)$ | $+$ | $-$ | Strictly decreasing from $+\infty$ to $0^+$ |

---

### 5. Why Each Interval of the Domain Must Be Analyzed Separately

1. **The Mean Value Theorem Requires a Connected Interval:**
   The theorem "$f'(x) > 0 \implies f$ is strictly increasing" relies on applying the Mean Value Theorem $f(b) - f(a) = f'(c)(b - a)$ on a closed interval $[a, b]$ where $f$ is continuous and differentiable everywhere inside. If $a$ and $b$ lie on opposite sides of an asymptote (such as $a = -2 < -1 < b = -0.5$), no such continuous interval $[a, b] \subset D_f$ exists!
2. **Concrete Contradiction If Intervals Are Merged:**
   Notice that $f'(x) > 0$ on $(-\infty, -1)$ **and** $f'(x) > 0$ on $(-1, 0)$. Yet if you mistakenly claimed "$f$ is increasing on $(-\infty, -1) \cup (-1, 0)$", pick $-2 < -0.5$:

$$
f(-2) = \frac{1}{4 - 1} = \frac{1}{3} > -\frac{4}{3} = \frac{1}{0.25 - 1} = f(-0.5)
$$

   Even though $-2 < -0.5$ and $f' > 0$ at every defined point, $f(-2) > f(-0.5)$ because the graph jumps from $+\infty$ down to $-\infty$ across the asymptote $x = -1$! Thus monotonicity holds **on $(-\infty, -1)$ and on $(-1, 0]$ separately**, never on their union.

---

## Verification and Consistency Checks

### Even-Symmetry Check Across Branches

Reflecting the strictly increasing left branch $(-\infty, -1)$ across the $y$-axis produces the strictly decreasing right branch $(1, \infty)$, and reflecting the rising half $(-1, 0]$ across $x = 0$ produces the falling half $[0, 1)$ below the arch peak $(0, -1)$.

---

## Why This Exercise Matters

- **Never Write "Increasing on $I_1 \cup I_2$":** Always list separate intervals of monotonicity ("increasing on $I_1$ and on $I_2$") whenever discontinuities separate them.
