# Casio W-96H NATO strap adapter, 20 mm (rev 2.1)

3D-printable adapter for fitting a 20 mm NATO strap to a Casio W-96H.
Unofficial project, not affiliated with Casio.

## Files
- `W96H_adapter_20mm_slot2.1.stl`: printable model (governs all geometry)
- `W96H_adapter_20mm_slot2.1.scad`: OpenSCAD file with print tuning
- `W96H_adapter_drawing_rev2.1.pdf`: dimensioned drawing

## Key dimensions (mm)
- Overall: 18.80 x 28.03 x 8.04
- Slot: 20.40 long, 1.90 wide, 20 deg tilt
- Screw holes: 2 x 2.30 through, 2.80 counterbore
- Between screw seats: 22.50

## Printing (suggested)
PETG, 0.2 mm layers, 4 walls, 40% infill or more, flat face (Z = 0) on the bed.
Suggested tolerance is +/-0.2 mm. Do a test print to check the fit.

## Print tuning (OpenSCAD)
- `scale_xy`: shrinkage compensation, e.g. 1.004
- `screw_hole_d`: 0 keeps the 2.3 mm holes; e.g. 2.5 opens up tight holes

Press F6 to render, then F7 to export the STL.

## Contributing
Open an issue with your printer, material and how the part fitted.

## License
CC BY 4.0, (c) 2026 Siddharth Kharat. See `LICENSE`.
