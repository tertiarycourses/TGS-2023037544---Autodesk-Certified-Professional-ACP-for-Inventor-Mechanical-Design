# Lab 7 — Blocks, Attributes & Bill of Materials

**Course:** Technical Drawing with AutoCAD Mechanical (TGS-2023037469)  
**Topic 05:** Design Specification  
**Software:** AutoCAD Mechanical (2021 or later with the Mechanical toolset)  
**Drawing file:** `Doorbell-Circuit.dwg` (in this folder)

## Learning outcome mapping

Turn repeated symbols into attributed blocks, add part references and generate a BOM (LO3 · K5 K6 · A6).

## Overview

Open the doorbell circuit project, convert its repeated symbols into blocks with attributes, attach part references, and generate a Bill of Materials with balloons and a parts list — the complete specification package.

**You will produce:** Doorbell-Circuit.dwg with attributed blocks, ballooned components and a generated parts list table.

**Tools / commands:** AutoCAD Mechanical · BLOCK · ATTDEF · Part Reference · AMBOM · AMPARTLIST · AMBALLOON

## Before you begin

1. Open **Doorbell-Circuit.dwg** from this folder in AutoCAD Mechanical.
2. Confirm the workspace is **Drafting & Annotation** and the drafting standard is **ISO** (`AMOPTIONS`).
3. Turn on the drafting aids you need with the function keys (F3 osnap, F8 ortho, F10 polar).

## Step-by-step

1. Open Doorbell-Circuit.dwg and identify the repeated components (switch, bell, battery, wiring symbols).

   ```text
   Command: OPEN ▸ Doorbell-Circuit.dwg
   ```

2. Define an attribute for the part number and description of one symbol.

   ```text
   Command: ATTDEF ▸ tag PARTNO
   ```

3. Create a block from the symbol including its attribute definition, then insert two instances and fill the values.

   ```text
   Command: BLOCK  then  INSERT
   ```

4. Attach part references to the main components, entering description and material into the BOM data.

   ```text
   Command: Annotate ▸ BOM ▸ Part Reference ▸ Create
   ```

5. Create the main Bill of Materials for the drawing and review the collected rows.

   ```text
   Command: AMBOM ▸ M
   ```

6. Place balloons on the referenced components and insert the parts list onto the drawing.

   ```text
   Command: AMBALLOON  then  AMPARTLIST
   ```

## Test it

Every component carries a numbered balloon, the parts list rows match the part references one-for-one, and editing a part reference updates the BOM and parts list automatically.

## Submit

Save your finished drawing in this folder (e.g. `Lab7-<your-name>.dwg`). Keep it for revision — the Practical Performance assessment uses the same workflow.
