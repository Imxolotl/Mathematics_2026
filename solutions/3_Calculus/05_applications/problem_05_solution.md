# Problem 5: Distance from Velocity

## Question

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

---

## Solution

### 1. Computing the Distance Traveled During the First $5$ Seconds

First check the sign of the velocity on the time interval $t \in [0, 5]$:

$$
v(t) = 4t + 2 \ge 4(0) + 2 = 2 > 0 \qquad \mathrm{for\ all}\ t \in [0, 5]
$$

Because $v(t) > 0$ throughout $[0, 5]$, the car moves continuously forward in one direction without ever reversing, so the total distance traveled equals the net change in position $\int_{0}^{5} v(t)\,dt$:

$$
\begin{aligned}
d = \int_{0}^{5}(4t + 2)\,dt &= \left[2t^2 + 2t\right]_{0}^{5} \\
                             &= \left(2(5)^2 + 2(5)\right) - \left(2(0)^2 + 2(0)\right) \\
                             &= 50 + 10 \\
                             &= 60\,\mathrm{m}
\end{aligned}
$$

Thus, the car travels **$60\,\mathrm{m}$** during the first $5$ seconds.

---

### 2. Why the Integral of Velocity Gives the Change in Position

There are two complementary ways—physical accumulation and the Fundamental Theorem of Calculus—to understand why $\int_{a}^{b} v(t)\,dt = s(b) - s(a)$:

1. **Riemann-Sum Accumulation of Small Steps:**
   Partition $[0, 5]$ into many tiny time subintervals of duration $\Delta t$. Over one short subinterval $[t_i, t_i + \Delta t]$, the velocity barely changes from $v(t_i)$, so the small change in position is $\Delta s_i \approx v(t_i)\,\Delta t$ ($\mathrm{m/s} \times \mathrm{s} = \mathrm{m}$). Summing all small displacements gives $\sum_{i} \Delta s_i = s(5) - s(0) \approx \sum_{i} v(t_i)\,\Delta t$; taking the limit as $\Delta t \to 0$ turns the Riemann sum into $\int_{0}^{5} v(t)\,dt$.
2. **Fundamental Theorem of Calculus:**
   By definition, velocity is the derivative of position: $v(t) = s'(t)$, meaning position $s(t)$ is an **antiderivative** of velocity $v(t)$. Evaluating $\int_{a}^{b} s'(t)\,dt$ by the Fundamental Theorem of Calculus immediately yields $s(b) - s(a)$.

---

### 3. What Must Change If Velocity Also Takes Negative Values

If $v(t)$ becomes negative during part of the trip (meaning the car reverses and drives backward):

1. **$\int_{a}^{b} v(t)\,dt$ Computes Net Displacement, Not Total Distance:**
   In $\int_{a}^{b} v(t)\,dt = s(b) - s(a)$, intervals where $v(t) < 0$ contribute **negative** changes in position that subtract from forward progress. For example, driving $30\,\mathrm{m}$ forward and $30\,\mathrm{m}$ backward gives $\int v(t)\,dt = 0\,\mathrm{m}$ net displacement, even though the odometer recorded $60\,\mathrm{m}$!
2. **Required Modification — Integrate Speed $|v(t)|$ by Splitting at Sign Changes:**
   To compute the **actual total distance traveled**, we must integrate the non-negative **speed** $|v(t)|$:

$$
d_{\mathrm{total}} = \int_{a}^{b} |v(t)|\,dt
$$

   Concretely, one first solves $v(t) = 0$ to find all turnaround times inside $(a, b)$, splits $[a, b]$ into subintervals where $v(t) \ge 0$ and where $v(t) \le 0$, integrates $+v(t)$ on forward intervals and $-v(t)$ on backward intervals, and adds the positive distances together.

---

## Verification and Consistency Checks

### Constant-Acceleration Kinematics / Trapezoid Check

Because $v(t) = 4t + 2$ is linear (constant acceleration $a = 4\,\mathrm{m/s}^2$ from $v(0) = 2\,\mathrm{m/s}$ to $v(5) = 22\,\mathrm{m/s}$), the average velocity is $\frac{2 + 22}{2} = 12\,\mathrm{m/s}$, giving distance $12\,\mathrm{m/s} \times 5\,\mathrm{s} = 60\,\mathrm{m}$ (also $v_0 t + \frac{1}{2}at^2 = 2(5) + \frac{1}{2}(4)(25) = 10 + 50 = 60\,\mathrm{m}$).

---

## Why This Exercise Matters

- **Displacement vs. Distance Parallel Signed Integral vs. Geometric Area:** Comparing $\int_a^b v(t)\,dt$ (displacement) with $\int_a^b |v(t)|\,dt$ (odometer distance) is the exact physical counterpart of comparing $\int_a^b f(x)\,dx$ (signed area) with $\int_a^b |f(x)|\,dx$ (geometric area) from Integrals Problem 9!
