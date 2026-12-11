<div align="center">

# 🛡️ Parametric Strategy in Military Cyberwarfare

### A Game-Theoretic & Algorithmic Analysis for Dynamic Decision-Making and Adversarial Forecasting

*Equilibrium derivation, adaptive learning dynamics and networked spillover in attacker–defender conflict over critical infrastructure*

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-numerical%20core-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualisation-11557c?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-reproducible-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Game Theory](https://img.shields.io/badge/Game%20Theory-zero--sum-e05c6e?style=for-the-badge)
![Evolutionary Dynamics](https://img.shields.io/badge/Evolutionary-Dynamics-4ec9a0?style=for-the-badge)

**Chloe Monique Quevedo** · BSc Thesis · LUISS Guido Carli University
Supervisor: **Prof. Xavier Venel**

</div>

---

## 🧾 In Short

This thesis models state-level cyber conflict over critical infrastructure as a **parametric zero-sum attacker–defender game**, and derives the analytical conditions under which a **full-support mixed Nash equilibrium** exists. It then tests whether that equilibrium is **dynamically reachable** under two adaptive learning processes, **fictitious play** and **replicator dynamics**, rather than assuming players compute it directly. Finally, it extends the model to a **multi-node infrastructure network with cross-node spillover**, solving the resulting joint game to measure how topology reshapes strategic value. The central result is that, under interdependence, **network position can dominate intrinsic asset value** in determining which targets an adversary prioritises.

---

## 📌 Abstract

Cyber operations against critical infrastructure are strategic interactions under uncertainty: attackers choose escalation intensity, defenders choose hardening levels, and neither observes the other's choice. Building on the attacker–defender framework of Ma et al. (2024), this thesis formalises the interaction as a 3 × 3 zero-sum game parameterised by attack rewards, attack costs and defence costs, and studies it in two stages.

**I. Equilibrium feasibility and learning dynamics.** Solving the indifference conditions shows that parameter orderings which are economically plausible are *not sufficient* for a full-support equilibrium. The initial calibration produces a **negative equilibrium probability** ($q_1 = -0.013$), and the infeasibility is independently confirmed by fictitious play and replicator dynamics, both of which drive the intermediate strategies to zero and collapse the support to a 2 × 2 subgame. Deriving explicit parameter restrictions gives a recalibrated game with interior equilibrium $\mathbf{p}^* = \mathbf{q}^* = (0.5, 0.4, 0.1)$ and value $v = 2.2$. Fictitious play converges to it within about 0.011 (max-norm). Replicator dynamics, consistent with the **conservative, Hamiltonian structure** of zero-sum replicator flows, does not converge pointwise but **orbits** the equilibrium, and its **time-averaged** trajectory recovers it within about 0.022.

**II. Networked conflict and spillover.** The model is extended to a five-node critical-infrastructure graph — military C2, power grid, telecoms, interbank messaging and nuclear SCADA — whose topology follows physical dependency and whose node-level payoff matrices are calibrated to documented operations (SolarWinds, Ukraine 2015/16, Viasat, Bangladesh Bank, Stuxnet). Spillover between adjacent nodes is introduced through attack- and defence-side coupling coefficients, yielding a **243 × 243 joint strategic game** solved by fictitious play and decomposed into per-node marginal strategies. Under spillover ($\alpha = 0.35$) the model exhibits a **hub-centrality inversion**: the telecoms hub, ranked third by intrinsic weight, becomes the attacker's highest-payoff target (expected attacker payoff 1.80 → 9.42), overtaking military C2. Scaling the network from 3 to 6 nodes shows the hub's payoff share rising while its weight share falls, widening the positional premium from +0.18 to +0.28.

> **Core insight:** in interdependent infrastructure, strategic value is a property of the **network**, not only of the node. Defensive allocation based on asset value alone systematically under-protects connective systems, and equilibrium analysis needs dynamic validation before it can inform policy.

---

## 🧭 Contents

- [In Short](#-in-short)
- [Abstract](#-abstract)
- [Why This Matters](#-why-this-matters)
- [Research Questions](#-research-questions)
- [Theoretical Model](#-theoretical-model)
- [Part I — Equilibrium Feasibility & Learning Dynamics](#-part-i--equilibrium-feasibility--learning-dynamics)
- [Part II — Networked Cyber Conflict](#-part-ii--networked-cyber-conflict)
- [Key Findings](#-key-findings)
- [Repository Structure](#-repository-structure)
- [Reproducibility](#-reproducibility)
- [Future Directions](#-future-directions)
- [Author](#-author)

---

## 🌐 Why This Matters

Critical infrastructure — command-and-control systems, power grids, telecommunications, financial messaging and industrial control systems — is now a primary theatre of interstate conflict. Defensive budgets are finite, attacker intent is unobservable, and infrastructure is **tightly coupled**: a breach in one system propagates into others.

This work contributes a framework for:

- **Defensive resource allocation.** Mixed equilibria give a principled answer to *"how often should each level of defence be deployed?"* when the adversary is strategic and unpredictable.
- **Adversarial forecasting.** Learning dynamics show how real adversaries, who adapt rather than solve equations, are likely to behave over repeated engagements, and when their behaviour will *not* settle.
- **Model-risk awareness.** Showing that intuitive parameter choices can yield infeasible equilibria is a direct warning for any policy model built on hand-calibrated payoffs.
- **Infrastructure prioritisation.** The hub-centrality result supports treating connective systems as strategic assets in their own right, not merely as supporting utilities.

---

## ❓ Research Questions

| # | Question | Method |
|---|---|---|
| **RQ1** | Under what parametric conditions does the attacker–defender game admit a full-support mixed Nash equilibrium? | Analytical derivation via indifference conditions |
| **RQ2** | Is that equilibrium reachable by adaptive players? | Fictitious play · replicator dynamics · simplex phase analysis |
| **RQ3** | How does embedding targets in a network with spillover alter equilibrium behaviour and payoffs? | Joint-strategy game over clique and hub-and-spoke topologies |
| **RQ4** | Can network position outweigh intrinsic target value? | Hub-centrality scaling experiment, $n = 3 \ldots 6$ |

---

## 📐 Theoretical Model

Building on the attacker–defender framework of **Ma et al. (2024)**, each player chooses among three escalation levels:

- **Attacker** $a \in \{a_0, a_1, a_2\}$ — no attack, moderate attack, high-intensity attack
- **Defender** $d \in \{d_0, d_1, d_2\}$ — no defence, moderate defence, full hardening

The attacker's payoff matrix is parameterised by attack rewards $w_1 < w_2$, attack costs $c^a_1 < c^a_2$, and defence costs $c^d_1 < c^d_2$:

$$
U \;=\;
\begin{pmatrix}
0 & c^d_1 & c^d_2 \\[2pt]
w_1 - c^a_1 & c^d_1 - c^a_1 & c^d_2 - c^a_1 \\[2pt]
w_2 - c^a_2 & w_2 + c^d_1 - c^a_2 & c^d_2 - c^a_2
\end{pmatrix}
$$

The game is **zero-sum** (defender payoff $= -U$). Notation is consistent throughout: $\mathbf{p}$ denotes the attacker's mixed strategy and $\mathbf{q}$ the defender's.

A full-support mixed equilibrium $(\mathbf{p}^*, \mathbf{q}^*)$ requires every pure strategy to earn the game value $v$ against the opponent's mix:

$$
U\mathbf{q}^* = v\,\mathbf{1}, \qquad \mathbf{p}^{*\top} U = v\,\mathbf{1}^{\top}, \qquad \mathbf{p}^*, \mathbf{q}^* \in \operatorname{int}(\Delta^2)
$$

Satisfying the ordering constraints is **necessary but not sufficient**: the solution must also lie strictly inside the probability simplex.

---

## 🔬 Part I — Equilibrium Feasibility & Learning Dynamics

*Notebook: [`learning_algorithms.ipynb`](learning_algorithms.ipynb)*

### Learning algorithms

**Fictitious play** — each player best-responds to the empirical frequency of the opponent's past actions:

$$
a_{t+1} \in \arg\max_{a}\, \big(U\,\bar{\mathbf{q}}_t\big)_a, \qquad
d_{t+1} \in \arg\min_{d}\, \big(\bar{\mathbf{p}}_t^{\top} U\big)_d
$$

**Two-population replicator dynamics** — strategies grow in proportion to their excess payoff over the population mean (explicit Euler integration, $\eta = 0.01$, 20,000 steps, simplex re-projection for numerical stability):

$$
\dot{p}_i = p_i\big[(U\mathbf{q})_i - \mathbf{p}^{\top}U\mathbf{q}\big], \qquad
\dot{q}_j = q_j\big[(-\mathbf{p}^{\top}U)_j + \mathbf{p}^{\top}U\mathbf{q}\big]
$$

### Stage 1 — Initial calibration: a feasibility failure

Parameters $w = (15, 25)$, $c^a = (5, 8)$, $c^d = (4, 7)$ satisfy every ordering assumption, yet solving the indifference system gives

$$
\mathbf{q} = (0.333,\; \mathbf{-0.013},\; 0.680)
$$

That is a **negative probability**, so no full-support equilibrium exists. Both algorithms detect the failure independently:

| Algorithm | Attacker $(p_0, p_1, p_2)$ | Defender $(q_0, q_1, q_2)$ | Diagnosis |
|---|---|---|---|
| Fictitious play | (0.714, **0.000**, 0.286) | (0.319, **0.000**, 0.680) | Middle strategies driven out; support collapses to 2 × 2 |
| Replicator dynamics | (1.000, 0.000, 0.000) | (0.000, 0.000, 1.000) | Converges to the simplex boundary |

### Stage 2 — Recalibration from the indifference conditions

Parameters derived analytically to place the equilibrium in the simplex interior — $w = (10, 20)$, $c^a = (5, 18)$, $c^d = (4, 6)$ — give

$$
\mathbf{p}^* = \mathbf{q}^* = (0.5,\; 0.4,\; 0.1), \qquad v = 2.2
$$

| Algorithm | Attacker | Defender | Max deviation from $(\mathbf{p}^*, \mathbf{q}^*)$ |
|---|---|---|---|
| Analytical equilibrium | (0.500, 0.400, 0.100) | (0.500, 0.400, 0.100) | — |
| Fictitious play (20k iter.) | (0.509, 0.402, 0.089) | (0.501, 0.400, 0.099) | ≈ 0.011 |
| Replicator — final state | (0.000, 1.000, 0.000) | (0.403, 0.597, 0.000) | *not convergent* |
| **Replicator — time-average** (burn-in 2k) | (0.498, 0.402, 0.099) | (0.509, 0.378, 0.113) | ≈ 0.022 |

### The orbit result

In zero-sum games, replicator dynamics conserve a relative-entropy (KL-divergence) function around the interior equilibrium. The flow therefore has a **Hamiltonian structure**: trajectories **cycle around** the equilibrium instead of converging to it, so the *instantaneous* strategy is misleading while the **time-average** recovers $(\mathbf{p}^*, \mathbf{q}^*)$. The notebook makes this visible through a **barycentric simplex phase portrait** and an animated trajectory.

> **Strategic reading:** an adaptive adversary facing a well-calibrated defender will not "settle". It keeps escalating and de-escalating in cycles. Its *long-run frequency* of escalation is forecastable even when its next move is not.

---

## 🕸️ Part II — Networked Cyber Conflict

*Notebook: [`network_analysis.ipynb`](network_analysis.ipynb)*

### Infrastructure graph

Five targets, each anchored to a documented real-world operation and given its own full-support payoff matrix $U_i$:

| Node | Target | Reference incident | Weight $w_i$ | Neighbours |
|---|---|---|---|---|
| N0 | Military C2 | SolarWinds (2020) | 1.797 | N1, N2 |
| N1 | Power Grid | Ukraine grid attacks (2015/16) | 1.106 | N0, N2, N3 |
| **N2** | **Telecoms (hub)** | Viasat KA-SAT (2022) | 0.833 | **N0, N1, N3, N4** |
| N3 | SWIFT / Banking | Bangladesh Bank heist (2016) | 0.681 | N1, N2 |
| N4 | Nuclear / SCADA | Stuxnet (2010) | 0.583 | N2 *(air-gapped from grid)* |

The topology follows **physical dependency**: telecoms connects every node, the grid powers everything except the air-gapped nuclear facility, and nuclear's only digital vector runs through communications. Weights follow a normalised **power law**, $w_i \propto (i+1)^{-0.7}$.

### Spillover payoff

Players choose a *joint* action profile across all nodes. Attacker utility at node $i$ combines local conflict with spillover from neighbours $\mathcal{N}(i)$:

$$
u_i(\mathbf{a}, \mathbf{d}) \;=\;
\underbrace{w_i\,U_i(a_i, d_i)}_{\text{local}}
\;+\; \alpha_{\text{att}} \!\!\sum_{j \in \mathcal{N}(i)}\! w_j\,U_j(a_j, d_i)
\;+\; \alpha_{\text{def}} \!\!\sum_{j \in \mathcal{N}(i)}\! w_i\,U_i(a_i, d_j)
$$

For $n = 5$ this produces a **$3^5 \times 3^5 = 243 \times 243$** joint payoff matrix. It is solved by fictitious play, and per-node strategies are recovered by **marginalising** the joint equilibrium distribution.

### Experiments

| Exp. | Topology | Spillover | Purpose |
|---|---|---|---|
| **1** | 3-node clique | $\alpha = 0$ | Baseline: weight alone drives payoffs |
| **2** | 5-node hub-and-spoke | $\alpha = 0$ | Isolate the effect of heterogeneous node economics |
| **3** | 3-node clique | $\alpha = 0 \rightarrow 0.35$ | Spillover amplification in a symmetric network |
| **4** | 5-node hub-and-spoke | $\alpha = 0 \rightarrow 0.35$ | Position vs. value; hub-centrality scaling for $n = 3 \ldots 6$ |

### Results — Experiment 4 (5-node hub-and-spoke)

| Node | Weight rank | $\mathbb{E}[U_A]$, no spillover | $\mathbb{E}[U_A]$, $\alpha = 0.35$ | Dominant A/D shift |
|---|:---:|:---:|:---:|---|
| N0 Military C2 | 1 | **5.567** | 9.209 | A0/D2 → A0/D2 |
| N1 Power Grid | 2 | 2.060 | 6.748 | A1/D1 → A1/**D2** |
| **N2 Telecoms** | 3 | 1.804 | **9.424** ▲ | A0/D2 → A0/D2 |
| N3 SWIFT/Bank | 4 | −1.836 | −2.235 | A2/D2 → A2/**D0** |
| N4 Nuclear/SCADA | 5 | 1.876 | 0.009 | A0/D2 → **A2**/D2 |

Under spillover, the telecoms hub's attacker payoff rises by about **5.2×** and **overtakes Military C2**, the highest-value asset in the network.

### Hub-centrality scaling

| Network size $n$ | Hub weight share | Hub payoff share ($\alpha = 0.35$) | **Hub premium** |
|:---:|:---:|:---:|:---:|
| 3 | 0.223 | 0.400 | **+0.177** |
| 4 | 0.189 | 0.407 | **+0.219** |
| 5 | 0.167 | 0.407 | **+0.240** |
| 6 | 0.151 | 0.431 | **+0.280** |

As the network grows, the hub's *intrinsic* share **falls** while its *strategic* share **rises**: the premium from position widens monotonically with scale.

---

## 💡 Key Findings

1. **Ordering ≠ feasibility.** Plausible parameter orderings can still imply negative equilibrium probabilities. Equilibrium existence has to be *derived*, not assumed.
2. **Algorithms as diagnostic instruments.** Fictitious play and replicator dynamics independently detect support collapse, which makes learning dynamics a practical **model-validation tool** for strategic models.
3. **Equilibrium as a centre of gravity, not a resting point.** In zero-sum cyber conflict, adaptive play orbits the equilibrium (Hamiltonian dynamics). Forecasts should target *long-run frequencies*, not point predictions.
4. **Hub-centrality inversion.** With spillover, a mid-value connective node becomes the most lucrative target, and its premium grows with network size.
5. **Nodes vs. edges.** Spillover also reshapes behaviour at the periphery: the nuclear facility shifts toward high-intensity attack, and the banking defender withdraws to no defence. Interdependence, not just asset value, drives equilibrium strategy.

---

## 📁 Repository Structure

```text
.
├── README.md
├── learning_algorithms.ipynb   # Part I  — equilibrium feasibility, FP, replicator dynamics, simplex analysis
└── network_analysis.ipynb      # Part II — joint network game, spillover, hub-centrality experiments
```

| Notebook | Thesis chapters | Contents |
|---|---|---|
| `learning_algorithms.ipynb` | Ch. 3 – 4 | Initial-calibration diagnostics · recalibrated equilibrium verification · time-averaged replicator dynamics · barycentric simplex phase portrait · animated trajectory |
| `network_analysis.ipynb` | Ch. 5 | Node-specific payoff matrices · clique & hub-and-spoke adjacency · joint payoff construction · marginalised equilibria · spillover experiments · hub-centrality scaling |

---

## 🔁 Reproducibility

```bash
git clone https://github.com/stylestarter/parametric-cyberwarfare-networks.git
cd parametric-cyberwarfare-networks
pip install numpy matplotlib jupyter
jupyter notebook
```

- **Deterministic:** fictitious play is deterministic given its initialisation, and stochastic graph generation is seed-fixed (`seed = 42`).
- **Self-contained:** each notebook runs top to bottom with no external data, and figures are exported as PNGs at 150 dpi.
- **Scale:** joint strategy spaces grow as $3^n$; the scaling experiment up to $n = 6$ (729 × 729) runs comfortably on a laptop.

---

## 🚀 Future Directions

- **Non-zero-sum extensions** with asymmetric stakes, where defender losses exceed attacker gains
- **Incomplete information:** Bayesian games over attacker type (state actor, proxy, criminal)
- **Scalable solvers:** replacing the joint $3^n$ formulation with network-structured or graphical-game methods for national-scale graphs
- **Empirical calibration** of node payoffs from incident-cost and threat-intelligence data
- **Dynamic topologies,** where defenders can sever or harden edges as a strategic action

---

## 👤 Author

**Chloe Monique Quevedo**
BSc Management and Computer Science — LUISS Guido Carli University (110/110)
MPA in Data Science for Public Policy — London School of Economics *(in progress)*

Supervisor: **Prof. Xavier Venel**

*Research interests: game theory · computational modelling · cybersecurity strategy · emerging-threat analytics*

<div align="center">
<br>
<sub>If you use or build on this work, please cite the thesis.</sub>
</div>
