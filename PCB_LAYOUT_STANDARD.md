# PCB layout and release standard

## Purpose and scope

This standard applies to new PCB designs and materially changed PCB layouts in repositories that adopt the common KiCad engineering conventions. It defines reusable engineering practices and review requirements; it does not prescribe one stack-up, track width, clearance, capacitor value, or placement pattern for every board.

Project requirements, component data sheets, the selected PCB manufacturer's current process documentation, and applicable safety or regulatory requirements take precedence where they impose stricter constraints. Record project-specific decisions and justified deviations with the design.

## Design rules

1. **Establish constraints before placement.** Identify electrical, thermal, mechanical, environmental, test, assembly, EMC, signal-integrity, and fabrication constraints before routing. Record critical limits, assumptions, and their sources.

2. **Place by function and current path.** Arrange components to support short, controlled current loops, clear signal paths, thermal management, assembly, and test access. Place power devices in relation to the power entry, loads, copper area, cooling, and return path; do not apply a blanket rule that high-current ICs must always be central. Keep noisy or high-current paths away from sensitive circuits where the circuit and return paths support that separation. Do not require a blanket analogue/digital split.

3. **Define stack-up and reference planes deliberately.** Agree the stack-up with the fabricator and choose it for the board's signal-integrity, power-distribution, thermal, EMC, and manufacturing needs. Preserve continuous reference planes under routed signals where practical. Do not route a fast signal across a reference-plane split without a reviewed return-current solution. For fast edges or high-frequency content (including designs operating above roughly 400 MHz), explicitly review plane continuity, return-path transitions, via geometry, and layer changes; frequency alone is not a substitute for edge-rate and field analysis.

4. **Design the power-distribution network (PDN).** Establish allowable DC drop, transient droop, ripple, noise, and current limits from the loads and regulator specifications. Assess the impedance of the complete supply/return path where transient performance warrants it. Keep high-di/dt loops compact and provide a low-inductance return. Pair power and return vias near a load or layer transition where this shortens the loop and supports the intended current path.

5. **Place and select decoupling capacitors for the actual circuit.** Place local high-frequency decoupling close to the relevant IC power and ground pins, with a short, low-inductance connection; same-side placement is preferred where practical, but package, pinout, stack-up, and via arrangement determine the best implementation. Select values, packages, and quantities from regulator stability requirements, IC guidance, PDN impedance, mounting inductance, and measured or simulated needs. Do not mix capacitor values reflexively or assume that more values automatically improve broadband decoupling.

6. **Size copper and vias for the real load.** Determine conductor and via dimensions from current, copper thickness, internal or external layer, temperature-rise limits, ambient conditions, length, geometry, and relevant component or fabrication limits. Check the limiting element in the complete path, including vias, pads, connectors, and terminals. Treat calculator outputs as estimates whose assumptions must be checked, not as validated ratings.

7. **Choose thermal details intentionally.** Distinguish copper thermal reliefs from thermal vias. Choose solid or relieved connections, copper spreading, via arrays, and heat sinks according to solderability, current, and heat-flow requirements. Verify that the copper and thermal path can dissipate the expected losses under the actual enclosure and ambient conditions.

8. **Encode fabrication constraints in KiCad.** Configure clearances, track widths, via and drill limits, board-edge constraints, copper features, and net classes from the selected process and project requirements. Record the source and revision/date of supplier values. Generic defaults and advertised capability minima are not automatically suitable production design rules; use appropriate manufacturing margin and confirm unusual features with the fabricator.

9. **Preserve mechanical and test access.** Define the board outline, keep-outs, mounting points, connector access, component height, enclosure clearances, and assembly constraints early. Place accessible test points and programming/debug connections where the test plan needs them. Check probe, fixture, cable, and tool access after considering the assembled enclosure.

10. **Run and review design-rule checks.** Run KiCad DRC after material layout changes and before release. Resolve violations or document a reviewed exception with its rationale. Check that the correct board setup, constraints, and net classes are active. A passing DRC demonstrates only compliance with the rules encoded in that check; it does not prove functional, thermal, EMC, signal-integrity, or regulatory compliance.

11. **Review the complete layout.** Inspect current loops, return paths, plane transitions, PDN, sensitive nodes, coupling paths, thermal paths, creepage/clearance where applicable, manufacturability, and assembly. Automated checks do not replace engineering review. Perform additional analysis or measurement where risk and requirements justify it.

12. **Keep release evidence with the project.** Retain the source KiCad files, applicable rule settings, agreed stack-up, fabrication notes, and review or test outputs needed to explain the released design. Distinguish design intent, DRC results, simulation, bench verification, EMC testing, and production evidence.

## Design principle

**Make layout constraints explicit and checkable, while keeping numeric limits specific to the board, components, environment, and manufacturing process.**

## Supporting references

Maintain supplier capability figures and calculator notes as dated research, not as universal design rules. In particular, see the Labbook research record for [PCB track dimensions and manufacturer capabilities](https://github.com/PhilipMcGaw/labbook/blob/main/pages/sites/projects/kicad/pcb_track_dimensions.txt). Confirm current values with the selected fabricator before each design release.
