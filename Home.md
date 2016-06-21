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


#Geometry optimization
The geometry optimization for molecules in gas phase is divided into 4 steps. The procedure is explained using the acetic acid example.

###Step 1: Structure Generation
In order to run reaction path finding calculations, you first need to generate the input structure(s). To do this, you need a visualization software such as Avogadro. When using Avogadro (or any other type of visualization software):
1. Draw your structure using the drawing tools
2. Check that all atoms are the correct element
3. Check that all atoms are connected to the appropriate number of hydrogen atoms (or other atoms)
4. Check the bond order for all connections
5. Run a quick low level geometry optimization (see below)
6. Double check structure to make sure it looks like a good guess at the starting structure for your reaction of interest (e.g. sometimes hydrogen atoms won't be oriented correctly, or the conformation of a ring structure may change in an undesirable way)
7. Save your file in .xyz format

See images below for more details:






