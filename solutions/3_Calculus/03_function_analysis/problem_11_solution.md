# Problem 11: A Parameter and the Number of Extrema

## Question

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

---

## Solution

### 1. Computing the Derivative and Setting Up the Critical-Point Equation

For every parameter value $a \in \mathbb{R}$, the cubic $f_a(x) = x^3 - 3ax$ is differentiable everywhere on $\mathbb{R}$:

$$
\begin{aligned}
f_a'(x) &= 3x^2 - 3a \\
        &= 3(x^2 - a)
\end{aligned}
$$

Critical points satisfy $f_a'(x) = 0$:

$$
3(x^2 - a) = 0 \iff x^2 = a
$$

Because $x^2 \ge 0$ for all real $x$, the number of real solutions to $x^2 = a$ depends directly on whether $a$ is negative, zero, or positive.

---

### 2. Case-by-Case Analysis of the Parameter $a$

#### Case 1: $a < 0$ — Zero Critical Points and No Extrema

- Since $a < 0$ and $x^2 \ge 0$, the equation $x^2 = a$ has **no real solutions** ($0$ critical points).
- Moreover, $x^2 - a \ge -a > 0$ for all $x \in \mathbb{R}$, so:

$$
f_a'(x) = 3(x^2 - a) \ge -3a > 0 \qquad \mathrm{for\ all}\ x \in \mathbb{R}
$$

- **Character:** $f_a$ is **strictly increasing on $(-\infty, \infty)$** with positive slope everywhere (even at $x = 0$, the slope is $f_a'(0) = -3a > 0$) and has **no local extrema**.

#### Case 2: $a = 0$ — One Critical Point, Which Is Not an Extremum

- When $a = 0$, we have $f_0(x) = x^3$ and $f_0'(x) = 3x^2$.
- Solving $3x^2 = 0$ gives **exact $1$ critical point**: $x = 0$.
- However, $f_0'(x) = 3x^2 > 0$ on $(-\infty, 0)$ **and** $f_0'(x) = 3x^2 > 0$ on $(0, \infty)$. Because $x = 0$ is a double root of $f_0'(x)$, the derivative touches zero **without changing sign**.
- **Character:** $x = 0$ is a **horizontal (stationary) inflection point**, not a local extremum. The function $f_0(x) = x^3$ remains **strictly increasing on $(-\infty, \infty)$** with **no local extrema**.

#### Case 3: $a > 0$ — Two Critical Points (One Local Maximum and One Local Minimum)

- When $a > 0$, $x^2 = a$ has **2 distinct real roots**: $x_1 = -\sqrt{a}$ and $x_2 = \sqrt{a}$, and the derivative factors as:

$$
f_a'(x) = 3\left(x - \sqrt{a}\right)\left(x + \sqrt{a}\right)
$$

- Sign of $f_a'(x)$:
  - On $\left(-\infty, -\sqrt{a}\right)$: $f_a'(x) > 0$ (strictly increasing)
  - On $\left(-\sqrt{a}, \sqrt{a}\right)$: $f_a'(x) < 0$ (strictly decreasing)
  - On $\left(\sqrt{a}, \infty\right)$: $f_a'(x) > 0$ (strictly increasing)
- **Character of the two critical points:**
  1. **Local maximum at $x = -\sqrt{a}$** ($f_a'$ changes $+ \to -$), with value:

$$
f_a\left(-\sqrt{a}\right) = \left(-\sqrt{a}\right)^3 - 3a\left(-\sqrt{a}\right) = -a\sqrt{a} + 3a\sqrt{a} = 2a\sqrt{a}
$$

  2. **Local minimum at $x = \sqrt{a}$** ($f_a'$ changes $- \to +$), with value:

$$
f_a\left(\sqrt{a}\right) = \left(\sqrt{a}\right)^3 - 3a\left(\sqrt{a}\right) = a\sqrt{a} - 3a\sqrt{a} = -2a\sqrt{a}
$$

---

### 3. Why the Structure of the Graph Changes Across $a = 0$

Look at the competition between the cubic term $x^3$ (which always pulls upward across the origin) and the linear term $-3ax$:
1. When $a < 0$, $-3ax$ has **positive slope** $-3a > 0$, reinforcing $x^3$ so that the curve rises monotonically without ever turning back.
2. At $a = 0$, the linear term disappears, leaving $x^3$ with a single flat instant $f_0'(0) = 0$ right on the threshold of turning back.
3. When $a > 0$, $-3ax$ has **negative slope** $-3a < 0$, which dominates $x^3$ near the origin ($|x| < \sqrt{a}$) and forces the middle of the curve downward, splitting the single critical point at $a = 0$ into a symmetric pair of extrema $\left(-\sqrt{a}, 2a\sqrt{a}\right)$ and $\left(\sqrt{a}, -2a\sqrt{a}\right)$!

---

## Summary Classification Table

| Parameter Case | Number of Critical Points | Critical Point(s) | Sign of $f_a'(x)$ | Extrema |
| :--- | :--- | :--- | :--- | :--- |
| $a < 0$ | $0$ | None | $+$ everywhere | None (strictly increasing) |
| $a = 0$ | $1$ | $x = 0$ | $+,\ 0,\ +$ (no sign change) | None (stationary inflection at $(0,0)$) |
| $a > 0$ | $2$ | $x = -\sqrt{a},\ \sqrt{a}$ | $+,\ 0,\ -,\ 0,\ +$ | Local max $2a\sqrt{a}$ at $-\sqrt{a}$; local min $-2a\sqrt{a}$ at $\sqrt{a}$ |

---

## Why This Exercise Matters

- **Critical Point $\neq$ Extremum:** Case 2 ($a = 0$) is the canonical reminder that $f'(x_0) = 0$ is only a *necessary* condition for a differentiable extremum; $f'$ must actually **change sign** across $x_0$ to produce a peak or valley.
