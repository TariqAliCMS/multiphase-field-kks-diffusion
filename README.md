# Multiphase-Field KKS Model with Composition and Diffusion

![solver](https://img.shields.io/badge/solver-CUDA%20C%2B%2B-76b900)
![precision](https://img.shields.io/badge/precision-double-blue)
![model](https://img.shields.io/badge/model-multiphase--field%20%2B%20KKS-informational)
![phases](https://img.shields.io/badge/phases-orth%20%C2%B7%20tetra%20%C2%B7%20mono%20%C2%B7%20amorphous-success)

A GPU (CUDA) multiphase-field solver in which every grain has its own order parameter and the
composition is coupled to the phase fields through the Kim–Kim–Suzuki (KKS) model: each phase keeps
its own composition, the interface keeps them in chemical equilibrium, and solute diffuses through
every phase. The solver is first checked against four analytical solutions ([Validation](#validation)),
then applied to an example: an amorphous oxide (Hf₀.₅Zr₀.₅O₂) crystallising into three competing
crystal phases (**orthorhombic**, **tetragonal**, **monoclinic**) that take up different amounts of
oxygen vacancies. As the grains grow they push vacancies out or pull them in, and the composition
field records which phase grew where.

<p align="center">
  <img src="docs/figures/parabolic_bulk50_2d.gif" width="92%">
</p>
<p align="center"><em>49 nuclei crystallising an amorphous matrix (256 × 256 nm). Left: phase. Right: vacancy fraction x.
Red grains are enriched in vacancies (tetra), blue grains are depleted (mono), pale grains stay near the starting value (orth).</em></p>

## Model

The model has two kinds of fields on a grid:

- **Phase fields** φᵢ(**r**, t), one per grain. φᵢ = 1 inside grain i, 0 outside, and between 0 and 1
  in the interface. Every grain belongs to one phase α(i): orth, tetra, mono or amorphous.
  In every cell the phase fields add up to one: Σᵢ φᵢ = 1.
- **Composition** x(**r**, t): the vacancy fraction, the only chemical variable.

### Step by step: what happens in one time step

1. **Find the grains present.** In each cell the code lists the grains with φ > 10⁻⁴ in the cell or its
   neighbours (up to 16). Cells with only one grain are bulk and need no phase-field update.
2. **Split the composition (KKS).** In each interface cell, x is split into one composition per phase,
   x_α, such that all phases have the same chemical potential (equation 3).
3. **Update the phase fields** with equation 4: interface energy plus the chemical driving force.
4. **Update the composition** with equation 5: solute diffuses inside every phase.
5. **Clean up.** φ is kept between 0 and 1 and rescaled so that Σᵢ φᵢ = 1.

### 1. Interpolation

Each phase contributes to a cell in proportion to

<p align="center"><img src="docs/figures/equations/eq01.png" width="298"></p>

which goes smoothly from h(0) = 0 to h(1) = 1 with zero slope at both ends.

### 2. Free energy

<p align="center"><img src="docs/figures/equations/eq02.png" width="660"></p>

- The first part is the **interface energy** (obstacle potential). For an interface of energy σᵢⱼ and width
  parameter η:

<p align="center"><img src="docs/figures/equations/eq03.png" width="560"></p>

- The second part is the **chemical energy**: g_α = G_α / V_m is the Gibbs energy of phase α per volume
  (V_m = 4.1 × 10⁻⁵ m³/mol), evaluated at that phase's own composition x_α.

### 3. KKS condition

The cell composition is the weighted sum of the phase compositions, and all phases share one chemical potential μ:

<p align="center"><img src="docs/figures/equations/eq04.png" width="418"></p>

**Newton–Raphson solver.** These equations are non-linear in general, so in every interface cell the code
solves them with a damped Newton–Raphson iteration. The unknowns are the phase compositions
**x** = (x₁, x₂, …); phase 1 is taken as the reference. The residuals are

<p align="center"><img src="docs/figures/equations/eq_af3e4700.png" width="284"></p>

<p align="center"><img src="docs/figures/equations/eq_fe3edaf7.png" width="592"></p>

and the Jacobian J = ∂R/∂**x** is

<p align="center"><img src="docs/figures/equations/eq_c475406a.png" width="563"></p>

Each iteration:

1. Evaluate G, ∂G/∂x and ∂²G/∂x² of every phase at the current x_α.
2. Build R and J (each row of J is scaled by its largest entry, to keep the matrix well conditioned).
3. Invert J (Gauss–Jordan with partial pivoting) and update

<p align="center"><img src="docs/figures/equations/eq_0a8e3631.png" width="360"></p>

   with each step limited to 10 % of x_α, so that no composition jumps out of range.
4. Stop when max |Δx_α| < 10⁻⁸ (at most 500 iterations).

The iteration starts from the phase compositions of the previous time step.
In bulk cells (one grain only) no solve is needed: x_α = x.

For the parabolic wells used here (section [Free energy](#free-energy)) the solution can be checked by hand,
x_α = x_min,α + μ/(2A_α); this is used for the analytical answers in [Validation](#validation).

### 4. Phase-field evolution equation

<p align="center"><img src="docs/figures/equations/eq_9e25853a.png" width="475"></p>

- N is the number of grains in the cell.
- The interface part is

<p align="center"><img src="docs/figures/equations/eq07.png" width="326"></p>

- The chemical part is the **KKS driving force** Δg: the free-energy difference between the two phases at their
  own compositions (from the Newton–Raphson solve), minus the energy needed to move the solute between them:

<p align="center"><img src="docs/figures/equations/eq_bf5d2b22.png" width="488"></p>

  where μ̄ is the mean chemical potential of the two phases (per volume). If Δg_ij < 0, phase i is more stable
  and grain i grows into grain j.
- The phase-field mobility follows from the interface mobility m (m⁴ J⁻¹ s⁻¹):

<p align="center"><img src="docs/figures/equations/eq09.png" width="168"></p>

  When the two phases have different compositions, m is lowered so that the interface cannot move faster than
  diffusion can bring or remove the solute it needs.

### 5. Diffusion equation (composition evolution)

<p align="center"><img src="docs/figures/equations/eq10.png" width="324"></p>

Solute moves down the gradient of each phase's own composition. The equation is written in flux form,
so the total amount of solute is conserved.

### 6. Numerics

- Explicit Euler in time, second-order central differences in space (5-point stencil in 2D), periodic boundaries.
- The time step is the smaller of the diffusion and phase-field limits, times a safety factor of 0.4:

<p align="center"><img src="docs/figures/equations/eq11.png" width="622"></p>

### Parameters

| | |
|---|---|
| domain | 256 × 256 cells, Δx = 1 nm, periodic, T = 700 K |
| interface | δ = 6 cells (η = 3 nm); σ = 0.40 (mono), 0.32 (orth), 0.31 (tetra) J/m² against amorphous, 0.635 J/m² crystal–crystal |
| mobility | m = 1 × 10⁻¹⁷ m⁴/(J s) crystal–amorphous, 3.3 × 10⁻¹⁹ crystal–crystal |
| diffusion | D = 5.5 × 10⁻¹⁷ m²/s in every phase |
| start | amorphous matrix at x₀ = 0.12; each nucleus starts at its own x_min |
| stop | the run ends when less than 0.1 % of the area is amorphous |

### Free energy

<img align="right" src="docs/figures/free_energy_all_phases.png" width="45%">

Each phase has a parabolic well (in J/mol):

<p align="center"><img src="docs/figures/equations/eq12.png" width="325"></p>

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

## Validation

Before the crystallisation runs, the solver is tested on four problems whose answer is known
from theory. Each test uses one crystal (orth) and the amorphous phase, 2D, with parabolic free
energies set in the input file (so the theory can be worked out by hand), and is run until it reaches
the state the theory describes. The numbers are collected in [`results/validation/summary.txt`](results/validation/summary.txt).
In every figure **black is the simulation and red is the analytical solution**.

The tests use their own wells, chosen so that the answers are simple:

| phase | x_min | A (kJ/mol) | G₀ (J/mol) |
|---|---|---|---|
| orth | 0.10 | 600 (V2: 1000) | −300 (V2: 0) |
| amorphous | 0.16 | 1000 | 0 |

For a parabolic well the composition at chemical potential μ follows directly from μ = dG/dx:

<p align="center"><img src="docs/figures/equations/eq_f1ae17a8.png" width="225"></p>

and two phases are in equilibrium when they share one tangent line: the **same slope** μ and the **same intercept**

<p align="center"><img src="docs/figures/equations/eq_1ebbc06c.png" width="450"></p>

| test | what is checked | simulation vs analytical |
|---|---|---|
| V1 flat interface | equilibrium compositions and amount of each phase | compositions within 4 × 10⁻⁴, slab width −0.9 % |
| V2 planar growth | growth rate when diffusion controls it | growth constant +6.5 % at 400 s, still falling |
| V3 curved interface | Gibbs–Thomson shift of the chemical potential | 0.9–2.3 % of the shift (4 radii) |
| V4 curvature flow | interface mobility | −3.9 % |
| all | total amount of solute | constant to 2.3 × 10⁻⁶ or better |

### V1: flat interface, equilibrium

<img align="right" src="docs/figures/validation_v1_flat_equilibrium.png" width="45%">

**Setup.** An orth slab (green) between two amorphous regions (grey), quasi-1D. At the start both
phases sit at the "wrong" compositions (grey dotted line); vacancies then diffuse and the interfaces
move until nothing changes.

**Theory.** Two phases in equilibrium share one chemical potential, so their compositions are where a
single straight line touches both free-energy curves: the **common tangent**. How much of each phase
forms then follows from conserving solute: the **lever rule**.

1. Common tangent (same slope and same intercept, equation above) gives μ = 5071 J/mol.
2. Compositions: x_orth = 0.10 + μ/(2·600 000) = 0.1042, x_amor = 0.16 + μ/(2·1 000 000) = 0.1625.
3. Lever rule for the slab width w in a box of length L with mean composition x̄:

<p align="center"><img src="docs/figures/equations/eq14.png" width="398"></p>

Together they give the red step.

**Result.** After 1500 s nothing changes any more. Orth sits at x = 0.1038 (analytical 0.1042) and
amorphous at x = 0.1623 (analytical 0.1625), and the slab is 166.0 cells wide against 167.5 from the
lever rule (−0.9 %).

<br clear="right">

### V2: planar growth controlled by diffusion

<p align="center"><img src="docs/figures/validation_v2_stefan_growth.png" width="62%"></p>
<p align="center"><em>Growth constant λ measured from the front position (black, fitted over a moving
10-frame window) against the analytical value (red).</em></p>

**Setup.** A thin orth slab grows into amorphous material that holds too few vacancies for equilibrium
(x = 0.14, while the interface needs 0.16). The slab can only grow as fast as vacancies diffuse away
from its front, so the growth is controlled by diffusion (the interface mobility is set high so it
does not slow the front).

**Theory.** This is the classical **Stefan problem**.

1. The two wells have the same curvature and the same G₀, so the common tangent is at μ = 0: the interface
   holds x = 0.10 on the orth side and x = 0.16 on the amorphous side.
2. The orth side is already at 0.10, so nothing diffuses inside it; all diffusion happens ahead of the front.
3. The composition ahead of the front is an error-function profile, and the front position is

<p align="center"><img src="docs/figures/equations/eq15.png" width="160"></p>

4. λ follows from the supersaturation Ω:

<p align="center"><img src="docs/figures/equations/eq16.png" width="811"></p>

5. The simulation's λ comes from the slope of s² against t: λ = √(slope / 4D).

**Result.** The measured growth constant starts high and falls steadily towards the analytical
value: +15 % at 50–100 s, +12 % at 100–150 s, +8 % at 190–300 s and **+6.5 % at 300–400 s**.
The excess comes from the start: the slab begins 20 nm wide (the analytical solution starts from
zero width) with a 6 nm wide interface, and this head start fades only slowly. At the end of the run
the simulation has not fully reached the analytical value.

### V3: curved interface, Gibbs–Thomson

<img align="right" src="docs/figures/validation_v3_gibbs_thomson.png" width="45%">

**Setup.** One orth **disc** in the middle of a closed box of **amorphous matrix**. The run continues
until the disc stops growing or shrinking: equilibrium. Four runs with different amounts of solute give
four disc radii (17, 24, 30 and 38 nm).

**Theory.** A curved interface pushes on the phase inside it (like the pressure inside a bubble), so a
small disc is less stable than a flat interface. To keep it in equilibrium the chemical potential μ
must shift away from the flat-interface value (dotted line), and the shift grows as 1/R:
the **Gibbs–Thomson** effect (red line). At equilibrium μ is the same everywhere, inside and outside.
In 2D (a disc, one curvature 1/R) the tangent lines of the two phases no longer share an intercept; they are
shifted by the curvature term:

<p align="center"><img src="docs/figures/equations/eq_3c936ffd.png" width="572"></p>

with σ = 0.3219 J/m². Solving it for μ at each measured radius gives the red line; for R → ∞ it returns the
flat value μ = 5071 J/mol of V1. The starting composition of each run sets how large the disc ends up.

**What the points are.** The simulation stores compositions, and each phase's composition gives μ
directly (μ = dG/dx of its free-energy curve). **Filled circles:** μ from the amorphous matrix far from
the disc. **Open squares:** μ from the centre of the orth disc.

**Result.** All four radii lie on the Gibbs–Thomson line, within 0.9–2.3 % of the shift. The disc and
the matrix give the same μ (to 1 J/mol), as equilibrium requires.

<br clear="right">

### V4: curvature flow

<img align="right" src="docs/figures/validation_v4_curvature_shrinkage.png" width="45%">

**Setup.** A round orth grain inside another orth grain: no chemistry and no composition difference,
only the grain-boundary energy, which makes the boundary shrink to reduce its length.

**Theory.**

1. The boundary moves inward with velocity v = m σ κ, where κ = 1/R is the curvature.
2. For a circle, dR/dt = −m σ / R, so R dR/dt = −m σ.
3. The area A = πR² then falls at a constant rate:

<p align="center"><img src="docs/figures/equations/eq18.png" width="422"></p>

   with m = 1 × 10⁻¹⁷ m⁴/(J s) and σ = 0.635 J/m². The grain vanishes at t = A₀ / (2π m σ).
4. The simulation's m is the measured slope divided by −2πσ.

**Result.** The area falls on a straight line as predicted; the measured mobility is 3.9 % below the
input value (the interface is 6 cells wide on a grain of radius 40 cells).

<br clear="right">

## Results

| run | nuclei | amorphous gone at | half crystallised | final area |
|---|---|---|---|---|
| one tetra grain | 1 (R = 20 nm) | 170 s | 83 s | tetra 100 % |
| orth + mono | 2 (R = 20 nm) | 100 s | 43 s | orth 50 %, mono 50 % |
| **50 grains** | **49 (R = 5 nm)** | **32 s** | **10.6 s** | **orth 66 %, tetra 25 %, mono 10 %** |

In every run the box-average composition stays constant to five digits, and x stays between 0.038 and 0.185.

**How each run starts.** The amorphous matrix is at x₀ = 0.12. Each nucleus is a disc placed by hand (Steps 1 and 2)
or at random without overlap (Step 3), and starts at its own preferred composition x_min. The run then
follows equations 3–5 with no further input until the amorphous phase is gone.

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

Free energy for this step: all four phases (the full set in the [Free energy](#free-energy) table).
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

## Code

The source code is not publicly available. This repository contains the results, figures and data only.
Access to the code can be requested from the author.

| path | contents |
|---|---|
| `docs/figures/` | all figures and GIFs shown above |
| `results/parabolic/` | input parameters, run log and mid-plane fields (`slices.npz`) of the three runs |
| `results/validation/` | validation summary (V1–V4) |

## Author

Tariq Ali, School of Materials Science and Engineering,
Kookmin University, Seoul.
