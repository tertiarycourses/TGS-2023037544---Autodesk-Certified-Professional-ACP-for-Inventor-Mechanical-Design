# Lab 3 — Construction Lines & Orthographic Projection

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 02:** Technical Drawing with AutoCAD Mechanical  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Orthographic-Projection.dwg` (in this folder)

## Learning outcome mapping

Use construction-line tools to align orthographic views and analyse a drawing's construction needs (LO2 · A4).

## Overview

Open the orthographic projection exercise drawing and use the AMCONSTLINES family to project features between the front, top and side views, keeping all three views perfectly aligned.

**You will produce:** A three-view orthographic projection with features aligned via horizontal, vertical and 45° construction lines.

**Tools / commands:** AutoCAD Mechanical · AMCONSTLINES · AMCONSTHOR · AMCONSTVER · AMAUTOCLINES

## Before you begin

1. Open **Orthographic-Projection.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open Orthographic-Projection.dwg and study the given views — identify which features must align between views.

   ```text
   Command: OPEN ▸ Orthographic-Projection.dwg
   ```

2. Open the construction-line dialog and review the available variations.

   ```text
   Command: AMCONSTLINES
   ```

3. Project feature widths from the front view to the top view with vertical construction lines.

   ```text
   Command: AMCONSTVER
   ```

4. Project feature heights from the front view to the side view with horizontal construction lines.

   ```text
   Command: AMCONSTHOR
   ```

5. Create automatic construction lines on a selected contour and compare with the manual approach.

   ```text
   Command: AMAUTOCLINES
   ```

6. Complete the missing view using the construction lines as guides, then freeze the construction layer to check the result.

   ```text
   Command: LAYER ▸ freeze AM_CL
   ```

## Test it

All three orthographic views align exactly along the construction lines; freezing the construction layer leaves a clean, complete three-view projection.

## Submit

Save your finished drawing in this folder (e.g. `Lab3-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
