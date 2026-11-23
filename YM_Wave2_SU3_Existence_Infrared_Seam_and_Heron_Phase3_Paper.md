---
title: "Wave 2 Technical Audit: Unconditional Concrete 4D SU(3) Existence Against OpenAI-YM-20261028, Non-Tautological OS/Dirichlet-Duhamel Conditional Bridge Seams, and Offline IBM Heron r2 Phase 3 Hardware Diagnostics"
author: "Yang-Mills Lean 4 Formalization & Lattice Diagnostics Archive (Private Local Branch)"
date: "November 21, 2026"
---

# Abstract

We document and audit Wave 2 of a formal-verification and computational-diagnostics program for 4D $SU(3)$ pure Yang-Mills theory. Every mathematical and empirical statement in this report is partitioned into three strictly non-overlapping epistemic buckets:

1. **Unconditionally Proved in Lean 4.32.0 (Standard Axioms Only):** Compiling against prebuilt artifacts of `OpenAI-YM-20261028` (`Solution.olean`, commit `3456e5e7...`) with zero `sorry`, zero custom `axiom` declarations, and only `[propext, Classical.choice, Quot.sound]`, we construct the concrete $3 \times 3$ special unitary gauge group `OpenAISU3Capstone.su3GaugeGroup`, prove closedness (`su3Image_closed`), exponential-map equivalence (`su3_generates_iff`), and Lie simplicity (`su3Simple`), and instantiate `YangMills.jointExistence` unconditionally to obtain **`OpenAISU3Capstone.su3Theory`** --- a kernel-checked theorem establishing existence of a continuum 4D $SU(3)$ Wightman Yang-Mills hierarchy without any external existence or infrared premises. On the scaffold side, we also prove abstract ground-state Dirichlet double-commutator identities (`ground_state_double_commutator_dirichlet_identity`), exact spectator-link vanishing (`dirichlet_spectator_links_vanish`), discrete Duhamel telescoping identities (`discrete_duhamel_telescoping_identity`), and automatic continuous-time lifting of discrete OS contraction (`semigroupExpClustering_of_discreteSemigroupGap`).
2. **Conditional ("If $X$, Then Mass Gap") Reduction / Bridge Lemmas --- Explicitly NOT Proofs of the Mass Gap:** Theorems `OpenAISU3Capstone.su3_mass_gap_from_os_dirichlet_duhamel`, `OpenAISU3Capstone.wightmanMassGap_of_osDirichletDuhamelData`, `DirichletPoincareFormSplitData.to_hasMassGap`, and `FullDouglasTransport.completes_a1_from_approximate_rg_duhamel` establish valid formal implications from explicit Osterwalder-Schrader (OS) contraction, uniform Dirichlet-Poincare coercivity, and UV-damped Duhamel intertwining hypotheses to `WightmanMassGap T Delta` or `HasMassGap`. **Instantiating those hypotheses uniformly as $L \to \infty$ and $a \to 0$ on concrete 4D $SU(3)$ Wilson lattice gauge theory remains the unsolved Millennium Prize problem.** No conditional wrapper theorem in this archive constitutes a proof of the continuum mass gap, and we adopt a strict **Wave 3 No-Wrapper Rule** forbidding further conditional `structure` wrappers in favor of unassumed concrete `SU(3)` Wilson-action estimates.
3. **Finite-Volume Classical and Quantum Hardware Diagnostics (Zero Extra QPU Seconds):** We archive `5,280` classical $SU(3)$ three-slice lattice configurations ($\beta = 5.85, 6.00$), `276`-dimensional Peter-Weyl double-commutator verification (max error `3.553e-15`), and an offline vectorized re-audit (`0.0` additional QPU seconds; `9,208` s = `153.47` min remaining on IBM Quantum) of all `8` live IBM Heron r2 (`ibm_kingston`, `ibm_marrakesh`) Phase 3 jobs archived in `audit/ibm_heron_phase3_raw_counts.npz`. We resolve two anomalies from the live campaign: (i) mixed-basis QWC projections previously inflated reported qutrit `|11>` leakage (`30.27%`--`39.59%`), whereas pure computational-basis `all-Z` shots isolate physical+readout `|11>` leakage to `6.35%`--`15.72%` (`cal |00>` readout baseline `4.04%`--`10.84%`); and (ii) exact depolarizing algebra $G_{1d}(\alpha) = \alpha + \alpha(1-\alpha)\langle O_1 \rangle_{\mathrm{ex}}^2 + (1-\alpha)\mu_{\mathrm{Haar}}(O_1^2)$ explains why $G_{1d} > 1$ at weak coupling ($g^2 = 0.8$) and why naive linear Ratio-ZNE overshoots to `3.54789` vs exact `2.26165` (`56.872%` error, missing the `99.73%` CI), while Fold-(1,3) and Mirror-Scale Moment-ZNE restore `99.73%` CI coverage at $g^2 = 0.8$ and reach `0.401%` error at $g^2 = 1.2$ and `0.471%` error at $g^2 = 2.0$. We also document negative/limiting results cleanly: unconstrained non-mirror `Q_leak` spectral floors fail (`survives_positively = false`) without stabilizer post-selection or mirror calibration, and an independent multi-gate `n8n` + Perplexity `sonar-pro` audit recommends holding public Wave 2 release until standalone provenance and continuum follow-ups are complete.

