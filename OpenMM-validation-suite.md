# General guidelines for validation suite

Here are some general guidelines on what the integration tests (beyond existing unit tests) should cover:
* A wide range of system sizes (roughly 100 to 100,000 atoms).
* Proteins, DNA, RNA.
* Implicit and explicit solvent.
* A variety of force field types (point charges, Drude particles, AMOEBA).
* Various types of constraints and virtual sites.
* Various integrators and NVE, NVT, NPT ensembles.
* Both standard and custom forces.
* All platforms and precision models

# Model test systems

We have implemented a battery of test systems that span a variety of complexities:
https://github.com/choderalab/repex/blob/master/repex/testsystems.py

This includes:
* `HarmonicOscillator`: A 3D harmonic oscillator.
* `PowerOscillator`: A single particle confined to an x^d well.
* `Diatom`: A free diatomic molecule in a harmonic well, with or without bond constraint.
* `DiatomicFluid`: A periodic box of diatomic particles, with or without bond constraint.
* `DipolarFluid`: A diatomic fluid with charges to create dipolar particles.
* `ConstraintCoupledHarmonicOscillator`: A pair of particles in 3D harmonic oscillator wells, coupled by a constraint
* `HarmonicOscillatorArray`: A 1D array of noninteracting particles in 3D harmonic oscillator wells.
* `SodiumChlorideCrystal`: FCC crystal of sodium chloride
* `LennardJonesCluster`: A non-periodic rectilinear grid of Lennard-Jones particles in a harmonic restraining potential.
* `LennardJonesFluid`: periodic rectilinear grid of Lennard-Jones particles.
* `CustomLennardJonesFluidMixture`: A periodic rectilinear grid of Lennard-Jones particled, but implemented via CustomBondForce and NonbondedForce.
* `WCAFluid`: Weeks-Chandler-Andersen system
* `IdealGas`: An 'ideal gas' of noninteracting particles in a periodic box.
* `WaterBox`: A water box test system (multiple water models possible, with variants including discharged versions, flexible and constrained waters, etc.)
* `AlanineDipeptideVacuum`: Alanine dipeptide in vacuum.
* `AlanineDipeptideImplicit`: Alanine dipeptide in implicit solvent
* `AlanineDipeptideExplicit`: Alanine dipeptide in explicit solvent.
* `LysozymeImplicit`: T4 lysozyme L99A with p-xylene ligand in OBC GBSA
* `MethanolBox`: A periodic box of methanol
* `MolecularIdealGas`: Molecular ideal gas (methanol box).
* `CustomGBForceSystem`: A system of particles with a CustomGBForce.
* `AMOEBAIonBox`: A single Ca2 ion in a water box.
* Lots of alchemically-modified systems

# Original OpenMM system tests

These tests will be performed on a variety of entities from the RCSB (initially specified by `pdbid` and prepared using `pdbfixer`).  These systems are tested in explicit and implicit solvent.

The tests consist of:
* **Comparisons between platforms.** We compute the forces and energies of lots of different systems, and make sure all platforms produce consistent results.
* **Force/energy consistency.** We use a finite difference approximation to compute the force based on the energy, then make sure that matches the standard force computation.
* **Energy conservation.** We run constant energy simulations and monitor the energy drift.
* **Average temperature accuracy.** We run constant temperature simulations and make sure the average kinetic energy matches the expected value.

During tests 3 and 4, we also monitor constrained distances to make sure they remain satisfied.

# Comparison to other programs. 

The OpenMM `app` layer has a variety of readers so that systems from other programs can be specified.  Energies and forces are compared to these other programs:
* Amber
* Gromacs
* CHARMM
* Tinker (to be written)

