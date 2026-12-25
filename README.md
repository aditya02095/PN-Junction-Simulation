1D PN Junction Semiconductor Device Simulation Using MATLAB
Overview

This project implements a one-dimensional (1D) silicon PN junction diode simulator using MATLAB. It numerically investigates the electrical and semiconductor properties of an abrupt PN junction under thermal equilibrium and externally applied forward bias.

The simulator solves the coupled semiconductor equations using finite-difference discretization and iterative numerical methods to calculate electrostatic potential, electric field, carrier concentrations, charge density, energy band diagrams, quasi-Fermi levels, and current density distributions.

The simulation is based on the drift-diffusion-Poisson model, incorporating field-dependent carrier mobility and an SRH-like recombination-generation model.

Features
One-dimensional abrupt PN junction simulation.
Asymmetric P-type and N-type doping concentrations.
Thermal equilibrium analysis using the nonlinear Poisson equation.
Calculation of built-in potential and depletion-region widths.
Electron and hole concentration distributions.
Electrostatic potential and electric field profiles.
Space-charge density calculation.
Forward-bias voltage sweep.
Self-consistent solution of Poisson and continuity equations.
Electric-field-dependent electron and hole mobility.
SRH-like recombination-generation model.
Scharfetter-Gummel-type discretization using the Bernoulli function.
Electron, hole, and total current density calculations.
Conduction band, valence band, and intrinsic energy level visualization.
Electron and hole quasi-Fermi level calculations.
Current-voltage (I-V) characteristics.
Export of simulation results in MATLAB .mat files.
Physical Model

The simulation is based on three fundamental semiconductor device equations.

1. Poisson Equation

The electrostatic potential is obtained by solving:

∇
2
𝜓
=
−
𝜌
𝜖
𝑠

where:

𝜓
 is the electrostatic potential.
𝜌
 is the space-charge density.
𝜖
𝑠
 is the semiconductor permittivity.

The charge density is:

𝜌
=
𝑞
(
𝑝
−
𝑛
+
𝑁
𝐷
−
𝑁
𝐴
)
2. Electron Continuity Equation
∂
𝑛
∂
𝑡
=
1
𝑞
∇
⋅
𝐽
𝑛
+
𝐺
−
𝑅
3. Hole Continuity Equation
∂
𝑝
∂
𝑡
=
−
1
𝑞
∇
⋅
𝐽
𝑝
+
𝐺
−
𝑅

The non-equilibrium simulation assumes steady-state operation.

4. Drift-Diffusion Current Equations

Electron current density:

𝐽
𝑛
=
𝑞
𝜇
𝑛
𝑛
𝐸
+
𝑞
𝐷
𝑛
𝑑
𝑛
𝑑
𝑥

Hole current density:

𝐽
𝑝
=
𝑞
𝜇
𝑝
𝑝
𝐸
−
𝑞
𝐷
𝑝
𝑑
𝑝
𝑑
𝑥

Total current density:

𝐽
=
𝐽
𝑛
+
𝐽
𝑝
5. SRH Recombination-Generation Model

An SRH-like recombination-generation expression is implemented:

𝑅
𝑆
𝑅
𝐻
=
𝑛
𝑝
−
𝑛
𝑖
2
𝜏
𝑝
0
(
𝑛
+
𝑛
𝑖
)
+
𝜏
𝑛
0
(
𝑝
+
𝑛
𝑖
)
6. Field-Dependent Mobility

Carrier mobility is modeled using a Caughey-Thomas-like expression:

𝜇
𝑛
(
𝐸
)
=
𝜇
𝑛
0
[
1
+
(
𝜇
𝑛
0
∣
𝐸
∣
𝑣
𝑠
𝑎
𝑡
,
𝑛
)
𝛽
𝑛
]
1
/
𝛽
𝑛

A similar expression is used for hole mobility.

Simulation Parameters

The default simulation parameters are:

Parameter	Value	Description
Temperature	300 K	Operating temperature
Acceptor concentration (
𝑁
𝐴
)	
10
16
 cm
−
3
	P-type doping
Donor concentration (
𝑁
𝐷
)	
10
17
 cm
−
3
	N-type doping
Intrinsic concentration (
𝑛
𝑖
)	
1.5
×
10
10
 cm
−
3
	Silicon intrinsic carrier concentration
Electron mobility (
𝜇
𝑛
0
)	1500 cm
2
/V·s	Low-field electron mobility
Hole mobility (
𝜇
𝑝
0
)	1000 cm
2
/V·s	Low-field hole mobility
Electron lifetime (
𝜏
𝑛
0
)	0.1 µs	Electron lifetime parameter
Hole lifetime (
𝜏
𝑝
0
)	0.1 µs	Hole lifetime parameter
Bandgap (
𝐸
𝑔
)	1.12 eV	Silicon bandgap
Maximum applied voltage	0.625 V	Forward-bias sweep limit
Voltage increment	
0.33
𝑉
𝑇
	Applied voltage step
Convergence tolerance	
10
−
5
	Potential convergence criterion
Numerical Methodology

The simulation consists of two major stages.

