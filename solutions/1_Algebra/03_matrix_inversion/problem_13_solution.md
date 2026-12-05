# Problem 13: Undoing a Composite Transformation

## Question

The matrices

$$
S=
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix},\qquad H=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
$$

describe nonuniform scaling and shear. For $T=HS$, find $T^{-1}$ in two ways:

1. first compute $T$, then its inverse,
2. use $(HS)^{-1}=S^{-1}H^{-1}$.

Compare the results. Additionally compute $H^{-1}S^{-1}$ and verify that the incorrect order gives a different matrix. Explain the rule: "when undoing a composition of operations, we undo them from the end."

---

## Solution

### 1. Way 1: Compute $T = HS$ First, Then Find $T^{-1}$

#### Step 1: Compute the Composite Matrix $T = HS$

$$
\begin{aligned}
T = HS &=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1(2) + 1(0) & 1(0) + 1(1) \\
0(2) + 1(0) & 0(0) + 1(1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 1 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Step 2: Invert $T$ Using the $2 \times 2$ Formula

Since $\det T = (2)(1) - (1)(0) = 2 \neq 0$:

$$
T^{-1} = \frac{1}{2}
\begin{pmatrix}
1 & -1 \\
0 & 2 \\
\end{pmatrix}
= \begin{pmatrix}
\frac{1}{2} & -\frac{1}{2} \\
0 & 1 \\
\end{pmatrix}
$$

---

### 2. Way 2: Compute $S^{-1}$ and $H^{-1}$ Individually, Then Form $S^{-1}H^{-1}$

#### Step 1: Find $S^{-1}$ and $H^{-1}$

- $S$ stretches the $x$-coordinate by $2$ and leaves $y$ unchanged, so $S^{-1}$ scales $x$ by $\frac{1}{2}$:

$$
S^{-1} =
\begin{pmatrix}
\frac{1}{2} & 0 \\
0 & 1 \\
\end{pmatrix}
$$

- $H$ shears horizontally by $+1 \cdot y$, so $H^{-1}$ shears horizontally in the opposite direction by $-1 \cdot y$ (and $\det H = 1$):

$$
H^{-1} =
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}
$$

#### Step 2: Multiply in Reversed Order $S^{-1}H^{-1}$

$$
\begin{aligned}
(HS)^{-1} = S^{-1} H^{-1} &=
\begin{pmatrix}
\frac{1}{2} & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
\frac{1}{2}(1) + 0(0) & \frac{1}{2}(-1) + 0(1) \\
0(1) + 1(0) & 0(-1) + 1(1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
\frac{1}{2} & -\frac{1}{2} \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

#### Comparison of Way 1 and Way 2

Both methods produce the exact same inverse matrix:

$$
T^{-1} = S^{-1} H^{-1} =
\begin{pmatrix}
\frac{1}{2} & -\frac{1}{2} \\
0 & 1 \\
\end{pmatrix}
$$

---

### 3. Computing the Incorrect Order $H^{-1}S^{-1}$

Multiplying the individual inverses **without** reversing the order gives:

$$
\begin{aligned}
H^{-1} S^{-1} &=
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
\frac{1}{2} & 0 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1\left(\frac{1}{2}\right) + (-1)(0) & 1(0) + (-1)(1) \\
0\left(\frac{1}{2}\right) + 1(0) & 0(0) + 1(1) \\
\end{pmatrix} \\
&=
\begin{pmatrix}
\frac{1}{2} & -1 \\
0 & 1 \\
\end{pmatrix}
\end{aligned}
$$

Comparing the $(1,2)$ entries shows $-\frac{1}{2} \neq -1$, so $H^{-1} S^{-1} \neq T^{-1}$. Indeed, testing $(HS)(H^{-1} S^{-1})$ confirms it fails to give $I$:

$$
T \left(H^{-1} S^{-1}\right) =
\begin{pmatrix}
2 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
\frac{1}{2} & -1 \\
0 & 1 \\
\end{pmatrix}
= \begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}
\neq I_2
$$

---

### 4. Explaining the Rule: "Undo Operations from the End"

1. **Action on a Vector $(x, y)^T$:**
   When $T = HS$ acts on a vector $(x, y)^T$, the rightmost matrix $S$ acts **first**, and $H$ acts **second**:

$$
\begin{pmatrix}
x \\
y \\
\end{pmatrix}
\xrightarrow{\ S\ (\mathrm{first:\ double\ }x)\ }
\begin{pmatrix}
2x \\
y \\
\end{pmatrix}
\xrightarrow{\ H\ (\mathrm{second:\ add\ }y\mathrm{\ to\ top})\ }
\begin{pmatrix}
2x + y \\
y \\
\end{pmatrix}
$$

2. **Reversing the Chain Step by Step:**
   Starting from the output $(u, v)^T = (2x + y, y)^T$, the most recently applied operation was adding $y = v$ to $2x$. To isolate $2x$, we **must first undo $H$** (subtract $v$, applying $H^{-1}$ to get $2x = u - v$) and **only then undo $S$** (divide by $2$, applying $S^{-1}$ to recover $x = \frac{u - v}{2} = \frac{1}{2}u - \frac{1}{2}v$):

$$
\begin{pmatrix}
2x + y \\
y \\
\end{pmatrix}
\xrightarrow{\ H^{-1}\ (\mathrm{undo\ last\ step})\ }
\begin{pmatrix}
2x \\
y \\
\end{pmatrix}
\xrightarrow{\ S^{-1}\ (\mathrm{undo\ first\ step})\ }
\begin{pmatrix}
x \\
y \\
\end{pmatrix}
$$

   If we mistakenly divide by $2$ *before* subtracting $y$ (which is what $H^{-1} S^{-1}$ does), we get $\frac{2x + y}{2} - y = x - \frac{1}{2}y \neq x$. Algebraically, placing $S^{-1} H^{-1}$ next to $HS$ allows the inner pair $S S^{-1}$ to meet and cancel first: $(H S)(S^{-1} H^{-1}) = H(S S^{-1})H^{-1} = H I H^{-1} = I$.

---

## Why This Exercise Matters

- **Socks-and-Shoes Principle in Linear Algebra:** Just as putting on socks then shoes is undone by taking off shoes first and socks second, any composite transformation $T = A_k \cdots A_2 A_1$ has inverse $T^{-1} = A_1^{-1} A_2^{-1} \cdots A_k^{-1}$.
