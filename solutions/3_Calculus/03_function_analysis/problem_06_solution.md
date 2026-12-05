# Problem 6: A Logarithmic Function

## Question

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

---

## Solution

### 1. Domain — Why the Analysis Must Begin Here

The terms $-x + 1$ are defined for all real $x$, whereas the natural logarithm $\ln x$ is defined **if and only if $x > 0$**. Therefore, the domain of $f$ is:

$$
D_f = (0, \infty)
$$

#### Why Starting with the Domain Is Essential

1. **The Derivative Formula Looks Algebraically Larger Than $D_f$:**
   Differentiating $f(x) = \ln x - x + 1$ gives $f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}$. Viewed purely as a rational expression, $\frac{1 - x}{x}$ can be evaluated at negative numbers (such as $x = -2$, giving $-\frac{3}{2}$), **even though $f(x)$ does not exist anywhere on $(-\infty, 0]$**! Without establishing $D_f = (0, \infty)$ first, one might mistakenly build a sign chart on $(-\infty, 0)$ for a nonexistent branch of $f$.
2. **Positivity of $x$ Simplifies Sign Analysis Immediately:**
   Knowing $x \in (0, \infty)$ guarantees from the outset that the denominator $x$ of $f'(x) = \frac{1 - x}{x}$ is **strictly positive**, so the sign of $f'(x)$ reduces immediately to the sign of $1 - x$.

---

### 2. Derivative, Monotonicity, and Global Maximum on $(0, \infty)$

For $x > 0$, differentiate $f(x) = \ln x - x + 1$:

$$
\begin{aligned}
f'(x) &= \frac{1}{x} - 1 \\
      &= \frac{1 - x}{x}
\end{aligned}
$$

Setting $f'(x) = 0$ on $(0, \infty)$ gives the unique critical point:

$$
\frac{1 - x}{x} = 0 \iff 1 - x = 0 \iff x = 1
$$

Since $x > 0$ everywhere on $D_f$:
- **On $(0, 1)$:** $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing** on $(0, 1]$.
- **At $x = 1$:** $f'(1) = 0$, and $f$ attains its **strict global maximum**:

$$
f(1) = \ln 1 - 1 + 1 = 0 - 1 + 1 = 0
$$

- **On $(1, \infty)$:** $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing** on $[1, \infty)$.

---

### 3. Finding All Zeros of $f$ Using Monotonicity

Notice that the transcendental equation $\ln x - x + 1 = 0$ ($\ln x = x - 1$) cannot be solved by elementary algebraic isolation of $x$. Instead, our monotonicity analysis solves it **completely and rigorously**:

1. At $x = 1$, direct substitution gives $f(1) = \ln 1 - 1 + 1 = 0$, so $x = 1$ is a zero.
2. On $(0, 1)$, $f$ is strictly increasing up to $f(1) = 0$, which forces $f(x) < f(1) = 0$ for every $x \in (0, 1)$.
3. On $(1, \infty)$, $f$ is strictly decreasing down from $f(1) = 0$, which forces $f(x) < f(1) = 0$ for every $x \in (1, \infty)$.

Therefore, $f(x) < 0$ for every $x \in (0, \infty) \setminus \{1\}$, proving that **$x = 1$ is the unique zero of $f$**.

---

## Verification and Consistency Checks

### Boundary Limits and Fundamental Logarithm Inequality

- As $x \to 0^+$: $\ln x \to -\infty$ and $-x + 1 \to 1$, so $\lim_{x\to 0^+} f(x) = -\infty$ (vertical asymptote $x = 0$).
- As $x \to +\infty$: $x$ outgrows $\ln x$, so $\lim_{x\to\infty}(\ln x - x + 1) = -\infty$.
- Testing sample points: $f\left(\frac{1}{e}\right) = -1 - \frac{1}{e} + 1 = -\frac{1}{e} < 0$ and $f(e) = 1 - e + 1 = 2 - e \approx -0.718 < 0$, consistent with $f(x) \le 0$ everywhere on $(0, \infty)$.

---

## Why This Exercise Matters

- **Proving Inequalities and Root Uniqueness via Calculus:** Showing that $f(x) = \ln x - x + 1$ has strict global maximum $f(1) = 0$ proves the celebrated inequality $\ln x \le x - 1$ for all $x > 0$ (with equality if and only if $x = 1$)—the geometric statement that the tangent line $y = x - 1$ to $y = \ln x$ at $(1, 0)$ lies above the concave curve $y = \ln x$ everywhere!
