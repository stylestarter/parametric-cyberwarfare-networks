<div align="center">

<img src="figures/emblem.svg" alt="Strategy simplex orbit and hub network" width="440"/>

# Parametric Strategy in Military Cyberwarfare

### A Game-Theoretic and Algorithmic Analysis for Dynamic Decision-Making and Adversarial Forecasting

**Chloe Monique Quevedo**
<br/>
BSc Thesis in Management and Computer Science, LUISS Guido Carli University (Rome)
<br/>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

![Game Theory](https://img.shields.io/badge/Game%20Theory-Nash%20Equilibria-3B82F6?style=for-the-badge)
![Learning](https://img.shields.io/badge/Learning-Fictitious%20Play%20%C2%B7%20Replicator-E05A6B?style=for-the-badge)
![Networks](https://img.shields.io/badge/Networks-Spillover%20%C2%B7%20Hub%20Centrality-8B5CF6?style=for-the-badge)

<br/>

**[Abstract](#abstract)** ·
**[Key Findings](#key-findings)** ·
**[The Game](#part-i-the-attacker-defender-game)** ·
**[Learning Dynamics](#learning-dynamics)** ·
**[Diagnosis](#part-ii-diagnosing-the-original-equilibrium)** ·
**[Parametric Conditions](#part-iii-the-conditions-for-a-full-support-equilibrium)** ·
**[Network Extension](#part-iv-from-one-target-to-a-network)** ·
**[Reproduce](#repository-and-reproducibility)**

</div>

---

## Abstract

Cyber conflict is often portrayed as a contest of technology, yet at its core it is a contest of **strategy**. This thesis studies how attackers and defenders make decisions in adversarial cyber environments through **game theory, adaptive learning, and network analysis**.

Starting from the attacker–defender model of Ma et al. (2024), the work combines **analytical equilibrium derivation** with **computational simulation** under two learning rules, *fictitious play* and *replicator dynamics*, to examine whether predicted equilibria actually emerge from adaptive behaviour. The analysis then extends from a single target to a **network of interconnected critical-infrastructure nodes**, showing how strategic incentives and network topology interact.

The result is a framework for understanding dynamic decision-making and adversarial adaptation in contemporary military cyberwarfare. It rests on two structural findings: one about **parameters** and one about **topology**.

---

## Key Findings

> [!IMPORTANT]
> **Finding 1: Equilibrium is conditional, not automatic.**
> A three-level attacker–defender game does *not* automatically sustain an equilibrium in which all three strategies are played. A full-support mixed Nash equilibrium exists only when the reward and cost parameters satisfy explicit **indifference and feasibility conditions** that the original framework never states. When those conditions fail, the intermediate strategies are eliminated and the game collapses to a contest between extremes. This thesis derives those conditions from first principles, constructs a configuration that satisfies them, and confirms the result with three independent methods.

> [!IMPORTANT]
> **Finding 2: In a network, position overrides priority.**
> Once actions propagate across operational dependencies, the most strategically valuable node is not the one with the highest standalone importance. The Telecommunications hub (ranked **3rd** by intrinsic weight) becomes the **1st** most valuable target under spillover. Its premium over its weight share **grows monotonically with network size**, from +17.7 to +28.0 percentage points as the network expands from 3 to 6 nodes.

<div align="center">

| Result | Value |
|:---|:---:|
| Equilibrium recovered by **three independent methods** (analytical, fictitious play, time-averaged replicator) | $(0.5,\ 0.4,\ 0.1)$ |
| Joint strategy profiles per player in the 5-node network | $3^5 = 243$ |
| Payoff-matrix entries evaluated per 5-node experiment | $243^2 = 59{,}049$ |
| Attacker payoff increase at the Telecoms hub under spillover | **+423%** |
| Hub centrality premium at $n = 6$ | **+0.280** |

</div>

---

## Motivation

The battlefield is already digital:

| Year | Incident | Strategic lesson |
|:---:|:---|:---|
| 2010 | **Stuxnet** reaches Iran's air-gapped Natanz enrichment facility | Isolated targets can be reached through their network dependencies |
| 2015–16 | **Ukrainian power grid** taken offline by cyberattack | The first confirmed cyberattack to cut electricity to civilians at scale |
| 2016 | **Bangladesh Bank / SWIFT** heist | Financial messaging exposes many attack surfaces |
| 2020 | **SolarWinds** supply-chain intrusion across U.S. federal agencies | Compromising a hub lets the cascade do the rest |
| 2022 | **Viasat** satellite network severed hours before the invasion of Ukraine | Attackers strike the most *connected* node, not the most "important" one |

Every defensive measure changes the attacker's incentives, and every offensive capability changes how defenders allocate resources. That interdependence is exactly what game theory was built to analyse. Yet real adversaries do not know the equilibrium in advance: they **learn**. This thesis asks whether equilibrium predictions survive contact with adaptive learning, and what changes when the battlefield becomes a network.

---

## Research Roadmap

```mermaid
flowchart LR
    A["Ch. 2<br/>Foundations<br/>Nash · FP · RD"] --> B["Ch. 3<br/>Build the game<br/>initial parameters"]
    B --> C{"Do learning dynamics<br/>recover a full-support<br/>equilibrium?"}
    C -- "No: a1, d1 collapse" --> D["Ch. 3.9<br/>Analytical proof<br/>negative probability"]
    D --> E["Ch. 4<br/>Derive parametric<br/>conditions"]
    E --> F["Ch. 4.5–4.6<br/>Construct and verify<br/>calibrated game"]
    F --> G["Ch. 4.8–4.9<br/>FP · RD · time-average<br/>· simplex"]
    G --> H["Ch. 5<br/>Network extension<br/>5 infrastructure nodes"]
    H --> I["Exp. 1–4<br/>spillover and<br/>hub premium"]
    I --> J["Ch. 6<br/>Two structural<br/>findings"]
```

---

## Part I: The Attacker–Defender Game

### Players and strategies

A two-player **zero-sum** game between an **attacker** (any adversarial entity: state units, criminal groups, independent hackers) and a **defender** (a government agency, a corporate security team, a critical-infrastructure operator). Each side chooses an intensity level:

| | Level 0 | Level 1 | Level 2 |
|:---|:---:|:---:|:---:|
| **Attacker** $A_i$ | $A_0$: No attack | $A_1$: Moderate attack | $A_2$: High-intensity attack |
| **Defender** $D_j$ | $D_0$: No defence | $D_1$: Moderate defence | $D_2$: Strong defence |

### Parameters

```math
\underbrace{w_1 < w_2}_{\text{attack rewards}}, \qquad
\underbrace{c_{a1} < c_{a2}}_{\text{attack costs}}, \qquad
\underbrace{c_{d1} < c_{d2}}_{\text{defence costs}}
```

Success conditions: $A_1$ succeeds only against $D_0$; $A_2$ succeeds against $D_0$ and $D_1$; $D_2$ neutralises every attack.

### General payoff matrix (attacker's payoff; the defender receives the negative)

```math
U \;=\;
\begin{array}{c|ccc}
 & D_0 & D_1 & D_2 \\ \hline
A_0 & 0 & c_{d1} & c_{d2} \\
A_1 & w_1 - c_{a1} & c_{d1} - c_{a1} & c_{d2} - c_{a1} \\
A_2 & w_2 - c_{a2} & w_2 + c_{d1} - c_{a2} & c_{d2} - c_{a2}
\end{array}
```

Under the zero-sum structure, a defender who over-invests against an opponent who never attacks transfers that cost to the attacker: misallocated defence is a real strategic loss.

Strategies are mixed: the attacker plays $p = (p_0, p_1, p_2)$ and the defender plays $q = (q_0, q_1, q_2)$, each in the probability simplex

```math
\Delta^2 = \left\{ x \in \mathbb{R}^3 \;:\; x_i \ge 0,\ \sum_{i=0}^{2} x_i = 1 \right\}.
```

A **Nash equilibrium** $(p^*, q^*)$ is a profile in which neither player can gain by deviating alone. In a **full-support** mixed equilibrium every strategy is played with positive probability, so each player must be *indifferent* among all three of their actions.

---

## Learning Dynamics

Equilibrium theory says where play *should* end up. Learning algorithms test whether adaptive players actually get there.

### Fictitious play (Brown, 1951)

Each player best-responds to the empirical frequency of the opponent's past actions. With action counts $C_i^t(a)$:

```math
\hat{p}^{\,t}(a) = \frac{C_1^t(a)}{t}, \qquad
\hat{q}^{\,t}(d) = \frac{C_2^t(d)}{t}
```

```math
a^t \in \arg\max_{a \in \{A_0,A_1,A_2\}} \; u_1\!\left(a, \hat{q}^{\,t}\right), \qquad
d^t \in \arg\max_{d \in \{D_0,D_1,D_2\}} \; u_2\!\left(d, \hat{p}^{\,t}\right)
```

In two-player zero-sum games the empirical distributions converge to the set of Nash equilibria (Robinson, 1951). That makes fictitious play a **diagnostic**: if it does not find the predicted equilibrium, the payoff structure may not support it.

### Replicator dynamics (Taylor and Jonker, 1978)

Strategies grow in proportion to how much they outperform the population average:

```math
\dot{x}_i \;=\; x_i \Big( u_i(x) - \bar{u}(x) \Big), \qquad \bar{u}(x) = \sum_k x_k\, u_k(x)
```

Discretised with step size $\eta = 0.01$:

```math
x_i^{t+1} \;\propto\; x_i^t + \eta\, x_i^t \Big( u_i(x^t) - \bar{u}(x^t) \Big)
```

In zero-sum games with an interior equilibrium, replicator dynamics are **conservative** (Hofbauer and Sigmund, 1998). Trajectories orbit the equilibrium instead of converging to it, and the quantity

```math
H(x, y) \;=\; \sum_i p_i^* \ln x_i \;+\; \sum_j q_j^* \ln y_j
```

is a constant of motion. The equilibrium is the centre of the orbit, not its resting point.

---

## Part II: Diagnosing the Original Equilibrium

### Initial calibration

| $w_1$ | $w_2$ | $c_{a1}$ | $c_{a2}$ | $c_{d1}$ | $c_{d2}$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 15 | 25 | 5 | 8 | 4 | 7 |

These values respect every ordering assumption of the model, and give the numerical payoff matrix:

```math
U \;=\;
\begin{array}{c|rrr}
 & D_0 & D_1 & D_2 \\ \hline
A_0 & 0 & 4 & 7 \\
A_1 & 10 & -1 & 2 \\
A_2 & 17 & 21 & -1
\end{array}
```

A warning sign is already visible: $U(A_1, D_1) = -1 < U(A_0, D_1) = 4$. A moderate attack against a moderate defence is worse than not attacking at all.

### What the algorithms found (20,000 iterations each)

<div align="center">
<img src="figures/fig01-fp-initial.png" alt="Fictitious play under initial parameters" width="900"/>
<br/><sub><b>Figure 1.</b> Fictitious play under the initial parameters. The intermediate strategies (orange) collapse to zero almost immediately and never recover.</sub>
</div>

<br/>

| Method | Attacker $(p_0, p_1, p_2)$ | Defender $(q_0, q_1, q_2)$ |
|:---|:---:|:---:|
| Fictitious play | $(0.715,\ 0.00005,\ 0.285)$ | $(0.318,\ 0.00005,\ 0.682)$ |
| Replicator dynamics (final iterate) | $(1.0,\ 0.0,\ 0.0)$ | $(0.0,\ 0.0,\ 1.0)$ |

<div align="center">
<img src="figures/fig02-rd-initial.png" alt="Replicator dynamics under initial parameters" width="900"/>
<br/><sub><b>Figure 2.</b> Replicator dynamics under the initial parameters. Cycling happens between two strategies only; the intermediate strategies are driven extinct from the start.</sub>
</div>

<br/>

Two algorithms built on entirely different principles, one on belief and best response and the other on evolutionary selection, eliminate $A_1$ and $D_1$. That points to a property of the payoff matrix itself, not of either algorithm.

### Stage 1: Attempting the full three-strategy equilibrium, by hand

Write $q_2 = 1 - q_0 - q_1$. The attacker's expected utilities against the defender's mixture are:

```math
\begin{aligned}
EU(A_0) &= 4q_1 + 7(1 - q_0 - q_1) &&= 7 - 7q_0 - 3q_1 \\
EU(A_1) &= 10q_0 - q_1 + 2(1 - q_0 - q_1) &&= 2 + 8q_0 - 3q_1 \\
EU(A_2) &= 17q_0 + 21q_1 - (1 - q_0 - q_1) &&= -1 + 18q_0 + 22q_1
\end{aligned}
```

Imposing indifference:

```math
EU(A_0) = EU(A_1) \;\Longrightarrow\; 5 = 15q_0 \;\Longrightarrow\; q_0 = \tfrac{1}{3}
```

```math
EU(A_0) = EU(A_2) \;\Longrightarrow\; 8 = 25q_0 + 25q_1 \;\Longrightarrow\; q_0 + q_1 = 0.32
```

```math
\boxed{\,q_1 = 0.32 - \tfrac{1}{3} \approx -0.013 \;<\; 0\,}
```

> [!WARNING]
> **A negative probability.** To make the attacker indifferent between $A_0$ and $A_1$, the defender would need more weight on $D_0$ than the total allowed on $D_0$ and $D_1$ combined. The two indifference conditions are incompatible: **no full-support equilibrium exists under these parameters.**

### Stage 2: The reduced-support equilibrium

Restricting supports to $\lbrace A_0, A_2 \rbrace$ and $\lbrace D_0, D_2 \rbrace$:

```math
\underbrace{7(1 - q_0)}_{EU(A_0)} = \underbrace{17q_0 - (1 - q_0)}_{EU(A_2)}
\;\Longrightarrow\; q_0^* = \tfrac{8}{25} = 0.32
```

```math
\underbrace{17(1 - p_0)}_{\text{vs. } D_0} = \underbrace{7p_0 - (1 - p_0)}_{\text{vs. } D_2}
\;\Longrightarrow\; p_0^* = \tfrac{18}{25} = 0.72
```

```math
p^* = (0.72,\ 0,\ 0.28), \qquad q^* = (0.32,\ 0,\ 0.68), \qquad v^* = 7 \cdot 0.68 = 4.76
```

**Exclusion check.** Neither player gains from deviating to an intermediate strategy:

```math
EU(A_1 \mid q^*) = 10(0.32) + 2(0.68) = 4.56 \;<\; v^* = 4.76
```

```math
U_{\text{att}}(D_1 \mid p^*) = 4(0.72) + 21(0.28) = 8.76 \;>\; v^* = 4.76
```

The analytical equilibrium matches the fictitious-play output almost exactly: $(0.72, 0, 0.28)$ against $(0.715, 0.00005, 0.285)$.

---

## Part III: The Conditions for a Full-Support Equilibrium

Rather than testing parameters and hoping, the thesis derives the conditions directly from the equilibrium definition.

### Attacker-side indifference determines the defender's mixture

```math
\begin{aligned}
U(A_0) &= q_1 c_{d1} + q_2 c_{d2} \\
U(A_1) &= q_0 w_1 + q_1 c_{d1} + q_2 c_{d2} - c_{a1} \\
U(A_2) &= w_2 (q_0 + q_1) + q_1 c_{d1} + q_2 c_{d2} - c_{a2}
\end{aligned}
```

```math
U(A_0) = U(A_1) \;\Longrightarrow\; c_{a1} = q_0\, w_1,
\qquad
U(A_0) = U(A_2) \;\Longrightarrow\; c_{a2} = w_2\,(q_0 + q_1)
```

### Defender-side indifference determines the attacker's mixture

```math
\begin{aligned}
U(D_0) &= p_1 (w_1 - c_{a1}) + p_2 (w_2 - c_{a2}) \\
U(D_1) &= c_{d1} + p_2 w_2 - p_1 c_{a1} - p_2 c_{a2} \\
U(D_2) &= c_{d2} - p_1 c_{a1} - p_2 c_{a2}
\end{aligned}
```

```math
U(D_0) = U(D_1) \;\Longrightarrow\; p_1 w_1 = c_{d1},
\qquad
U(D_0) = U(D_2) \;\Longrightarrow\; p_1 w_1 + p_2 w_2 = c_{d2}
```

### Closed-form equilibrium

Each player's mixture is pinned down by the **opponent's** costs, a defining feature of mixed equilibria in zero-sum games:

```math
\boxed{
\begin{aligned}
q_0^* &= \frac{c_{a1}}{w_1}, &\quad q_1^* &= \frac{c_{a2}}{w_2} - \frac{c_{a1}}{w_1}, &\quad q_2^* &= 1 - \frac{c_{a2}}{w_2} \\[8pt]
p_1^* &= \frac{c_{d1}}{w_1}, &\quad p_2^* &= \frac{c_{d2} - c_{d1}}{w_2}, &\quad p_0^* &= 1 - \frac{c_{d1}}{w_1} - \frac{c_{d2} - c_{d1}}{w_2}
\end{aligned}
}
```

### Feasibility: the parameter region that admits full support

Requiring every probability to lie in $[0, 1]$:

```math
\underbrace{0 \le c_{a1} \le w_1, \quad 0 \le c_{a2} \le w_2, \quad \frac{c_{a2}}{w_2} \ge \frac{c_{a1}}{w_1}}_{\text{defender's mixture is valid}}
\qquad\qquad
\underbrace{c_{d2} \ge c_{d1} \ge 0, \quad \frac{c_{d1}}{w_1} + \frac{c_{d2} - c_{d1}}{w_2} \le 1}_{\text{attacker's mixture is valid}}
```

> [!NOTE]
> **This explains the failure in Part II.** The initial calibration gives $c_{a1}/w_1 = 5/15 = 0.333$ but $c_{a2}/w_2 = 8/25 = 0.32$. The condition $c_{a2}/w_2 \ge c_{a1}/w_1$ is violated by exactly the margin that produced $q_1 \approx -0.013$. In other words, the high-intensity attack must be *proportionally* more costly, relative to its reward, than the moderate one.

### Constructing a valid configuration

Rewards and defence costs are chosen inside the feasible region ($w_2 = 2w_1$, with $c_{d1}/w_1 = 0.4$ and $(c_{d2} - c_{d1})/w_2 = 0.1$, summing to $0.5 \le 1$). The attack costs then follow from the calibration rule

```math
c_{a1} = w_1 - c_{d1} + \frac{w_1}{w_2}\,(c_{d1} - c_{d2}) = 5,
\qquad
c_{a2} = w_2 + c_{d1} - c_{d2} = 18
```

| $w_1$ | $w_2$ | $c_{a1}$ | $c_{a2}$ | $c_{d1}$ | $c_{d2}$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 10 | 20 | **5** | **18** | 4 | 6 |

```math
U_{\text{cal}} \;=\;
\begin{array}{c|rrr}
 & D_0 & D_1 & D_2 \\ \hline
A_0 & 0 & 4 & 6 \\
A_1 & 5 & -1 & 1 \\
A_2 & 2 & 6 & -12
\end{array}
```

### Verification

```math
q^* = \left(\tfrac{5}{10},\ \tfrac{18}{20} - \tfrac{5}{10},\ 1 - \tfrac{18}{20}\right) = (0.5,\ 0.4,\ 0.1)
```

```math
p^* = \left(1 - 0.4 - 0.1,\ \tfrac{4}{10},\ \tfrac{6 - 4}{20}\right) = (0.5,\ 0.4,\ 0.1)
```

Every row and every column pays the same against the opponent's equilibrium mixture, so indifference holds exactly:

```math
U_{\text{cal}}\, q^* = \begin{pmatrix} 2.2 \\ 2.2 \\ 2.2 \end{pmatrix},
\qquad
p^{*\top} U_{\text{cal}} = \begin{pmatrix} 2.2 & 2.2 & 2.2 \end{pmatrix},
\qquad
v^* = 2.2
```

### Learning dynamics on the calibrated game

<div align="center">
<img src="figures/fig03-fp-calibrated.png" alt="Fictitious play under calibrated parameters" width="900"/>
<br/><sub><b>Figure 3.</b> Fictitious play under the calibrated parameters. All three strategies now survive and settle near (0.5, 0.4, 0.1).</sub>
</div>

<br/>

<div align="center">
<img src="figures/fig04-rd-calibrated.png" alt="Replicator dynamics under calibrated parameters" width="900"/>
<br/><sub><b>Figure 4.</b> Replicator dynamics under the calibrated parameters. Persistent cycling across <i>all three</i> strategies. No strategy is ever eliminated: this is the Hamiltonian orbit, not a failure to converge.</sub>
</div>

<br/>

Reading the final replicator iterate, $(0.0, 1.0, 0.0)$, would be misleading: it is just one point on a moving orbit. The right estimator is the **time average**:

```math
\bar{x}(T) = \frac{1}{T} \sum_{t=1}^{T} x^{(t)}, \qquad
\bar{y}(T) = \frac{1}{T} \sum_{t=1}^{T} y^{(t)}, \qquad
\lim_{T \to \infty} \big(\bar{x}(T), \bar{y}(T)\big) = (p^*, q^*)
```

computed here with a burn-in of 2,000 iterations.

<div align="center">
<img src="figures/fig05-rd-time-averaged.png" alt="Time-averaged replicator dynamics" width="900"/>
<br/><sub><b>Figure 5.</b> Time-averaged replicator dynamics. The orbit's centre of mass recovers the equilibrium.</sub>
</div>

### Three methods, one equilibrium

| Method | Mechanism | Attacker | Defender |
|:---|:---|:---:|:---:|
| **Analytical derivation** | Indifference conditions | $(0.500,\ 0.400,\ 0.100)$ | $(0.500,\ 0.400,\ 0.100)$ |
| **Fictitious play** | Belief and best response | $(0.504,\ 0.398,\ 0.098)$ | $(0.501,\ 0.389,\ 0.110)$ |
| **Replicator, time-averaged** | Evolutionary selection | $(0.498,\ 0.402,\ 0.100)$ | $(0.509,\ 0.378,\ 0.113)$ |

### The orbit made visible

Each mixed strategy maps to a point in the plane through the barycentric transformation

```math
\mathbf{r} = x_0\, \mathbf{v}_0 + x_1\, \mathbf{v}_1 + x_2\, \mathbf{v}_2,
\qquad
\mathbf{v}_0 = (0, 0),\quad \mathbf{v}_1 = (1, 0),\quad \mathbf{v}_2 = \left(\tfrac{1}{2}, \tfrac{\sqrt{3}}{2}\right)
```

<div align="center">
<img src="figures/fig06-simplex-orbit.png" alt="Replicator trajectory on the 2-simplex" width="520"/>
<br/><sub><b>Figure 6.</b> The attacker's replicator trajectory on the 2-simplex. Closed loops sweep the interior around the equilibrium at (0.5, 0.4, 0.1): the geometric signature of a conservative Hamiltonian system.</sub>
</div>

<br/>

> *The equilibrium is not where the system stops. It is the structure around which the orbit continuously organises itself.*

---

## Part IV: From One Target to a Network

Real cyber conflict does not unfold at a single point. The calibrated game is embedded in a network of critical-infrastructure targets, each with **its own payoff matrix** that reflects its real attack and defence economics.

### The infrastructure portfolio

| Node | Target | Documented attack | Rank | Weight $w_i$ |
|:---:|:---|:---|:---:|:---:|
| $N_0$ | Military Command and Control | SolarWinds, 2020 | 1 | 1.80 |
| $N_1$ | National Power Grid | Ukraine blackout, 2015/16 | 2 | 1.11 |
| $N_2$ | Telecommunications Backbone | Viasat, 2022 | 3 | 0.83 |
| $N_3$ | SWIFT / Central Bank | Bangladesh Bank, 2016 | 4 | 0.68 |
| $N_4$ | Nuclear Facility SCADA | Stuxnet, 2010 | 5 | 0.58 |

The ranking follows a *blind-then-destroy* doctrine (Libicki, 2009). Importance weights follow a power-law decay with $\gamma = 0.7$, normalised to sum to $n$:

```math
w_i \;=\; n \cdot \frac{(i+1)^{-\gamma}}{\sum_{j=0}^{n-1} (j+1)^{-\gamma}}, \qquad \gamma = 0.7
```

The exponent $\gamma = 0.7$ avoids two degenerate cases: at $\gamma = 0$ the ranking is ignored, and at $\gamma \ge 1$ the lower-ranked nodes become negligible.

### Node-specific payoff matrices (attacker payoff)

```math
U_0^{\text{C2}} = \begin{bmatrix} 0 & 1 & 3 \\ 7 & 0 & 2 \\ 16 & 17 & -1 \end{bmatrix}
\quad
U_1^{\text{Grid}} = \begin{bmatrix} 0 & 4 & 5 \\ 7 & 3 & 4 \\ 6 & 10 & -5 \end{bmatrix}
\quad
U_2^{\text{Tel}} = \begin{bmatrix} 0 & 4 & 6 \\ 7 & 1 & 3 \\ 7 & 11 & -7 \end{bmatrix}
```

```math
U_3^{\text{SWIFT}} = \begin{bmatrix} 0 & 6 & 10 \\ 8 & 4 & 8 \\ 14 & 20 & 6 \end{bmatrix}
\quad
U_4^{\text{Nuc}} = \begin{bmatrix} 0 & 1 & 2 \\ 5 & 0 & 1 \\ 11 & 12 & -1 \end{bmatrix}
```

Rows are attacker actions $A_0, A_1, A_2$; columns are defender actions $D_0, D_1, D_2$.

| Node | Strategic character |
|:---|:---|
| $N_0$ Military C2 | High attack cost; attacker deterred, defender commits to maximum hardening |
| $N_1$ Power Grid | Accessible SCADA; moderate attack has the best return; genuinely contested |
| $N_2$ Telecoms | Balanced parameters; neither side commits to extremes |
| $N_3$ SWIFT / Bank | Low attack entry cost; defender must fortify heavily |
| $N_4$ Nuclear SCADA | Prohibitive attack cost reflecting air-gapped isolation |

### Topology: documented dependencies, not random edges

A random Erdős–Rényi graph would make results depend on the random draw. Instead, $A_{ij} = 1$ **if and only if** a cyber action at node $j$ has an immediate, direct operational impact on node $i$ through shared infrastructure.

```math
A \;=\;
\begin{array}{c|ccccc}
 & N_0 & N_1 & N_2 & N_3 & N_4 \\ \hline
N_0 & 0 & 1 & 1 & 0 & 0 \\
N_1 & 1 & 0 & 1 & 1 & 0 \\
N_2 & 1 & 1 & 0 & 1 & 1 \\
N_3 & 0 & 1 & 1 & 0 & 0 \\
N_4 & 0 & 0 & 1 & 0 & 0
\end{array}
\qquad \deg(N_2) = 4
```

Telecoms connects to every node, mirroring its real role as the connective tissue of critical infrastructure (Rinaldi et al., 2001). That generalises to a **hub-and-spoke rule** for any $n \in [3, 8]$: $N_2$ connects to all nodes, and $N_1$ connects to all nodes except the Nuclear facility.

### Spillover: how actions propagate

With neighbour set $\mathcal{N}(i) = \lbrace j : A_{ij} = 1 \rbrace$, the payoff at node $i$ under joint profiles $(\mathbf{a}, \mathbf{d})$ is

```math
V_i(\mathbf{a}, \mathbf{d}) \;=\;
\underbrace{w_i\, U_i[a_i, d_i]}_{\text{local}}
\;+\; \underbrace{\alpha_{\text{att}} \sum_{j \in \mathcal{N}(i)} w_j\, U_j[a_j, d_i]}_{\text{attacker spillover}}
\;+\; \underbrace{\alpha_{\text{def}} \sum_{j \in \mathcal{N}(i)} w_i\, U_i[a_i, d_j]}_{\text{defender spillover}}
```

```math
U_{\text{total}}(\mathbf{a}, \mathbf{d}) = \sum_{i=0}^{n-1} V_i(\mathbf{a}, \mathbf{d}),
\qquad
\alpha_{\text{att}} = \alpha_{\text{def}} \in \{0,\ 0.35\}
```

The game stays zero-sum because every term is a positively weighted combination of zero-sum node games.

### Joint strategy space and marginals

Each player now chooses an action at **every** node at once, giving $3^n$ joint profiles and a $3^n \times 3^n$ payoff matrix (27 × 27 for 3 nodes, 243 × 243 for 5, 729 × 729 for 6). Fictitious play runs on the joint matrix, and the converged joint distribution $\pi$ is collapsed to per-node marginals:

```math
\mu_k(s) \;=\; \sum_{\mathbf{p}\,:\, p_k = s} \pi(\mathbf{p}), \qquad s \in \{0, 1, 2\}
```

```mermaid
flowchart LR
    M["Node matrices U_i<br/>weights w_i"] --> J["Joint payoff matrix<br/>3^n x 3^n"]
    T["Adjacency A<br/>hub-and-spoke"] --> J
    S["Spillover<br/>alpha = 0 or 0.35"] --> J
    J --> F["Fictitious play<br/>5,000 iterations"]
    F --> G["Per-node marginals<br/>mu_k(s)"]
    G --> R["Dominant actions<br/>expected payoffs"]
```

---

### Experiment 1: Three-node clique, no spillover

$X$ = Military C2 ($w = 3$), $Y$ = Power Grid ($w = 2$), $Z$ = Telecoms ($w = 1$), in a full clique. Every pair among these three has a direct dependency.

<div align="center">
<img src="figures/exp1-network-3node.png" alt="Experiment 1 network" width="520"/>
<img src="figures/exp1-distributions-payoffs.png" alt="Experiment 1 distributions and payoffs" width="900"/>
<br/><sub><b>Experiment 1.</b> Each node converges to its own equilibrium: deterrence at Military C2, a contest at the Power Grid, caution at Telecoms.</sub>
</div>

### Experiment 2: Five-node hub-and-spoke, no spillover

<div align="center">
<img src="figures/exp2-strategy-per-node.png" alt="Experiment 2 strategies per node" width="900"/>
<img src="figures/exp2-payoffs-per-node.png" alt="Experiment 2 payoffs per node" width="900"/>
<br/><sub><b>Experiment 2.</b> With α = 0, edges are strategically inert. N3 (SWIFT) is the only node where the defender holds the advantage: attacker −1.836, defender +1.836.</sub>
</div>

<br/>

Baseline dominant actions are set entirely by local matrices:

```math
N_0 = \tfrac{A_0}{D_2}, \quad N_1 = \tfrac{A_1}{D_1}, \quad N_2 = \tfrac{A_0}{D_2}, \quad N_3 = \tfrac{A_2}{D_2}, \quad N_4 = \tfrac{A_0}{D_2}
```

### Experiment 3: Activating the network (three nodes, $\alpha = 0 \to 0.35$)

<table>
<tr>
<td width="50%"><img src="figures/exp3-no-spillover.png" alt="No spillover"/></td>
<td width="50%"><img src="figures/exp3-full-spillover.png" alt="Full spillover"/></td>
</tr>
<tr>
<td align="center"><sub>No spillover (α = 0)</sub></td>
<td align="center"><sub>Full spillover (α = 0.35)</sub></td>
</tr>
</table>

<div align="center">
<img src="figures/exp3-payoff-comparison.png" alt="Experiment 3 payoff comparison" width="900"/>
</div>

| Node | Weight | $E[U]_{\text{att}}$, $\alpha = 0$ | $E[U]_{\text{att}}$, $\alpha = 0.35$ | Change |
|:---|:---:|:---:|:---:|:---:|
| $X$ Military C2 | 3 | +9.42 | +9.88 | **+5%** |
| $Y$ Power Grid | 2 | +3.92 | +13.56 | **+246%** |
| $Z$ Telecoms | 1 | +2.18 | +10.89 | **+399%** |

Amplification is **inversely related to weight**: the least important node gains the most, because it sits within reach of heavier neighbours. The defender at the Power Grid also moves from $D_1$ to $D_2$, because maximum hardening there now protects the neighbours too.

### Experiment 4: Network overrides priority (five nodes, $\alpha = 0 \to 0.35$)

<div align="center">
<img src="figures/exp4-network-5node-spillover.png" alt="Experiment 4 network under full spillover" width="760"/>
<br/><sub><b>Experiment 4.</b> Five-node hub-and-spoke network under full spillover. N2 (Telecoms, centre) accumulates spillover from all four neighbours.</sub>
</div>

<br/>

<table>
<tr>
<td width="60%"><img src="figures/exp4-payoffs-n0-n2.png" alt="Payoffs N0 to N2"/></td>
<td width="40%"><img src="figures/exp4-payoffs-n3-n4.png" alt="Payoffs N3 and N4"/></td>
</tr>
</table>

| Node | Dominant action, $\alpha = 0$ | Dominant action, $\alpha = 0.35$ | $E[U]_{\text{att}}$ shift |
|:---|:---:|:---:|:---|
| $N_0$ Military C2 | $A_0 / D_2$ | $A_0 / D_2$ | $+5.57 \to +9.21$ (+65%) |
| $N_1$ Power Grid | $A_1 / D_1$ | $A_1 / D_2$ | defender upgrades to maximum hardening |
| $N_2$ Telecoms hub | $A_0 / D_2$ | $A_0 / D_2$ | $+1.80 \to +9.42$ (**+423%**) |
| $N_3$ SWIFT / Bank | $A_2 / D_2$ | $A_2 / D_0$ | defender **abandons** hardening: the hub's defensive spillover substitutes for it |
| $N_4$ Nuclear SCADA | $A_0 / D_2$ | $A_2 / D_2$ | becomes a **high-intensity target** through the hub |

```math
\underbrace{N_0 > N_1 > N_2 > N_3 > N_4}_{\text{no spillover}}
\quad\longrightarrow\quad
\underbrace{N_2 > N_0 > N_1 > N_3,\, N_4}_{\text{full spillover}}
```

The $N_4$ shift recovers the structural logic of **Stuxnet**: an air-gapped facility reached by propagating through its network dependencies rather than confronting its isolation directly.

### The hub premium grows with the network

Is the inversion specific to five nodes? The **hub centrality premium** measures how much more value $N_2$ captures than its weight alone predicts:

```math
\operatorname{premium}(n) \;=\;
\frac{E[U]_{\text{att}}(N_2)}{\sum_i E[U]_{\text{att}}(N_i)}\Bigg|_{\alpha = 0.35}
\;-\;
\frac{w_{N_2}}{\sum_i w_i}
```

<div align="center">
<img src="figures/fig07-hub-premium.png" alt="Hub centrality premium as n grows" width="900"/>
<br/><sub><b>Figure 7.</b> Left: N2's weight share falls as nodes are added, while its spillover payoff share rises. The shaded gap is the hub premium. Right: N2's absolute attacker payoff under full spillover against no spillover.</sub>
</div>

<br/>

| $n$ | 3 | 4 | 5 | 6 |
|:---|:---:|:---:|:---:|:---:|
| Hub premium | +0.177 | +0.219 | +0.240 | **+0.280** |

From $n = 3$ to $n = 6$, $N_2$'s weight share falls from 0.222 to 0.151 while its payoff share under spillover rises from 0.399 to 0.430. Its absolute payoff rises from 6.50 to 10.41, against roughly 1.3 to 1.9 with no spillover. Every node added is another propagation channel into the hub, so **the premium does not plateau**.

---

## Implications

| For | Implication |
|:---|:---|
| **Threat modelling** | Equilibrium claims must be *derived*, not assumed. A model that projects mixed-strategy balance onto a payoff structure unable to support it produces confident predictions with no link to real adversary behaviour. |
| **Defence budgeting** | Allocating by static priority ranking chronically under-protects hubs. The misallocation grows as infrastructure becomes more interconnected. |
| **Cyber intelligence** | Short-run behaviour is not a stable configuration. An adversary that suddenly looks aggressive may be passing through one phase of a strategic orbit. The right metric is the **time-averaged** distribution, not the snapshot. |
| **Strategy** | Cyberwarfare is played across a dependency graph, not as a set of separate one-on-one contests. |

> *A defender who thinks in nodes will be consistently outmaneuvered by an attacker who thinks in edges.*

---

## Limitations and Future Work

| Excluded | Natural extension |
|:---|:---|
| Asymmetric information (players know the payoff matrices) | Bayesian fictitious play |
| Multi-actor ecology (states, criminal groups, private firms) | Expanded player sets, coalition dynamics |
| Static topology | Adjacency matrix as a function of game state |
| Strategic topology manipulation (adding or removing edges before a campaign) | Network formation games |

Each extension will complicate the model. None is expected to undo the structural insight that the network produces.

---

## Repository and Reproducibility

```text
parametric-cyberwarfare-networks/
├── learning_algorithms.ipynb   # Chapters 3–4: single-location game
├── network_analysis.ipynb      # Chapter 5: multi-node network extension
├── figures/                    # Figures used in this README
└── README.md
```

| Notebook | Contents | Thesis reference |
|:---|:---|:---|
| `learning_algorithms.ipynb` | Fictitious play and replicator dynamics under the initial parameters | Ch. 3.7–3.8 |
| | Fictitious play and replicator dynamics under the calibrated parameters | Ch. 4.8–4.9.1 |
| | Time-averaged replicator dynamics with burn-in | Sec. 4.9.2 |
| | Simplex phase portrait and animation | Sec. 4.9.3 |
| `network_analysis.ipynb` | Node matrices, hub-and-spoke adjacency, joint payoff builder, marginal extraction | Ch. 5, Pseudocodes 3–9 |
| | Experiments 1–4 and hub-premium scaling for $n = 3$ to $6$ | Sec. 5.7.1–5.7.5 |

### Run locally

```bash
git clone https://github.com/stylestarter/parametric-cyberwarfare-networks.git
cd parametric-cyberwarfare-networks
pip install numpy matplotlib jupyter
jupyter notebook
```

| Setting | Single-location | Network |
|:---|:---:|:---:|
| Iterations | 20,000 | 5,000 |
| Replicator step size $\eta$ | 0.01 | — |
| Burn-in for time average | 2,000 | — |
| Initial distribution | uniform $(1/3, 1/3, 1/3)$ | uniform counts |
| Spillover $\alpha$ | — | 0 and 0.35 |
| Weight decay $\gamma$ | — | 0.7 |

---

## Citation

```bibtex
@thesis{quevedo2026parametric,
  author  = {Quevedo, Chloe Monique},
  title   = {Parametric Strategy in Military Cyberwarfare: A Game-Theoretic and
             Algorithmic Analysis for Dynamic Decision-Making and Adversarial Forecasting},
  school  = {LUISS Guido Carli University},
  type    = {BSc Thesis, Management and Computer Science},
  year    = {2026},
  note    = {Supervisor: Prof. Xavier Venel}
}
```

## Key References

- Ma, X., Abdelfattah, W., Luo, D., Innab, N., Shutaywi, M., and Deebani, W. (2024). Non-cooperative game theory with generative adversarial network for effective decision-making in military cyber warfare. *Annals of Operations Research*.
- Nash, J. F. (1951). Non-cooperative games. *Annals of Mathematics*, 54(2), 286–295.
- Brown, G. W. (1951). Iterative solution of games by fictitious play. In *Activity Analysis of Production and Allocation*.
- Robinson, J. (1951). An iterative method of solving a game. *Annals of Mathematics*, 54(2), 296–301.
- Taylor, P. D., and Jonker, L. B. (1978). Evolutionary stable strategies and game dynamics. *Mathematical Biosciences*, 40, 145–156.
- Hofbauer, J., and Sigmund, K. (1998). *Evolutionary Games and Population Dynamics*. Cambridge University Press.
- Fudenberg, D., and Levine, D. K. (1998). *The Theory of Learning in Games*. MIT Press.
- Alpcan, T., and Başar, T. (2011). *Network Security: A Decision and Game-Theoretic Approach*. Cambridge University Press.
- Rinaldi, S. M., Peerenboom, J. P., and Kelly, T. K. (2001). Identifying, understanding, and analyzing critical infrastructure interdependencies. *IEEE Control Systems Magazine*, 21(6), 11–25.
- Barabási, A.-L., and Albert, R. (1999). Emergence of scaling in random networks. *Science*, 286(5439), 509–512.

The full 38-entry reference list is in the thesis.

---

<div align="center">

<sub>Supervised by Prof. Xavier Venel · LUISS Guido Carli University · 2025/2026</sub>

<br/>

*The war is ongoing. The iterations continue. And every cycle is, as it has always been, a hypothesis converging.*

</div>