---

# 1. Scope & Epistemic Boundary (Zero-Wrapper Audit)

Formal verification projects in mathematical physics risk conflating *conditional infrastructure* ("given structure `X`, deduce conclusion `Y`") with an *unconditional proof of `Y`*. Classical numerical simulations and small-system quantum experiments likewise cannot discharge infinite-volume ($L \to \infty$) or continuum ($a \to 0$) analytical bounds in Lean's kernel. To enforce complete mathematical candor, Table 1 separates every Wave 2 output into its exact epistemic tier.

| Bucket | Status & Logical Force | Representative Verified Artifacts / Theorems | What It Does **NOT** Establish |
| :--- | :--- | :--- | :--- |
| **1. Unconditional Lean 4.32.0** | Proved in Lean kernel on `[propext, Classical.choice, Quot.sound]` (`0` `sorry`, `0` custom axioms) | `su3GaugeGroup`, `su3Simple`, **`su3Theory`** (`YangMills.jointExistence`), `ground_state_double_commutator_dirichlet_identity`, `discrete_duhamel_telescoping_identity`, `semigroupExpClustering_of_discreteSemigroupGap` | Does **not** prove exponential decay $\Delta > 0$ on $\Omega^\perp$ or the Clay mass gap |
| **2. Conditional Bridges ("If $X$, then Gap")** | Valid Lean implication $X \implies \text{MassGap}$; premise $X$ is **unproved** on 4D $SU(3)$ | `su3_mass_gap_from_os_dirichlet_duhamel`, `wightmanMassGap_of_osDirichletDuhamelData`, `DirichletPoincareFormSplitData.to_hasMassGap`, `FullDouglasTransport.completes_a1_from_approximate_rg_duhamel` | Does **not** prove $X$ holds uniformly as $L \to \infty, a \to 0$; instantiating $X$ is the open Clay problem |
| **3. Finite-Volume Classical & QPU Diagnostics** | Empirical IEEE-754 computation (`5,280` configs) and NISQ hardware sampling (`8q` `2x2`, `12q` `3x2`) | `dirichlet_os_patch_results.json`, `three_slice_v2_5280.json`, `ibm_heron_phase3_offline_audit_results.json`, `n8n_wave2_referee_verdict.json` | Zero formal proof force for $L \to \infty, a \to 0$; unconstrained `Q_leak` floors fail without leakage control |

## 1.1 Premise-to-Obligation Audit of the Infrared Seam

In `OpenAI-YM-20261028`, `YM.EveryPhase.Decay` proves an algebraic clustering rate $0 \le \langle A, (e^{-sH} - P_0)A \rangle \le M s^{-2}$ in every pure phase, which suffices for vacuum uniqueness (`W0.uniqueVacuum`) and continuum Wightman construction (`YangMills.jointExistence`), but does not supply an exponential gap $\Delta > 0$. Our Wave 2 Lean module `YM_SU3_FoundationsAndOSSeam.lean` removes the circular `hJoint` and tautological `∃ Δ, WightmanMassGap T Δ` premises present in an earlier internal draft and replaces them with `HierarchyOSDirichletDuhamelData T Δ` (`SU3InfraredOSDirichletDuhamelHypothesis`). Table 2 maps each assumed field directly to the unsolved Clay analytical obligation it represents.

| Field in `HierarchyOSDirichletDuhamelData` | Exact Mathematical Content Assumed in `hIR` | Open Clay / Constructive QFT Obligation |
| :--- | :--- | :--- |
| `Δ_str_pos`, `M_poincare_pos` | Uniform positive retained-space gap $\Delta_{\mathrm{str}} > 0$ and Dirichlet-Poincare remainder floor $M_{\mathrm{poincare}} > 0$ | Proving uniform-in-$(L,a)$ IR coercivity of the continuum/blocked $SU(3)$ Hamiltonian form on $\Omega^\perp$ |
| `η_nonneg`, `η_lt_one`, `duhamel_contractive` | Form-relative mixing $\eta < 1$ and step defect $\delta_0 \ge 0$ with $e^{-(1-\eta)\min(\Delta_{\mathrm{str}}, M_{\mathrm{poincare}})} + \delta_0 < 1$ | Controlling RG cross-couplings and Duhamel errors uniformly across all blocking scales $a_k \to 0$ |
| `os_semigroup_witness` (part 1) | Concrete `YM.OS.Semigroup` unit-step contraction $\|S.E(1) x\| \le (e^{-\gamma_0} + \delta_0)\|x\|$ on $\ker S.\mathrm{orth}$ | Upgrading OpenAI's $O(s^{-2})$ `Decay.lean` estimate to uniform exponential contraction $O(e^{-\Delta s})$ |
| `os_semigroup_witness` (part 2) | `SemigroupExpClustering S (exp γ) γ` $\implies$ `energyMomentum.projection (SubgapMassShell γ) = 0` | Analytic continuation / spectral-projection transfer from Euclidean OS clustering on $H_{\mathrm{os}}$ to the reconstructed Wightman `energyMomentum` measure |

