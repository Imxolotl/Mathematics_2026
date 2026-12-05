# Problem 13: A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

---

## Solution

### 1. Writing the Forward Evaluation Layers

Starting from the input $x$, the function $f(x) = e^{\sin(x^2)}$ is built by applying three elementary operations one after another:

$$
x \xrightarrow{\ \mathrm{Layer\ 1:\ square}\ } u = x^2 \xrightarrow{\ \mathrm{Layer\ 2:\ sine}\ } v = \sin(x^2) \xrightarrow{\ \mathrm{Layer\ 3:\ exponential}\ } y = e^{\sin(x^2)}
$$

Specifically:
- **Innermost layer:** $u(x) = x^2$, with derivative $\frac{du}{dx} = 2x$
- **Middle layer:** $v(u) = \sin u$, with derivative $\frac{dv}{du} = \cos u$
- **Outermost layer:** $y(v) = e^v$, with derivative $\frac{dy}{dv} = e^v$

---

### 2. Why Differentiation Moves Through the Layers in Reverse Order

1. **Unwrapping Nested Boxes from Outside In:**
   When *evaluating* $f(x)$, you must compute the innermost value $x^2$ first before you can take its sine, and you must know $\sin(x^2)$ before you can exponentiate it. That makes $e^{(\cdot)}$ the **outermost wrapper** enclosing everything else. When *differentiating*, you cannot differentiate inside an expression until you first differentiate the outer function that wraps around it—peeling off one layer at a time from the outside ($e^v$) to the middle ($\sin u$) to the core ($x^2$), while keeping the inner arguments intact at each stage.

2. **Chain of Instantaneous Rates:**
   By the three-layer chain rule:

$$
\frac{dy}{dx} = \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}
$$

   Writing the factors from outermost derivative $\frac{dy}{dv}$ to innermost derivative $\frac{du}{dx}$ traverses the evaluation chain in exact reverse order: $e^{(\cdot)} \longrightarrow \sin(\cdot) \longrightarrow (\cdot)^2$.

---

### 3. Step-by-Step Computation of $f'(x)$

Unpeeling the three layers from outermost to innermost:

$$
\begin{aligned}
f'(x) &= \left(e^{\sin(x^2)}\right)' \\
      &= e^{\sin(x^2)} \cdot \left(\sin(x^2)\right)' \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot \left(x^2\right)' \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot (2x) \\
      &= 2x\cos(x^2)e^{\sin(x^2)}
\end{aligned}
$$

---

## Verification and Consistency Checks

### Small-$x$ Taylor Approximation Check

For $x$ very close to $0$, we have $\sin(x^2) \approx x^2$ and $e^{x^2} \approx 1 + x^2$, so $f(x) = e^{\sin(x^2)} \approx 1 + x^2$. Differentiating $1 + x^2$ predicts $f'(x) \approx 2x$ near $x = 0$ (and in particular $f'(0) = 0$). Checking our formula as $x \to 0$:

$$
2x\cos(x^2)e^{\sin(x^2)} \approx 2x \cdot \cos(0) \cdot e^0 = 2x \cdot 1 \cdot 1 = 2x
$$

which agrees completely in both leading coefficient and power of $x$.

---

## Why This Exercise Matters

- **Scalability of the Chain Rule:** Whether a composition has $2$, $3$, or $k$ nested layers, the rule never changes—differentiate the outer layer leaving its interior untouched, and multiply by the derivative of the interior until you reach $x' = 1$.
