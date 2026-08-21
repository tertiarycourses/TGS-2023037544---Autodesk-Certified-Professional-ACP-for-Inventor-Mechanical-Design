# Lab 5 - Creating Dimensions

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 04 | Design Documentation |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `Power-Dimensions.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Fully dimension a machined part to specification with Power Dimensions (LO2 · K5 · A3).

## Scenario

Open the Power Dimensions exercise drawing and dimension it completely: linear, radial, angular and ordinate dimensions via AMPOWERDIM, then a chained set with AMAUTODIM - every size a machinist needs, nothing duplicated.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `Power-Dimensions.dwg` | Primary ISO dimensioning starter |
| `Editing-Dimensions.dwg` | Dimension editing and tolerance extension |
| `Multiple-Dimensions.dwg` | Chain, baseline and multiple-dimension extension |
| `Hole-Charts-and-Fits.dwg` | Hole chart, fit and tolerance extension |
| `Annotation-Symbols.dwg` | Manufacturing annotation review |
| `Shaft-Calculations.dwg` | Advanced calculation-driven documentation challenge |
| `Machined-Part.dwg` | Legacy dimensioning warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

Power-Dimensions.dwg fully dimensioned to ISO, supported by editing, multiple-dimension and hole-chart checks.

**Tools / commands:** AutoCAD Mechanical · AMPOWERDIM · AMAUTODIM · DIMSTYLE (via AMOPTIONS)

## Before you begin

1. Copy `Power-Dimensions.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open Power-Dimensions.dwg and plan the dimension scheme - datum edges, feature sizes and hole positions.

   ```text
   Command: OPEN > Power-Dimensions.dwg
   ```

2. Place linear dimensions from the datum edges with Power Dimension - note it recognises each object type.

   ```text
   Command: AMPOWERDIM
   ```

3. Dimension the holes and fillets - Power Dimension applies radial/diameter dimensions automatically.

   ```text
   Command: AMPOWERDIM  (pick circle/arc)
   ```

4. Add an angular dimension across the inclined face.

   ```text
   Command: AMPOWERDIM > Angular
   ```

5. Create a chained (continued) dimension set along the bottom edge with multiple dimensioning.

   ```text
   Command: AMAUTODIM > Parallel > Chain
   ```

6. Verify the dimension style follows the ISO standard - text height, arrows and extension-line offsets.

   ```text
   Command: AMOPTIONS > Dimension
   ```

## Review questions

1. Which edges should act as datums to avoid tolerance accumulation?
2. Where would chained dimensions create ambiguity or stacked tolerance risk?
3. Which annotations belong in a hole chart instead of repeated callouts?

## Evidence to retain

- [ ] Completed Power-Dimensions.dwg
- [ ] A screenshot of one linear, one radial/diameter and one angular dimension
- [ ] A dimension audit listing any duplicate, missing or overridden dimensions

## Acceptance criteria

Every feature is dimensioned exactly once, chained dimensions share one baseline system, and all dimensions follow the ISO dimension style with no overrides.

## Submit

Save the completed drawing as `Lab5-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
