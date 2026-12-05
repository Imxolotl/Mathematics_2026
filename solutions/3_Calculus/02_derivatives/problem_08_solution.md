# Problem 8: Two Exponential Functions

## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

---

## Solution

### 1. Computing the Derivative $f'(x)$

By the sum rule, we differentiate each exponential term separately:

1. **First term $e^{2x - 3}$:**
   Applying the chain rule to $e^{u(x)}$ with inner function $u(x) = 2x - 3$ and $u'(x) = 2$:

$$
\left(e^{2x - 3}\right)' = e^{2x - 3} \cdot (2x - 3)' = 2e^{2x - 3}
$$

2. **Second term $5^x$:**
   Applying the general exponential differentiation rule $\left(a^x\right)' = a^x \ln a$ (for $a > 0$) with base $a = 5$:

$$
\left(5^x\right)' = 5^x \ln 5
$$

Combining both derivatives gives:

$$
f'(x) = 2e^{2x - 3} + 5^x \ln 5
$$

---

### 2. Explaining Why $2$ Appears in the First Term and $\ln 5$ Appears in the Second

Although both extra factors ($2$ and $\ln 5$) ultimately arise from the chain rule applied to the natural exponential $e^u$, they reflect two distinct features of exponential functions:

#### 1. Origin of the Factor $2$ in $2e^{2x - 3}$ (Scaling of the Input Variable)

Here the base is already Euler's number $e$ (for which $(e^u)' = e^u$), while the exponent $u(x) = 2x - 3$ changes **twice as fast** as $x$ ($\frac{du}{dx} = 2$; note that the constant shift $-3$ has derivative $0$). By the chain rule:

$$
\frac{d}{dx}\left(e^{2x - 3}\right) = e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) = 2e^{2x - 3}
$$

Thus the factor $2$ comes from the **slope of the linear exponent** $2x - 3$.

#### 2. Origin of the Factor $\ln 5$ in $5^x \ln 5$ (Change of Base to the Natural Base $e$)

Here the exponent is simply $x$ (slope $1$), **but the base is $5 \neq e$**. Using the inverse identity $5 = e^{\ln 5}$, we rewrite $5^x$ with base $e$:

$$
5^x = \left(e^{\ln 5}\right)^x = e^{(\ln 5)x}
$$

Now $5^x$ has been converted into $e^{v(x)}$ with linear exponent $v(x) = (\ln 5)x$! Differentiating via the exact same chain rule brings down the constant coefficient $\ln 5$ from the exponent:

$$
\begin{aligned}
\frac{d}{dx}\left(5^x\right) &= \frac{d}{dx}\left(e^{(\ln 5)x}\right) \\
                             &= e^{(\ln 5)x} \cdot \frac{d}{dx}\left((\ln 5)x\right) \\
                             &= e^{(\ln 5)x} \cdot \ln 5 \\
                             &= 5^x \ln 5
\end{aligned}
$$

Thus the factor $\ln 5 \approx 1.6094$ converts the growth rate of base $5$ into natural logarithmic units (whereas for base $e$, $\ln e = 1$, which is why $(e^x)' = e^x \ln e = e^x$ needs no visible logarithm factor).

---

## Verification and Consistency Checks

### Alternative Rewrite of the First Term Using Exponent Laws

Notice $e^{2x - 3} = e^{-3} \cdot e^{2x} = e^{-3}\left(e^2\right)^x$. Applying the base-$a$ rule with $a = e^2$ gives:

$$
\left(e^{-3}\left(e^2\right)^x\right)' = e^{-3}\left(e^2\right)^x \ln\left(e^2\right) = e^{2x - 3} \cdot 2 = 2e^{2x - 3}
$$

confirming that both mechanisms are completely unified by $\left(a^{kx + b}\right)' = k(\ln a)\,a^{kx + b}$.

---

## Why This Exercise Matters

- **Why Base $e$ Is "Natural" in Calculus:** Base $e$ is the unique positive base whose tangent slope at $x = 0$ equals $1$ ($\ln e = 1$). Every other base $a > 0$ carries the scaling factor $\ln a$ upon differentiation.
