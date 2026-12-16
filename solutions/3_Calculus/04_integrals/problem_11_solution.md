# Problem 11: Choose the Method First

## Question

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

---

## Solution

### 1. First Integral: $\int \sin(3x)\,dx$

#### Method Choice and Structural Recognition

- **Chosen method:** **Linear substitution** ($u = 3x$).
- **How it is recognized:** The integrand is a basic trigonometric function $\sin(\cdot)$ evaluated at a **linear inner expression** $u = 3x$, whose derivative $u'(x) = 3$ is a non-zero constant. Whenever an inner function has constant derivative $k$, substituting $u = kx$ ($dx = \frac{1}{k}\,du$) reduces the integral directly to an elementary table integral.

#### Calculation

Let $u = 3x$, so $du = 3\,dx \implies dx = \frac{1}{3}\,du$:

$$
\begin{aligned}
\int \sin(3x)\,dx &= \int \sin u \left(\frac{1}{3}\,du\right) \\
                  &= \frac{1}{3}\int \sin u\,du \\
                  &= -\frac{1}{3}\cos u + C \\
                  &= -\frac{1}{3}\cos(3x) + C
\end{aligned}
$$

*(Check: $\left(-\frac{1}{3}\cos(3x) + C\right)' = -\frac{1}{3}(-\sin(3x))\cdot 3 = \sin(3x)$.)*

---

### 2. Second Integral: $\int x\ln x\,dx$ (Domain $x > 0$)

#### Method Choice and Structural Recognition

- **Chosen method:** **Integration by parts** ($\int u\,dv = uv - \int v\,du$), choosing $u = \ln x$ and $dv = x\,dx$.
- **How it is recognized:** The integrand is a **product** of two different families—an algebraic power $x$ and a logarithm $\ln x$—with no inner composition whose derivative appears outside. Crucially, unlike $\sin x$ or $e^x$, we cannot easily integrate $\ln x$ directly, **whereas differentiating $u = \ln x$ gives $du = \frac{1}{x}\,dx$**, completely eliminating the logarithm and leaving a pure power product!

#### Calculation

For $x > 0$, set:

$$
u = \ln x \implies du = \frac{1}{x}\,dx
$$

$$
dv = x\,dx \implies v = \frac{x^2}{2}
$$

Applying integration by parts:

$$
\begin{aligned}
\int x\ln x\,dx &= \frac{x^2}{2}\ln x - \int \frac{x^2}{2} \cdot \frac{1}{x}\,dx \\
                &= \frac{x^2}{2}\ln x - \frac{1}{2}\int x\,dx \\
                &= \frac{x^2}{2}\ln x - \frac{1}{2} \cdot \frac{x^2}{2} + C \\
                &= \frac{1}{2}x^2\ln x - \frac{1}{4}x^2 + C
\end{aligned}
$$

*(Check: $\left(\frac{1}{2}x^2\ln x - \frac{1}{4}x^2 + C\right)' = x\ln x + \frac{1}{2}x^2 \cdot \frac{1}{x} - \frac{1}{2}x = x\ln x$.)*

---

### 3. Third Integral: $\int \frac{x}{\sqrt{x^2 + 1}}\,dx$

#### Method Choice and Structural Recognition

- **Chosen method:** **Integration by substitution** ($u = x^2 + 1$).
- **How it is recognized:** Under the square root sits the quadratic inner expression $u = x^2 + 1$ (defined and positive for all $x \in \mathbb{R}$). Its derivative is $u'(x) = 2x$, and the numerator $x = \frac{1}{2}(2x)$ is a constant multiple of that derivative! Thus $x\,dx = \frac{1}{2}\,du$ collapses the entire fraction into a simple power $u^{-1/2}$.

#### Calculation

Let $u = x^2 + 1$, so $du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du$:

$$
\begin{aligned}
\int \frac{x}{\sqrt{x^2 + 1}}\,dx &= \int \frac{1}{\sqrt{u}}\left(\frac{1}{2}\,du\right) \\
                                  &= \frac{1}{2}\int u^{-1/2}\,du \\
                                  &= \frac{1}{2} \cdot \frac{u^{1/2}}{\frac{1}{2}} + C \\
                                  &= \sqrt{u} + C \\
                                  &= \sqrt{x^2 + 1} + C
\end{aligned}
$$

*(Check: $\left(\sqrt{x^2 + 1} + C\right)' = \frac{1}{2\sqrt{x^2 + 1}} \cdot (2x) = \frac{x}{\sqrt{x^2 + 1}}$.)*

---

## Summary Comparison of Method Selection

| Integral | Key Structural Clue | Chosen Technique | Role of $x$ Factor |
| :--- | :--- | :--- | :--- |
| $\int \sin(3x)\,dx$ | Linear argument $3x$ inside $\sin(\cdot)$ | Linear substitution $u = 3x$ | Divides by slope $3$ |
| $\int x\ln x\,dx$ | Product $(\mathrm{power}) \times (\mathrm{logarithm})$ | By parts ($u = \ln x$, $dv = x\,dx$) | Integrated to $\frac{1}{2}x^2$, then cancels $\frac{1}{x}$ |
| $\int \frac{x}{\sqrt{x^2+1}}\,dx$ | Outside $x \propto (x^2 + 1)' = 2x$ | Substitution $u = x^2 + 1$ | Absorbed into $x\,dx = \frac{1}{2}\,du$ |

---

## Why This Exercise Matters

- **Flexible Factor Assignment in Integration by Parts:** Compare $\int x\cos x\,dx$ (Problem 8, where $u = x$ is differentiated) with $\int x\ln x\,dx$ (here, where $u = \ln x$ is differentiated and $x$ is integrated!). The guiding principle is never "always differentiate $x$", but rather "differentiate whichever factor simplifies most dramatically."
