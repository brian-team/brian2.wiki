The basic Morphology class is a branch with n compartments. It also has a list and dictionary of children, which are branches. Each compartment has coordinates (x, y, z), diameter, length, area and distance.
The implied geometry used to calculate axial resistances is the following:
* Diameter is the diameter in the middle of the compartment.
* Truncated cones between the middle of successive compartments.
* Half-cylinders at boundaries.
This provides n+1 values for resistances. Capacitances and other surfacic quantities are directly calculated from `area`.
