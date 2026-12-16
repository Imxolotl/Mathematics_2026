# Problem 12: Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

---

## Solution

### 1. Definition of Variables and Units

```text
   ================ Existing Museum Wall (0 PLN/m) ================
          |                                                |
          | x [m]                                    x [m] |
          | (300 PLN/m)       Exhibition Room        (300 PLN/m)
          |                    Area A = x * y              |
          +------------------------------------------------+
                                y [m]
                            (500 PLN/m)
```

- $x$ $[\mathrm{m}]$: length of each of the **two newly built walls perpendicular** to the existing wall (unit cost: $300\ \mathrm{PLN/m}$ each).
- $y$ $[\mathrm{m}]$: length of the **single newly built wall parallel** to the existing wall (unit cost: $500\ \mathrm{PLN/m}$).
- $A$ $[\mathrm{m}^2]$: floor area of the rectangular exhibition room, $A = x y$.
- Total construction budget: $30{,}000\ \mathrm{PLN}$.

---

### 2. Mathematical Model

1. **Budget Constraint:**
   To maximize floor area, the entire $30{,}000\ \mathrm{PLN}$ budget is utilized. Building two walls of length $x$ at $300\ \mathrm{PLN/m}$ each costs $2 \cdot 300x = 600x\ \mathrm{PLN}$, and building one wall of length $y$ at $500\ \mathrm{PLN/m}$ costs $500y\ \mathrm{PLN}$:

$$
600x + 500y = 30{,}000
$$

   Dividing both sides by $100$ simplifies the constraint to $6x + 5y = 300$, and solving for $y$ eliminates the second variable:

$$
y = \frac{300 - 6x}{5} = 60 - \frac{6}{5}x = 60 - 1.2x
$$

2. **Single-Variable Objective Function (Area to Maximize):**
   Substituting $y = 60 - \frac{6}{5}x$ into $A = x y$:

$$
A(x) = x\left(60 - \frac{6}{5}x\right) = 60x - \frac{6}{5}x^2
$$

---

### 3. Domain Resulting from the Problem Statement

A physically meaningful exhibition room requires both dimensions $x$ and $y$ to be strictly positive:

$$
\begin{cases}
x > 0, \\
y = 60 - \frac{6}{5}x > 0 \iff \frac{6}{5}x < 60 \iff x < 50.
\end{cases}
$$

Thus, the feasible domain of the objective function is:

$$
D_A = (0, 50) \quad [\mathrm{m}]
$$

---

### 4. Computation of the Derivative

Differentiating $A(x) = 60x - \frac{6}{5}x^2$ with respect to $x$ on $(0, 50)$:

$$
A'(x) = 60 - \frac{12}{5}x
$$

---

### 5. Determination and Analytical Verification of the Optimum

#### Finding the Critical Point

Set $A'(x) = 0$:

$$
60 - \frac{12}{5}x = 0 \iff \frac{12}{5}x = 60 \iff x = 60 \cdot \frac{5}{12} = 25\,\mathrm{m} \in (0, 50)
$$

Compute the corresponding parallel wall length $y$ and maximum floor area $A_{\max}$:

$$
y = 60 - \frac{6}{5}(25) = 60 - 30 = 30\,\mathrm{m}
$$

$$
A_{\max} = A(25) = 25 \cdot 30 = 750\,\mathrm{m}^2
$$

#### Verifying That $x = 25\,\mathrm{m}$ Is the Strict Global Maximum on $(0, 50)$

1. **First-Derivative Sign Test:**
   - For $x \in (0, 25)$: $\frac{12}{5}x < 60 \implies A'(x) > 0$, so $A(x)$ is **strictly increasing** on $(0, 25]$.
   - For $x \in (25, 50)$: $\frac{12}{5}x > 60 \implies A'(x) < 0$, so $A(x)$ is **strictly decreasing** on $[25, 50)$.
2. **Second-Derivative Check:**
   $A''(x) = -\frac{12}{5} = -2.4 < 0$ for all $x \in (0, 50)$ (strictly concave downward parabola).

Both tests prove that $x = 25\,\mathrm{m}$ uniquely achieves the **global maximum** area on $(0, 50)$.

---

### 6. Interpretation of the Result in Context