Once those premises are supplied, Lean unconditionally proves: (i) $\Delta = -\log(e^{-(1-\eta)\min(\Delta_{\mathrm{str}}, M_{\mathrm{poincare}})} + \delta_0) > 0$, (ii) discrete exponential clustering `DiscreteSemigroupGap S Δ`, (iii) continuous-time exponential clustering `SemigroupExpClustering S (Real.exp Δ) Δ` using `YM.OS.Semigroup.norm_decrease` in `OpenAISU3Capstone.semigroupExpClustering_of_discreteSemigroupGap`, (iv) `WightmanMassGap T Δ`, and (v) vanishing of every state's diagonal energy-momentum measure on `SubgapMassShell Δ`. Again, deriving the four table inputs from the 4D $SU(3)$ Wilson measure as $L \to \infty, a \to 0$ is entirely open.

## 1.2 Wave 3 No-Wrapper Rule

To prevent architectural stagnation around conditional signatures, we adopt an explicit constraint for Wave 3: **no new conditional `structure` hypotheses wrapping mass-gap conclusions will be added.** Subsequent Lean formalizations must target **unconditional, unassumed theorems proved directly from concrete 4D (or lattice) $SU(3)$ Wilson-action definitions**, such as: (a) a concrete infinite-volume strong-coupling exponential decay theorem for $\beta < \beta_0$ (e.g., Osterwalder-Seiler / Dobrushin uniqueness on `SU(3)`), or (b) an explicit analytical bound on the 2:1 `SU(3)` block-spin intertwining defect $\|T_c P - P T_f\|$ without assuming convergence of a continuum gap parameter.

---

# 2. Unconditional Concrete SU(3) Construction Against OpenAI-YM-20261028

## 2.1 Architecture and Pinned Environment

`OpenAI-YM-20261028` (`git commit 3456e5e75cf8d4cd558955a5c7638fba2d68f464`, toolchain `leanprover/lean4:v4.32.0`) proved `YangMills.jointExistence` polymorphically over `[GaugeGroup G]` and `IsSimpleGaugeGroup G`, instantiating only `SU(2)` in `ConcreteSU2.lean`. Following `ConcreteSU2.lean` so that importing the heavy `Solution.olean` remains tactic-free and memory-safe, we split the concrete `SU(3)` development into three files tracked in `openai_ym_capstone/`:

- `YM_SU3_FoundationsAndOSSeam.lean` (`1,031` lines, `SHA-256: c33ad9a4e8d6bca51577a7a46f5dd46746fcab34dc0f5e29175aa1a4a965277b`): imports `PublicTheory`, `PublicWilson`, `ChallengeSpec`, and `YM.OS.Core`. Proves closedness (`su3Image_closed`), bi-directional exponential-generator characterization (`su3_generates_iff`) via spectral diagonalization and Frechet differentiation at $t = 0$, Lie algebra simplicity (`su3LieAlgebra_simple`, `su3Simple`) via concrete Gell-Mann matrices (`gellMannMatrix`, `ad(i\lambda_2)`, `ad(i\lambda_7)` root projections), and the §4 OS/Dirichlet-Duhamel clustering bridge.
- `YM_ConcreteSU3_Capstone.lean` (`74` lines, `SHA-256: bbdd6f4452b5488100d6d92f24de2df841f81db67367b143dbd53546c58f5254`): imports `Solution` and `YM_SU3_FoundationsAndOSSeam`. Unconditionally proves `su3Theory` (`YangMills.jointExistence su3GaugeGroup su3Simple`) and exposes the conditional corollary `su3_mass_gap_from_os_dirichlet_duhamel`.
- `AuditSU3Kernel.lean` (`61` lines, `SHA-256: ebdfc8fa50afb9328bfe9c88e174eb4ac2794ab072eb26a48529470a4a746b40`): modeled on `OpenAI-YM-20261028/VerifyJoint.lean`, using `(← getEnv).setExporting false` and walking the reachable dependency graph `ci.getUsedConstantsAsSet` across all `9` exported roots.

