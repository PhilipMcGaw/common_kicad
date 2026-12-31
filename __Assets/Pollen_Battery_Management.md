# Pollen Robotics battery management KiCad assets

These project-local assets support the battery management material used in this project.

Source: [pollen-robotics/lib_KiCAD](https://github.com/pollen-robotics/lib_KiCAD), revision `c2738d5519ed4e0a4f6c5f0f8952efd11d1316fe`.

Included files:

- `Symbols/Library_Pollen.kicad_sym`: the `BSZ034N04LS` and `HY2120` symbols used by the charger schematic.
- `Footprints/Lib_Pollen.pretty`: the Pollen footprints used by the schematic and board, including BSZ034N04LS, Molex PicoBlade, and Qwiic logo.
- `Footprints/LCSC_parts_lib.pretty/IND-SMD_L7.2-W6.6_GPSR0730.kicad_mod`: the battery inductor footprint used by the schematic and board.
- `3D Shapes/Pollen Robotics/Molex_530470210.stp`: the Molex connector model.

The Molex footprint model path is relative to this project. The Pollen BSZ034N04LS footprint refers to a 3D model named `BSZ034N04LS.STEP` that was not present in the source KiCad library, so no model is included for that footprint.

Standard device symbols and footprints remain provided by KiCad 10 libraries.
