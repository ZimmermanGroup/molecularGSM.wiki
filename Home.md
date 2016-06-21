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

[[images/avogadro-tools.png]]

**Avogadro Tools**

**Optimize Structures Before Saving**

**Double check structures before saving**

_Poor_ starting structure guess

_Good_ starting structure guess

Both structures above are optimized; the bottom one is lower in energy though.

**Save Structure in .xyz format**

The .xyz file you save holds the Cartesian coordinates that define the structure you generated. These coordinates will be used for DFT geometry optimizations using QChem.

###Step 2: Setting Up Your Input Files
In order to run an optimization you need the following files:
1. An input file that contains the Cartesian coordinates of the input structure (generated above)
2. q001.template.inp
3. submitall.qsh
4. getOptEnergy
5. makeXYZ

Sample files can be found @@@@

3. Knowledge of the appropriate levels of theory to run your calculation at:

Density functional (ex. B3LYP)
Exchange Functional
Correlation Functional
Basis set (ex. 6-31+G*)
Restricted or Unrestricted DFT
Effective Core Potential (ECP) for heavy atoms
The charge of your structure
The spin multiplicity of your structure
Once you have the above files, and details about your calculations you can generate your input file.
The file q001.template.inp is a template file for optimization calculations.
Blank input file with explanations in red
* Exclamation point (!) indicates that the line is commented out. QChem will not read the line.
$rem	
JOBTYPE	Tells QChem which type of job is being ran
EXCHANGE	Defines the density functional being used
! CORRELATION	Specifies the use of an optional correlation functional
! UNRESTRICTED	Defines if calculation uses restricted or unrestricted DFT
SCF_ALGORITHM	Specifies the SCF algorithm used in QChem
SCF_MAX_CYCLES	max # SCF cycles before convergence failure
BASIS	Indicates the basis set being used
ECP	Effective Core Potential being used on heavy atoms
WAVEFUNCTION_ANALYSIS	
GEOM_OPT_MAX_CYCLES	max # geom opts before the optimization fails
scf_convergence	convergence threshold for SCF cycles	
SYM_IGNORE	Indicates if symmetry is ignored	
SYMMETRY	Indicates if symmetry is turned on	
molden_format	Prints xyz coordinates in molden format in the output file
$end	
$molecule	
0 1	Charge | Multiplicity
Cartesian coordinates of structure
$end	
To generate your input file copy this file to a new one with the designated name of your choice.
Example: cp q001.template.inp q002.methane.inp
Then edit your new file and fill in the appropriate levels of theory etc. for your calculation.

#Example
Acetic Acid geometry optimization run using the following levels of theory
B3LYP density functional, restricted DFT, LANL2DZ basis set, neutral molecule, spin multiplicity of 1

$rem
JOBTYPE OPT
EXCHANGE B3LYP
! CORRELATION PBE
! UNRESTRICTED TRUE
SCF_ALGORITHM diis
SCF_MAX_CYCLES 150
BASIS LANL2DZ
ECP LANL2DZ
WAVEFUNCTION_ANALYSIS FALSE 
GEOM_OPT_MAX_CYCLES 300 
scf_convergence 6 
SYM_IGNORE TRUE 
SYMMETRY FALSE
molden_format true 
$end

$molecule
0   1
O    -1.93776     -0.72249     0.00000
C    -0.83158     -0.21089    -0.00000
O     0.28198     -0.96655    -0.00000
C    -0.52791      1.25073    -0.00000
H    -1.46497      1.81470    -0.00000
H     0.03663      1.51185    -0.89846
H     0.03663      1.51185     0.89846
H    -0.05498    -1.88701     0.00000
$end