Building `Solution` locally on Windows exhausted the host virtual commit limit during parallel memory-mapping of `18,121` Mathlib/YM modules (`MapViewOfFile` `.olean.private` failures). We verified `YM_SU3_FoundationsAndOSSeam.lean` both locally on SSD (`rc = 0` in `95.24` s) and in full 3-stage Modal Linux verification (`modal_verify_concrete_su3_capstone.py`), staging `44,037` `.olean`, `.olean.private`, `.olean.server`, and `.ir` files from Modal volume `ym-audit-cache-v2` onto local container NVMe `/tmp/ym_nvme` with 64 threads (`91.98` s). All pinned `OpenAI-YM-20261028` SHA-256 digests (`lean-toolchain`, `PublicTheory.lean`, `PublicWilson.lean`, `ChallengeSpec.lean`, `Solution.lean`, `ConcreteSU2.lean`) were verified unchanged against commit `3456e5e75cf8d4cd558955a5c7638fba2d68f464`.

## 2.2 Kernel Audit Receipt (`concrete_su3_verify_receipt.json`)

The full Modal Linux run completed with `elapsed_s = 196.1`, `foundations_returncode = 0` (`74.38` s), `capstone_returncode = 0` (`14.46` s), `kernel_audit_returncode = 0` (`12.69` s), `has_sorry = false`, and `static_forbidden_token_total = 0` across all four audited source files (`YM_SU3_FoundationsAndOSSeam.lean`, `YM_ConcreteSU3_Capstone.lean`, `DouglasTheoremTransport.lean`, `WilsonLoopGramFormGapBridge.lean`). `AuditSU3Kernel.lean` checked `70` reachable declarations in namespace `OpenAISU3Capstone` (`isUnsafe = false`, `isPartial = false`, zero `.axiomInfo`, zero `.opaqueInfo`) and confirmed that every one of the `9` root endpoints depends strictly on `[propext, Classical.choice, Quot.sound]`:

```text
KERNEL_ROOT_OK OpenAISU3Capstone.su3GaugeGroup                           axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.su3Image_closed                         axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.su3_generates_iff                       axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.su3Simple                               axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.su3Theory                               axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.dirichlet_poincare_and_duhamel_positive_rate axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.semigroupExpClustering_of_discreteSemigroupGap axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.wightmanMassGap_of_osDirichletDuhamelData axioms=[propext, Classical.choice, Quot.sound]
KERNEL_ROOT_OK OpenAISU3Capstone.su3_mass_gap_from_os_dirichlet_duhamel axioms=[propext, Classical.choice, Quot.sound]
KERNEL_NAMESPACE_AUDIT_PASS declarations_checked=70 roots_verified=9
```

Local scaffold compilation in `Yang-Mills-Lean-4-Scaffold-Archive` (`lake build DouglasTheoremTransport WilsonLoopGramFormGapBridge`) is likewise verified clean alongside `OpenAI-YM-20261028` remaining untouched on tracked git status. Note that `OpenAISU3Capstone.su3Theory` inherits its axioms and definitions from the pre-audited `OpenAI-YM-20261028` codebase (`3456e5e7...`), whose internal soundness is accepted as the upstream baseline.

---

# 3. Classical SU(3) Peter-Weyl & Three-Slice Lattice Diagnostics

## 3.1 Elimination of the Extensive $-E_0$ Penalty and $9/16$ OS Centering (`dirichlet_os_patch_results.json`)

An earlier finite-volume Electric Comparison inequality (`ElectricComparisonFormSplitData` in `WilsonLoopGramFormGapBridge.lean` §4) subtracted an extensive ground-state upper bound $-E_0 \propto -N_{\mathrm{plaq}}/g^2$, forcing the bare-Haar remainder floor negative past critical coupling ($g^2 < 7.79423$ on $3^3$ with $81$ plaquettes and $g^2 < 12.0$ on $4^3$ with $192$ plaquettes). Formalizing the ground-state Doob/Dirichlet double-commutator identity in §9 (`ground_state_double_commutator_dirichlet_identity`, `ground_state_dirichlet_sum_of_squares`, `dirichlet_spectator_links_vanish`, `extensive_e0_wall_vs_dirichlet_elimination`) removes $-E_0$ algebraically whenever $[M_f, H_B] = 0$.

Exact numerical verification in the `276`-dimensional `SU(3)` Peter-Weyl single-plaquette basis confirms machine-precision agreement (`max_lie_derivative_vs_fierz_err = 1.653e-10`, `max_su3_trace_range_violation = 0.0`, `disjoint_spectator_electric_cross_E2 = 0.0` across 15 observables on $3^3$, `dirichlet_E0_subtraction = 0.0`) over $g^2 \in [0.8, 25.0]$:

