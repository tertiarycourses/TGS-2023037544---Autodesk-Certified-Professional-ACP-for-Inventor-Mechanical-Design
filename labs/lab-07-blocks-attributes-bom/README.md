# Lab 7 - Blocks, Attributes & Bill of Materials

| Course detail | Information |
|---|---|
| Course | Technical Drawing with AutoCAD Mechanical (TGS-2023037469) |
| Topic 05 | Design Specification |
| Software | AutoCAD Mechanical 2021 or later |
| Primary drawing | `BOM-Structure.dwg` |
| Courseware version | v9.0 (21 August 2026) |

## Learning outcome mapping

Turn repeated symbols into attributed blocks, add part references and generate a BOM (LO3 · K5 K6 · A6).

## Scenario

Open the structured assembly drawing, review its mechanical components, attach or edit part references, and generate a Bill of Materials with balloons and a parts list - the complete specification package.

## Provided DWG set

| Drawing | Intended use |
|---|---|
| `BOM-Structure.dwg` | Primary structured BOM starter |
| `Part-References.dwg` | Part-reference creation warm-up |
| `BOM-Parts.dwg` | Parts-list and balloon extension |
| `Configure-BOM.dwg` | BOM column and standards configuration extension |
| `Revision-Lists.dwg` | Revision-control documentation challenge |
| `Drive-Assembly-Mechanical.dwg` | Mechanical-structure comparison |
| `Drive-Assembly-AutoCAD.dwg` | Plain AutoCAD comparison for reusable drawing data |
| `Doorbell-Circuit.dwg` | Legacy attributed-block warm-up drawing |

> Work on a saved copy. The supplied files are genuine AutoCAD DWGs and may contain AutoCAD Mechanical proxy objects; open them in AutoCAD Mechanical, not a generic viewer, to retain mechanical intelligence.

## What you will produce

BOM-Structure.dwg with verified part data, numbered balloons and a generated parts list table.

**Tools / commands:** AutoCAD Mechanical · BLOCK · ATTDEF · Part Reference · AMBOM · AMPARTLIST · AMBALLOON

## Before you begin

1. Copy `BOM-Structure.dwg` to a personal working folder and open the copy in AutoCAD Mechanical.
2. Confirm the Drafting & Annotation workspace and the required ISO drafting standard in `AMOPTIONS`.
3. Use `ZOOM` Extents and inspect model space, layouts, layers and the Mechanical Browser before editing.
4. Keep the original supplied file unchanged so you can restart or compare your result.

## Step-by-step

1. Open BOM-Structure.dwg and inspect the component hierarchy in the Mechanical Browser.

   ```text
   Command: OPEN > BOM-Structure.dwg
   ```

2. Review the existing part references and identify any missing part number, description or material values.

   ```text
   Command: Annotate > BOM > Part Reference > Edit
   ```

3. Create or correct part references for at least three components.

   ```text
   Command: Annotate > BOM > Part Reference > Create
   ```

4. Compare the structured assembly with BOM-Parts.dwg and note how component structure affects BOM rows.

   ```text
   Command: OPEN > BOM-Parts.dwg
   ```

5. Create the main Bill of Materials for the drawing and review the collected rows.

   ```text
   Command: AMBOM > M
   ```

6. Place balloons on the referenced components and insert the parts list onto the drawing.

   ```text
   Command: AMBALLOON  then  AMPARTLIST
   ```

## Review questions

1. How does mechanical component structure change the BOM compared with plain blocks?
2. Which part-reference fields are essential for purchasing and manufacturing?
3. What information should be controlled through BOM configuration rather than typed into each row?

## Evidence to retain

- [ ] Completed BOM-Structure.dwg
- [ ] A screenshot of the Mechanical Browser and the generated BOM
- [ ] A comparison note for Drive-Assembly-Mechanical.dwg versus Drive-Assembly-AutoCAD.dwg

## Acceptance criteria

Every component carries a numbered balloon, the parts list rows match the part references one-for-one, and editing a part reference updates the BOM and parts list automatically.

## Submit

Save the completed drawing as `Lab7-<your-name>.dwg`. Retain the evidence above with your lab file for review and assessment preparation.
