# Hardware: Top Arm V2.1

The Top Arm is the 3D-printed housing of the GymBeam unit. This page lists its CAD files and dimension drawings, and gives the key measurements so you don't have to open CAD to check a size.

All files live in the main repo under [`hardware/top-arm/`](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/tree/main/hardware/top-arm).

## Files

| File | What it is |
|---|---|
| [`cad/gymbeam-top-arm-v2.1.step`](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/cad/gymbeam-top-arm-v2.1.step) | **Source model.** Exact solid geometry. Edit this one. |
| [`cad/gymbeam-top-arm-v2.1.stl`](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/cad/gymbeam-top-arm-v2.1.stl) | Triangle mesh for 3D printing. Regenerate it from the STEP after any change; don't edit it directly. |
| [`drawings/…-outside-dimensions.pdf`](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/drawings/gymbeam-top-arm-v2.1-outside-dimensions.pdf) | Top, front, side and 3D views with overall sizes, plus a table of all 32 holes and round features (page 2). |
| [`drawings/…-inside-dimensions.pdf`](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/drawings/gymbeam-top-arm-v2.1-inside-dimensions.pdf) | Six section cuts (A-A to F-F) showing inside openings, pockets, cavity sizes and wall thicknesses. |
| `drawings/*.png` | Image versions of the drawing sheets, for quick viewing on a phone. |
| `drawings/*.txt` | Every measured value as plain text. |
| `scripts/*.py` | FreeCAD scripts that generate the drawings from the STEP (see [Software used](#software-used-freecad)). |

## Model overview

The model has **two separate solids** with about **0.5 mm clearance** between them:

- **Part A** (blue in the drawings): the top plate with windows, and a side wall carrying the pivot boss.
- **Part B** (orange): a thin-walled shell that forms the lower body.

All positions are in mm, measured from the model's minimum corner (0, 0, 0).

![Outside dimensions](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/drawings/gymbeam-top-arm-v2.1-outside-dimensions.png?raw=true)

## Outside dimensions (mm)

| | X (width) | Y (length) | Z (height) | Volume |
|---|---|---|---|---|
| Whole model | 56.54 | 73.50 | 56.47 | 38.0 cm³ |
| Part A | 56.54 | 73.40 | 56.07 | 22.3 cm³ |
| Part B | 35.33 | 73.38 | 46.52 | 15.6 cm³ |

At 100% infill in PLA, the whole model weighs about 47 g.

## Inside dimensions (mm)

![Inside dimensions, sheet 1](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/drawings/gymbeam-top-arm-v2.1-inside-dimensions-sheet-1.png?raw=true)

| Feature | Size |
|---|---|
| Inside of body, width (X) | **38.70** |
| Inside of body, length (Y) | **68.37** at mid-height, 67.48 lower down |
| Inside height, top plate underside to floor | **43.20** at centre, **47.82** near the side |
| Large top window (through the top surface) | **24.00 × 16.00** |
| Small top window | **15.00 × 12.96** |
| Pocket under the large window | **35.75 × 27.11** |
| Pocket under the small window | **35.75 × 37.01** |
| Clear width just under the top plate | **33.25** |

![Inside dimensions, sheet 2](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/blob/main/hardware/top-arm/drawings/gymbeam-top-arm-v2.1-inside-dimensions-sheet-2.png?raw=true)

### Wall thicknesses

| Wall | Thickness |
|---|---|
| Part B shell | 2.30–2.36 |
| Part A side wall | 2.00 |
| Rim around the pockets | 2.36 |
| Top plate beside the large window | 5.11 |
| Top plate beside the small window | 9.61 |

## Holes and fixings (mm)

| Feature | Size | Notes |
|---|---|---|
| Pivot bore (H19) | ⌀5.00 | Through a ⌀9.80 boss on the side wall, with 4.86 of material around it. Stepped flange of ⌀31 / ⌀42.2 / ⌀46.2. |
| Screw holes (H1–H10) | ⌀1.70 | Pilot size for M2 screws. H1, H2, H4 and H5 go down through the top. H3, H9 and H10 are angled. |
| Top hole (H17) | ⌀4.00 | Sits in a ⌀6.16 counterbore (H20). |
| Part B holes (H11, H12) | ⌀2.40, ⌀2.50 | |

Page 2 of the outside-dimensions PDF has the full table, with every feature's position, axis and depth.

## Software used: FreeCAD

The model was designed in SOLIDWORKS. For viewing, measuring and editing we use **[FreeCAD](https://www.freecad.org/)**, a free, open-source 3D CAD program that opens STEP files directly. On the development PC, FreeCAD 1.1.4 was installed from the official Windows installer on FreeCAD's GitHub releases page. It was a per-user install, which needs no admin rights, and goes to `%LOCALAPPDATA%\Programs\FreeCAD 1.1\`. It needs no extra configuration or add-ons; its bundled Python already includes everything the scripts use.

FreeCAD is used two ways. To look at the model, open the `.step` file in the normal FreeCAD window. To regenerate the drawings, run the scripts in `scripts/` with `freecadcmd.exe`, the command-line version of FreeCAD that is installed alongside it. The scripts read the STEP, measure it, and write the PDF, PNG and TXT files into `drawings/`.

## Regenerating the drawings

Run these from the repo root:

```powershell
$fc = "$env:LOCALAPPDATA\Programs\FreeCAD 1.1\bin\freecadcmd.exe"
& $fc -c "exec(open(r'hardware/top-arm/scripts/inspect_model.py', encoding='utf-8').read())"       # prints sizes and holes
& $fc -c "exec(open(r'hardware/top-arm/scripts/outside_dimensions.py', encoding='utf-8').read())"  # outside PDF/PNG/TXT (~2 min)
& $fc -c "exec(open(r'hardware/top-arm/scripts/inside_dimensions.py', encoding='utf-8').read())"   # section PDF/PNG/TXT
```

To produce a new version, copy the STEP to a new file name (for example `…-v2.2.step`) and update the file names at the top of each script.

## Notes and limits

- **Edit the STEP, not the STL.** The STL is only a mesh, so accurate edits aren't possible on it.
- **Drawing labels can be crowded.** The drawings are auto-generated. Where labels are close together, the `.txt` files and the feature table have the exact values.
- **Section cuts are single slices.** If you need a size somewhere that no section passes through, add another cut to the plan at the top of `inside_dimensions.py`.
- **21 tiny ⌀0.30 features are left out of the tables.** They look like decorative detail.
