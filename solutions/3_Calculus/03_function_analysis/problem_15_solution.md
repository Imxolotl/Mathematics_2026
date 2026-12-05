# Problem 15: Find the Error in the Monotonicity Analysis

## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

---

## Solution

### 1. Diagnosing the Error Without Differentiating Again

#### Why Knowing Only the Zeros of $f'(x)$ Never Fixes the Sign Chart

Many completely different derivatives share the exact same set of zeros $\{-1, 1\}$ yet have opposite or non-alternating signs:
- $p_1(x) = +3(x - 1)(x + 1)$ has zeros $\{-1, 1\}$ and signs $+,\ -,\ +$.
- $p_2(x) = -3(x - 1)(x + 1)$ has the **same** zeros $\{-1, 1\}$ and reversed signs $-,\ +,\ -$.
- $p_3(x) = 3(x - 1)^2(x + 1)$ has the **same** zeros $\{-1, 1\}$ and signs $-,\ +,\ +$.

Therefore, listing the roots of $f'(x) = 0$ only tells us *where* the sign of $f'(x)$ **might** change—it never tells us *which* intervals are positive or negative until we inspect the leading coefficient (or factor signs / test points).

#### Exact Errors in the Student's Reasoning

1. **Reversed Sign of the Quadratic Derivative (Primary Error):**
   In $f'(x) = 3(x - 1)(x + 1) = 3x^2 - 3$, the leading coefficient multiplying $x^2$ is **$+3 > 0$**, so the graph of $y = f'(x)$ is an **upward-opening parabola** ($\cup$). An upward-opening parabola dips **below** the $x$-axis (negative) *between* its roots $(-1, 1)$ and lies **above** the $x$-axis (positive) *outside* them! The student applied the sign rule for a downward-opening parabola ($a < 0$), flipping every interval's monotonicity and swapping the local maximum and local minimum.
2. **Improper Union Notation for Monotonicity (Secondary Structural Error):**
   Even when two disjoint intervals have the same derivative sign, monotonicity should be stated separately on each interval ("on $(-\infty, -1]$ and on $[1, \infty)$") rather than on their union $(-\infty, -1) \cup (1, \infty)$ (for instance, here $f(-1) = 2 > -2 = f(1)$ even though $-1 < 1$!).

---

### 2. Correct Sign Chart for $f'(x) = 3(x - 1)(x + 1)$

Tracking the sign of each factor across $(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$ (since $3 > 0$):

| Interval / Point | Sign of $3$ | Sign of $x + 1$ | Sign of $x - 1$ | Sign of $f'(x) = 3(x - 1)(x + 1)$ |
| :--- | :--- | :--- | :--- | :--- |
| $(-\infty, -1)$ | $+$ | $-$ | $-$ | $+$ |
| $x = -1$ | $+$ | $0$ | $-$ | $0$ |
| $(-1, 1)$ | $+$ | $+$ | $-$ | $-$ |
| $x = 1$ | $+$ | $+$ | $0$ | $0$ |
| $(1, \infty)$ | $+$ | $+$ | $+$ | $+$ |

---

### 3. Correct Intervals of Monotonicity and Character of Extrema

- **Strictly increasing:** on $(-\infty, -1]$ and on $[1, \infty)$.
- **Strictly decreasing:** on $[-1, 1]$.
- **Local maximum at $x = -1$** (where $f'$ changes sign from $+$ to $-$):

$$
f(-1) = (-1)^3 - 3(-1) = -1 + 3 = 2 \implies (-1, 2)
$$

- **Local minimum at $x = 1$** (where $f'$ changes sign from $-$ to $+$):

$$
f(1) = (1)^3 - 3(1) = 1 - 3 = -2 \implies (1, -2)
$$

---

### 4. Verification Using One Simple Test Point in Each Interval

1. **Interval $(-\infty, -1)$ — choose $x = -2$:**

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = +9 > 0
$$

   Confirms $f'(x) > 0$ ($f$ is strictly increasing on $(-\infty, -1]$).

2. **Interval $(-1, 1)$ — choose $x = 0$:**

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0
$$

   Confirms $f'(x) < 0$ ($f$ is strictly decreasing on $[-1, 1]$).

3. **Interval $(1, \infty)$ — choose $x = 2$:**

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = +9 > 0
$$

   Confirms $f'(x) > 0$ ($f$ is strictly increasing on $[1, \infty)$).

---

## Why This Exercise Matters

- **3-Second Sanity Check ($x = 0$):** Simply plugging $x = 0$ into $f'(0) = 3(-1)(1) = -3 < 0$ takes three seconds and would have immediately caught the student's reversed sign chart before writing a single conclusion!
