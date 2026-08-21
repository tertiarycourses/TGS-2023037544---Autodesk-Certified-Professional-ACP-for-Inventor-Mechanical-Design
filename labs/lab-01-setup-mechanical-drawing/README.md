# Lab 1 - Setting Up a New Mechanical Drawing

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 01 | Getting Started with AutoCAD Mechanical |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Workspaces.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Devise metrics and guidelines for technical drawing production - template, workspace, units and limits (LO1 · A1).

## Scenario

Create a new drawing from the ACADISO template, select the Drafting & Annotation workspace, set decimal millimetre units and A3 drawing limits, and import the ISO drafting standard - the setup guideline every drawing in this course follows.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Workspaces.dwg` | Guided starter for workspace and navigation checks |
| `Configure-Annotation.dwg` | ISO annotation and standards configuration audit |
| `Conveyor-AutoCAD.dwg` | Layer and object-property audit challenge |
| `Gripper-Assembly.dwg` | Mechanical-layer and structure inspection challenge |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

A correctly configured ISO metric drawing, saved as MyFirstDrawing.dwg, plus the Workspaces.dwg exploration file.

**Tools / commands:** AutoCAD Mechanical · ACADISO template · UNITS · LIMITS · AMOPTIONS

## Before you begin

1. Copy `Workspaces.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Start AutoCAD Mechanical and create a new drawing from the ACADISO (or am_iso) template.

   ```text
   Command: QNEW  (template: acadiso.dwt)
   ```

2. Set the workspace to Drafting & Annotation from the status-bar gear icon, then open Workspaces.dwg and try switching workspaces.

   ```text
   Command: WORKSPACE > setCurrent > Drafting & Annotation
   ```

3. Set the drawing units to Decimal length with 0.00 precision, millimetres.

   ```text
   Command: UNITS > Type: Decimal > Precision: 0.00
   ```

4. Set the drawing limits to an A3 sheet - lower-left 0,0 and upper-right 420,297 - then zoom to the limits.

   ```text
   Command: LIMITS > 0,0 > 420,297  then  ZOOM > All
   ```

5. Open the mechanical options and confirm the ISO drafting standard is current; note the layers, text and dimension settings it controls.

   ```text
   Command: AMOPTIONS > AM:Standards > ISO
   ```

6. Save the drawing as MyFirstDrawing.dwg in your working folder.

   ```text
   Command: QSAVE  (MyFirstDrawing.dwg)
   ```

## Review questions

1. Which settings are controlled by the drafting standard rather than by an individual object?
2. Which layer or property inconsistencies in Conveyor-AutoCAD.dwg would prevent a clean office standard?
3. What should be stored in a reusable mechanical template for future projects?

## Evidence to retain

- [ ] MyFirstDrawing.dwg configured for ISO metric drafting
- [ ] A screenshot or short note recording the current standard, units and limits
- [ ] A three-item layer/property audit from one extension drawing

## Acceptance criteria

The status bar shows the Drafting & Annotation workspace, UNITS reports Decimal / 0.00, the grid fills an A3 area after ZOOM All, and AMOPTIONS shows ISO as the current standard.

## Submit

Save the completed drawing as `Lab1-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
