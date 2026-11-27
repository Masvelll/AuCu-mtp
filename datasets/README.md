# DFT reference configurations

The two MLIP CFG files preserve the configuration order and reference labels used for the manuscript’s energy and force comparison. Atom type 0 is Cu and type 1 is Au. Cell vectors and Cartesian positions are in Å, total cell energies are in eV (VASP electronic free energy, TOTEN), and Cartesian forces are in eV/Å.

| File | Configurations | Atom counts across configurations | Reference labels |
| --- | ---: | --- | --- |
| [train.cfg](train.cfg) | 609 | 21,334 Cu and 15,236 Au | Energy, forces and six `PlusStress` components |
| [test.cfg](test.cfg) | 77 | 5,544 Cu and 754 Au | Energy and forces for Cu₇₂Auₙ slabs with n = 4, 7, 9 or 11 |
| [test_stress_labels.json](test_stress_labels.json) | 77 | Same slabs as test.cfg | Six DFT stress components and the full cell volume for each slab |

To match test stresses to a structure, use the CFG’s `Feature candidate` value and the JSON record’s `candidate` string, preserving leading zeros (for example, `"000"`). The JSON records give the component order as xx, yy, zz, yz, xz, xy. The training CFG uses the same order. `PlusStress` and `plus_stress_eV` are extensive quantities in eV. To obtain GPa in the stored sign convention, multiply by 160.2176634 and divide by the full cell volume in Å³, including slab vacuum. The JSON also gives `stress_kbar` in kbar.

The CFGs are byte-for-byte copies of the evaluation inputs archived as `train_vasp.cfg` and `corrected_reference.cfg`. The separate test stress file contains the DFT labels used for the supplementary stress comparison.
