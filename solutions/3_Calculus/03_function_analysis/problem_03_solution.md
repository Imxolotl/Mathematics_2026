# Problem 3: A Rational Function

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

---

## Solution

### 1. Domain and Intercepts (Zeros)

1. **Domain:**
   The denominator vanishes when $x - 2 = 0 \iff x = 2$. Hence:

$$
D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty)
$$

2. **Zeros ($x$-intercepts):**
   For $x \neq 2$, a fraction equals zero if and only if its numerator equals zero:

$$
f(x) = 0 \iff x + 1 = 0 \iff x = -1
$$

   Since $-1 \in D_f$, the unique zero of $f$ is $x = -1$, giving the $x$-intercept $(-1, 0)$. (Also, at $x = 0$, the $y$-intercept is $f(0) = -\frac{1}{2}$, giving $\left(0, -\frac{1}{2}\right)$.)

---

### 2. Vertical and Horizontal Asymptotes

#### 1. Vertical Asymptote at $x = 2$

As $x \to 2$, the numerator approaches $2 + 1 = 3 > 0$, while the denominator $x - 2 \to 0$:
- Left-hand limit ($x \to 2^-$, so $x - 2 < 0$):

$$
\lim_{x\to 2^-}\frac{x + 1}{x - 2} = -\infty
$$

- Right-hand limit ($x \to 2^+$, so $x - 2 > 0$):

$$
\lim_{x\to 2^+}\frac{x + 1}{x - 2} = +\infty
$$

Therefore, the vertical line **$x = 2$ is a vertical asymptote**.

#### 2. Horizontal Asymptote at $x \to \pm\infty$

Dividing numerator and denominator by $x$ for $x \neq 0$:

$$
\lim_{x\to\pm\infty}\frac{x + 1}{x - 2} = \lim_{x\to\pm\infty}\frac{1 + \frac{1}{x}}{1 - \frac{2}{x}} = \frac{1 + 0}{1 - 0} = 1
$$

Therefore, the horizontal line **$y = 1$ is a horizontal asymptote** at both $-\infty$ and $+\infty$. (Since a horizontal asymptote exists in both directions, there is no oblique asymptote.)

---

### 3. Derivative, Monotonicity, and Extrema

Applying the quotient rule for $x \neq 2$:

$$
\begin{aligned}
f'(x) &= \frac{1 \cdot (x - 2) - (x + 1) \cdot 1}{(x - 2)^2} \\
      &= \frac{x - 2 - x - 1}{(x - 2)^2} \\
      &= -\frac{3}{(x - 2)^2}
\end{aligned}
$$

For every $x \neq 2$, $(x - 2)^2 > 0$, so:

$$
f'(x) = -\frac{3}{(x - 2)^2} < 0 \qquad \mathrm{for\ all}\ x \in (-\infty, 2) \cup (2, \infty)
$$

- **Monotonicity:** $f$ is **strictly decreasing on $(-\infty, 2)$** and **strictly decreasing on $(2, \infty)$**.
- **Extrema:** Because $f'(x)$ is never zero, $f$ has **no local extrema**.

---

### 4. Sketch of the Graph

Rewriting $f(x) = \frac{(x - 2) + 3}{x - 2} = 1 + \frac{3}{x - 2}$ confirms that the graph is a rectangular hyperbola centered at $(2, 1)$, lying below $y = 1$ for $x < 2$ and above $y = 1$ for $x > 2$:

```text
                  y
                  ^
                  |         :      |
                  |         :      |  Right branch (x > 2):
                  |         :       \ decreases from +inf toward y = 1
                  |         :        \
                  |         :         * (5, 2)
                  |         :           ' - . _
            1 - - + - - - - + - - - - - - - - - - - - -   <- Horizontal asymptote y = 1
      _ . - '     |         :
  - -'    (-1,0)  |         :
    ------*-------+---------+-------------------------> x
                0 * (0,-1/2):
                  |   \     :
                  |    \    :  Left branch (x < 2):
                  |     |   :  decreases from y = 1 toward -inf
                  |     |   :
                            ^
                    Vertical asymptote x = 2
```

---

## Verification and Consistency Checks

### Consistency of Intercepts, Limits, and Monotonicity

- On $(-\infty, 2)$: as $x$ increases from $-\infty$ to $2^-$, $f(x)$ drops continuously from $1^-$ through $(-1, 0)$ and $\left(0, -\frac{1}{2}\right)$ to $-\infty$—every single piece of data agrees!
- On $(2, \infty)$: as $x$ increases from $2^+$ to $+\infty$, $f(x)$ drops continuously from $+\infty$ through $(3, 4)$ and $(5, 2)$ down toward $1^+$.

---

## Why This Exercise Matters

- **Homographic Function Blueprint:** Rewriting $\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$ reveals the horizontal shift $+2$ (vertical asymptote $x = 2$), the vertical shift $+1$ (horizontal asymptote $y = 1$), and the derivative $-\frac{3}{(x - 2)^2}$ simultaneously.
