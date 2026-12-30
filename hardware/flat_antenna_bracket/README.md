# Flat antenna bracket

One flat printed plate with 13 connector holes, one every **20 mm**, engraved 0 to 240.
It takes SMA (or RP-SMA) female bulkhead connectors, which share the same 1/4"-36 thread.

| | |
|---|---|
| Plate | 262 × 56 × 7 mm |
| Connector holes | 6.6 mm, through 3 mm of plastic |
| Recess around each hole | 15 mm wide, 4 mm deep, for the nut and an 8 mm socket |
| Mounting holes | 8 × M4 countersunk, at x = ±15 and ±55 mm, y = ±21 mm from the plate's centre |

## Files

| File | Use |
|---|---|
| `flat_antenna_bracket.3mf` | open in the slicer, includes print settings |
| `flat_antenna_bracket.stl` | any slicer, no settings |
| `flat_antenna_bracket.step` | editing in CAD |

## Printing

PETG, 4 walls, 40 % infill, numbers facing up, no supports. About 72 g.
The 3MF is laid out for a 256 × 256 mm bed. On a 220 × 220 mm bed, turn the part 45° and skip the brim.
Test one hole with a real connector before printing the whole plate.

## Connectors

- SMA female bulkhead with a **maximum panel thickness of 3 mm or more** (4 mm or more is better).
- The B210's own ports are standard SMA female, so the cable end there is SMA male.

## Spacing

- 2.4 GHz: holes 60 mm apart (about λ/2).
- 5.8 GHz: holes 20 mm apart (under λ/2, about 26 mm).
- Calibrate with all the antennas fitted, since close antennas affect each other.

## Not compatible with the pod yet

The 8 × M4 holes fit a separate tripod mount that is not in this repository.
They do **not** line up with the 4 × M3 pillars of `hardware/df_unit/pod_base`.
