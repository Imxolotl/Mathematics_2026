# Problem 9: An Oblique Asymptote

## Question

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

---

## Solution

### 1. Domain and Polynomial Division

The rational function $f(x) = \frac{x^2 + 1}{x - 1}$ has domain $D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, \infty)$. Because the degree of the numerator ($\deg = 2$) exceeds the degree of the denominator ($\deg = 1$) by exactly $1$, dividing $x^2 + 1$ by $x - 1$ produces a linear quotient plus a proper rational remainder.

Performing polynomial division (or equivalently writing $x^2 + 1 = (x^2 - 1) + 2 = (x - 1)(x + 1) + 2$):

$$
\begin{aligned}
f(x) = \frac{x^2 + 1}{x - 1} &= \frac{(x - 1)(x + 1) + 2}{x - 1} \\
                             &= x + 1 + \frac{2}{x - 1}, \qquad x \neq 1
\end{aligned}
$$

Here:
- **Linear quotient:** $q(x) = x + 1$
- **Remainder term:** $R(x) = \frac{2}{x - 1}$ (constant remainder $2$ over divisor $x - 1$)

---

### 2. Vertical Asymptote at $x = 1$

Near the excluded point $x = 1$, the linear part $x + 1$ approaches $2$, while the remainder fraction $\frac{2}{x - 1}$ blows up to $\pm\infty$:
- Left-hand limit ($x \to 1^-$, so $x - 1 < 0$):

$$
\lim_{x\to 1^-}\left(x + 1 + \frac{2}{x - 1}\right) = -\infty
$$

- Right-hand limit ($x \to 1^+$, so $x - 1 > 0$):

$$
\lim_{x\to 1^+}\left(x + 1 + \frac{2}{x - 1}\right) = +\infty
$$

Therefore, the vertical line **$x = 1$ is a vertical asymptote**.

---

### 3. Horizontal vs. Oblique Asymptote and Why the Remainder Term Vanishes

#### 1. Absence of Horizontal Asymptotes

As $x \to +\infty$, $x + 1 \to +\infty$, and as $x \to -\infty$, $x + 1 \to -\infty$, so $\lim_{x\to\pm\infty} f(x) = \pm\infty$. Hence there is **no horizontal asymptote**.

#### 2. Why the Remainder Term $\frac{2}{x - 1}$ Vanishes for Large $|x|$

Consider the vertical difference between the graph $y = f(x)$ and the straight line $y = x + 1$:

$$
f(x) - (x + 1) = \frac{2}{x - 1}
$$

Why does $\frac{2}{x - 1} \to 0$ as $x \to \pm\infty$?
- The numerator $2$ is a **fixed constant** (degree $0$), whereas the denominator $x - 1$ grows unboundedly in magnitude ($|x - 1| \to \infty$ as $|x| \to \infty$).
- Dividing a fixed constant $2$ by an arbitrarily large quantity produces a quotient arbitrarily close to $0$:

$$
\lim_{x\to\pm\infty}\left[f(x) - (x + 1)\right] = \lim_{x\to\pm\infty}\frac{2}{x - 1} = 0
$$

#### 3. Conclusion: Oblique Asymptote

By definition, a line $y = mx + b$ ($m \neq 0$) is an **oblique (slant) asymptote** if $\lim_{x\to\infty}[f(x) - (mx + b)] = 0$ (or as $x \to -\infty$). Because $\lim_{x\to\pm\infty}[f(x) - (x + 1)] = 0$, the line

$$
y = x + 1
$$

is the **oblique asymptote** of $f(x)$ at both $-\infty$ and $+\infty$. Moreover, the sign of the remainder $\frac{2}{x - 1}$ tells us which side of the asymptote the graph lies on:
- For $x > 1$ (including $x \to +\infty$): $\frac{2}{x - 1} > 0$, so $f(x)$ approaches $y = x + 1$ **from above**.
- For $x < 1$ (including $x \to -\infty$): $\frac{2}{x - 1} < 0$, so $f(x)$ approaches $y = x + 1$ **from below**.

---

## Verification and Consistency Checks

### Checking via the Standard Limit Formulas $m = \lim\frac{f(x)}{x}$ and $b = \lim(f(x) - mx)$

1. Slope $m$:

$$
m = \lim_{x\to\pm\infty}\frac{f(x)}{x} = \lim_{x\to\pm\infty}\frac{x^2 + 1}{x^2 - x} = 1
$$

2. Intercept $b$:

$$
b = \lim_{x\to\pm\infty}\left(\frac{x^2 + 1}{x - 1} - x\right) = \lim_{x\to\pm\infty}\frac{x^2 + 1 - (x^2 - x)}{x - 1} = \lim_{x\to\pm\infty}\frac{x + 1}{x - 1} = 1
$$

giving $y = mx + b = x + 1$, in exact agreement with polynomial division.

---

## Why This Exercise Matters

- **Degree-Difference Rule ($\deg P - \deg Q = 1$):** Whenever a rational function $\frac{P(x)}{Q(x)}$ has numerator degree exactly $1$ higher than denominator degree, polynomial long division $f(x) = (mx + b) + \frac{r(x)}{Q(x)}$ ($\deg r < \deg Q$) exposes the oblique asymptote $y = mx + b$ and the vanishing error term $\frac{r(x)}{Q(x)} \to 0$ in one step.
