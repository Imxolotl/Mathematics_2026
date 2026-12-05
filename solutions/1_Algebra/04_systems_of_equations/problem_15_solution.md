# Problem 15: Classifying Three Systems

## Question

For each of the following systems, perform only as much elimination as necessary to recognize its type:

**System 1**

$$
\begin{cases}
x+y=2, \\
x-y=0,
\end{cases}
$$

**System 2**

$$
\begin{cases}
x+y=2, \\
2x+2y=4,
\end{cases}
$$

**System 3**

$$
\begin{cases}
x+y=2, \\
2x+2y=5.
\end{cases}
$$

For each, justify the classification: one solution, infinitely many solutions, or no solution.

---

## Solution

In each $2 \times 2$ system below, a **single forward elimination step** eliminating $x$ from Row 2 reduces the augmented matrix to row echelon form, which is already enough to read off the exact solution type without solving further.

---

### 1. System 1 — Exactly One Solution

#### Minimal Elimination

Start with the augmented matrix and perform $R_2 \leftarrow R_2 - R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
1 & -1 & \mid & 0 \\
\end{pmatrix}
\xrightarrow{\ R_2 \leftarrow R_2 - R_1\ }
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -2 & \mid & -2 \\
\end{pmatrix}
$$

We stop here—no back-substitution is needed to classify the system.

#### Justification

- **No contradiction:** Neither row has the form $(0\ \ 0 \mid c)$ with $c \neq 0$, so the system is consistent.
- **No free variables:** Both columns have non-zero pivots ($1$ in Column 1 and $-2$ in Column 2). With $2$ pivots for $2$ unknowns ($2 - 2 = 0$ free variables), Row 2 uniquely determines $y$ and Row 1 then uniquely determines $x$.
- **Classification:** **Exactly one solution.**

---

### 2. System 2 — Infinitely Many Solutions

#### Minimal Elimination

Start with the augmented matrix and perform $R_2 \leftarrow R_2 - 2R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 4 \\
\end{pmatrix}
\xrightarrow{\ R_2 \leftarrow R_2 - 2R_1\ }
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

We stop here.

#### Justification

- **No contradiction:** Row 2 is $(0\ \ 0 \mid 0)$, representing the identity $0 = 0$, so the system is consistent (the second equation was simply $2$ times the first equation).
- **Presence of a free variable:** There is only $1$ pivot (in Column 1) for $2$ unknowns ($x$ and $y$), leaving $2 - 1 = 1$ free variable ($y = t \in \mathbb{R}$, with $x = 2 - t$).
- **Classification:** **Infinitely many solutions.**

---

### 3. System 3 — No Solution (Inconsistent)

#### Minimal Elimination

Start with the augmented matrix and perform $R_2 \leftarrow R_2 - 2R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 5 \\
\end{pmatrix}
\xrightarrow{\ R_2 \leftarrow R_2 - 2R_1\ }
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 1 \\
\end{pmatrix}
$$

We stop immediately.

#### Justification

- **Contradictory row:** Row 2 is $(0\ \ 0 \mid 1)$, which corresponds to the equation $0x + 0y = 1$, i.e., $0 = 1$. Since $0 = 1$ is false for all real pairs $(x, y)$, no pair $(x, y)$ can satisfy both equations simultaneously.
- **Classification:** **No solution** (inconsistent system).

---

## Verification and Summary Comparison Table

| System | Echelon Matrix After 1 Step | Bottom Row Structure | Pivots vs. Unknowns | Classification | Geometric Picture in $\mathbb{R}^2$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **System 1** | Row 2: $(0,\ -2 \mid -2)$ | Non-zero pivot $-2 \neq 0$ | $2$ pivots, $2$ unknowns | **1 unique solution** | Intersecting lines (at $(1,1)$) |
| **System 2** | Row 2: $(0,\ 0 \mid 0)$ | Identity $0 = 0$ | $1$ pivot, $2$ unknowns ($1$ free) | **Infinitely many solutions** | Coincident (identical) lines |
| **System 3** | Row 2: $(0,\ 0 \mid 1)$ | Contradiction $0 = 1$ | Pivot in augmented column | **No solution** | Parallel, distinct lines |

---

## Why This Exercise Matters

- **Recognizing All Three Cases Directly from Row Echelon Form:** Every linear system ultimately falls into one of these three structural patterns after forward elimination:
  1. No row $(0\ \dots\ 0 \mid c \neq 0)$ and every variable has a pivot $\implies$ **unique solution**.
  2. No row $(0\ \dots\ 0 \mid c \neq 0)$ and at least one non-pivot (free) variable $\implies$ **infinitely many solutions**.
  3. At least one row $(0\ \dots\ 0 \mid c \neq 0)$ $\implies$ **no solution**.
