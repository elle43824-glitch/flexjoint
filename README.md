# FlexJoint Studio

Rigid + flexible joints that print **in place** on the [Snapmaker U1](https://www.snapmaker.com/) with Snapmaker Orca.

FlexJoint Studio is a small browser app: you choose a joint, move a few sliders, and download a `.3mf` project in which the rigid part is assigned to extruder 1 (PLA, PETG, …) and the flexible part to extruder 2 (TPU). Nothing is uploaded; everything runs locally in the page.

**Why a generator?** TPU does not bond to PLA or PETG, so a flexible part printed next to a rigid one peels off after a few flexes. The joints made here capture the TPU mechanically: dovetail keys inside pockets, ribs inside grooves. The app also checks the geometry (closed solids, no overlap between the two materials, fits the build volume) and the mechanics (bending strain, spring stiffness) before you print.

## The three joints

| Joint | What it is | Default size | TPU |
|---|---|---|---|
| **FlexHinge** | Two rigid plates joined by a TPU web with dovetail keys. Folds flat. | 56 × 40 × 3 mm | 0.21 cm³ |
| **FlexSpring** | A serpentine TPU strip between two plates: soft spring, damper or compliant foot. | 52 × 40 × 10 mm | 0.73 cm³ |
| **FlexGrip** | A rigid core with a TPU sleeve whose ribs fill grooves in the core. | 20.8 × 94.8 × 8 mm | 4.90 cm³ |

Every parameter has a check next to it. A check is green when the value is fine, yellow when the app had to change what you asked for, red when the part should not be printed as it is. The export is enabled only when no check is red.

## Use it

1. Open `index.html` in a browser (double-click works, no server needed), or use the [hosted page](https://elle43824-glitch.github.io/flexjoint/).
2. Pick the joint, adjust the sliders, choose the nozzle, the layer height and the two materials.
3. Click **Download the project for Orca (.3mf)**.
4. Open the file in Snapmaker Orca, check the preview, slice and print.

The project uses the U1 presets of the chosen nozzle and materials. The rigid part is on extruder 1 with 15 % infill by default, the TPU part on extruder 2 with 100 % infill (the grip sleeve defaults to 30 %), and the prime tower is on because both materials are visible.

### Printing notes

- Print flat, as exported: no supports, no brim needed.
- The TPU web of the hinge is only a few layers thick. Let the bed cool before the first flex and work the hinge back and forth 10–20 times to break it in.
- A TPU web of one or two layers tears along the layer lines; the app asks for at least three.
- The stiffness shown for the spring assumes TPU 95A (about 30 MPa). Treat it as a rough guide and test one piece before relying on it.
- The U1 presets start with a thicker first layer (0.25 mm for the 0.20 mm preset). The app puts the top of the TPU on a layer boundary, so the web of the default hinge is 0.85 mm = 4 layers, not 0.80 mm.

## What was verified

All of the following was done on a PC, with the real **Snapmaker Orca 2.4.2** in headless mode:

- `node tools/selftest.mjs`: 59 checks on the generators, plus 300 random parameter sets that all build as closed, non-overlapping solids.
- `node tools/e2e.mjs <orca-test-dir>`: each joint is exported and sliced by Orca. The rigid part is printed by T0, the TPU by T1, the TPU part is solid, and it ends at the height the generator predicts.
- A file exported from the page in a real browser (Chromium, `file://` and `http://`) was sliced by Orca with the same result.

| Joint | Layers | Tool changes | TPU up to | Orca time |
|---|---|---|---|---|
| FlexHinge | 15 | 4 | z = 0.85 mm (4 layers) | 13 min 26 s |
| FlexSpring | 50 | 40 | z = 8.05 mm (40 layers) | 39 min 16 s |
| FlexGrip | 40 | 41 | z = 8.05 mm (40 layers) | 59 min 38 s |

**Not verified:** the joints have not been printed on a physical U1 yet. The geometry and the slicing are checked, the mechanical behaviour (strain, stiffness, fatigue life) is calculated, not measured.

## How it works

- `js/joints.js`: the three generators. Each returns two closed solids (rigid, flexible), the numbers shown in the UI, and the checks.
- `js/export.js`: builds the Orca project (U1 machine, process and filament presets; two parts with per-part infill settings).
- `js/threeMF.js`, `js/zip.js`: the `.3mf` writer.
- `js/preview.js`: the isometric view (depth-buffer rasteriser on a 2D canvas) and the horizontal section.
- `js/app.js`, `index.html`, `css/style.css`: the page.
- `js/profiles.js`, `js/settings.js`: U1 presets and project settings, generated from the Orca profiles.
- `tools/`: `build.sh` (bundle to `app.bundle.js`), `selftest.mjs`, `e2e.mjs`.

The `.3mf` uses the Orca/Snapmaker conventions verified by slicing: one object with two parts, `extruder` per part, per-part `sparse_infill_density` / `sparse_infill_pattern` / `wall_loops`, a 12-value component transform, and the plate's `filament_map_mode` set to `Manual`.

## Development

```bash
bash tools/build.sh       # rebuild app.bundle.js after changing anything in js/
node tools/selftest.mjs   # generator tests (no browser, no slicer)
node tools/e2e.mjs /path/to/orca-test   # needs Snapmaker Orca 2.4.2 extracted at /tmp/orca
```

The page loads `app.bundle.js`, so `index.html` works from `file://` and from GitHub Pages. Only `index.html`, `css/`, `app.bundle.js` and the docs are needed to publish.

## Licence

- Application code: **MIT**, see [LICENSE](LICENSE).
- U1 preset data (`js/profiles.js`, `js/configkeys.js`, `js/defaults.js`) and `app.bundle.js`, which contains it: **AGPL-3.0**, see [LICENSE-AGPL-3.0](LICENSE-AGPL-3.0). The preset data is derived from Snapmaker Orca 2.4.2; [NOTICE.md](NOTICE.md) lists every file.

Not affiliated with Snapmaker or OrcaSlicer.