| $g^2$ | Exact $E_0^{(1p)}$ | Eigen Residual | Excitation LHS | Double-Commutator RHS | Abs Error |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `25.0` | `0.119988` | `1.741e-17` | `33.34333507` | `33.34333507` | `0.0` |
| `15.0` | `0.1999444` | `3.349e-17` | `20.01667467` | `20.01667467` | `3.553e-15` |
| `10.0` | `0.29981215` | `9.335e-17` | `13.35836026` | `13.35836026` | `1.776e-15` |
| `5.0` | `0.59848873` | `1.396e-16` | `6.71687827` | `6.71687827` | `8.882e-16` |
| `2.0` | `1.47545358` | `1.44e-13` | `2.79448962` | `2.79448962` | `8.882e-16` |
| `1.2` | `2.37736671` | `5.389e-16` | `1.81491003` | `1.81491003` | `4.441e-16` |
| `0.8` | `3.29129142` | `2.073e-15` | `1.34671238` | `1.34671238` | `2.22e-16` |

Furthermore, because the real trace of $SU(3)$ matrices takes values in $[-3/2, 3]$ (Waitz/deltoid bound), shifting the OS plaquette observable by $c_{\mathrm{opt}} = 0.75$ reduces $\sup_{U \in SU(3)} |\operatorname{Re} \operatorname{Tr} U - c|$ from `3.0` to `2.25`, cutting the norm-squared factor in the OS dressing bound by an exact factor $(9/4)^2 / 3^2 = 9/16 = 0.5625$ (`1459.0` $\to$ `821.125` on $3^3$, `3457.0` $\to$ `1945.0` on $4^3$). Again, this resolves an *internal finite-volume algebraic artifact*; proving a uniform continuum Poincare floor $M_{\mathrm{poincare}} > 0$ on $\Omega^\perp \cap \ker P$ remains an open analytic problem.

## 3.2 `5,280`-Configuration Three-Slice Transfer Diagnostics (`three_slice_v2_5280.json`)

We re-analyzed `5,280` pure $SU(3)$ gauge configurations (`2,640` at $\beta = 5.85$ and `2,640` at $\beta = 6.00$, each across `22` independent streams of `120` configurations, spatial-only blocking $12^3 \times 12 \to 6^3 \times 12 \to 3^3 \times 12$ with $L_t = 12$ unblocked and physical box $L/r_0 = 2.9554$ at $\beta = 5.85$, $2.2356$ at $\beta = 6.00$). Four quantitative conclusions emerge:

1. **Shrinking Discrete Duhamel Defect Toward Smaller Lattice Spacing:** The empirical 1-step intertwining defect $\delta_1 = \|E_1\|_{\mathrm{op}}$ for Rank-3 `Flavor729_Multiscale` drops from `0.05704 +/- 0.00383` at $\beta = 5.85$ to `0.04707 +/- 0.00324` at $\beta = 6.00$ (`delta_1_ratio_6p00_over_5p85 = 0.82521`, a `-17.48%` reduction; normalized ratio $\delta_1 / \|P_{10}\|_{\mathrm{op}}$ drops from `0.08363 +/- 0.00556` to `0.07028 +/- 0.00480`). Telescoping identities hold to `<= 2.805e-17` across all ranks and couplings, with empirical $m$-step norms decreasing monotonically ($m = 1 \dots 4$: `0.04707 -> 0.01150 -> 0.00237 -> 0.00047` at $\beta = 6.00$, Rank 3).
2. **Honest Smearing Control Attribution (Rank 3 vs. Rank 4):** At Rank 3 on two-step composed $12^3 \to 6^3 \to 3^3$ `coarse_plaq_1x1`, `Flavor729` beats unsmeared `Conv_BareWilson` (`+0.95875 pp`, $z = 10.84$, `21/22` LOSO at $\beta = 5.85$; `+1.31274 pp`, $z = 13.04$, `22/22` LOSO at $\beta = 6.00$) and `Matched_APE012_PlaqOnly` (`+0.76695 pp`, $z = 7.20$, `22/22` at $\beta = 5.85$; `+0.55072 pp`, $z = 4.79$, `18/22` at $\beta = 6.00$), **but trails** unsupervised `Pooled_MultiAPE_PCA` (`-0.11818 pp` at $\beta=5.85$, `-0.28102 pp` at $\beta=6.00$) and `Matched_APE2_Wilson` (`-0.43573 pp`, `-0.76122 pp`). Thus at Rank 3, spatial link smearing rather than Heisenberg Flavor indexing drove peak capture. Expanding to **Rank 4**, however, enables `Flavor729` on `coarse_plaq_1x1` to outperform `Pooled_MultiAPE_PCA` by `+0.13838 +/- 0.05404 pp` ($z = 2.56$, `17/22`) at $\beta = 5.85$ and **`+0.37560 +/- 0.07498 pp` (`+5.01` $\sigma$, `18/22` LOSO)** at $\beta = 6.00$ (`5.26347%` vs `4.88787%`), while `Matched_APE2_Wilson` still leads by `0.09480 pp` (`5.35828%`, $z = -2.13$).
3. **Why Unsmeared $8a \times 8a$ (`coarse_sq_2x2` on $3^3$) Failed:** Rather than projection collapse, unsmeared $8a \times 8a$ loops on $3^3$ have intrinsic correlator `SNR = -0.68` ($\beta=5.85$) and `-1.06` ($\beta=6.00$) at $\delta = 1$ (pure perimeter-law UV noise). Across the $12^3 \to 6^3$ step with `APE = 2` spatial smearing, $4a \times 4a$ `sq_2x2` capture rises cleanly to `25.128% / 29.577% / 34.803%` at $\beta = 5.85$ (`R3 / R4 / R12`) and `26.110% / 31.014% / 37.047%` at $\beta = 6.00$.
4. **Falsification on Larger Unblocked Loops at Step 2:** On `coarse_rect_1x2` and `coarse_chair_6`, pre-registered `gate1_two_step_overlap` returned `false` (`COMPOSITION_FALSIFIED_AT_STEP_2`), limiting two-step composed overlap claims strictly to `coarse_plaq_1x1`.

