# Lab 6 - Layouts, Title Blocks & Viewports

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 05 | Design Specification |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Views-and-Layouts.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Document a design on a paper-space layout with a title block and scaled viewports (LO3 · A5 A6).

## Scenario

Open the Views and Layouts drawing, set up an ISO A3 layout, insert the title block, and create scaled layout viewports presenting the model - the deliverable sheet a design office releases.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Views-and-Layouts.dwg` | Primary paper-space and viewport starter |
| `Sheet-Model.dwg` | Sheet-model documentation extension |
| `Titleblocks-and-Borders.dwg` | Title block and border configuration extension |
| `Annotation-Views.dwg` | Advanced annotation-view challenge |
| `Title Block.dwg` | Legacy title-block warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

An ISO A3 layout with a completed title block and two locked, scaled viewports, plotted to PDF.

**Tools / commands:** AutoCAD Mechanical · Layout · AMTITLE · MVIEW · Page Setup Manager · PLOT

## Before you begin

1. Copy `Views-and-Layouts.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open Views-and-Layouts.dwg and switch to a layout tab to enter paper space.

   ```text
   Command: OPEN > Views-and-Layouts.dwg  then  click Layout1
   ```

2. Set the page to ISO A3 (420 x 297) landscape in the Page Setup Manager.

   ```text
   Command: PAGESETUP > DWG To PDF.pc3 > ISO A3
   ```

3. Insert the drawing border and title block for the ISO standard and fill in the title-block fields.

   ```text
   Command: AMTITLE > A3
   ```

4. Create a rectangular viewport showing the whole model and set its scale to 1:2 from the status bar.

   ```text
   Command: MVIEW  then  scale 1:2
   ```

5. Add a second viewport showing a detail area at 1:1, then lock both viewport displays.

   ```text
   Command: MVIEW > lock Display
   ```

6. Plot the layout to an A3 PDF and check the printed scale.

   ```text
   Command: PLOT > DWG To PDF.pc3 > 1:1
   ```

## Review questions

1. Why is model geometry drawn at 1:1 while viewport scale is set in paper space?
2. Which title-block fields must be complete before controlled release?
3. What failure can occur when a viewport remains unlocked?

## Evidence to retain

- [ ] Completed Views-and-Layouts.dwg
- [ ] A plotted A3 PDF showing the 1:2 main view and 1:1 detail
- [ ] A screenshot confirming both viewport displays are locked

## Acceptance criteria

The layout plots to an A3 PDF where the main view measures exactly 1:2 and the detail 1:1, and panning inside the locked viewports is impossible.

## Submit

Save the completed drawing as `Lab6-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
