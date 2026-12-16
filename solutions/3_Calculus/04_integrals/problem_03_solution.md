# Problem 3: Recognizing Basic Antiderivatives

## Question

Compute

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

---

## Solution

### 1. Matching Each Term with a Known Derivative Formula

By linearity of the indefinite integral, we integrate term by term on $\mathbb{R}$, matching each elementary function with the derivative formula it reverses:

1. **Exponential term $2e^x$:**
   - Known derivative: $\left(e^x\right)' = e^x$
   - Corresponding antiderivative: $\int 2e^x\,dx = 2e^x$

2. **Cosine term $3\cos x$:**
   - Known derivative: $(\sin x)' = \cos x$
   - Corresponding antiderivative: $\int 3\cos x\,dx = 3\sin x$

3. **Sine term $-4\sin x$:**
   - Known derivative: $(\cos x)' = -\sin x$
   - Because $-\sin x$ is already the exact derivative of $+\cos x$, multiplying by $4$ gives $(4\cos x)' = -4\sin x$.
   - Corresponding antiderivative: $\int (-4\sin x)\,dx = 4\cos x$

---

### 2. Combining the Antiderivatives

Summing the three pieces and appending a single arbitrary integration constant $C \in \mathbb{R}$ gives:

$$
\int\left(2e^x + 3\cos x - 4\sin x\right)\,dx = 2e^x + 3\sin x + 4\cos x + C
$$

---

### 3. Verification by a Single Differentiation

Differentiating the entire expression $F(x) = 2e^x + 3\sin x + 4\cos x + C$ at once:

$$
\begin{aligned}
F'(x) &= \left(2e^x + 3\sin x + 4\cos x + C\right)' \\
      &= 2\left(e^x\right)' + 3(\sin x)' + 4(\cos x)' + (C)' \\
      &= 2e^x + 3\cos x + 4(-\sin x) + 0 \\
      &= 2e^x + 3\cos x - 4\sin x
\end{aligned}
$$

The derivative reproduces the original integrand exactly, confirming in particular the $+4\cos x$ sign.

---

## Why This Exercise Matters

- **Eliminating Trigonometric Sign Confusion:** Students often hesitate over whether $\int \sin x\,dx$ is $+\cos x$ or $-\cos x$. Checking the result with one 5-second differentiation ($(\cos x)' = -\sin x$) eliminates sign mistakes permanently without rote memorization.
