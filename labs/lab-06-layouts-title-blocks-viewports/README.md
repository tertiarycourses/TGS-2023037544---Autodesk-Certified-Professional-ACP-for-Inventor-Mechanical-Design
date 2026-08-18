# Lab 6 — Layouts, Title Blocks & Viewports

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 05:** Design Specification  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Title Block.dwg` (in this folder)

## Learning outcome mapping

Document a design on a paper-space layout with a title block and scaled viewports (LO3 · A5 A6).

## Overview

Open the Title Block drawing, set up an ISO A3 layout, insert the title block, and create scaled layout viewports presenting the model — the deliverable sheet a design office releases.

**You will produce:** An ISO A3 layout with a completed title block and two locked, scaled viewports, plotted to PDF.

**Tools / commands:** AutoCAD Mechanical · Layout · AMTITLE · MVIEW · Page Setup Manager · PLOT

## Before you begin

1. Open **Title Block.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open 'Title Block.dwg' and switch to a layout tab to enter paper space.

   ```text
   Command: OPEN ▸ Title Block.dwg  then  click Layout1
   ```

2. Set the page to ISO A3 (420 × 297) landscape in the Page Setup Manager.

   ```text
   Command: PAGESETUP ▸ DWG To PDF.pc3 ▸ ISO A3
   ```

3. Insert the drawing border and title block for the ISO standard and fill in the title-block fields.

   ```text
   Command: AMTITLE ▸ A3
   ```

4. Create a rectangular viewport showing the whole model and set its scale to 1:2 from the status bar.

   ```text
   Command: MVIEW  then  scale 1:2
   ```

5. Add a second viewport showing a detail area at 1:1, then lock both viewport displays.

   ```text
   Command: MVIEW ▸ lock Display
   ```

6. Plot the layout to an A3 PDF and check the printed scale.

   ```text
   Command: PLOT ▸ DWG To PDF.pc3 ▸ 1:1
   ```

## Test it

The layout plots to an A3 PDF where the main view measures exactly 1:2 and the detail 1:1, and panning inside the locked viewports is impossible.

## Submit

Save your finished drawing in this folder (e.g. `Lab6-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
