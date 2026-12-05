# Problem 12: Several Rules at Once

## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

---

## Solution

### 1. Differentiation Plan (Order of Decisions)

Before differentiating, we inspect the structure of $f(x) = (x^2 + 1)^3 e^x$ from the outermost operation inward:

1. **Rule for the Whole Expression — Product Rule:**
   At the top level, $f(x)$ is the **product** $u(x) \cdot v(x)$ of two factors:
   - First factor: $u(x) = (x^2 + 1)^3$
   - Second factor: $v(x) = e^x$
   Therefore, our overarching rule is the **product rule**: $f'(x) = u'(x)v(x) + u(x)v'(x)$.

2. **Rule for the First Factor $u(x) = (x^2 + 1)^3$ — Chain Rule:**
   When computing $u'(x)$, we observe that $(x^2 + 1)^3$ is a **composition** $h(g(x))$ with outer power function $h(w) = w^3$ and inner polynomial $w = g(x) = x^2 + 1$. Thus we apply the **chain rule** to differentiate $u(x)$, while $v(x) = e^x$ differentiates directly via $(e^x)' = e^x$.

---

### 2. Carrying Out the Calculation

#### Step 1: Differentiate Each Factor Individually

- Applying the chain rule to $u(x) = (x^2 + 1)^3$:

$$
\begin{aligned}
u'(x) &= 3(x^2 + 1)^2 \cdot (x^2 + 1)' \\
      &= 3(x^2 + 1)^2 (2x) \\
      &= 6x(x^2 + 1)^2
\end{aligned}
$$

- Differentiating $v(x) = e^x$:

$$
v'(x) = e^x
$$

#### Step 2: Assemble via the Product Rule

$$
\begin{aligned}
f'(x) &= u'(x)v(x) + u(x)v'(x) \\
      &= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x
\end{aligned}
$$

---

### 3. Organizing the Result by Factoring Out Common Factors

Both terms in $6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x$ share:
- the common exponential factor $e^x$, and
- the common polynomial power $(x^2 + 1)^2$ (the lower power of $x^2 + 1$).

Factoring $(x^2 + 1)^2 e^x$ out of both terms:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right] \\
      &= (x^2 + 6x + 1)(x^2 + 1)^2 e^x
\end{aligned}
$$

---

## Verification and Consistency Checks

### Value and Slope Check at $x = 0$ and Sign Structure

1. **At $x = 0$:** Near $x = 0$, $(1 + x^2)^3 = 1 + 3x^2 + \dots$ and $e^x = 1 + x + \dots$, so $f(x) = (1 + 3x^2 + \dots)(1 + x + \dots) = 1 + x + O(x^2)$, meaning $f'(0)$ must equal $1$. Evaluating our factored derivative at $x = 0$:

$$
f'(0) = (0 + 0 + 1)(0 + 1)^2 e^0 = 1 \cdot 1 \cdot 1 = 1
$$

2. **Immediate Benefit of Factoring:** In the factored form $(x^2 + 6x + 1)(x^2 + 1)^2 e^x$, since $(x^2 + 1)^2 > 0$ and $e^x > 0$ everywhere, solving $f'(x) = 0$ reduces immediately to the single quadratic equation $x^2 + 6x + 1 = 0$ ($x = -3 \pm 2\sqrt{2}$)—something that would be hidden if the derivative were left unfactored!

---

## Why This Exercise Matters

- **Outside-In Rule Selection:** Always ask *"what is the last operation performed to build $f(x)$?"* Here the last operation is multiplying $(x^2 + 1)^3$ by $e^x$, so the product rule governs the outer structure while the chain rule acts inside the first factor.
- **Factoring Rather Than Expanding:** Factoring out $(x^2 + 1)^2 e^x$ produces a compact expression ready for sign and extremum analysis without ever expanding $(x^2 + 1)^3$.
