# Lab 1 — Setting Up a New Mechanical Drawing

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 01:** Getting Started with AutoCAD Mechanical  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Workspaces.dwg` (in this folder)

## Learning outcome mapping

Devise metrics and guidelines for technical drawing production — template, workspace, units and limits (LO1 · A1).

## Overview

Create a new drawing from the ACADISO template, select the Drafting & Annotation workspace, set decimal millimetre units and A3 drawing limits, and import the ISO drafting standard — the setup guideline every drawing in this course follows.

**You will produce:** A correctly configured ISO metric drawing, saved as MyFirstDrawing.dwg, plus the Workspaces.dwg exploration file.

**Tools / commands:** AutoCAD Mechanical · ACADISO template · UNITS · LIMITS · AMOPTIONS

## Before you begin

1. Open **Workspaces.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Start AutoCAD Mechanical and create a new drawing from the ACADISO (or am_iso) template.

   ```text
   Command: QNEW  (template: acadiso.dwt)
   ```

2. Set the workspace to Drafting & Annotation from the status-bar gear icon, then open Workspaces.dwg and try switching workspaces.

   ```text
   Command: WORKSPACE ▸ setCurrent ▸ Drafting & Annotation
   ```

3. Set the drawing units to Decimal length with 0.00 precision, millimetres.

   ```text
   Command: UNITS ▸ Type: Decimal ▸ Precision: 0.00
   ```

4. Set the drawing limits to an A3 sheet — lower-left 0,0 and upper-right 420,297 — then zoom to the limits.

   ```text
   Command: LIMITS ▸ 0,0 ▸ 420,297  then  ZOOM ▸ All
   ```

5. Open the mechanical options and confirm the ISO drafting standard is current; note the layers, text and dimension settings it controls.

   ```text
   Command: AMOPTIONS ▸ AM:Standards ▸ ISO
   ```

6. Save the drawing as MyFirstDrawing.dwg in your working folder.

   ```text
   Command: QSAVE  (MyFirstDrawing.dwg)
   ```

## Test it

The status bar shows the Drafting & Annotation workspace, UNITS reports Decimal / 0.00, the grid fills an A3 area after ZOOM All, and AMOPTIONS shows ISO as the current standard.

## Submit

Save your finished drawing in this folder (e.g. `Lab1-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
