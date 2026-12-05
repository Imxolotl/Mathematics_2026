# Problem 7: A Trigonometric Function

## Question

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

---

## Solution

### 1. Derivative and Critical Points Inside $(0, 2\pi)$

The function $f(x) = \sin x + \cos x$ is continuous on the closed interval $[0, 2\pi]$ and differentiable everywhere:

$$
f'(x) = \cos x - \sin x
$$

Setting $f'(x) = 0$ on $(0, 2\pi)$:

$$
\cos x - \sin x = 0 \iff \sin x = \cos x
$$

Note that $\cos x$ cannot be $0$ at a solution (since $\cos x = 0$ implies $\sin x = \pm 1 \neq 0$). Dividing both sides by $\cos x$ gives:

$$
\tan x = 1
$$

On $(0, 2\pi)$, $\tan x = 1$ in the first quadrant and third quadrant, yielding two interior critical points:

$$
x_1 = \frac{\pi}{4}, \qquad x_2 = \pi + \frac{\pi}{4} = \frac{5\pi}{4}
$$

---

### 2. Sign of $f'(x)$ and Intervals of Monotonicity on $[0, 2\pi]$

The critical points $\frac{\pi}{4}$ and $\frac{5\pi}{4}$ divide $[0, 2\pi]$ into three subintervals. Testing a convenient angle in each open subinterval:
1. **On $\left(0, \frac{\pi}{4}\right)$** (test $x = \frac{\pi}{6}$):
   $f'\left(\frac{\pi}{6}\right) = \frac{\sqrt{3}}{2} - \frac{1}{2} > 0 \implies f$ is **strictly increasing on $\left[0, \frac{\pi}{4}\right]$**.
2. **On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$** (test $x = \frac{\pi}{2}$):
   $f'\left(\frac{\pi}{2}\right) = 0 - 1 = -1 < 0 \implies f$ is **strictly decreasing on $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$**.
3. **On $\left(\frac{5\pi}{4}, 2\pi\right)$** (test $x = \frac{3\pi}{2}$):
   $f'\left(\frac{3\pi}{2}\right) = 0 - (-1) = +1 > 0 \implies f$ is **strictly increasing on $\left[\frac{5\pi}{4}, 2\pi\right]$**.

---

### 3. Evaluating and Comparing Critical Points and Endpoints

We compute $f(x) = \sin x + \cos x$ at both endpoints ($x = 0, 2\pi$) and both interior critical points ($x = \frac{\pi}{4}, \frac{5\pi}{4}$):

1. **Left endpoint $x = 0$:**

$$
f(0) = \sin 0 + \cos 0 = 0 + 1 = 1
$$

2. **First critical point $x = \frac{\pi}{4}$:**

$$
f\left(\frac{\pi}{4}\right) = \sin\frac{\pi}{4} + \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.4142
$$

3. **Second critical point $x = \frac{5\pi}{4}$:**

$$
f\left(\frac{5\pi}{4}\right) = \sin\frac{5\pi}{4} + \cos\frac{5\pi}{4} = -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.4142
$$

4. **Right endpoint $x = 2\pi$:**

$$
f(2\pi) = \sin 2\pi + \cos 2\pi = 0 + 1 = 1
$$

#### Classification and Comparison Table on $[0, 2\pi]$

| Point $x \in [0, 2\pi]$ | Type of Candidate | Exact Value $f(x)$ | Decimal Approx. | Classification on $[0, 2\pi]$ |
| :--- | :--- | :--- | :--- | :--- |
| $x = 0$ | Left endpoint | $1$ | $+1.0000$ | Endpoint local minimum on $[0, 2\pi]$ (since $f$ increases to its right) |
| $x = \frac{\pi}{4}$ | Interior critical point ($f'=0$) | $\sqrt{2}$ | $+1.4142$ | **Interior local maximum and global maximum** |
| $x = \frac{5\pi}{4}$ | Interior critical point ($f'=0$) | $-\sqrt{2}$ | $-1.4142$ | **Interior local minimum and global minimum** |
| $x = 2\pi$ | Right endpoint | $1$ | $+1.0000$ | Endpoint local maximum on $[0, 2\pi]$ (since $f$ increases up to $2\pi$) |

Ordering the values shows $-\sqrt{2} < 1 < \sqrt{2}$:
- **Global maximum on $[0, 2\pi]$:** $f\left(\frac{\pi}{4}\right) = \sqrt{2}$
- **Global minimum on $[0, 2\pi]$:** $f\left(\frac{5\pi}{4}\right) = -\sqrt{2}$
- **Endpoint values:** $f(0) = f(2\pi) = 1$ (matching by $2\pi$-periodicity, and strictly between $-\sqrt{2}$ and $\sqrt{2}$).

---

## Verification and Consistency Checks

### Phase-Shift Trigonometric Identity Check

Using $\sin\frac{\pi}{4} = \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2}$, we can combine $\sin x + \cos x$ into a single shifted sine wave:

$$
f(x) = \sqrt{2}\left(\frac{\sqrt{2}}{2}\sin x + \frac{\sqrt{2}}{2}\cos x\right) = \sqrt{2}\sin\left(x + \frac{\pi}{4}\right)
$$

Since $\sin\theta$ has amplitude $1$, attaining $+1$ at $\theta = \frac{\pi}{2}$ ($x = \frac{\pi}{4}$) and $-1$ at $\theta = \frac{3\pi}{2}$ ($x = \frac{5\pi}{4}$), $f(x)$ immediately has maximum $\sqrt{2}$ at $x = \frac{\pi}{4}$ and minimum $-\sqrt{2}$ at $x = \frac{5\pi}{4}$, confirming all calculations.

---

## Why This Exercise Matters

- **Closed-Interval Optimization Protocol:** On any closed bounded interval $[a, b]$, finding extrema requires comparing interior critical points ($f'(x) = 0$) alongside both boundary endpoints $a$ and $b$.
