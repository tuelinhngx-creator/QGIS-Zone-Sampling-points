# Zone sampling tool: QGIS + QField (updated 2026-12-08, v0.4)

**Decision:** QField is the field app (not Mergin Maps). Reasons: navigation and stake-out with precise view and audio ping, a plugin API for custom buttons, and it is free (cable sync through QFieldSync, or the QFieldCloud Community plan).

**Location:** `TLN_GIS_project/zone_sampling_tool/`
- `zone_sampling.zip`: QGIS plugin v0.4 (Processing provider "Zone sampling"), QGIS 3.34 to 4.x. The user runs QGIS 4.2.3 on Windows.
- `README.md`: settings and workflow
- `zones_to_gpkg.py`: converts zones.tif + stats.csv to an editable GPKG (GDAL only)
- Demos: O'Hagan South (`OHagan_South_*`) and Riversdale West (`riversdale_*`, `Riversdale_West_*.png`; `Riversdale_West_QGIS_view_v0.4.png` shows what QGIS displays)

**Standard workflow (all in QGIS, no WSL):**
1. Run *Generate sample sites by zone type* with **v23 types raster** = `runs/<field>/out_v23/types.tif`, reached in Windows QGIS as `\\wsl$\Ubuntu\home\linh\zones\...`. The plugin polygonizes it in-process with GDAL (type_id = raster value).
2. Add the field boundary (optional).
3. Leave **Zone groups** at its default, `1,2=1; 3,4=2; 5,6,7=3; 8,9=4; 10=M`: 5 sites per group if the field is at least 40 ac, otherwise 4.
4. Outputs:
   - *Sample sites*: circled group numbers. White with a black ring = planned, solid black = sampled, grey dashed = skipped. Site IDs 1-1 … M-5.
   - *Zones by group*: catalog colours, with the legend showing type → group.
5. Advanced parameters: headland 30 m, edge buffer 12 m, spacing 40 m, seed, and an override rule (e.g. `4=3`).

**Pitfalls seen:**
- Running on `zones_utm17n.shp` with field `zone` uses the raw v23 IDs (301, 201 …), not functional types: one site per raw zone, no groups. Use `types.tif` or a type_id layer instead.
- An empty Zone groups box turns grouping off. Since v0.4 it is pre-filled.
- `clean_types.py` is still available but no longer needed. Without `--protect`, it can merge away small types.

**Tool 2**, *Set up QField sampling layer*: builds the form (auto sampled_at, sampler, gps_acc_m, move_dist_m) and writes the `<project>.qml` QField project plugin. QField buttons: Next site, Nearest planned, Sampled, Move here + sampled, Skip, Back to planned, auto-advance.

**Status:**
- Riversdale West, v0.4 run from the raster with default settings: 25 sites, 5 per group. Group 4 (DC-P, 0.21 ac) sites are about 10 m apart, inside the headland. The Riversdale type raster was traced from the PNG.
- QField plugin: written against the QField 4.4 API and syntax-checked. Not yet tested on a device.

**Possible next step:** fold tool 1 into the server packager.
