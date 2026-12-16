# Problem 1: Motion — from Position to Velocity

## Question

The position of a point is described by

$$
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

---

## Solution

### 1. Determining Velocity $v(t)$ and Acceleration $a(t)$

In one-dimensional kinematics along a coordinate axis:
- **Velocity** $v(t)$ is the first derivative of position with respect to time $t$:

$$
\begin{aligned}
v(t) = s'(t) &= \left(t^3 - 6t^2 + 9t + 2\right)' \\
             &= 3t^2 - 12t + 9 \\
             &= 3(t^2 - 4t + 3) \\
             &= 3(t - 1)(t - 3), \qquad t \ge 0
\end{aligned}
$$

- **Acceleration** $a(t)$ is the first derivative of velocity (the second derivative of position) with respect to time $t$:

$$
\begin{aligned}
a(t) = v'(t) = s''(t) &= \left(3t^2 - 12t + 9\right)' \\
                      &= 6t - 12 \\
                      &= 6(t - 2), \qquad t \ge 0
\end{aligned}
$$

---

### 2. Finding the Times at Which the Point Stops

The point is momentarily at rest whenever its instantaneous velocity equals zero ($v(t) = 0$):

$$
3(t - 1)(t - 3) = 0 \iff t = 1 \quad \mathrm{or} \quad t = 3
$$

Both times belong to the physical domain $t \ge 0$. Evaluating the position at these instants:
- At $t = 1$: $s(1) = 1^3 - 6(1)^2 + 9(1) + 2 = 6$ (the point stops and reverses from forward to backward motion).
- At $t = 3$: $s(3) = 3^3 - 6(3)^2 + 9(3) + 2 = 2$ (the point stops and reverses from backward to forward motion).

---

### 3. Intervals of Motion in the Positive and Negative Directions

The direction of motion along the coordinate axis is governed by the **sign of the velocity $v(t) = 3(t - 1)(t - 3)$** on $[0, \infty)$:

| Time Interval / Instant | Sign of $t - 1$ | Sign of $t - 3$ | Sign of $v(t)$ | Physical Motion of the Point |
| :--- | :--- | :--- | :--- | :--- |
| $[0, 1)$ | $-$ | $-$ | $+$ | Moves in the **positive direction** (from $s(0)=2$ to $s(1)=6$) |
| $t = 1$ | $0$ | $-$ | $0$ | Momentarily stops at $s(1) = 6$ (turnaround) |
| $(1, 3)$ | $+$ | $-$ | $-$ | Moves in the **negative direction** (from $s(1)=6$ back to $s(3)=2$) |
| $t = 3$ | $+$ | $0$ | $0$ | Momentarily stops at $s(3) = 2$ (turnaround) |
| $(3, \infty)$ | $+$ | $+$ | $+$ | Moves in the **positive direction** (from $s(3)=2$ toward $+\infty$) |

#### Summary of Motion Directions

- **Positive direction ($v(t) > 0$):** for $t \in [0, 1)$ and for $t \in (3, \infty)$.
- **Negative direction ($v(t) < 0$):** for $t \in (1, 3)$.

---

## Verification and Consistency Checks

### Position Trajectory Check

- Starting at $s(0) = 2$ with initial velocity $v(0) = +9 > 0$, the particle advances $4$ units forward to $s(1) = 6$, retreats $4$ units backward during $(1, 3)$ to $s(3) = 2$, and then advances forward forever for $t > 3$ (e.g., $s(4) = 64 - 96 + 36 + 2 = 6 > 2$). Every change in $s(t)$ matches the sign of $v(t)$.

---

## Why This Exercise Matters

- **Translating Function Analysis into Kinematics:** Monotonicity of $s(t)$ ($s' > 0$ vs. $s' < 0$) corresponds directly to forward vs. backward motion, while local extrema of $s(t)$ ($s'(t) = 0$ with a sign change) are the turnaround points of the trajectory!