---

# 4. Offline IBM Heron r2 Hardware Re-Audit (0.0 Extra QPU Seconds)

Between Phase 1 (`ibm_kingston`, `dc0ik7ts2omc7389c0a0`, `7` s, TREX electric energy `3.995224 +/- 0.015635` vs `4.0`, `0.1194%` error), Phase 2 (`ibm_kingston`, `dc0ke5lhdvas73bjks9g`, `136` s, $g^2 = 1.2$ Rayleigh gap `2.75133` vs `2.99583`, `8.162%` error), and the Phase 3 campaign (`1401.0` s = `23.35` min across `8` jobs on `ibm_kingston` and `ibm_marrakesh`), `1592` s were consumed from the `10800` s allocation, leaving **`9208` s (`153.47` min)** conserved untouched.

After saving raw job bitstrings locally into `audit/ibm_heron_phase3_raw_counts.npz` (`1,341,641` bytes, `SHA-256: 3190f43e85e34b21c71bff20a1a5a0b3bdca4528c84a4dc87f8764afe4d639ac`), we executed `audit/heron_phase3_offline_leakage_and_moment_zne_audit.py --offline` (`qpu_seconds_spent_by_audit = 0.0`, `max_c6bd93a_replay_diff = 2.682e-06`) using vectorized Walsh-Hadamard transforms over the $2^8 = 256$ basis states.

## 4.1 Disentangling True `|11>` Qutrit Leakage From Mixed QWC Basis Rotations

In the physical qutrit encoding per plaquette (`|00>, |01>, |10>` physical; `|11>` unphysical), the earlier live report computed `qutrit_11_leakage_fraction` across *all QWC measurement groups mixed together*, yielding `30.27%`--`39.59%` (even `27.97%`--`30.45%` on `FakeKingston`). Evaluating noiseless exact statevectors reveals that a `100%`-noiseless statevector yields `all_z_exact_11_fraction = 0.0` in computational `all-Z` shots, whereas measuring $X$ or $Y$ Pauli strings rotates computational `|00>` by $H^{\otimes 2}$ or $(S^\dagger H)^{\otimes 2}$ to put `25%` probability mass on bitstring `11`, creating a `25.04%`--`29.91%` noiseless baseline under naive bitstring aggregation! Filtering strictly to **`all-Z` (`ZZZZZZZZ`) circuits** removes basis-rotation artifacts and isolates actual physical + readout leakage across all `7` eight-qubit runs (Table 3).

| Run Tag (Scale `s`) | Backend | Exact Mixed `|11>` | `all-Z` `|11>` (Per-Plaq Mean) | Cal `|00>` `|11>` | Mirror `|11>` | Legacy Mixed | TREX `eps_leak` (`99.73%` UB) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `g2=1.2` (`s=1`) | `kingston` | `26.00%` | **`6.35%`** (`1.76%`) | `4.52%` | `17.48%` | `31.78%` | `5.26%` (`6.84%`) |
| `g2=1.2` (`s=3`) | `kingston` | `26.00%` | **`11.59%`** (`3.13%`) | `7.55%` | `33.37%` | `36.02%` | `9.24%` (`11.29%`) |
| `g2=0.8` (`s=1`) | `kingston` | `25.04%` | **`9.31%`** (`2.56%`) | `4.04%` | `16.41%` | `30.27%` | `6.89%` (`8.67%`) |
| `g2=0.8` (`s=3`) | `kingston` | `25.04%` | **`15.72%`** (`4.39%`) | `6.22%` | `32.06%` | `34.08%` | `12.22%` (`14.52%`) |
| `g2=0.8` (`s=1`) | `marrakesh` | `25.04%` | **`12.99%`** (`3.43%`) | `10.84%` | `23.99%` | `32.91%` | `10.24%` (`12.48%`) |
| `g2=2.0` (`s=1`) | `kingston` | `29.91%` | **`6.67%`** (`1.82%`) | `4.46%` | `18.29%` | `35.40%` | `6.01%` (`7.46%`) |
| `g2=2.0` (`s=3`) | `kingston` | `29.91%` | **`10.81%`** (`3.07%`) | `8.37%` | `35.68%` | `39.59%` | `8.76%` (`10.70%`) |

