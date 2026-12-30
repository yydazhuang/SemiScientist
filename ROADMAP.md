# Initial development roadmap

**Planning document, not a schedule of completed work.** The 90-day sequence below is a proposed implementation path. Deliverables depend on validated assumptions, available data, and benchmark review; calendar dates are intentionally not promised.

## Days 1–30: Scientific foundation and minimal reproducible task

- Define geometry, material, observation, parameter, and output schemas with explicit units.
- Implement a small deterministic CPU forward generator for the proposed low-field MoS₂ reference model.
- Create synthetic development fixtures for limiting cases, geometry changes, noise, and physical ambiguity.
- Build transparent numerical fitting and measurement-selection baselines.
- Verify independent truth generation, unit consistency, and parameter-identifiability diagnostics.

**Exit criteria:** reproducible synthetic cases, documented assumptions, independently checked reference results, and actionable diagnostics for underconstrained inputs. No physical-device accuracy claim.

## Days 31–60: Agent evaluation and simulation interface

- Add an independent verifier, held-out geometry splits, uncertainty and diagnostic scoring, and budget-constrained experiment design.
- Package a pinned CPU reference environment and document how to reproduce the classical baseline.
- Evaluate scientific-agent workflows against the same tasks; count failures and abstentions rather than only successful cases.
- Design a simulation/TCAD interface with explicit accepted-bias checks, parameter provenance, and validity-domain checks.
- Investigate external datasets only where licenses, device lineage, measurement definitions, and operating conditions are documented.

**Exit criteria:** auditable public development tasks and verifier, evidence of leakage prevention, and reported comparisons with classical baselines. Reference modeling remains separate from measured-device calibration.

## Days 61–90: Device-to-circuit pilot and broader research architecture

- Explore translation from validated device-level abstractions to simple circuit models and held-out operating conditions.
- Investigate physics-informed surrogate models only where independent test results justify their use.
- Identify interfaces for materials data, circuit simulation, and AI-assisted design-space exploration.
- Publish a technical report describing successes, failures, limitations, and unresolved research questions.
- Review next-stage priorities for process optimization, chip architecture, design-technology co-optimization (DTCO), and system-technology co-optimization (STCO).

**Exit criteria:** one reproducible end-to-end scientific workflow, with explicit evidence boundaries; no claim of physical fabrication, circuit sign-off, or whole-chip autonomous design without the corresponding evidence.

## Cross-cutting requirements

- Record data sources and permissions, experimental versus synthetic labels, software versions, settings, and reproducible commands.
- Keep private or proprietary experimental records out of public datasets.
- Validate at matched physical conditions and report uncertainty and applicability limits.
- Use held-out controls that expose incorrect causal attribution or leakage.
- Maintain an explicit distinction between proposed work and tested outcomes.
