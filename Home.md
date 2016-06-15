# Welcome to the molecular GSM wiki!

1. Overview
1. Installation
1. Geometry optimization
1. Running a growing string calculation
1. See also
1. References
1. External links

# Overview
This package provides the source code for installation of molecular GSM.

# Installation
To compile the source code, run the Makefile by typing
```bash
make
```
in your terminal. Set the environmental variables as follows:
```bash
# -------- Define environmental variable C_COMPILER -----------
FC = icpc -std=c++11 -openmp -I$(MKLROOT)/include
```

Example python code:
```python
#lattice and initial atom setup for unit cell
slab = fcc111('Pt', size=(3,3,3), vacuum=10)
add_adsorbate(slab, 'Au', 2.5, 'fcc')
```
