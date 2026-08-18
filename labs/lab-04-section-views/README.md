# Lab 4 — Modify Tools & Section Views

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 03:** Part Lists  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Sawblade.dwg` (in this folder)

## Learning outcome mapping

Review and edit a part with the modify toolset, then produce a standard section view (LO2 · A3 A4).

## Overview

Open the Sawblade part drawing, tidy the geometry with trim/fillet/chamfer, then draw a section line with AMSECTIONLINE and hatch the cut faces to produce a standards-compliant section view.

**You will produce:** Sawblade.dwg with corrected geometry, a labelled A–A cutting plane and a hatched section view.

**Tools / commands:** AutoCAD Mechanical · TRIM · AMFILLET2D · CHAMFER · AMSECTIONLINE · HATCH

## Before you begin

1. Open **Sawblade.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open Sawblade.dwg and inspect the part — find overlapping edges and sharp corners to treat.

   ```text
   Command: OPEN ▸ Sawblade.dwg
   ```

2. Trim the overshooting edges using quick-mode trim with a crossing fence.

   ```text
   Command: TRIM
   ```

3. Round the internal corners of the blade cutouts with a 2 mm fillet.

   ```text
   Command: AMFILLET2D ▸ radius 2
   ```

4. Bevel the arbor-hole edge with a 1 × 45° chamfer.

   ```text
   Command: CHAMFER ▸ distance 1 ▸ angle 45
   ```

5. Draw a cutting-plane line A–A through the arbor hole, with arrows and labels.

   ```text
   Command: AMSECTIONLINE
   ```

6. Hatch the cut faces — note the hatch finds contour-layer boundaries (AM_0…AM_3) automatically.

   ```text
   Command: HATCH ▸ ANSI31
   ```

7. Review the section against the Section View Style: label size, arrows and cutting-plane appearance.

   ```text
   Command: VIEWSECTIONSTYLE
   ```

## Test it

The sawblade geometry is clean (no overshoots), fillets and chamfers are applied, and a hatched section view with a labelled A–A cutting plane matches the ISO section view style.

## Submit

Save your finished drawing in this folder (e.g. `Lab4-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
