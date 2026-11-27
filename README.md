# Au–Cu Moment Tensor Potential

This repository contains the fitted Au–Cu Moment Tensor Potential (MTP) used in the molecular dynamics simulations and the DFT reference configurations used in the manuscript’s model evaluation.

- [Production potential](potential/fitted.mtp) — MLIP model with two species (0 = Cu, 1 = Au), a Chebyshev radial basis and a 5 Å cutoff.
- [Reference datasets](datasets/README.md) — 609 training configurations and 77 held-out Cu₇₂Auₙ slabs, with DFT energies, forces and stress labels.
- [Worked examples](examples/README.md) — evaluate one held-out slab with MLIP or LAMMPS and compare the result with the archived MTP energy and forces.
