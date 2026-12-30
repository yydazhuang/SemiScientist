# SemiScientist

**AI for Science across the semiconductor research stack.**

SemiScientist is a research initiative exploring how AI agents, physical models, simulation, and experimental evidence can work together to advance semiconductor science and engineering. The goal is to make scientific workflows reproducible, physically grounded, and explicit about uncertainty, rather than simply producing plausible answers.

**Status:** Early research proposal and roadmap. No production platform, fabricated device, measured-data calibration, or complete benchmark implementation is claimed yet.

## Research directions

| Layer | Intended capability |
| --- | --- |
| Materials | Literature-grounded material discovery and parameter provenance |
| Devices | Physics-aware modeling, inverse problems, and TCAD integration |
| Experiments | Identifiability analysis, uncertainty quantification, and informative measurement selection |
| Circuits and systems | Device-to-circuit model translation, design-space exploration, and AI-assisted EDA |
| Scientific agents | Reproducible tool execution, evidence tracking, and independent verification |

## First module: Monolayer MoS₂ FET benchmark

The first concrete research question is whether an agent can distinguish dielectric-induced background charge, contact effects, gate electrostatics, and channel transport in controlled transistor geometries. A change in apparent threshold voltage or two-terminal current alone is not sufficient evidence of improved intrinsic mobility.

The proposal compares four device stages:

1. Planar SiO₂/Si back-gated devices.
2. Supported devices using Al₂O₃, HfO₂, or another specified high-k insulator.
3. Suspended channels with an insulated local top gate and supported contacts.
4. Released channels with a true gate-all-around (GAA) topology.

The initial benchmark is designed for synthetic, low-field, CPU-reproducible tasks. It prioritizes parameter identifiability, held-out predictions, uncertainty, and experimental planning before any claims about real-device performance.

- [Research proposal and benchmark scope](docs/mos2-fet-benchmark.md)
- [Initial 90-day development roadmap](ROADMAP.md)
- [Original public AI4S-Benchmark proposal #143](https://github.com/AI4S-Bench/ai4s-benchmark/discussions/143) (submitted; not a final acceptance or completed benchmark)

## Scientific principles

- Separate measured observations, fitted quantities, literature priors, and assumed parameters.
- Validate units, bias ranges, device geometry, and model applicability before interpreting results.
- Treat inverse problems as non-identifiable when the observations do not constrain a unique answer.
- Compare agents with transparent classical numerical baselines and independent checks.
- Keep synthetic evidence distinct from experimental validation, simulation calibration, and fabrication.

## Collaboration

Scientific discussion, feedback, and potential collaboration are welcome through GitHub Issues.

This repository currently contains research documentation. Code, datasets, reproducible environments, and an appropriate reuse license will be considered as the implementation is developed.
