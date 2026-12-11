# Steellet — recovered 2022 CAD geometry

**Status: archive / engineering review; not released for manufacture.**

Recovered from the project Drive's original AutoCAD 2007-era DWG, modified 2022-03-02. Opened on Omega using Arjhang CAD / CADCraft CLI v0.21.0. The original DWG is retained unchanged in Drive. CADCraft reported 84 model entities, zero skipped entities and no read notes; this does not independently prove full DWG/DXF round-trip fidelity.

## Deliverables
- `ring-profiles-2022.dxf`: CADCraft export, model geometry in millimetres (INSUNITS=4).
- `ring-profiles-2022.svg`: vector plot of the same drawing.
- `ring-profiles-2022.png`: rendered plot.

## Dimensions recovered from the geometry
- Left profile: central bore Ø7 mm; 16 holes Ø2 mm equally spaced on Ø15 mm pitch circle.
- Right profile: central bore Ø7 mm; outer arcs R10/R9 mm.
- The profiles represent an early design, not the splined-bore rings in the later prototype photographs. Do not combine the geometries as if they were one revision.

## Release gates
Ring thickness, material grade, tolerances, spline profile and fits, shell and shaft dimensions, thread specification, end cap geometry, stack height, assembly method, zero index and bit orientation are not established by this drawing. The left outer polyline is not marked closed and must be checked before CAM. Confirm actual target version and compare DXF geometry to the source DWG before any manufacturing release.

Source DWG SHA-256: 6564d3e6df1b11851631d37c5e9b844eb854a00912a0e8309dc70ef4b05fc2e3
