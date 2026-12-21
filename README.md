# Multiphase-Field KKS Model with Diffusion and Phase Transformation

![solver](https://img.shields.io/badge/solver-CUDA%20C%2B%2B-76b900)
![precision](https://img.shields.io/badge/precision-double-blue)
![model](https://img.shields.io/badge/model-multiphase--field%20%2B%20KKS-informational)
![phases](https://img.shields.io/badge/phases-orth%20%C2%B7%20tetra%20%C2%B7%20mono%20%C2%B7%20amorphous-success)

A GPU (CUDA) multiphase-field solver in which every grain has its own order parameter and the
composition is coupled to the phase fields through the Kim–Kim–Suzuki (KKS) model: each phase keeps
its own composition, the interface keeps them in chemical equilibrium, and solute diffuses through
every phase. It is applied to an amorphous oxide (Hf₀.₅Zr₀.₅O₂) crystallising into three competing
crystal phases (**orthorhombic**, **tetragonal**, **monoclinic**) that take up different amounts of
oxygen vacancies ([Results](#results)). As the grains grow they push vacancies out or pull them in, and
the composition field records which phase grew where. At the end, the solver is checked against three
analytical solutions ([Validation](#validation)).

<p align="center">
  <img src="docs/figures/parabolic_bulk50_2d.gif" width="92%">
</p>
<p align="center"><em>49 nuclei crystallising an amorphous matrix (256 × 256 nm). Left: phase. Right: vacancy fraction x.
Red grains are enriched in vacancies (tetra), blue grains are depleted (mono), pale grains stay near the starting value (orth).</em></p>

## Model

The model is built up in order. Parts 1–4 define the energy, parts 5–6 split the composition
between the phases, parts 7–9 move the interfaces and the solute, and part 10 shows how the code puts
them together in one time step.

### 1 · Fields on the grid

| field | meaning |
|---|---|
| **φᵢ(r, t)** | phase field of grain i: 1 inside the grain, 0 outside, between 0 and 1 in the interface; Σᵢ φᵢ = 1 in every cell |
| **x(r, t)** | composition: the vacancy fraction |
| **α(i)** | the phase grain i belongs to: orth, tetra, mono or amorphous |

### 2 · Free energy of each phase

<img align="right" src="docs/figures/free_energy_all_phases.png" width="45%">

Each phase α has a parabolic Gibbs energy (in J/mol) around its own preferred composition x_min,α:

<p align="center"><img src="docs/figures/equations/eq_454a86c4.png" width="628"></p>

| phase | x_min | A (kJ/mol) | G₀ (kJ/mol) | G − G_amor at x₀ = 0.12 |
|---|---|---|---|---|
| mono | 0.05 | 600 | −9.0 | −6.06 kJ/mol |
| orth | 0.10 | 600 | −6.5 | −6.26 kJ/mol |
| tetra | 0.17 | 600 | −6.0 | −4.50 kJ/mol |
| amorphous | 0.12 | 1000 | 0 | 0 |

- The amorphous curve lies **above every crystal curve at every composition** (the smallest gap is
  1.65 kJ/mol). The amorphous phase is never stable, so crystallisation always runs to completion.
- The wells sit at different vacancy fractions, so a growing grain has to exchange vacancies with the
  amorphous phase around it: mono rejects them, tetra absorbs them, orth needs almost none.
- These are model curves, built to give realistic driving forces (5–6 kJ/mol). The code also contains
  a DFT-based free energy.

<br clear="right">

### 3 · Interpolation function

Inside an interface several grains share a cell. Each one contributes with the weight

<p align="center"><img src="docs/figures/equations/eq_e7f1aada.png" width="525"></p>

h goes smoothly from h(0) = 0 to h(1) = 1 with zero slope at both ends.

### 4 · Total free energy

The interface energy (obstacle potential) and the chemical energy from (1), weighted by (2):

<p align="center"><img src="docs/figures/equations/eq_803e6cc0.png" width="724"></p>

| symbol | meaning |
|---|---|
| first term | interface energy (gradient + obstacle potential) |
| second term | chemical energy of each phase at its own composition x_α |
| σᵢⱼ | interface energy between grains i and j (J/m²) |
| η | interface width parameter: δ = 6 cells gives η = 3 nm |

### 5 · KKS condition: one chemical potential

F in (3) needs one composition per phase, x_α, but the grid stores only the cell composition x.
KKS fixes the x_α with two conditions: they must average to x, and every phase must have the
same chemical potential μ:

<p align="center"><img src="docs/figures/equations/eq_5d18ae67.png" width="673"></p>

In bulk cells there is only one phase, so x_α = x and nothing has to be solved.

### 6 · Solving (4) by Newton–Raphson

(4) is non-linear in general, so in every interface cell the code solves it for
**x** = (x₁, x₂, …) with a damped Newton–Raphson iteration (phase 1 is the reference):

<p align="center"><img src="docs/figures/equations/eq_8996ddd9.png" width="745"></p>

| solver setting | value |
|---|---|
| starting guess | the phase compositions of the previous time step |
| linear solve | Gauss–Jordan with partial pivoting; each row of J scaled by its largest entry |
| step limit | 10 % of x_α per iteration, so no composition jumps out of range |
| convergence | max \|Δx_α\| < 10⁻⁸ (at most 500 iterations) |

> [!NOTE]
> For the parabolic wells of (1) the solution can be checked by hand, x_α = x_min,α + μ/(2A_α).
> The analytical answers in [Validation](#validation) use this.

### 7 · Driving force between two grains

With the x_α from part 6, the chemical driving force between grain i and grain j is

<p align="center"><img src="docs/figures/equations/eq_aa7ee09a.png" width="625"></p>

the free-energy difference of the two phases at their own compositions, minus the energy needed to move
solute between them (μ̄ = mean chemical potential of the two phases, per volume).
If Δg_ij < 0, phase i is more stable and grain i grows into grain j.

### 8 · Phase-field evolution

Each pair of grains in a cell exchanges φ, driven by the interface energy from (3) and the chemical force (6):

<p align="center"><img src="docs/figures/equations/eq_40a4585f.png" width="642"></p>

| symbol | meaning |
|---|---|
| N | number of grains present in the cell |
| δF_int/δφ | interface part: curvature and the obstacle potential |
| M_ij | phase-field mobility, from the interface mobility m_ij (m⁴ J⁻¹ s⁻¹) |

> [!NOTE]
> When the two phases have different compositions, m is lowered so that the interface cannot move faster
> than diffusion can bring or remove the solute it needs.

### 9 · Diffusion

Solute moves down the gradient of each phase's own composition x_α from part 6:

<p align="center"><img src="docs/figures/equations/eq_883c403a.png" width="542"></p>

The equation is written in flux form, so the total amount of solute is conserved.

### 10 · One time step in the code

```mermaid
flowchart LR
    A(["φ, x at t"]) --> B["① find the grains<br/>in each cell"]
    B --> C["② KKS split<br/>Newton–Raphson"]
    C --> D["③ phase-field<br/>update"]
    D --> E["④ diffusion<br/>update"]
    E --> F["⑤ rescale φ<br/>so Σφ = 1"]
    F --> G(["φ, x at t + Δt"])
```

| | what the code does | equations |
|:-:|---|:-:|
| ① | lists the grains with φ > 10⁻⁴ in each cell and its neighbours (up to 16); cells with one grain are bulk | |
| ② | splits x into the phase compositions x_α | (4), (5) |
| ③ | computes the driving force and moves the interfaces | (6), (7) |
| ④ | lets solute diffuse inside every phase | (8) |
| ⑤ | keeps φ between 0 and 1 and rescales it so that Σᵢ φᵢ = 1 | |

Both updates use explicit Euler in time and second-order central differences in space (5-point stencil
in 2D, periodic boundaries), in double precision on the GPU. The time step is

<p align="center"><img src="docs/figures/equations/eq_fa778bf7.png" width="583"></p>

here set by diffusion.

### Parameters

| | |
|---|---|
| domain | 256 × 256 cells, Δx = 1 nm, periodic, T = 700 K |
| interface | δ = 6 cells (η = 3 nm); σ = 0.40 (mono), 0.32 (orth), 0.31 (tetra) J/m² against amorphous, 0.635 J/m² crystal–crystal |
| mobility | m = 1 × 10⁻¹⁷ m⁴/(J s) crystal–amorphous, 3.3 × 10⁻¹⁹ crystal–crystal |
| diffusion | D = 5.5 × 10⁻¹⁷ m²/s in every phase |
| start | amorphous matrix at x₀ = 0.12; each nucleus starts at its own x_min |
| stop | the run ends when less than 0.1 % of the area is amorphous |

## Results

| run | nuclei | amorphous gone at | half crystallised | final area |
|---|---|---|---|---|
| one tetra grain | 1 (R = 20 nm) | 170 s | 83 s | tetra 100 % |
| orth + mono | 2 (R = 20 nm) | 100 s | 43 s | orth 50 %, mono 50 % |
| **50 grains** | **49 (R = 5 nm)** | **32 s** | **10.6 s** | **orth 66 %, tetra 25 %, mono 10 %** |

In every run the box-average composition stays constant to five digits, and x stays between 0.038 and 0.185.

**How each run starts.** The amorphous matrix is at x₀ = 0.12. Each nucleus is a disc placed by hand (Steps 1 and 2)
or at random without overlap (Step 3); Step 4 uses one disc of each phase, and starts at its own preferred composition x_min. The run then
follows equations 4–8 with no further input until the amorphous phase is gone.

### Step 1: one tetra grain

<img align="right" src="docs/figures/free_energy_tetra_amor.png" width="38%">

Free energy for this step: tetra and amorphous only. Tetra lies 4.50 kJ/mol below amorphous at x₀ = 0.12,
and its minimum sits at a higher vacancy fraction (0.17).

<br clear="right">

<table>
<tr>
<td width="50%"><img src="docs/figures/parabolic_sq2_tetra_2d.gif"></td>
<td width="50%"><img src="docs/figures/parabolic_sq2_tetra_1d.gif"></td>
</tr>
<tr><td colspan="2" align="center"><em>Left: phase and composition maps. Right: φ and x along the horizontal centre line;
the large markers are the interface grid points.</em></td></tr>
</table>

<p align="center"><img src="docs/figures/phase_comp_1d_times_sq2_tetra.png" width="62%"></p>
<p align="center"><em>The same centre line at 0, 20, 40, 60 and 80 s: φ (solid) and x (dashed) from the grain centre outward.</em></p>

<details>
<summary><b>Interface at 82 s, grid point by grid point</b> (click to open)</summary>
<p align="center"><img src="docs/figures/phase_comp_1d_sq2_tetra.png" width="80%"></p>
</details>

Tetra wants x = 0.17, more than the amorphous matrix holds (0.12). The grain pulls vacancies in from the
amorphous region around it, leaving a depleted zone ahead of the front. Its core, which grew first, holds the most vacancies.

<details>
<summary><b>Interface positions over time</b> (click to open)</summary>
<p align="center"><img src="docs/figures/parabolic_sq2_tetra_gb_motion.png" width="60%"></p>
</details>

### Step 2: orth and mono

<img align="right" src="docs/figures/free_energy_orth_mono_amor.png" width="38%">

Free energy for this step: orth, mono and amorphous. Both crystals lie about 6 kJ/mol below amorphous at x₀
(orth −6.26, mono −6.06 kJ/mol). Orth's minimum (0.10) is close to x₀; mono's (0.05) is far below it.

<br clear="right">

<table>
<tr>
<td width="50%"><img src="docs/figures/parabolic_sq3_orth_mono_2d.gif"></td>
<td width="50%"><img src="docs/figures/parabolic_sq3_orth_mono_1d.gif"></td>
</tr>
</table>

Mono wants x = 0.05 and pushes vacancies out, so an enriched (orange) layer builds up in front of it.
Once the two grains meet, the orth grain takes up the vacancies mono rejects: it ends at x ≈ 0.14,
above its own preferred 0.10, while mono ends at about 0.10.

<details>
<summary><b>Interface positions over time</b> (click to open)</summary>
<p align="center"><img src="docs/figures/parabolic_sq3_orth_mono_gb_motion.png" width="60%"></p>
</details>

### Step 3: 50 grains

<img align="right" src="docs/figures/free_energy_all_phases.png" width="38%">

Free energy for this step: all four phases (the full set in the [free-energy](#2--free-energy-of-each-phase) table).
Orth and mono have the largest driving forces; tetra, at −4.50 kJ/mol, has the weakest.

<br clear="right">

<p align="center"><img src="docs/figures/parabolic_bulk50_kinetics.png" width="100%"></p>

- **Crystallisation:** 6 % of the area is crystal at the start (the nuclei). Half the box has crystallised
  at 10.6 s, 95 % at 23.4 s, and all of it at 32 s.
- **Phase selection:** orth and mono win more area than their share of nuclei; tetra, with the weakest
  driving force, loses area.

  | phase | share of nuclei | share of final area |
  |---|---|---|
  | orth | 59 % | 66 % |
  | tetra | 33 % | 25 % |
  | mono | 8 % | 10 % |

- **No grain disappears:** the run stops as soon as the amorphous phase is gone, before coarsening begins.

<p align="center"><img src="docs/figures/parabolic_bulk50_gb_motion.png" width="60%"></p>
<p align="center"><em>Interface positions every 8 s, coloured by time, over the final phases.</em></p>

### Step 4: growth rate of one grain of each phase

One disc (R₀ = 10 nm) of orth, mono or tetra in amorphous material at x₀ = 0.12, with the model
parameters of the table in [Model](#parameters). The box is 512 × 512 × 2 nm, large enough that the
matrix far from the grain stays at 0.12 during the run.

<p align="center"><img src="docs/figures/single_grain_growth_rate.png" width="92%"></p>
<p align="center"><em>Left: grain radius. Right: growth rate dR/dt.</em></p>

| phase | R at 40 s | R at 100 s | R at 150 s | dR/dt, 0–20 s | dR/dt, 40–60 s | dR/dt, 120–140 s |
|---|---|---|---|---|---|---|
| orth | 61 nm | 143 nm | **211 nm** | 1.26 nm/s | 1.35 nm/s | **1.36 nm/s** |
| mono | 64 nm | 136 nm | 194 nm | 1.38 nm/s | 1.24 nm/s | 1.14 nm/s |
| tetra | 50 nm | 108 nm | 155 nm | 1.00 nm/s | 0.98 nm/s | 0.93 nm/s |

**R grows almost linearly in time**, so the interface, not diffusion, sets the speed. The KKS driving
force (equation 6) at the start is set by G₀, because the amorphous phase is at its minimum (μ = 0):
mono −9.0, orth −6.5, tetra −6.0 kJ/mol. How it changes during growth depends on how much solute each
phase has to exchange with the amorphous phase:

| phase | x_min | exchange with the matrix | amorphous x at the interface, 120 s | driving force, 120 s |
|---|---|---|---|---|
| orth | 0.10 | small (0.02) | 0.128 | −6.2 kJ/mol |
| mono | 0.05 | rejects 0.07 | 0.147 | −5.7 kJ/mol |
| tetra | 0.17 | absorbs 0.05 | 0.102 | −4.4 kJ/mol |

- **Mono** starts fastest (largest driving force) but slows down: the vacancies it rejects pile up in
  front of it, raise the chemical potential of the amorphous phase there, and weaken the driving force
  from −9.0 to −5.7 kJ/mol. Orth overtakes it after about 25 s.
- **Orth** exchanges almost no solute, so its driving force hardly changes; its rate rises slightly as
  the grain grows and the curvature term σ/R falls, and then stays constant at 1.36 nm/s.
- **Tetra** is slowest: smallest driving force, and the vacancies it absorbs leave a depleted zone in
  front of it that lowers the driving force further.

The same ranking shows up in the 50-grain run (Step 3): orth and mono gain area relative to their share
of nuclei, and tetra, the slowest grower, loses area.

## Validation

The solver is tested on three problems whose answer is known
from theory. Each test uses one crystal (orth) and the amorphous phase, 2D, with parabolic free
energies set in the input file (so the theory can be worked out by hand), and is run until it reaches
the state the theory describes. The numbers are collected in [`results/validation/summary.txt`](results/validation/summary.txt).
In every figure **black is the simulation and red is the analytical solution**.

| test | what is checked | simulation vs analytical |
|---|---|---|
| **V1** curved interface | Gibbs–Thomson shift of the chemical potential | 0.9–2.3 % of the shift (4 radii) |
| **V2** curvature flow | interface mobility | −3.9 % |
| **V3** disc growth | growth rate and composition field when diffusion controls growth (5 supersaturations) | growth constant within 2 %; R² − R₀² within 4 % |
| all | total amount of solute | constant to 2.3 × 10⁻⁶ or better |

**Wells used in the tests.** They are chosen so that every answer can be worked out by hand:

| phase | x_min | A (kJ/mol) | G₀ (J/mol) |
|---|---|---|---|
| orth | 0.10 | 600 | −300 |
| amorphous | 0.16 | 1000 | 0 |

Two results are used throughout: the composition of a parabolic phase at chemical potential μ, and the
**common tangent** (same slope μ and same intercept) that two phases share at equilibrium:

<p align="center"><img src="docs/figures/equations/eq_8e5c1782.png" width="718"></p>

---

### V1 · Curved interface: Gibbs–Thomson

<img align="right" src="docs/figures/validation_v3_gibbs_thomson.png" width="45%">

**Setup.** One orth **disc** in the middle of a closed box of **amorphous matrix**, run until the disc
stops growing or shrinking. Four runs with different amounts of solute give four radii (17–38 nm).

**Theory.** A curved interface pushes on the phase inside it (like the pressure inside a bubble). At
equilibrium μ is the same everywhere, but the two tangent lines no longer share an intercept: they are
shifted by the curvature term (2D disc, one curvature 1/R, σ = 0.3219 J/m²):

<p align="center"><img src="docs/figures/equations/eq_3c936ffd.png" width="572"></p>

Solving it for μ at each radius gives the red line; for R → ∞ it returns the flat-interface common tangent (μ = 5071 J/mol).
**Filled circles:** μ from the amorphous matrix far from the disc. **Open squares:** μ from the disc centre.

**Result.** The disc and the matrix give the same μ (to 1 J/mol), as equilibrium requires:

| R (nm) | μ simulation (J/mol) | μ analytical (J/mol) | error, % of the shift |
|---|---|---|---|
| 17.1 | −7614 | −7725 | −0.9 |
| 24.0 | −3934 | −4115 | −2.0 |
| 30.3 | −2126 | −2254 | −1.8 |
| 38.0 | −648 | −782 | −2.3 |

<br clear="right">

---

### V2 · Curvature flow

<img align="right" src="docs/figures/validation_v4_curvature_shrinkage.png" width="45%">

**Setup.** A round orth grain inside another orth grain: no chemistry, only the grain-boundary energy,
which makes the boundary shrink.

**Theory.** The boundary moves with velocity v = mσκ (κ = 1/R). For a circle this makes the area fall at
a constant rate:

<p align="center"><img src="docs/figures/equations/eq_9f65a0a1.png" width="585"></p>

with m = 1 × 10⁻¹⁷ m⁴/(J s) and σ = 0.635 J/m². The simulation's m is the measured slope divided by −2πσ.

**Result.**

| | simulation | input | difference |
|---|---|---|---|
| mobility m (m⁴/J s) | 9.61 × 10⁻¹⁸ | 1.00 × 10⁻¹⁷ | −3.9 % |

The area falls on a straight line as predicted; the small deficit comes from the 6-cell interface on a
grain of radius 40 cells.

<br clear="right">

---

### V3 · Growth of a disc controlled by diffusion

<img align="right" src="docs/figures/validation_disc_growth_lambda.png" width="45%">

**Setup.** An orth disc (R₀ = 5 nm) in a 512 × 512 × 2 nm amorphous box, run for 150 s at five
supersaturations Ω = 0.10 … 0.30. The test wells have equal curvature and equal G₀
(A = 1000 kJ/mol, G₀ = 0 for both), so the interface equilibrium is x_p = 0.10 (orth) and
x_eq = 0.16 (amorphous). Two settings make the run match the assumptions of the theory:
σ = 0.02 J/m², so that curvature barely shifts x_eq, and m = 10⁻¹⁵ m⁴/(J s), so that only diffusion
limits the growth.

**Supersaturation.** Ω is how far the matrix is from equilibrium, measured in units of the
composition jump across the interface:

<p align="center"><img src="docs/figures/equations/eq_d317ce3b.png" width="726"></p>

Ω = 0: the matrix is already in equilibrium and nothing grows. The larger Ω, the steeper the
gradient that carries the rejected solute away, and the faster the disc grows.

<br clear="right">

**Theory: derivation step by step** (Frank 1950). Assumptions: a sharp interface with local
equilibrium (x = x_eq on the matrix side), uniform particle composition x_p, constant D, an infinite
matrix, and a round disc.

*Step 1 — diffusion in the matrix,* in polar coordinates (r > R):

<p align="center"><img src="docs/figures/equations/eq_5d14fbdd.png" width="579"></p>

*Step 2 — similarity variable.* With s = r²/(4Dt) and x(r, t) = f(s), the chain rule gives
∂x/∂t = −(s/t) f′ and (D/r) ∂/∂r(r ∂x/∂r) = (1/t)(s f′)′, so the PDE becomes an ordinary
differential equation:

<p align="center"><img src="docs/figures/equations/eq_d63a1826.png" width="525"></p>

E₁(∞) = 0, so the far-field condition is met automatically.

*Step 3 — the interface position.* x(R) = x_eq must hold at every time, so s must be constant at
the interface. That is only possible if R grows as √t:

<p align="center"><img src="docs/figures/equations/eq_3f0ccd3a.png" width="485"></p>

*Step 4 — solute balance at the moving interface.* Advancing by dR turns matrix at x_eq into particle
at x_p; the excess (x_eq − x_p) must be carried away by diffusion:

<p align="center"><img src="docs/figures/equations/eq_b0ecc538.png" width="683"></p>

*Step 5 — result.* Substituting and cancelling D/R gives the equation for the growth constant λ:

<p align="center"><img src="docs/figures/equations/eq_d02891c8.png" width="244"></p>

It is solved numerically for λ at each Ω (red line in the figure). The simulation's λ comes from
the slope of R² against t between 50 and 150 s: λ² = (dR²/dt)/D.

**Result: growth constant.**

| Ω | 0.10 | 0.15 | 0.20 | 0.25 | 0.30 |
|---|---|---|---|---|---|
| λ simulation | 0.3619 | 0.4951 | 0.6257 | 0.7592 | 0.9045 |
| λ analytical | 0.3692 | 0.4996 | 0.6286 | 0.7605 | 0.8982 |
| difference | −2.0 % | −0.9 % | −0.5 % | −0.2 % | +0.7 % |

**Result: radius against time.** Theory predicts R² − R₀² = λ²Dt, a straight line through the origin
with no free parameter. The simulated curves (solid) lie on these lines (dashed) for every Ω; at 150 s
R² − R₀² is within ±4 % of λ²Dt. The small seed and the large box matter here: a larger seed in a
uniform matrix grows too fast in the first seconds (there is no depleted layer around it yet), and a
small box fills up with rejected solute.

<p align="center"><img src="docs/figures/validation_disc_growth_r2.png" width="62%"></p>

**Result: compositions.** The matrix side of the interface sits at 0.1592 – 0.1598 (theory 0.16) and
the orth inside at 0.100. Solute is conserved to 2 × 10⁻⁷.

**Limit of the test.** Above Ω ≈ 0.3 the disc does not stay round (256 × 256 box, R₀ = 10 nm, first 40 s):
at Ω = 0.4 it turns square and at Ω = 0.5 it grows dendrite arms (the Mullins–Sekerka instability, helped
by the small σ). The theory assumes a round disc, so these runs are not compared.

<p align="center"><img src="docs/figures/validation_disc_growth_shapes.gif" width="92%"></p>

*References:* F. C. Frank, *Proc. R. Soc. Lond. A* **201**, 586 (1950);
H. B. Aaron, D. Fainstein, G. R. Kotler, *J. Appl. Phys.* **41**, 4404 (1970).

<br clear="right">

## Code

The source code is not publicly available. This repository contains the results, figures and data only.
Access to the code can be requested from the author.

| path | contents |
|---|---|
| `docs/figures/` | all figures and GIFs shown above |
| `results/parabolic/` | input parameters, run log and mid-plane fields (`slices.npz`) of the three runs |
| `results/validation/` | validation summary (V1–V3) and the disc-growth radius and composition data |
| `results/single_grain/` | radius and composition data of the one-grain runs (Step 4) |

## Author

Tariq Ali, School of Materials Science and Engineering,
Kookmin University, Seoul.
