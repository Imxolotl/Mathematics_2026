# Problem 10: A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

---

## Solution

### 1. Geometric Setup and Building the Cost Function

```text
   Opposite bank:   A' ------ x ------> P ------------ (500 - x) ------------ B
                    |                  /
                    | 100 m          /  Underwater segment AP:
     River          |              /    length = sqrt(x^2 + 100^2), unit cost = 2c
                    |            /
   Near bank:       A ----------'       Land segment PB:
                                        length = 500 - x, unit cost = c
```

Let $A'$ denote the point on the opposite bank directly across from $A$, so $\triangle AA'P$ has a right angle at $A'$ with $|AA'| = 100\,\mathrm{m}$ and $|A'B| = 500\,\mathrm{m}$.
- **Decision variable $x$:** Let $x\ [\mathrm{m}]$ be the distance along the opposite bank from $A'$ toward $B$ to the landing point $P$ where the cable emerges from the water.
- **Unit costs:** Let $c > 0$ denote the cost per meter of laying cable **on land**; then the cost per meter **underwater** is $2c$.
- **Segment lengths:**
  - Underwater length (by the Pythagorean theorem on $\triangle AA'P$):

$$
|AP| = \sqrt{100^2 + x^2} = \sqrt{x^2 + 10{,}000}
$$

  - Land length from $P$ to $B$:

$$
|PB| = 500 - x
$$

Multiplying each segment's length by its unit cost gives the total cost function $C(x)$:

$$
C(x) = 2c\sqrt{x^2 + 10{,}000} + c(500 - x) = c\left(2\sqrt{x^2 + 10{,}000} + 500 - x\right)
$$

---

### 2. Determining the Domain of $C(x)$

Why must the optimal landing point $P$ satisfy $0 \le x \le 500$?
- Landing to the left of $A'$ ($x < 0$) would make **both** the underwater cable $\sqrt{x^2 + 10{,}000} > 100$ and the land cable $500 - x > 500$ strictly longer than landing directly at $A'$ ($x = 0$).
- Landing past $B$ ($x > 500$) would require an underwater segment longer than $\sqrt{500^2 + 100^2}$ *plus* backtracking on land of length $x - 500 > 0$, strictly worse than heading straight to $B$ ($x = 500$).

Therefore, the relevant domain is the closed bounded interval:

$$
D_C = [0, 500] \quad [\mathrm{m}]
$$

*(Here $x = 0$ means crossing straight perpendicular to the river and running $500\,\mathrm{m}$ on land; $x = 500$ means running the entire cable diagonally underwater directly from $A$ to $B$.)*

---

### 3. Finding the Cost-Minimizing Landing Point $x$

Differentiating $C(x) = c\left(2(x^2 + 10{,}000)^{1/2} + 500 - x\right)$ on $[0, 500]$ using the chain rule:

$$
\begin{aligned}
C'(x) &= c\left(2 \cdot \frac{1}{2\sqrt{x^2 + 10{,}000}} \cdot (2x) - 1\right) \\
      &= c\left(\frac{2x}{\sqrt{x^2 + 10{,}000}} - 1\right)
\end{aligned}
$$

Since $c > 0$, setting $C'(x) = 0$ gives:

$$
\frac{2x}{\sqrt{x^2 + 10{,}000}} = 1 \iff 2x = \sqrt{x^2 + 10{,}000}
$$

Notice this requires $x > 0$. Squaring both sides:

$$
\begin{aligned}
4x^2 &= x^2 + 10{,}000 \\
3x^2 &= 10{,}000 \\
x^2 &= \frac{10{,}000}{3} \\
x &= \frac{100}{\sqrt{3}} = \frac{100\sqrt{3}}{3}\,\mathrm{m} \approx 57.74\,\mathrm{m}
\end{aligned}
$$

Clearly $x^* = \frac{100\sqrt{3}}{3} \approx 57.74\,\mathrm{m}$ lies strictly inside $[0, 500]$.

---

### 4. Verifying Global Optimality on $[0, 500]$ and Interpreting the Solution

Comparing $C'(x)$ signs and comparing $C(x^*)$ against both boundary endpoints $x = 0$ and $x = 500$:
- For $0 \le x < \frac{100\sqrt{3}}{3}$: $4x^2 < x^2 + 10{,}000 \implies C'(x) < 0$ (cost strictly decreases).
- For $\frac{100\sqrt{3}}{3} < x \le 500$: $4x^2 > x^2 + 10{,}000 \implies C'(x) > 0$ (cost strictly increases).

Evaluating the total cost at the critical point and both endpoints:
1. **Perpendicular crossing ($x = 0$):** $C(0) = c(2 \cdot 100 + 500) = 700c$.
2. **Optimal angled crossing ($x^* = \frac{100}{\sqrt{3}} \approx 57.74\,\mathrm{m}$):**
   Since $\sqrt{(x^*)^2 + 10{,}000} = \sqrt{\frac{40{,}000}{3}} = \frac{200}{\sqrt{3}}$:

$$
C\left(\frac{100\sqrt{3}}{3}\right) = c\left(2 \cdot \frac{200}{\sqrt{3}} + 500 - \frac{100}{\sqrt{3}}\right) = c\left(500 + \frac{300}{\sqrt{3}}\right) = \left(500 + 100\sqrt{3}\right)c \approx 673.21\,c
$$

3. **All-underwater diagonal ($x = 500$):** $C(500) = 2c\sqrt{260{,}000} = 200\sqrt{26}\,c \approx 1019.80\,c$.

#### Optimal Engineering Prescription

The cable should emerge from the water at **$x = \frac{100\sqrt{3}}{3}\,\mathrm{m} \approx 57.74\,\mathrm{m}$ downstream from the point directly opposite $A$** (traveling $\frac{200\sqrt{3}}{3} \approx 115.47\,\mathrm{m}$ underwater at a $30^\circ$ angle to the normal, and the remaining $500 - \frac{100\sqrt{3}}{3} \approx 442.26\,\mathrm{m}$ along the river bank to $B$).

---

## Why This Exercise Matters

- **Snell's Law of Refraction in Economics:** Notice $\sin\theta = \frac{x^*}{|AP|} = \frac{100/\sqrt{3}}{200/\sqrt{3}} = \frac{1}{2} = \frac{c}{2c}$ ($\theta = 30^\circ$)! Minimizing weighted travel cost obeys the exact same sine law as light refracting between water and air.
