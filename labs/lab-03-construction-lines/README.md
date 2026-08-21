# Lab 3 - Construction Lines & Orthographic Projection

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 02 | Technical Drawing with AutoCAD Mechanical |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Construction-Lines.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Use construction-line tools to align orthographic views and analyse a drawing's construction needs (LO2 · A4).

## Scenario

Open the construction-line exercise drawing and use the AMCONSTLINES family to project features between the front, top and side views, keeping all three views perfectly aligned.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Construction-Lines.dwg` | Primary construction-line starter |
| `Designing-Lines.dwg` | Extension for rays, xlines and design geometry |
| `Orthographic-Projection.dwg` | Legacy three-view warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

A three-view orthographic projection with features aligned via horizontal, vertical and 45 degrees construction lines.

**Tools / commands:** AutoCAD Mechanical · AMCONSTLINES · AMCONSTHOR · AMCONSTVER · AMAUTOCLINES

## Before you begin

1. Copy `Construction-Lines.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open Construction-Lines.dwg and study the given views - identify which features must align between views.

   ```text
   Command: OPEN > Construction-Lines.dwg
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
   Command: LAYER > freeze AM_CL
   ```

## Review questions

1. Which dimensions must agree across the front, top and side views?
2. Why should construction geometry remain on a dedicated non-plotting layer?
3. When is an infinite XLINE preferable to a finite LINE?

## Evidence to retain

- [ ] Completed Construction-Lines.dwg with aligned views
- [ ] A screenshot before and after freezing the construction layer
- [ ] A short note identifying one construction need discovered during review

## Acceptance criteria

All three orthographic views align exactly along the construction lines; freezing the construction layer leaves a clean, complete three-view projection.

## Submit

Save the completed drawing as `Lab3-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
