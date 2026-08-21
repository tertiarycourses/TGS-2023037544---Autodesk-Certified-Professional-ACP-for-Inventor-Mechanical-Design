# Lab 2 - Creating Centerlines

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 02 | Technical Drawing with AutoCAD Mechanical |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Motor-Centerlines.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Apply standard centerline symbology with the AMCENTLINE / AMCENCR* family (LO1 · K1 · A2).

## Scenario

Open the motor profile drawing and add standard centerlines and centerline crosses to its holes and cylindrical features, so any engineer in any region reads the symmetry and hole centres the same way.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Motor-Centerlines.dwg` | Primary centerline starter |
| `Holes-and-Slots.dwg` | Extension for center marks and repeated feature patterns |
| `BearingCase.dwg` | Legacy warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

Motor-Centerlines.dwg fully annotated with centerlines and center crosses, plus a checked hole-and-slot extension.

**Tools / commands:** AutoCAD Mechanical · AMCENTLINE · AMCENCROSS · AMCENCRINHOLE · AMCENCRFULLCIRCLE

## Before you begin

1. Copy `Motor-Centerlines.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open Motor-Centerlines.dwg from the lab folder and zoom to the complete motor profile.

   ```text
   Command: OPEN > Motor-Centerlines.dwg  then  ZOOM > Extents
   ```

2. Draw a centerline through the main bore: pick the start and end points on the contour edges and note the automatic extension.

   ```text
   Command: AMCENTLINE
   ```

3. Place a centerline cross on a plain hole by picking its center point.

   ```text
   Command: AMCENCROSS
   ```

4. Insert centerline crosses into the existing mounting holes - the cross adapts to each hole diameter.

   ```text
   Command: AMCENCRINHOLE
   ```

5. Create evenly distributed centerline crosses around the bolt circle of the flange.

   ```text
   Command: AMCENCRFULLCIRCLE
   ```

6. Open the Centerline Settings and adjust the extension value, then observe the centerlines update.

   ```text
   Command: AMOPTIONS > AM:Standards > Centerline
   ```

## Review questions

1. When should a full centerline be used instead of a center mark?
2. How does the AM_7 layer support consistent review and plotting?
3. Which hole-and-slot features need symmetry indicators and which do not?

## Evidence to retain

- [ ] Completed Motor-Centerlines.dwg
- [ ] One screenshot showing centerline objects on AM_7
- [ ] A brief comparison of manual lines versus AutoCAD Mechanical centerline objects

## Acceptance criteria

Every hole and cylindrical feature carries a centerline or cross on layer AM_7, the bolt circle shows evenly distributed radial centerlines, and changing the extension setting updates them all.

## Submit

Save the completed drawing as `Lab2-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
