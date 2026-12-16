# Problem 4: Substitution as Reversing the Chain Rule

## Question

Compute

$$
\int 2x(x^2+1)^4\,dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

---

## Solution

### 1. Recognizing the Substitution Candidate $u$ and Its Derivative

Inspecting the integrand $2x(x^2 + 1)^4$, notice that it contains a nested composition $(x^2 + 1)^4$ multiplied on the outside by $2x$:
- **Candidate for the new variable $u$:** Choose the inner expression inside the $4$-th power:

$$
u = g(x) = x^2 + 1
$$

- **Checking its derivative:** Differentiating $u = x^2 + 1$ with respect to $x$ gives:

$$
\frac{du}{dx} = 2x \implies du = 2x\,dx
$$

The factor $2x$ multiplying $(x^2 + 1)^4\,dx$ is **the exact derivative $g'(x)$** of the inner function $g(x) = x^2 + 1$! Thus the integrand has the exact chain-rule derivative structure $h'(g(x)) \cdot g'(x)$, which is why substitution simplifies it in a single step.

---

### 2. Computing the Integral by Substitution

Grouping $2x\,dx = du$ and replacing $x^2 + 1$ by $u$:

$$
\begin{aligned}
\int 2x(x^2 + 1)^4\,dx &= \int (x^2 + 1)^4 (2x\,dx) \\
                       &= \int u^4\,du \\
                       &= \frac{u^5}{5} + C
\end{aligned}
$$

Substituting $u = x^2 + 1$ back in terms of the original variable $x$ yields:

$$
\int 2x(x^2 + 1)^4\,dx = \frac{1}{5}(x^2 + 1)^5 + C
$$

---

### 3. Verification by Differentiation (Chain Rule)

Differentiating $F(x) = \frac{1}{5}(x^2 + 1)^5 + C$ using the chain rule:

$$
\begin{aligned}
F'(x) &= \frac{1}{5} \cdot 5(x^2 + 1)^4 \cdot (x^2 + 1)' + 0 \\
      &= (x^2 + 1)^4 (2x) \\
      &= 2x(x^2 + 1)^4
\end{aligned}
$$

Notice how the chain rule brings down the outer exponent $5$ (canceling $\frac{1}{5}$) and multiplies by the inner derivative $2x$—the exact reverse of the substitution steps performed above.

---

## Why This Exercise Matters

- **Chain Rule in Reverse:** Integration by substitution $\int f(g(x))g'(x)\,dx = \int f(u)\,du$ is not a separate trick; it is literally the chain rule $\left(F(g(x))\right)' = F'(g(x))g'(x)$ read from right to left.
- **Efficiency over Expansion:** Expanding $(x^2 + 1)^4$ into $x^8 + 4x^6 + 6x^4 + 4x^2 + 1$ and multiplying by $2x$ is possible for exponent $4$ (and completely impractical for exponent $40$), whereas $u = x^2 + 1$ handles any power $(x^2 + 1)^n$ effortlessly.