Stage 1: Thermal Equilibrium Simulation
Define physical constants and doping concentrations.
Calculate the built-in potential.
Calculate total and individual depletion-region widths.
Calculate Debye lengths.
Construct the spatial simulation domain.
Generate the normalized doping profile.
Initialize electrostatic potential and carrier concentrations.
Discretize the nonlinear Poisson equation using finite differences.
Solve the resulting tridiagonal system using the Thomas algorithm.
Iterate until the potential converges.
Calculate equilibrium electric field, charge density, and carrier concentrations.
Generate equilibrium plots.
Stage 2: Non-Equilibrium Simulation Under Applied Bias
Define the forward-bias voltage sweep.
Calculate the electric field.
Update field-dependent electron and hole mobilities.
Construct the electron continuity equation.
Construct the hole continuity equation.
Solve the continuity equations using the Thomas algorithm.
Update the Poisson equation using the calculated carrier concentrations.
Repeat the coupled solution until convergence.
Calculate electron and hole current densities.
Calculate total current density.
Extract the I-V characteristics.
Calculate energy bands and quasi-Fermi levels at the final bias point.
Numerical Techniques

The following numerical techniques are implemented:

Finite Difference Method (FDM): Spatial discretization of the governing semiconductor equations.
Newton-Type Linearization: Treatment of the nonlinear Poisson equation.
Thomas Algorithm: Efficient solution of tridiagonal linear systems.
Scharfetter-Gummel-Type Discretization: Numerical treatment of carrier transport using the Bernoulli function.
Self-Consistent Iteration: Coupled solution of Poisson and carrier continuity equations.
Field-Dependent Mobility: Modeling of carrier mobility reduction at high electric fields.
Simulation Results

The MATLAB script generates the following figures:

Figure	Description
Figure 1	Equilibrium electrostatic potential versus position
Figure 2	Equilibrium electric field versus position
Figure 3	Equilibrium electron and hole concentrations
Figure 4	Equilibrium space-charge density
Figure 5	Equilibrium conduction band diagram
Figure 6	Conduction band at the final applied bias
Figure 7	Electrostatic potential at the final applied bias
Figure 8	Electric field at the final applied bias
Figure 9	Electron and hole concentrations at the final applied bias
Figure 11	Electron, hole, and total current versus applied voltage
Figure 13	Total current density versus position
Figure 14	Energy band diagram and quasi-Fermi levels
Generated Data Files

The simulation automatically saves the following MATLAB .mat files:

File	Stored Variables	Description
input_params.mat	Na, Nd, Vbi, W, Wn, Wp, Ldn, Ldp, Ldi	Input and junction parameters
cond_band.mat	xx1, Ec	Conduction band profile
tot_charge.mat	xx1, ro	Equilibrium charge density
el_field.mat	xx1, el_field1, el_field2	Equilibrium electric field
np_data.mat	xx1, nf, pf	Equilibrium electron and hole concentrations
pot_1.mat	fi	Final electrostatic potential
Requirements
MATLAB (supporting local functions in scripts).
Standard MATLAB numerical computation and plotting functionality.

No additional MATLAB toolboxes are explicitly required by the provided implementation.

How to Run
Clone or download this repository.
Open MATLAB.
Navigate to the project directory.
Run the main MATLAB simulation script.
matlab
run('pn_junction_simulation.m')

Wait for the equilibrium and non-equilibrium numerical solutions to converge.
View the generated figures.
Access the saved .mat files for further analysis.
Applications

This simulator can be used for:

Understanding PN junction electrostatics.
Studying depletion-region formation and behavior.
Analyzing electron and hole transport.
Investigating electric-field-dependent mobility.
Studying forward-bias diode operation.
Visualizing semiconductor energy band diagrams.
Understanding quasi-Fermi-level separation.
Analyzing electron and hole contributions to diode current.
Studying the I-V characteristics of semiconductor diodes.
Learning numerical methods used in semiconductor device simulation.
Limitations
The simulator assumes a one-dimensional abrupt PN junction.
Uniform doping concentrations are assumed on both sides.
The non-equilibrium simulation assumes steady-state operation.
Simplified mobility and recombination models are used.
The energy band model assumes a fixed silicon bandgap and an approximate intrinsic energy reference.
Numerical accuracy depends on mesh resolution, initial conditions, and convergence behavior.
The implementation requires further validation of bias boundary conditions, current conservation, and numerical convergence before quantitative comparison with experimental measurements or commercial TCAD results.
Some saved quantities represent equilibrium results rather than final-bias results.
Future Improvements

Possible extensions to the project include:

Reverse-bias simulation.
Improved Newton-Raphson convergence and damping.
Improved voltage stepping and bias initialization.
Current conservation verification.
More comprehensive SRH recombination modeling.
Temperature-dependent mobility and bandgap.
Non-uniform doping profiles.
Adaptive mesh refinement near the depletion region.
Comparison with analytical PN junction equations.
Validation against Synopsys Sentaurus Device or experimental I-V data.
Project Information
Property	Description
Project	1D PN Junction Semiconductor Device Simulation
Programming Language	MATLAB
Device	Silicon PN Junction Diode
Simulation Type	1D Semiconductor Device Simulation
Physical Model	Drift-Diffusion-Poisson Model
Operating Conditions	Thermal Equilibrium and Forward Bias
License

Specify an appropriate open-source license before distributing or publishing this project.
