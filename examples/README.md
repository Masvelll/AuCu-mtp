# Single-point energy and forces for Cu₇₂Au₁₁

These examples evaluate candidate 000 from the manuscript’s held-out test set with the fitted Au–Cu potential. Both use the same periodic slab at fixed coordinates. The CFG and LAMMPS inputs contain only the geometry and atom types.

| Input | Cu type | Au type |
| --- | --- | --- |
| MLIP `slab.cfg` | 0 | 1 |
| LAMMPS `slab.data` | 1 | 2 |

Run the commands below from `examples/` using the included [production model](../potential/fitted.mtp).

## MLIP

Use an MLIP executable that lists `calculate_efs` under `mlp list`. The study used an MPI build.

```sh
mpirun -np 1 mlp calculate_efs ../potential/fitted.mtp slab.cfg --output_filename=predicted.cfg
```

The tested MPI build writes `predicted.cfg_0`. Compare its `Energy` and its `fx fy fz` columns to [the archived MTP prediction](expected.cfg).

## LAMMPS

Use LAMMPS built with the MLIP interface that accepts `pair_style mlip mlip.ini`. This example was tested with LAMMPS 29 Aug 2024, Update 2.

```sh
mpirun -np 1 lmp -in in.single_point
```

Read the total potential energy from `PotEng` at step 0. The file `forces.dump` gives the forces in atom-ID order.

## Expected result

Both calculations give a total potential energy of **−284.208326986199 eV** for the 83-atom cell. For atom 83 (Au), the expected force is **(0.219524, −1.091895, 0.366693) eV/Å**. The archived CFG gives all 83 force vectors to six decimal places. When comparing results, allow 0.000001 eV for the total energy and 0.000001 eV/Å for each force component.
