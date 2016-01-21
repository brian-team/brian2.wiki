The basic Morphology class is a branch with n compartments. It also has a list and dictionary of children, which are branches. Each compartment has coordinates (`x`, `y`, `z`), `diameter`, `length`, `area` and `distance`.
The implied geometry used to calculate axial resistances is the following:
* `diameter` is the diameter in the middle of the compartment.
* Truncated cones between the middle of successive compartments.
* Half-cylinders at boundaries.
This provides n+1 values for resistances, which are calculated from `diameter` and `length`. Capacitances and other surfacic quantities are directly calculated from `area`. Coordinates are not used for the simulation, i.e., they are electrically neutral.

Therefore this is slightly different from Neuron, which considers that a branch is a sequence of truncated cones delimiting junctions between compartments. It might be different from the standard interpretation of the SWC format.
