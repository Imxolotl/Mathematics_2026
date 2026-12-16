# Problem 15: Recovering a Function from Its Derivative and a Condition

## Question

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

---

## Solution

### 1. Recognizing the Integration Method

To recover $F(x)$ from $F'(x) = 2x e^{x^2}$, we must compute the indefinite integral $\int 2x e^{x^2}\,dx$.

- **Method:** **Integration by substitution** ($u = x^2$).
- **Why this method fits:** Inside the exponential sits the inner function $u = x^2$, and multiplying $e^{x^2}$ on the outside is $2x$, which is **the exact derivative $(x^2)' = 2x$**! Thus $2x e^{x^2}$ has the exact chain-rule form $e^{u(x)} u'(x)$.

---

### 2. Determining the Entire Family of Antiderivatives

Let $u = x^2$, so $du = 2x\,dx$. Substituting into the indefinite integral:

$$
\begin{aligned}
F(x) = \int 2x e^{x^2}\,dx &= \int e^{x^2} (2x\,dx) \\
                           &= \int e^u\,du \\
                           &= e^u + C \\
                           &= e^{x^2} + C
\end{aligned}
$$

Thus, the complete family of functions on $\mathbb{R}$ having derivative $2x e^{x^2}$ is:

$$
F(x) = e^{x^2} + C, \qquad C \in \mathbb{R}
$$

---

### 3. Determining the Constant $C$ from the Initial Condition $F(0) = 3$

Substitute $x = 0$ into $F(x) = e^{x^2} + C$ and set the result equal to $3$:

$$
F(0) = e^{0^2} + C = 3
$$

Be careful to note that $e^0 = 1$ (**not** $0$!—a classic pitfall is assuming $F(0) = C$ without evaluating $e^0$):

$$
\begin{aligned}
1 + C &= 3 \\
C &= 3 - 1 \\
C &= 2
\end{aligned}
$$

Substituting $C = 2$ back into the family gives the unique function $F$:

$$
F(x) = e^{x^2} + 2
$$

---

### 4. Complete Two-Part Verification

#### Check 1: Verification of the Derivative ($F'(x) = 2x e^{x^2}$)

Differentiating $F(x) = e^{x^2} + 2$ using the chain rule and the constant rule:

$$
\begin{aligned}
F'(x) &= \left(e^{x^2} + 2\right)' \\
      &= e^{x^2} \cdot \left(x^2\right)' + 0 \\
      &= 2x e^{x^2}
\end{aligned}
$$

#### Check 2: Verification of the Point Condition ($F(0) = 3$)

Evaluating $F(x) = e^{x^2} + 2$ at $x = 0$:

$$
F(0) = e^{0^2} + 2 = e^0 + 2 = 1 + 2 = 3
$$

Both requirements of the initial-value problem are satisfied identically.

---

## Why This Exercise Matters

- **Watch Out for Non-Zero Values at $x = 0$:** For polynomials without constant term, $F_0(0) = 0$ so $C = F(0)$, **but** for exponentials and cosines ($e^0 = 1$, $\cos 0 = 1$), $F_0(0) = 1 \neq 0$, so $1 + C = 3$ gives $C = 2$ rather than $3$! Always substitute $x = 0$ explicitly.
- **Gateway to Differential Equations:** Solving $F'(x) = f(x)$ with $F(x_0) = y_0$ is the simplest initial-value problem—the general integral gives an infinite family of curves, and one point condition selects a single curve from the family.
