# Problem 13: A Logarithm and an Asymptote

## Question

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

---

## Solution

### 1. Domain, Zeros, and Sign of $f(x)$

- **Domain:** Given explicitly by the requirement of $\ln x$:

$$
D_f = (0, \infty)
$$

  (No symmetry exists since $D_f$ lies entirely to the right of $0$.)
- **Zero ($x$-intercept):** For $x > 0$, $\frac{\ln x}{x} = 0 \iff \ln x = 0 \iff x = 1$, giving the unique intercept $(1, 0)$.
- **Sign:**
  - On $(0, 1)$: $\ln x < 0$ and $x > 0 \implies f(x) < 0$.
  - On $(1, \infty)$: $\ln x > 0$ and $x > 0 \implies f(x) > 0$.

---

### 2. Behavior at Both Ends of the Domain (Asymptotes)

#### 1. Left Boundary $x \to 0^+$ (Vertical Asymptote)

As $x \to 0^+$, we have $\ln x \to -\infty$ and $\frac{1}{x} \to +\infty$. This is **not** an indeterminate form—it is the product $(-\infty) \cdot (+\infty) = -\infty$:

$$
\lim_{x\to 0^+}\frac{\ln x}{x} = \lim_{x\to 0^+}\left(\ln x \cdot \frac{1}{x}\right) = -\infty
$$

Therefore, the positive $y$-axis **$x = 0$ is a vertical asymptote** (the curve plunges to $-\infty$ along the negative $y$-axis).

#### 2. Right Boundary $x \to +\infty$ (Horizontal Asymptote)

As $x \to +\infty$, both $\ln x \to +\infty$ and $x \to +\infty$ ($\frac{\infty}{\infty}$), but any positive power of $x$ outgrows $\ln x$. Explicitly, setting $x = e^t$ (so $t = \ln x \to +\infty$ as $x \to +\infty$) reduces this limit directly to Problem 5 ($\lim_{t\to\infty}\frac{t}{e^t} = 0$):

$$
\lim_{x\to\infty}\frac{\ln x}{x} = \lim_{t\to\infty}\frac{t}{e^t} = 0
$$

Since $f(x) > 0$ for $x > 1$, $f(x) \to 0^+$ from above, so **$y = 0$ is a horizontal asymptote as $x \to +\infty$**.

---

### 3. First Derivative, Monotonicity, and Maximum

Applying the quotient rule for $x > 0$:

$$
\begin{aligned}
f'(x) &= \frac{\left(\frac{1}{x}\right)x - (\ln x)(1)}{x^2} \\
      &= \frac{1 - \ln x}{x^2}
\end{aligned}
$$

Since $x^2 > 0$ for all $x > 0$, the sign of $f'(x)$ matches $1 - \ln x$:
- **Critical point:** $1 - \ln x = 0 \iff \ln x = 1 \iff x = e \approx 2.718$.
- **On $(0, e)$:** $\ln x < 1 \implies f'(x) > 0 \implies f$ is **strictly increasing on $(0, e]$**.
- **On $(e, \infty)$:** $\ln x > 1 \implies f'(x) < 0 \implies f$ is **strictly decreasing on $[e, \infty)$**.
- **Global and local maximum:** At $x = e$,

$$
f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.3679 \implies \left(e, \frac{1}{e}\right)
$$

  Thus the range of $f$ is $\left(-\infty, \frac{1}{e}\right]$.

---

### 4. Second Derivative, Convexity, and Inflection Point

Differentiating $f'(x) = \frac{1 - \ln x}{x^2}$ for $x > 0$:

$$
\begin{aligned}
f''(x) &= \frac{\left(-\frac{1}{x}\right)x^2 - (1 - \ln x)(2x)}{x^4} \\
       &= \frac{-x - 2x + 2x\ln x}{x^4} \\
       &= \frac{2\ln x - 3}{x^3}
\end{aligned}
$$

Setting $f''(x) = 0$ gives $\ln x = \frac{3}{2} \iff x = e^{3/2} = e\sqrt{e} \approx 4.4817$:
- **Concave** ($f''(x) < 0$, $\cap$): on $\left(0, e^{3/2}\right)$.
- **Convex** ($f''(x) > 0$, $\cup$): on $\left(e^{3/2}, \infty\right)$.
- **Inflection point:** $\left(e^{3/2},\ \frac{3}{2e^{3/2}}\right) \approx (4.48, 0.335)$.

---

### 5. Which Information Is Necessary for a Correct Sketch — and Sketch

To draw a faithful graph of $f(x) = \frac{\ln x}{x}$, **five pieces of information are indispensable**:
1. **Domain $x > 0$ and vertical asymptote $\lim_{x\to 0^+} f(x) = -\infty$** (shows nothing exists left of $x = 0$, and the curve rises from $-\infty$ near the $y$-axis rather than starting at $(0, 0)$).
2. **Unique zero $(1, 0)$** (pins down where the curve crosses the $x$-axis).
3. **Global maximum $\left(e, \frac{1}{e}\right)$** (places the single rounded peak to the right of $x = 1$).
4. **Horizontal asymptote $\lim_{x\to\infty} f(x) = 0^+$** (prevents drawing the curve dipping back below the $x$-axis for $x > e$).
5. **Inflection point at $x = e^{3/2} \approx 4.48$** (shows where the curve switches from arching downward over the peak to leveling out smoothly above $y = 0$).

```text
          y
          ^
    1/e - + - - - - - - - * (e, 1/e) Global Max (approx (2.72, 0.37))
          |            . ' ' .
          |          /         o (e^(3/2), 3/(2e^(3/2))) Inflection
          |        /             ' - . _
    ------+-------*----------------------+------------------> x
        0 |     (1,0)                    e       e^(3/2)
          |    /
          |   |
          |  |   <- Vertical asymptote x = 0 (f(x) -> -infinity)
```

---

## Why This Exercise Matters

- **Bonus Consequence ($e^\pi > \pi^e$):** Because $f(x) = \frac{\ln x}{x}$ achieves its strict global maximum at $x = e$ and strictly decreases on $[e, \infty)$, we have $\frac{\ln e}{e} > \frac{\ln\pi}{\pi}$ (since $\pi > e$), so $\pi\ln e > e\ln\pi \implies e^\pi > \pi^e$ without a calculator!
