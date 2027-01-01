# Repository agent instructions

## Software engineering standard

Apply the common [Embedded and Robotic Software Engineering Standard (ERSES) v1.0](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/engineering_software_standard.md) to all new and materially changed software in this repository.

Existing code is grandfathered. Refactor it only when that code is edited, or when extracting/moving it into an external file or reusable module materially improves reuse, testing, or maintainability. Do not perform wholesale legacy refactoring solely for compliance. Keep unrelated legacy code unchanged and preserve behaviour unless a change is explicitly required and tested.

Apply software rules to source code, build scripts, test code, and automation where relevant. Do not apply software-specific rules mechanically to hardware design files, generated artefacts, or documentation. Project-specific safety and interface requirements may strengthen the baseline but must not silently weaken it. Record justified deviations.

## PCB layout and release standard

Apply the repository's [PCB layout and release standard](PCB_LAYOUT_STANDARD.md) when creating or materially changing PCB layouts. Numeric constraints must be selected for the specific design, components, environment, and current fabricator process; do not turn supplier capability minima or generic calculator outputs into universal design rules. Record justified deviations and project-specific decisions with the design.

## Schematic drawing guidelines

Use these conventions when creating or materially editing KiCad schematics. Treat them as readability guidelines and make a justified exception when following them would make a circuit harder to understand.

- Organize circuitry into clearly named functional blocks. Group related components, leave visual space between blocks, and make each block's inputs and outputs clear.
- For complex designs, use a block diagram to show functional relationships and power or data flow. Structure hierarchical sheets to reflect those blocks, with clear interfaces between sheets.
- Keep the schematic on the default grid. Align related components, wires, labels, and power symbols; leave enough space that reference designators, values, and notes remain readable.
- Use a consistent visual style for symbols, labels, reference designators, and component values. Review custom and imported symbols for style, pin names and numbers, and pin placement that supports a readable circuit drawing.
- Show signal flow clearly where practical: inputs to the left, outputs to the right, positive power symbols up, and ground symbols down. Draw wires explicitly between pins rather than relying on coincident attachment points.
- Avoid awkward wire crossings and four-way junctions. Keep short connections long enough to see clearly, and use labels when wires between blocks would add clutter.
- Choose label scope deliberately: local labels for connections within a sheet, hierarchical labels for sheet interfaces, and global labels only for signals that intentionally connect across the design.
- Add notes for design intent that is not obvious from the circuit. Useful details include connector pinouts, signal descriptions, device addresses, configuration choices, key calculations, test instructions, and hardware revision changes.

## Microcontroller programming interfaces

- Provide accessible programming and debugging connections on the board where practical. Label the required signals and document the connector pinout and voltage levels.
- Document the mapping between package pin numbers, MCU port names, and firmware pin identifiers when those naming schemes differ.
- Record programmer or bootloader requirements, selected configuration options, and any pin functions that change between programming and normal operation.
- Check the current MCU datasheet and maintained toolchain documentation before recording device-specific programming instructions. Do not treat third-party tutorial versions, URLs, or example wiring values as authoritative design requirements.

## Hardware-in-the-loop testing

- Where firmware behavior depends on real electrical inputs or outputs, consider hardware-in-the-loop (HIL) tests that drive the device under test and observe its pins or interfaces.
- Define each test as an input sequence and the expected observable response, including the expected inactive state after inputs are released.
- Make failures explicit and diagnosable: report the test case, observed value, and expected value, and provide a clear overall pass/fail result.
- Keep test fixtures and test control separate from the device under test when practical, so the fixture can stimulate and measure the target without relying on the target to judge itself.
- Prefer repeatable tests with bounded waits and documented wiring, voltage levels, and setup requirements.

## C++ preprocessor and platform-specific code

- Use preprocessor macros sparingly. Prefer typed constants, `constexpr`, or functions when they provide the same result, since macros perform text substitution without normal type checking or scope rules.
- Reserve conditional compilation for build-time options and genuine platform or device differences. Keep each branch understandable, and verify supported configurations because code that compiles for one board or core may not compile or behave the same on another.
- Use compiler-provided macros for build or source-location diagnostics when they make logs more useful. Make debug logging configurable so release builds can omit unnecessary output and its associated resource cost.
- Treat Arduino and MCU-core extensions such as `F()` and `PROGMEM` as target-specific. Confirm their behavior and memory benefit for the selected board and core before relying on them.

## Wired communication interfaces

- Document the layers and settings used by each interface: electrical transceiver or bus, logic-level compatibility, protocol, framing, addressing, and timing. Do not use a physical-layer name such as RS-485 as if it specified a higher-level protocol such as Modbus.
- For half-duplex differential buses, document transmit/receive direction control and turnaround timing. Design termination, biasing, topology, and node loading for the actual bus layout and transceiver limits; do not copy resistor values from a tutorial without checking the device datasheet and network requirements.
- For shared buses, document device discovery and addressing, and validate received data with the protocol's available integrity checks (such as CRC). Handle missing devices, timeouts, and invalid data explicitly.
- For 1-Wire designs, document bus pull-up and power arrangements, device ROM identifiers, and any conversion or strong-pull-up timing requirements. Verify these against the device datasheet, especially when using parasite power or longer cables.
- Include a connector pinout and practical test points or access for bringing up the interface. Keep pin maps and test instructions consistent with the schematic and firmware.
