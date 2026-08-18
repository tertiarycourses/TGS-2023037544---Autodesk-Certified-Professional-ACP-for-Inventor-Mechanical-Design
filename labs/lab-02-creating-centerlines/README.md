# Lab 2 — Creating Centerlines

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 02:** Technical Drawing with AutoCAD Mechanical  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `BearingCase.dwg` (in this folder)

## Learning outcome mapping

Apply standard centerline symbology with the AMCENTLINE / AMCENCR* family (LO1 · K1 · A2).

## Overview

Open the BearingCase part drawing and add standard centerlines and centerline crosses to its holes and cylindrical features, so any engineer in any region reads the symmetry and hole centres the same way.

**You will produce:** BearingCase.dwg fully annotated with centerlines, centerline crosses in holes and a bolt-circle pattern.

**Tools / commands:** AutoCAD Mechanical · AMCENTLINE · AMCENCROSS · AMCENCRINHOLE · AMCENCRFULLCIRCLE

## Before you begin

1. Open **BearingCase.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open BearingCase.dwg from the lab folder and zoom to the front view of the bearing case.

   ```text
   Command: OPEN ▸ BearingCase.dwg  then  ZOOM ▸ Extents
   ```

2. Draw a centerline through the main bore: pick the start and end points on the contour edges and note the automatic extension.

   ```text
   Command: AMCENTLINE
   ```

3. Place a centerline cross on a plain hole by picking its center point.

   ```text
   Command: AMCENCROSS
   ```

4. Insert centerline crosses into the existing mounting holes — the cross adapts to each hole diameter.

   ```text
   Command: AMCENCRINHOLE
   ```

5. Create evenly distributed centerline crosses around the bolt circle of the flange.

   ```text
   Command: AMCENCRFULLCIRCLE
   ```

6. Open the Centerline Settings and adjust the extension value, then observe the centerlines update.

   ```text
   Command: AMOPTIONS ▸ AM:Standards ▸ Centerline
   ```

## Test it

Every hole and cylindrical feature carries a centerline or cross on layer AM_7, the bolt circle shows evenly distributed radial centerlines, and changing the extension setting updates them all.

## Submit

Save your finished drawing in this folder (e.g. `Lab2-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
