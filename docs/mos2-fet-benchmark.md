# MoS₂ FET benchmark: identifiability-aware inference and experiment design

**Status:** Proposal-stage research module, based on [AI4S-Benchmark Discussion #143](https://github.com/AI4S-Bench/ai4s-benchmark/discussions/143). This document summarizes the public proposal; it is not an accepted task specification, a calibrated TCAD model, or an experimental result.

## 1. Scientific motivation

A monolayer transistor's measured conductance can reflect several coupled mechanisms: dielectric-induced background charge, capacitance and electrostatics, contact injection, and intrinsic channel transport. A scientific agent should identify which explanations the available observations support, quantify uncertainty, and select useful follow-up measurements.

The first release will focus on a diffusive, low-drain-bias accumulation regime. High-field physics, ballistic transport, stability, mechanical release, and fabrication feasibility are outside the initial calibrated scope.

## 2. Controlled device family

| Stage | Geometry and insulator | Primary control |
| --- | --- | --- |
| A | Supported monolayer MoS₂ on SiO₂/Si with a back gate | Baseline |
| B | Otherwise comparable supported device with Al₂O₃, HfO₂, or another parameterized high-k oxide | Dielectric material and gate coupling, with physical-thickness and EOT-matched comparisons |
| C | Partial or full channel suspension above an etched recess; insulated local top gate; supported source/drain anchors | Cavity depth, suspended span, and gate coupling as independent variables |
| D | Released channel with a conformal dielectric and a connected gate conductor surrounding the accessible perimeter | GAA electrostatics; not merely two independent gates |

Use independent channel, contact, suspended, and gate lengths. Define the suspended span fraction as suspended length divided by channel length. Include supported top-gate and suspended back-gate controls so that releasing the channel is not confounded with introducing a top gate.

Illustrative development geometries: 280 nm baseline SiO₂; stage C recess depths of 0, 50, 100, and 150 nm; span fractions of 0, 0.25, 0.5, 0.75, and 1. These are proposed synthetic settings rather than process specifications.

## 3. Physics abstractions and observables

Under the initial assumptions, the sheet resistance is 1/(q μ n_s), where q is the elementary charge, μ is carrier mobility, and n_s is sheet carrier density. The channel resistance is assembled from supported and suspended segments in series. Contact terms are modeled separately using an effective finite-contact transmission-line reference, within its validity limits.

Geometry-dependent gate coupling must be characterized independently where simple planar electrostatics are insufficient. Comparisons should control carrier density and drain bias rather than assuming that equal gate voltage gives equal induced charge.

A central ambiguity is that resistance constrains the product μ n_s, not necessarily either factor independently. Contact geometry can also leave contact resistivity and under-contact sheet resistance coupled. The benchmark rewards identifying these ambiguities, not confident unconstrained parameter estimates.

Static charge, time-dependent fluctuations, and spectral noise are distinct observables. Noise analysis is a possible later extension, not proof of background charge suppression.

## 4. Proposed task contract

**Public inputs:** documented synthetic paired-device observations; oxide properties, geometry, calibrated or supplied effective gate coupling, measurement conditions, and a finite catalog of possible follow-up observations.

**Candidate outputs:** structured JSON containing effective charge offsets, identifiable resistance and transport parameters, uncertainty intervals, diagnostic flags, predictions at held-out conditions, and a ranked selection of up to three measurements. When information is insufficient, describe constrained parameter combinations and independent evidence needed to resolve them.

**Reference environment:** CPU-only Python, NumPy, and SciPy; CSV/JSON data; optionally a separately validated electrostatic reference. First scored tasks should not require GPU access, proprietary TCAD, an external network, or experimental hardware.

## 5. Evaluation design (proposed)

- Validate schemas, units, geometry, nonnegative physical quantities, and measurement budgets.
- Compare recovered identifiable parameters and held-out predictions against independently generated truth, accounting for measurement noise.
- Include paired null-effect, capacitance-only, mobility-density ambiguity, contact ambiguity, and misspecified-model controls.
- Check signed inferred background-charge changes only under appropriate matched conditions.
- Score appropriate abstention and diagnostic flags separately from numerical accuracy.
- Evaluate selected follow-up measurements with a hidden reference refitter and a fixed catalog; maintain separation between public development cases and hidden evaluation cases.
- Benchmark against classical bounded fitting and information-design baselines before asserting that the task requires advanced agent reasoning.

Initial metrics and thresholds will be frozen only after benchmark development and pilot validation. Stage D is limited to supplied or independently verified electrostatic coupling, not a calibrated transport or manufacturing prediction.

## 6. Evidence and limitations

The public proposal reports analytical checks and a synthetic known-coupling measurement-selection pilot. In that pilot, coupling-contrast selection reduced background-charge inversion RMSE relative to random selection (about 51% over 2,048 synthetic realizations). This is not a result from a trained agent, a measured device, or a validated TCAD workflow.

Source and condition matching, raw-data rights, numerical reproduction, calibration, uncertainty coverage, and independent verification must be addressed before extending claims to real devices.

Useful motivation and reference sources, as listed in the public proposal:

- [Dielectric-induced charge doping in monolayer MoS₂](https://doi.org/10.1021/acs.nanolett.6c03443)
- [Data from direct evaporation of single-crystal metal contacts for 2D semiconductors](https://doi.org/10.5061/dryad.xwdbrv1tz) (dataset description; numerical reproduction and license review pending)
- [Finite transfer-length contacts in atomic transistors](https://doi.org/10.1038/s41467-022-32582-9)
- [Direct probing of carrier transfer length](https://doi.org/10.1038/s41586-026-10707-0)
- [Suspended single-layer MoS₂ devices](https://doi.org/10.1063/1.4827477)
- [Monolayer MoS₂ nanosheet GAA transistor](https://doi.org/10.1088/1361-6528/ad134b)
- [Low-frequency noise in supported and suspended MoS₂ transistors](https://doi.org/10.1109/TED.2018.2848973)

See [the submitted proposal](https://github.com/AI4S-Bench/ai4s-benchmark/discussions/143) for the full reference list and evaluation rationale.
