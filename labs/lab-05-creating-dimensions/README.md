# Lab 5 — Creating Dimensions

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 04:** Design Documentation  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Machined-Part.dwg` (in this folder)

## Learning outcome mapping

Fully dimension a machined part to specification with Power Dimensions (LO2 · K5 · A3).

## Overview

Open the machined part exercise drawing and dimension it completely: linear, radial, angular and ordinate dimensions via AMPOWERDIM, then a chained set with AMAUTODIM — every size a machinist needs, nothing duplicated.

**You will produce:** Machined-Part.dwg fully dimensioned to ISO — linear, radial, angular and an ordinate hole set.

**Tools / commands:** AutoCAD Mechanical · AMPOWERDIM · AMAUTODIM · DIMSTYLE (via AMOPTIONS)

## Before you begin

1. Open **Machined-Part.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open Machined-Part.dwg and plan the dimension scheme — datum edges, feature sizes, hole positions.

   ```text
   Command: OPEN ▸ Machined-Part.dwg
   ```

2. Place linear dimensions from the datum edges with Power Dimension — note it recognises each object type.

   ```text
   Command: AMPOWERDIM
   ```

3. Dimension the holes and fillets — Power Dimension applies radial/diameter dimensions automatically.

   ```text
   Command: AMPOWERDIM  (pick circle/arc)
   ```

4. Add an angular dimension across the inclined face.

   ```text
   Command: AMPOWERDIM ▸ Angular
   ```

5. Create a chained (continued) dimension set along the bottom edge with multiple dimensioning.

   ```text
   Command: AMAUTODIM ▸ Parallel ▸ Chain
   ```

6. Verify the dimension style follows the ISO standard — text height, arrows and extension-line offsets.

   ```text
   Command: AMOPTIONS ▸ Dimension
   ```

## Test it

Every feature is dimensioned exactly once, chained dimensions share one baseline system, and all dimensions follow the ISO dimension style with no overrides.

## Submit

Save your finished drawing in this folder (e.g. `Lab5-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
