# Problem 8: Number of Requests Handled by a Server

## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

---

## Solution

### 1. Total Number of Requests Arriving During $[0, 5]$

Because $r(t)$ gives the arrival rate in $\mathrm{requests/min}$ and $dt$ has units of $\mathrm{min}$, integrating $r(t)$ from $t = 0$ to $t = 5$ accumulates the total number of incoming requests ($\mathrm{requests/min} \times \mathrm{min} = \mathrm{requests}$):

$$
\begin{aligned}
N_{\mathrm{total}} = \int_{0}^{5} r(t)\,dt &= \int_{0}^{5}(100 + 20t)\,dt \\
                                           &= \left[100t + 10t^2\right]_{0}^{5} \\
                                           &= \left(100(5) + 10(5)^2\right) - (0 + 0) \\
                                           &= 500 + 250 \\
                                           &= 750\ \mathrm{requests}
\end{aligned}
$$

Thus, a total of **$750$ requests** arrived during the first $5$ minutes.

---

### 2. Average Rate of Incoming Requests Over $[0, 5]$

Applying the average-value formula over the $5$-minute interval $[0, 5]$:

$$
\begin{aligned}
r_{\mathrm{avg}} &= \frac{1}{5 - 0}\int_{0}^{5} r(t)\,dt \\
                 &= \frac{750\ \mathrm{requests}}{5\ \mathrm{min}} \\
                 &= 150\ \mathrm{requests/min}
\end{aligned}
$$

Thus, the average incoming traffic rate is **$150\ \mathrm{requests/min}$**.

---

### 3. Comparing $r_{\mathrm{avg}}$ with the Endpoint Rates $r(0)$ and $r(5)$

Evaluate the arrival rate at the start ($t = 0$) and end ($t = 5$) of the monitoring window:
- Initial rate:

$$
r(0) = 100 + 20(0) = 100\ \mathrm{requests/min}
$$

- Final rate:

$$
r(5) = 100 + 20(5) = 200\ \mathrm{requests/min}
$$

#### Comparison

Notice that the integral average $r_{\mathrm{avg}} = 150\ \mathrm{requests/min}$ lies **exact halfway** between $r(0) = 100$ and $r(5) = 200$:

$$
r_{\mathrm{avg}} = 150 = \frac{100 + 200}{2} = \frac{r(0) + r(5)}{2} = r(2.5)
$$

**Why this exact midpoint equality holds here:**
Because $r(t) = 100 + 20t$ is a **linear function** of $t$ (traffic ramps up at a constant acceleration of $20\ \mathrm{requests/min^2}$), the region under $y = r(t)$ on $[0, 5]$ is a straight-edged trapezoid. The area of a trapezoid equals its width times the arithmetic mean of its two parallel vertical sides ($\frac{100 + 200}{2} \times 5 = 750$), so the continuous integral average coincides with the simple endpoint average $\frac{r(0) + r(5)}{2}$ and is attained at the midpoint $t = 2.5\ \mathrm{min}$. *(By contrast, for a nonlinear curved rate like $f(x) = x^2$ in Problem 6, the integral average $3$ differed from the endpoint average $\frac{0 + 9}{2} = 4.5$!)*

---

## Verification and Consistency Checks

### Base-Load Plus Ramp-Up Decomposition

Splitting $r(t) = 100 + 20t$ into two physical components over $5$ minutes:
1. Constant baseline traffic of $100\ \mathrm{requests/min}$ for $5\ \mathrm{min}$: $100 \times 5 = 500\ \mathrm{requests}$.
2. Additional linearly ramping traffic $20t$ (triangle of base $5$ and height $100$): $\frac{1}{2} \times 5 \times 100 = 250\ \mathrm{requests}$.
3. Total: $500 + 250 = 750\ \mathrm{requests}$, matching our integral calculation.

---

## Why This Exercise Matters

- **Integrating Rates in Computing and Engineering:** Whether integrating network throughput ($\mathrm{MB/s} \to \mathrm{MB}$), server request rate ($\mathrm{req/min} \to \mathrm{requests}$), or electrical power ($\mathrm{W} = \mathrm{J/s} \to \mathrm{J}$), integrating any rate with respect to time yields the total accumulated quantity.