## 4.2 Exact Depolarizing Mechanism for $G_{1d} > 1$ and the $g^2 = 0.8$ Naive Ratio-ZNE Failure

At $g^2 = 0.8$, the unnormalized excitation $O_1|\Omega\rangle$ is normalized offline by dividing by its exact vacuum norm, while the full state is depolarized as $\rho(\alpha) = \alpha |\Omega\rangle\langle\Omega| + (1-\alpha) I / 2^8$. Under this channel, the measured Gram norm $G_{1d} = \operatorname{Tr}[\rho(\alpha) O_1^2]$ obeys the exact closed-form identity:
$$
G_{1d}(\alpha) = \alpha + \alpha(1-\alpha)\langle O_1 \rangle_{\mathrm{ex}}^2 + (1-\alpha)\,\mu_{\mathrm{Haar}}(O_1^2),
$$
where the second term arises because $(O_1 - \langle O_1 \rangle_{\mathrm{ex}})^2 = O_1^2 - 2\langle O_1 \rangle_{\mathrm{ex}} O_1 + \langle O_1 \rangle_{\mathrm{ex}}^2$ has expectation $1$ on $|\Omega\rangle$ whereas the operator matrix uses vacuum-subtracted variance only cleanly at $\alpha = 1$. At $g^2 = 0.8$, $\langle O_1 \rangle_{\mathrm{ex}} = 1.973927$ so $\langle O_1 \rangle_{\mathrm{ex}}^2 = 3.896389$ ($\mu_{\mathrm{Haar}}(O_1^2) = 0.90501$). Substituting `alpha_mirror = 0.86417` yields $G_{1d}^{\mathrm{depol}} = 1.444457$ (`G_1d_depol_matrix_eval = 1.444457`, matching full $256 \times 256$ matrix evaluation to `6` decimals; measured `G_1d = 1.346796`, predicting `lam_depol = 3.08671` vs measured `3.11391` at `s=1`, and predicting `lam_depol = 2.25856` vs measured `2.24595` at `s=3`). At $g^2 = 1.2$ ($\langle O_1 \rangle_{\mathrm{ex}}^2 = 0.62047$), `G_1d_exact_depol_formula = 1.027982` vs measured `1.029083` (`s=1`).

| $g^2$ (`exact`) | `s=1` Gap (`s=3`) | Naive Ratio Lin (Rel Err, `99.73%` CI, In?) | Fold-(1,3) Moment-ZNE (Err, `99.73%` CI, In?) | Mirror-Scale Moment-ZNE (Err, `99.73%` CI, In?) |
| :--- | :--- | :--- | :--- | :--- |
| `1.2` (`2.99583`) | `2.77703` (`2.45055`) | `2.94027` (`1.855%`, `[2.41541, 3.41437]`, **Y**) | `2.94403` (`1.729%`, `[2.33952, 3.41988]`, **Y**) | **`3.00784` (`0.401%`**, `[2.27803, 3.56597]`, **Y**) |
| `0.8` (`2.26165`) | `3.11391` (`2.24595`) | `3.54789` (**`56.872%`**, `[2.53122, 4.43917]`, **N**) | `3.49323` (`54.455%`, **`[2.07891, 4.36180]`**, **Y**) | `3.59859` (`59.113%`, **`[1.87921, 4.63521]`**, **Y**) |
| `2.0` (`5.12643`) | `4.66009` (`3.69099`) | `5.14464` (`0.355%`, `[4.55486, 5.70483]`, **Y**) | **`5.15060` (`0.471%`**, `[4.55891, 5.77797]`, **Y**) | `5.37735` (`4.895%`, `[4.64158, 6.12407]`, **Y**) |

Because Fold-(1,3) and Mirror-Scale Moment-ZNE extrapolate the denominator $G_{1d}$ and numerator $K_{1d}$ linearly before taking $K_{\mathrm{ZNE}}/G_{\mathrm{ZNE}}$ (with `10,000` valid joint bootstrap draws out of `10,000`), they propagate $G_{1d}$ curvature uncertainty properly: at $g^2 = 0.8$, **naive linear Ratio-ZNE misses the exact gap (`3.54789`, `56.872%` error, exponential Ratio `3.66656`, `62.119%`, exact outside the `99.73%` CI)**, whereas both Fold-(1,3) (`[2.07891, 4.36180]`) and Mirror-Scale Moment-ZNE (`[1.87921, 4.63521]`) contain `2.26165` inside their `99.73%` bootstrap intervals while acknowledging wide uncertainty due to weak-coupling depth.

