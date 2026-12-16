# Problem 7: Exponential Growth

## Question

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

---

## Solution

### 1. Verifying $N'(t) = k N(t)$ by Differentiation

Treating the initial population $N_0 > 0$ and the growth-rate constant $k > 0$ as constants with respect to time $t$, differentiate $N(t) = N_0 e^{kt}$ using the constant-multiple rule and the chain rule $\left(e^{kt}\right)' = k e^{kt}$:

$$
\begin{aligned}
N'(t) &= \left(N_0 e^{kt}\right)' \\
      &= N_0 \left(e^{kt}\right)' \\
      &= N_0 \left(k e^{kt}\right) \\
      &= k \left(N_0 e^{kt}\right) \\
      &= k N(t)
\end{aligned}
$$

This verifies that at every instant $t$, the rate of growth $N'(t)$ is directly proportional to the current population size $N(t)$, with proportionality constant $k$ (the relative growth rate $\frac{N'(t)}{N(t)} = k$).

---

### 2. Finding the Population Doubling Time $T$

The **doubling time** $T$ is the time elapsed from $t = 0$ (when $N(0) = N_0 > 0$) until the population reaches twice its initial size, $N(T) = 2 N_0$:

$$
N_0 e^{kT} = 2 N_0
$$

Since $N_0 > 0$, divide both sides by $N_0$:

$$
e^{kT} = 2
$$

Take the natural logarithm of both sides ($\ln(e^{kT}) = kT$) and divide by $k > 0$:

$$
\begin{aligned}
kT &= \ln 2 \\
T &= \frac{\ln 2}{k}
\end{aligned}
$$

Thus, the doubling time is **$T = \frac{\ln 2}{k} \approx \frac{0.6931}{k}$**.

---

### 3. Why the Doubling Time Does Not Depend on $N_0$

1. **Algebraic Explanation (Linear Scaling Cancellation):**
   In the equation $N_0 e^{kT} = 2 N_0$ (and more generally in $N(t + T) = N_0 e^{k(t + T)} = N(t) e^{kT} = 2 N(t)$), the initial size $N_0$ enters purely as a multiplicative scale factor on both sides, so dividing by $N_0$ removes it completely before solving for $T$.
2. **Physical / Biological Explanation (Proportional Growth Rate):**
   Because $N'(t) = k N(t)$, every individual in the population reproduces at the same average per-capita rate $k$ independently of how large the colony is. If Colony B starts with $10$ times as many organisms as Colony A ($10 N_0$ vs. $N_0$), Colony B needs to add $10$ times as many new organisms to double—**but** it also has $10$ times as many organisms reproducing simultaneously ($N'_B = 10 N'_A$)! The $10\times$ larger target and the $10\times$ faster absolute growth rate balance out identically, so every population governed by $e^{kt}$ doubles in the same fixed time $T = \frac{\ln 2}{k}$ starting from *any* moment $t$.

---

## Verification and Consistency Checks

### Substitution Check at $t + T$ for Arbitrary Starting Time $t$

Evaluating $N\left(t + \frac{\ln 2}{k}\right)$ for any time $t \ge 0$:

$$
N\left(t + \frac{\ln 2}{k}\right) = N_0 e^{k\left(t + \frac{\ln 2}{k}\right)} = N_0 e^{kt + \ln 2} = N_0 e^{kt} \cdot e^{\ln 2} = 2 N(t)
$$

confirming that the population doubles over **every** time window of length $T = \frac{\ln 2}{k}$, regardless of $N_0$ or $t$.

---

## Why This Exercise Matters

- **Signature Property of Exponential Processes:** Constant doubling time (for $k > 0$, such as cell division or compound interest—where $T \approx \frac{0.70}{k}$ is the origin of finance's "Rule of 70") and constant half-life (for radioactive decay $k < 0$) uniquely characterize exponential functions.
