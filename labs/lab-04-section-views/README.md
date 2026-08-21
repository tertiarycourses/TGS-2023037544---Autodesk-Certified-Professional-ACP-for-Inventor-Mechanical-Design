# Lab 4 - Modify Tools & Section Views

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 03 | Part Lists |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Cylinder-Part.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Review and edit a part with the modify toolset, then produce a standard section view (LO2 · A3 A4).

## Scenario

Open the cylinder part drawing, tidy the geometry with trim/fillet/chamfer, then draw a section line with AMSECTIONLINE and hatch the cut faces to produce a standards-compliant section view.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Cylinder-Part.dwg` | Primary section-view starter |
| `Cylinder-Part-Hatched.dwg` | Comparison drawing for hatch and section review |
| `Power-Commands.dwg` | Extension for Power Copy, Edit and Erase |
| `Weld-Flange.dwg` | Extension for fillet, chamfer and fabrication annotation |
| `Shaft-Spring-Assembly.dwg` | Advanced mechanical part-generator challenge |
| `Sawblade.dwg` | Legacy modify-tools warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

Cylinder-Part.dwg with corrected geometry, a labelled A-A cutting plane and a hatched section view.

**Tools / commands:** AutoCAD Mechanical · TRIM · AMFILLET2D · CHAMFER · AMSECTIONLINE · HATCH

## Before you begin

1. Copy `Cylinder-Part.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open Cylinder-Part.dwg and inspect the part - identify the bore, shoulders and edges that the section must reveal.

   ```text
   Command: OPEN > Cylinder-Part.dwg
   ```

2. Trim the overshooting edges using quick-mode trim with a crossing fence.

   ```text
   Command: TRIM
   ```

3. Round the specified shoulder transitions with a 2 mm fillet.

   ```text
   Command: AMFILLET2D > radius 2
   ```

4. Bevel the bore edge with a 1 x 45 degrees chamfer.

   ```text
   Command: CHAMFER > distance 1 > angle 45
   ```

5. Draw a cutting-plane line A-A through the bore, with arrows and labels.

   ```text
   Command: AMSECTIONLINE
   ```

6. Hatch the cut faces - note the hatch finds contour-layer boundaries (AM_0...AM_3) automatically.

   ```text
   Command: HATCH > ANSI31
   ```

7. Review the section against the Section View Style: label size, arrows and cutting-plane appearance.

   ```text
   Command: VIEWSECTIONSTYLE
   ```

## Review questions

1. Which internal features become clearer in section than in an exterior view?
2. Why must adjacent components use distinguishable hatch orientation or spacing?
3. Which edits are safer with Power Commands because the geometry carries mechanical intelligence?

## Evidence to retain

- [ ] Completed Cylinder-Part.dwg with A-A section
- [ ] A screenshot showing section line, label and hatch
- [ ] A review note comparing the result with Cylinder-Part-Hatched.dwg

## Acceptance criteria

The cylinder geometry is clean (no overshoots), fillets and chamfers are applied, and a hatched section view with a labelled A-A cutting plane matches the ISO section view style.

## Submit

Save the completed drawing as `Lab4-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