## 4.3 Block-Diagonality, Unconstrained `Q_leak` Floor Failure, and `12q` `3x2` Scope

Exact matrix diagnostics verify $[H, P_{\mathrm{phys}}] = [O_1, P_{\mathrm{phys}}] = 0$ to machine precision (`max|P M Q|`: `G_0_1 = 0.0`, `G_1_1 = 0.0`, `H_0_0 = 0.0`, `H_0_1 = 4.08e-16`, `H_1_1 = 4.66e-16`), proving that coherences between physical qutrit states $P_{\mathrm{phys}}$ and leaked `|11>` states $Q_{\mathrm{leak}}$ vanish identically. However, `Q_leak M Q_leak` carries large unphysical spectrum (`max|Q H Q| = 19.2444`, `max|Q O_1^2 Q| = 6.0`). **Crucially, computing worst-case unconstrained `Q_leak` Spectral Envelopes fails to guarantee positivity (`survives_positively = false`, `numerator_min_margin < 0` across all `7` runs: `-5.312854` to `-41.510306`),** confirming mathematically that certified hardware spectral floors cannot dispense with either active `|11>` stabilizer leakage post-selection or explicit mirror depolarizing calibration (`shot_only` floors `0.67397`--`3.82479`, `mirror_aligned` floors `0.09288`--`3.04335`).

On the `12q` `3x2` lattice (`ibm_marrakesh`, `dc0u37inj2vs73dekb40`, `9.0` s, `7` circuits), we restrict claims strictly to intensive ground-state energy density and $\langle W_1 \rangle$ (not a `12q` gap): `E0_total = 16.60447` (`2.76741`/plaq) vs exact `14.2819` (`2.38032`/plaq, `16.262%` err), `W1_sym_mag = 1.16064` vs exact `1.46252`, `alpha_mirror_survival = 0.750182`, and `all-Z` `|11>` `13.9974%` (`cal |00>` `8.2031%`) vs legacy mixed-QWC `41.1849%` (noiseless mixed `29.6853%`). Given that full 3+1D $SU(3)$ periodic Krylov/electric dynamics require $>3,200$ CNOT/CZ gates per Trotter step while remaining classically tractable in reduced electric sectors, all `153.47` remaining QPU minutes remain conserved.

---

# 5. Live Cloud `n8n` + Perplexity Referee Verdict & Wave 3 Roadmap

We submitted all verified Wave 2 metrics to our private-proxied Modal cloud `n8n@2.48.7` + Perplexity `sonar-pro` multi-gate referee (`audit/query_n8n_wave2_referee.py` -> `audit/n8n_wave2_referee_verdict.json`, `HTTP = 200`). All four deterministic local gates passed (`status = "CORE_GATES_PASS"`, `all_core_gates_passed = true`): Dirichlet zero-$E_0$ (`3.553e-15 < 1e-12`), Duhamel continuum drop (`0.05704 -> 0.04707`, `-17.48%`), Rank-4 Flavor gain (`+5.01` $\sigma > 3$), and barren-zone QPU budget conservation (`9,208` s remaining). At the same time, the Perplexity `sonar-pro` referee returned an appropriately stringent **`NO-GO for unconditional publication and QPU banking as stated; GO for classical follow-up after artifact and statistical audits`**:

- It flagged that `Q_leak` worst-case floor failure is a blocking limitation against unconstrained QPU lower bounds (`NO-GO for worst-case claim; GO for bounded empirical claim`).
- It emphasized that `.olean` binaries alone are insufficient for referee scrutiny without full source, pinned toolchain/container digests, and clean theorem-statement audits (satisfied by `openai_ym_capstone/` plus `concrete_su3_verify_receipt.json`).
- It noted that OpenTimestamps proves existence prior to a Bitcoin block height rather than mathematical correctness (`GO as provenance only`) and requires stamping sources, logs, hashes, and raw data jointly (implemented via our 15-proof SHA-256d Merkle ledger in `timestamps/`).
- It approved the classical `16^3 x 24 -> 2^3 x 24` 3D spatial Wilson-flow verification on Modal/Docker (`GO, but do not spend QPU budget`) while holding public Wave 2 publication until provenance hardening and continuum-oriented follow-ups pass independent audit.

In accordance with both the referee feedback and the Wave 3 No-Wrapper Rule, all Wave 2 materials remain on local branch `private-wave2-roadmap-su3-heron` with `origin/master` untouched, and Wave 3 focuses strictly on: (1) formalizing **unconditional concrete `SU(3)` Wilson-action estimates** in Lean `4.32.0` (strong-coupling cluster/Dobrushin decay or an unassumed 2:1 block-spin defect bound) without adding conditional `structure` wrappers, and (2) running the reproducible Modal/Docker classical `16^3 x 24 -> 2^3 x 24` 3D spatial Wilson-flow benchmark at zero QPU spend.