To build the largest possible exhibition room within the $30{,}000\ \mathrm{PLN}$ budget:
- Construct the **two perpendicular side walls** to length **$x = 25\ \mathrm{m}$** each (costing $2 \times 25 \times 300 = 15{,}000\ \mathrm{PLN}$).
- Construct the **parallel front wall** opposite the existing museum wall to length **$y = 30\ \mathrm{m}$** (costing $30 \times 500 = 15{,}000\ \mathrm{PLN}$).
- This encloses a **$25\ \mathrm{m} \times 30\ \mathrm{m}$ room** of maximum floor area **$750\ \mathrm{m}^2$** (notice that half the budget, $15{,}000\ \mathrm{PLN}$, is allocated to each direction!).

---

### 7. Post-Solution Verification: Graph of $A(x)$ and Numerical Table

*(Produced after completing the analytical solution above, purely as independent verification.)*

#### Graph of $A(x) = 60x - 1.2x^2$ on $[0, 50]$

```text
     A(x) [m^2]
      ^
  750 + - - - - - - - - - * (25, 750) Global Maximum
      |               . ' : ' .
  720 +             *     :     * (20, 720) & (30, 720)
      |           /       :       \
  480 +         *         :         * (10, 480) & (40, 480)
      |       /           :           \
    0 *-----+-----+-------+-----+-------+----> x [m]
      0    10    20      25    30      50
```

#### Numerical Verification Table Near the Optimum $x = 25\ \mathrm{m}$

| Perpendicular Side $x\ [\mathrm{m}]$ | Parallel Side $y = 60 - 1.2x\ [\mathrm{m}]$ | Total Cost $600x + 500y\ [\mathrm{PLN}]$ | Room Area $A(x) = xy\ [\mathrm{m}^2]$ |
| :--- | :--- | :--- | :--- |
| $20.0$ | $36.0$ | $30{,}000$ | $720.00$ |
| $24.0$ | $31.2$ | $30{,}000$ | $748.80$ |
| $24.5$ | $30.6$ | $30{,}000$ | $749.70$ |
| **$25.0$** | **$30.0$** | **$30{,}000$** | **$750.00$ (Maximum)** |
| $25.5$ | $29.4$ | $30{,}000$ | $749.70$ |
| $26.0$ | $28.8$ | $30{,}000$ | $748.80$ |
| $30.0$ | $24.0$ | $30{,}000$ | $720.00$ |

Every perturbation $x = 25 \pm \delta$ ($\delta > 0$) decreases the area by exact $1.2\delta^2\ \mathrm{m}^2$ (for example, $\delta = 0.5 \implies 750 - 0.30 = 749.70\ \mathrm{m}^2$; $\delta = 1 \implies 750 - 1.20 = 748.80\ \mathrm{m}^2$), confirming $x = 25\ \mathrm{m}$ numerically.

---

### 8. Modeling Decisions vs. Execution of Calculations

1. **Parts Requiring Mathematical Modeling (Translating Reality into Mathematics):**
   - Choosing geometric variables $x$ and $y$ with consistent physical units ($\mathrm{m}$, $\mathrm{m}^2$, $\mathrm{PLN}$).
   - Recognizing that the existing wall costs $0\ \mathrm{PLN}$, that there are **two** perpendicular walls ($2 \times 300x = 600x$) and **one** parallel wall ($500y$), and that maximizing area uses the full $30{,}000\ \mathrm{PLN}$ budget ($600x + 500y = 30{,}000$).
   - Imposing physical positivity $x > 0$ and $y > 0$ to determine the domain $(0, 50)$.
   - Translating $(x, y, A) = (25, 30, 750)$ back into an actionable construction plan.

2. **Parts Consisting of Algorithmic Calculation Execution:**
   - Solving $600x + 500y = 30{,}000$ algebraically for $y = 60 - \frac{6}{5}x$ and expanding $A(x) = 60x - \frac{6}{5}x^2$.
   - Differentiating $A(x)$ via the power rule to obtain $A'(x) = 60 - \frac{12}{5}x$.
   - Solving the linear equation $60 - \frac{12}{5}x = 0$ for $x = 25$, checking the signs of $A'$ and $A''$, and evaluating the numerical table entries.
