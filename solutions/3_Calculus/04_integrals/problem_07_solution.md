# Problem 7: Integration by Parts as Reversing the Product Rule

## Question

Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

---

## Solution

### 1. Deriving and Explaining Integration by Parts from the Product Rule

For two differentiable functions $u(x)$ and $v(x)$, the **product rule for differentiation** states:

$$
\left(u(x)v(x)\right)' = u'(x)v(x) + u(x)v'(x)
$$

Integrating both sides with respect to $x$ reverses the derivative on the left-hand side:

$$
u(x)v(x) = \int u'(x)v(x)\,dx + \int u(x)v'(x)\,dx
$$

Rearranging to isolate $\int u(x)v'(x)\,dx$ yields the **integration-by-parts formula**:

$$
\int u(x)v'(x)\,dx = u(x)v(x) - \int u'(x)v(x)\,dx
$$

or in compact differential notation ($du = u'(x)\,dx$, $dv = v'(x)\,dx$):

$$
\int u\,dv = uv - \int v\,du
$$

#### Meaning of the Formula

Unlike substitution (which reverses the chain rule for nested compositions), integration by parts reverses the product rule for products of unrelated functions (such as a polynomial $x$ times an exponential $e^x$). It **does not eliminate the integral sign in one step**; instead, it trades an unfamiliar integral $\int u\,v'\,dx$ for an already-integrated product $u v$ minus a **simpler** new integral $\int u'\,v\,dx$, where differentiating $u$ simplifies the integrand.

---

### 2. Computing $\int x e^x\,dx$

Notice that $x e^x$ is not a chain-rule derivative (since $(e^x)' = e^x$ has no extra $x$ factor). Instead, choose:
- Factor to differentiate:

$$
u = x \implies du = 1\,dx = dx
$$

- Factor to integrate:

$$
dv = e^x\,dx \implies v = e^x
$$

Substituting $u, v, du, dv$ into $\int u\,dv = uv - \int v\,du$:

$$
\begin{aligned}
\int x e^x\,dx &= x e^x - \int e^x\,dx \\
               &= x e^x - e^x + C \\
               &= (x - 1)e^x + C
\end{aligned}
$$

---

### 3. Verification by Differentiation

Differentiating $F(x) = (x - 1)e^x + C$ using the product rule:

$$
\begin{aligned}
F'(x) &= (x - 1)' e^x + (x - 1)\left(e^x\right)' + 0 \\
      &= 1 \cdot e^x + x e^x - e^x \\
      &= x e^x
\end{aligned}
$$

Observe how the $-e^x$ term in $F(x) = x e^x - e^x + C$ exists specifically so that its derivative $-e^x$ cancels the unwanted $+1 \cdot e^x$ term produced when differentiating $x e^x$!

---

## Why This Exercise Matters

- **Understanding the $- \int v\,du$ Subtraction Term:** If you tried guessing $x e^x$ as an antiderivative of $x e^x$, the product rule gives $(x e^x)' = e^x + x e^x$—overshooting by $+e^x$. Integration by parts systematically subtracts $\int e^x\,dx = e^x$ to cancel that overshoot.
