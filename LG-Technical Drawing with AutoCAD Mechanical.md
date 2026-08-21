# Technical Drawing with AutoCAD Mechanical — Learner Guide

**WSQ Course Code:** TGS-2023037469  |  **Conducted by:** Tertiary Infotech Academy Pte Ltd (UEN 201200696W)  |  **Version v9.0 · 21 August 2026**

## Contents

- [Introduction](#introduction)
- [Course Learning Outcomes](#course-learning-outcomes)
- [Before You Start - Setting Up AutoCAD Mechanical](#before-you-start---setting-up-autocad-mechanical)
- [Topic 01 - Getting Started with AutoCAD Mechanical](#topic-01---getting-started-with-autocad-mechanical)
  - [Lab 1 - Setting Up a New Mechanical Drawing](#lab-1---setting-up-a-new-mechanical-drawing)
- [Topic 02 - Technical Drawing with AutoCAD Mechanical](#topic-02---technical-drawing-with-autocad-mechanical)
  - [Lab 2 - Creating Centerlines](#lab-2---creating-centerlines)
  - [Lab 3 - Construction Lines & Orthographic Projection](#lab-3---construction-lines--orthographic-projection)
- [Topic 03 - Part Lists](#topic-03---part-lists)
  - [Lab 4 - Modify Tools & Section Views](#lab-4---modify-tools--section-views)
- [Topic 04 - Design Documentation](#topic-04---design-documentation)
  - [Lab 5 - Creating Dimensions](#lab-5---creating-dimensions)
- [Topic 05 - Design Specification](#topic-05---design-specification)
  - [Lab 6 - Layouts, Title Blocks & Viewports](#lab-6---layouts-title-blocks--viewports)
  - [Lab 7 - Blocks, Attributes & Bill of Materials](#lab-7---blocks-attributes--bill-of-materials)
- [AutoCAD Mechanical Command Reference](#autocad-mechanical-command-reference)
- [Assessment Preparation](#assessment-preparation)
- [Glossary](#glossary)


## Introduction

This Learner Guide accompanies the WSQ course Technical Drawing with AutoCAD Mechanical (TGS-2023037469), conducted by Tertiary Infotech Academy Pte Ltd. It provides step-by-step instructions for all 7 hands-on labs, organised by the five course topics that make up the SkillsFuture Skills Framework TSC Technical Drawing (DSN-TDR-4005-1.1). Every lab uses a curated set of real drawing files (DWG) supplied in the labs/ folder of the course repository (36 validated DWGs in total).

Use this guide alongside the course slide deck and the DWG files in each labs/ sub-folder. Each lab lists the AutoCAD Mechanical commands to run at every step, the drawing file to open, and a 'Test it' check so you can confirm your result before moving on. AutoCAD Mechanical commands are shown in UPPERCASE (e.g. AMPOWERDIM); type them at the command line or pick the matching ribbon tool.


## Course Learning Outcomes

- LO1: Formulate solutions for technical drawing problems using the AutoCAD Mechanical toolset to devise metrics and guidelines.
- LO2: Review and analyse technical drawings to deliver design solutions.
- LO3: Review technical drawings to ensure conformance to specifications and standards.


## Before You Start - Setting Up AutoCAD Mechanical

**What you need**

- Autodesk AutoCAD with the Mechanical toolset installed (AutoCAD Mechanical), or AutoCAD 2021 or later with the Mechanical toolset enabled.
- The lab drawing files (DWG) provided in each labs/ sub-folder - download them from the LMS or the course Google Drive.
- A three-button mouse with a scroll wheel - essential for Pan (press wheel), Zoom (roll wheel) and Orbit (Shift + press wheel).
- This Learner Guide and the course slides, which are your approved open-book materials for the assessment.

**Launch and verify AutoCAD Mechanical**

Start AutoCAD Mechanical and confirm you are in the Mechanical environment before you begin. Create a new drawing from a mechanical template, switch to the Drafting & Annotation workspace, and confirm the current drafting standard is ISO.

```bash
QNEW                 ; new drawing (template: acadiso.dwt or am_iso.dwt)
WORKSPACE  -> Drafting & Annotation
AMOPTIONS  -> AM:Standards tab -> confirm ISO is current
UNITS      -> Decimal, precision 0.00 (millimetres)
```

**Conventions used in every lab**

- Commands are shown in UPPERCASE - type them at the command line and press Enter, or pick the equivalent ribbon tool.
- AM* commands (AMCENTLINE, AMPOWERDIM, AMBOM ...) are AutoCAD Mechanical toolset commands, not plain AutoCAD.
- Open the DWG named at the top of each lab from that lab's folder before you start the steps.
- Save your work frequently with QSAVE; use SAVEAS to keep a copy of your finished lab drawing.
- Use the function keys for drafting aids: F3 object snap, F7 grid, F8 ortho, F9 snap, F10 polar, F12 dynamic input.


## Topic 01 - Getting Started with AutoCAD Mechanical

User interface · drafting aids · units & limits · drafting standards   (Mapping: LO1 · K1 K2 · A1 A2)

**Key concepts**

- AutoCAD vs AutoCAD Mechanical - AutoCAD Mechanical adds standards-based parts libraries and mechanical automation on top of AutoCAD.
- The drafting standard - One profile (ISO, ANSI, DIN …) drives layers, text, dimensions, symbols — your drawing-office metric.
- Precision drafting aids - Grid, snap, ortho, polar tracking and object snaps keep every line exact.
- Model space vs paper space - Design full-size in model space; document to scale on paper-space layouts.


### Lab 1 - Setting Up a New Mechanical Drawing

Learning outcome mapping: Devise metrics and guidelines for technical drawing production — template, workspace, units and limits (LO1 · A1).

**Scenario**

Create a new drawing from the ACADISO template, select the Drafting & Annotation workspace, set decimal millimetre units and A3 drawing limits, and import the ISO drafting standard — the setup guideline every drawing in this course follows.

**Drawing files**

Open labs/lab-01-setup-mechanical-drawing/Workspaces.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Workspaces.dwg - Guided starter for workspace and navigation checks
- Configure-Annotation.dwg - ISO annotation and standards configuration audit
- Conveyor-AutoCAD.dwg - Layer and object-property audit challenge
- Gripper-Assembly.dwg - Mechanical-layer and structure inspection challenge

**What you'll build**

A correctly configured ISO metric drawing, saved as MyFirstDrawing.dwg, plus the Workspaces.dwg exploration file.   (Tools: AutoCAD Mechanical · ACADISO template · UNITS · LIMITS · AMOPTIONS.)

**Step-by-step**

1. Start AutoCAD Mechanical and create a new drawing from the ACADISO (or am_iso) template.

   ```bash
   QNEW  (template: acadiso.dwt)
   ```

2. Set the workspace to Drafting & Annotation from the status-bar gear icon, then open Workspaces.dwg and try switching workspaces.

   ```bash
   WORKSPACE ▸ setCurrent ▸ Drafting & Annotation
   ```

3. Set the drawing units to Decimal length with 0.00 precision, millimetres.

   ```bash
   UNITS ▸ Type: Decimal ▸ Precision: 0.00
   ```

4. Set the drawing limits to an A3 sheet — lower-left 0,0 and upper-right 420,297 — then zoom to the limits.

   ```bash
   LIMITS ▸ 0,0 ▸ 420,297  then  ZOOM ▸ All
   ```

5. Open the mechanical options and confirm the ISO drafting standard is current; note the layers, text and dimension settings it controls.

   ```bash
   AMOPTIONS ▸ AM:Standards ▸ ISO
   ```

6. Save the drawing as MyFirstDrawing.dwg in your working folder.

   ```bash
   QSAVE  (MyFirstDrawing.dwg)
   ```


**Review questions**

- Which settings are controlled by the drafting standard rather than by an individual object?
- Which layer or property inconsistencies in Conveyor-AutoCAD.dwg would prevent a clean office standard?
- What should be stored in a reusable mechanical template for future projects?

**Evidence to retain**

- MyFirstDrawing.dwg configured for ISO metric drafting
- A screenshot or short note recording the current standard, units and limits
- A three-item layer/property audit from one extension drawing

**Test it**

The status bar shows the Drafting & Annotation workspace, UNITS reports Decimal / 0.00, the grid fills an A3 area after ZOOM All, and AMOPTIONS shows ISO as the current standard.

> **Note:** The same activity is provided in labs/lab-01-setup-mechanical-drawing/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


## Topic 02 - Technical Drawing with AutoCAD Mechanical

Mechanical structure · components · centerlines · construction lines · geometry   (Mapping: LO1 LO2 · K2 K3 · A2 A3)

**Key concepts**

- Mechanical structure - Group geometry into parts and assemblies — components — managed in the Mechanical Browser.
- Folders & component views - Reusable containers: edit one instance and every instance updates.
- Special mechanical lines - Section lines, zigzag lines, break-out lines and symmetrical lines on the correct AM layers.
- Centerline family - AMCENTLINE and the AMCENCR* commands standardise centerline symbology (K1).


### Lab 2 - Creating Centerlines

Learning outcome mapping: Apply standard centerline symbology with the AMCENTLINE / AMCENCR* family (LO1 · K1 · A2).

**Scenario**

Open the motor profile drawing and add standard centerlines and centerline crosses to its holes and cylindrical features, so any engineer in any region reads the symmetry and hole centres the same way.

**Drawing files**

Open labs/lab-02-creating-centerlines/Motor-Centerlines.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Motor-Centerlines.dwg - Primary centerline starter
- Holes-and-Slots.dwg - Extension for center marks and repeated feature patterns
- BearingCase.dwg - Legacy warm-up drawing

**What you'll build**

Motor-Centerlines.dwg fully annotated with centerlines and center crosses, plus a checked hole-and-slot extension.   (Tools: AutoCAD Mechanical · AMCENTLINE · AMCENCROSS · AMCENCRINHOLE · AMCENCRFULLCIRCLE.)

**Step-by-step**

1. Open Motor-Centerlines.dwg from the lab folder and zoom to the complete motor profile.

   ```bash
   OPEN ▸ Motor-Centerlines.dwg  then  ZOOM ▸ Extents
   ```

2. Draw a centerline through the main bore: pick the start and end points on the contour edges and note the automatic extension.

   ```bash
   AMCENTLINE
   ```

3. Place a centerline cross on a plain hole by picking its center point.

   ```bash
   AMCENCROSS
   ```

4. Insert centerline crosses into the existing mounting holes — the cross adapts to each hole diameter.

   ```bash
   AMCENCRINHOLE
   ```

5. Create evenly distributed centerline crosses around the bolt circle of the flange.

   ```bash
   AMCENCRFULLCIRCLE
   ```

6. Open the Centerline Settings and adjust the extension value, then observe the centerlines update.

   ```bash
   AMOPTIONS ▸ AM:Standards ▸ Centerline
   ```


**Review questions**

- When should a full centerline be used instead of a center mark?
- How does the AM_7 layer support consistent review and plotting?
- Which hole-and-slot features need symmetry indicators and which do not?

**Evidence to retain**

- Completed Motor-Centerlines.dwg
- One screenshot showing centerline objects on AM_7
- A brief comparison of manual lines versus AutoCAD Mechanical centerline objects

**Test it**

Every hole and cylindrical feature carries a centerline or cross on layer AM_7, the bolt circle shows evenly distributed radial centerlines, and changing the extension setting updates them all.

> **Note:** The same activity is provided in labs/lab-02-creating-centerlines/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


### Lab 3 - Construction Lines & Orthographic Projection

Learning outcome mapping: Use construction-line tools to align orthographic views and analyse a drawing's construction needs (LO2 · A4).

**Scenario**

Open the construction-line exercise drawing and use the AMCONSTLINES family to project features between the front, top and side views, keeping all three views perfectly aligned.

**Drawing files**

Open labs/lab-03-construction-lines/Construction-Lines.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Construction-Lines.dwg - Primary construction-line starter
- Designing-Lines.dwg - Extension for rays, xlines and design geometry
- Orthographic-Projection.dwg - Legacy three-view warm-up drawing

**What you'll build**

A three-view orthographic projection with features aligned via horizontal, vertical and 45° construction lines.   (Tools: AutoCAD Mechanical · AMCONSTLINES · AMCONSTHOR · AMCONSTVER · AMAUTOCLINES.)

**Step-by-step**

1. Open Construction-Lines.dwg and study the given views — identify which features must align between views.

   ```bash
   OPEN ▸ Construction-Lines.dwg
   ```

2. Open the construction-line dialog and review the available variations.

   ```bash
   AMCONSTLINES
   ```

3. Project feature widths from the front view to the top view with vertical construction lines.

   ```bash
   AMCONSTVER
   ```

4. Project feature heights from the front view to the side view with horizontal construction lines.

   ```bash
   AMCONSTHOR
   ```

5. Create automatic construction lines on a selected contour and compare with the manual approach.

   ```bash
   AMAUTOCLINES
   ```

6. Complete the missing view using the construction lines as guides, then freeze the construction layer to check the result.

   ```bash
   LAYER ▸ freeze AM_CL
   ```


**Review questions**

- Which dimensions must agree across the front, top and side views?
- Why should construction geometry remain on a dedicated non-plotting layer?
- When is an infinite XLINE preferable to a finite LINE?

**Evidence to retain**

- Completed Construction-Lines.dwg with aligned views
- A screenshot before and after freezing the construction layer
- A short note identifying one construction need discovered during review

**Test it**

All three orthographic views align exactly along the construction lines; freezing the construction layer leaves a clean, complete three-view projection.

> **Note:** The same activity is provided in labs/lab-03-construction-lines/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


## Topic 03 - Part Lists

Machinery generators · modify tools · power commands · section views   (Mapping: LO2 · K4 K5 · A3 A4)

**Key concepts**

- Machinery generators - Shaft, spring, belt/chain and cam generators design and calculate standard machinery (K4).
- Power editing - Power Copy, Power Edit, Power Erase and the Power Manipulator keep mechanical intelligence intact.
- Modify toolset - Move, rotate, mirror, stretch, scale, trim, extend, offset, fillet and chamfer.
- Section views - Section lines and the Section View Style Manager produce standard section documentation.


### Lab 4 - Modify Tools & Section Views

Learning outcome mapping: Review and edit a part with the modify toolset, then produce a standard section view (LO2 · A3 A4).

**Scenario**

Open the cylinder part drawing, tidy the geometry with trim/fillet/chamfer, then draw a section line with AMSECTIONLINE and hatch the cut faces to produce a standards-compliant section view.

**Drawing files**

Open labs/lab-04-section-views/Cylinder-Part.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Cylinder-Part.dwg - Primary section-view starter
- Cylinder-Part-Hatched.dwg - Comparison drawing for hatch and section review
- Power-Commands.dwg - Extension for Power Copy, Edit and Erase
- Weld-Flange.dwg - Extension for fillet, chamfer and fabrication annotation
- Shaft-Spring-Assembly.dwg - Advanced mechanical part-generator challenge
- Sawblade.dwg - Legacy modify-tools warm-up drawing

**What you'll build**

Cylinder-Part.dwg with corrected geometry, a labelled A–A cutting plane and a hatched section view.   (Tools: AutoCAD Mechanical · TRIM · AMFILLET2D · CHAMFER · AMSECTIONLINE · HATCH.)

**Step-by-step**

1. Open Cylinder-Part.dwg and inspect the part — identify the bore, shoulders and edges that the section must reveal.

   ```bash
   OPEN ▸ Cylinder-Part.dwg
   ```

2. Trim the overshooting edges using quick-mode trim with a crossing fence.

   ```bash
   TRIM
   ```

3. Round the specified shoulder transitions with a 2 mm fillet.

   ```bash
   AMFILLET2D ▸ radius 2
   ```

4. Bevel the bore edge with a 1 × 45° chamfer.

   ```bash
   CHAMFER ▸ distance 1 ▸ angle 45
   ```

5. Draw a cutting-plane line A–A through the bore, with arrows and labels.

   ```bash
   AMSECTIONLINE
   ```

6. Hatch the cut faces — note the hatch finds contour-layer boundaries (AM_0…AM_3) automatically.

   ```bash
   HATCH ▸ ANSI31
   ```

7. Review the section against the Section View Style: label size, arrows and cutting-plane appearance.

   ```bash
   VIEWSECTIONSTYLE
   ```


**Review questions**

- Which internal features become clearer in section than in an exterior view?
- Why must adjacent components use distinguishable hatch orientation or spacing?
- Which edits are safer with Power Commands because the geometry carries mechanical intelligence?

**Evidence to retain**

- Completed Cylinder-Part.dwg with A-A section
- A screenshot showing section line, label and hatch
- A review note comparing the result with Cylinder-Part-Hatched.dwg

**Test it**

The cylinder geometry is clean (no overshoots), fillets and chamfers are applied, and a hatched section view with a labelled A–A cutting plane matches the ISO section view style.

> **Note:** The same activity is provided in labs/lab-04-section-views/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


## Topic 04 - Design Documentation

Content libraries · properties · text · dimensions · layers   (Mapping: LO2 LO3 · K5 · A3 A4 A5)

**Key concepts**

- Content libraries - Organise reusable standard content and make frequent parts accessible.
- Automatic property management - Every mechanical command honours the Object Property Settings — objects land on the right layer.
- Power Dimensions - Manufacturing-focused dimensioning: AMPOWERDIM recognises the object and picks the dimension type.
- Mechanical layers - 31 AM_* layer definitions created and managed automatically.


### Lab 5 - Creating Dimensions

Learning outcome mapping: Fully dimension a machined part to specification with Power Dimensions (LO2 · K5 · A3).

**Scenario**

Open the Power Dimensions exercise drawing and dimension it completely: linear, radial, angular and ordinate dimensions via AMPOWERDIM, then a chained set with AMAUTODIM — every size a machinist needs, nothing duplicated.

**Drawing files**

Open labs/lab-05-creating-dimensions/Power-Dimensions.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Power-Dimensions.dwg - Primary ISO dimensioning starter
- Editing-Dimensions.dwg - Dimension editing and tolerance extension
- Multiple-Dimensions.dwg - Chain, baseline and multiple-dimension extension
- Hole-Charts-and-Fits.dwg - Hole chart, fit and tolerance extension
- Annotation-Symbols.dwg - Manufacturing annotation review
- Shaft-Calculations.dwg - Advanced calculation-driven documentation challenge
- Machined-Part.dwg - Legacy dimensioning warm-up drawing

**What you'll build**

Power-Dimensions.dwg fully dimensioned to ISO, supported by editing, multiple-dimension and hole-chart checks.   (Tools: AutoCAD Mechanical · AMPOWERDIM · AMAUTODIM · DIMSTYLE (via AMOPTIONS).)

**Step-by-step**

1. Open Power-Dimensions.dwg and plan the dimension scheme — datum edges, feature sizes and hole positions.

   ```bash
   OPEN ▸ Power-Dimensions.dwg
   ```

2. Place linear dimensions from the datum edges with Power Dimension — note it recognises each object type.

   ```bash
   AMPOWERDIM
   ```

3. Dimension the holes and fillets — Power Dimension applies radial/diameter dimensions automatically.

   ```bash
   AMPOWERDIM  (pick circle/arc)
   ```

4. Add an angular dimension across the inclined face.

   ```bash
   AMPOWERDIM ▸ Angular
   ```

5. Create a chained (continued) dimension set along the bottom edge with multiple dimensioning.

   ```bash
   AMAUTODIM ▸ Parallel ▸ Chain
   ```

6. Verify the dimension style follows the ISO standard — text height, arrows and extension-line offsets.

   ```bash
   AMOPTIONS ▸ Dimension
   ```


**Review questions**

- Which edges should act as datums to avoid tolerance accumulation?
- Where would chained dimensions create ambiguity or stacked tolerance risk?
- Which annotations belong in a hole chart instead of repeated callouts?

**Evidence to retain**

- Completed Power-Dimensions.dwg
- A screenshot of one linear, one radial/diameter and one angular dimension
- A dimension audit listing any duplicate, missing or overridden dimensions

**Test it**

Every feature is dimensioned exactly once, chained dimensions share one baseline system, and all dimensions follow the ISO dimension style with no overrides.

> **Note:** The same activity is provided in labs/lab-05-creating-dimensions/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


## Topic 05 - Design Specification

Blocks & attributes · sheets & layouts · viewports · xrefs · BOM & parts lists   (Mapping: LO3 · K5 K6 · A5 A6)

**Key concepts**

- Blocks & attributes - Reusable symbols carrying data — part numbers, prices, comments — ready for extraction.
- Layouts & viewports - Paper-space sheets with title blocks and scaled viewports produce the deliverable document.
- External references (K6) - XREF coordinates multi-user projects — reference others' drawings without merging them.
- BOM & parts lists - Part references feed AMBOM; balloons and parts lists document every component (K5).


### Lab 6 - Layouts, Title Blocks & Viewports

Learning outcome mapping: Document a design on a paper-space layout with a title block and scaled viewports (LO3 · A5 A6).

**Scenario**

Open the Views and Layouts drawing, set up an ISO A3 layout, insert the title block, and create scaled layout viewports presenting the model — the deliverable sheet a design office releases.

**Drawing files**

Open labs/lab-06-layouts-title-blocks-viewports/Views-and-Layouts.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- Views-and-Layouts.dwg - Primary paper-space and viewport starter
- Sheet-Model.dwg - Sheet-model documentation extension
- Titleblocks-and-Borders.dwg - Title block and border configuration extension
- Annotation-Views.dwg - Advanced annotation-view challenge
- Title Block.dwg - Legacy title-block warm-up drawing

**What you'll build**

An ISO A3 layout with a completed title block and two locked, scaled viewports, plotted to PDF.   (Tools: AutoCAD Mechanical · Layout · AMTITLE · MVIEW · Page Setup Manager · PLOT.)

**Step-by-step**

1. Open Views-and-Layouts.dwg and switch to a layout tab to enter paper space.

   ```bash
   OPEN ▸ Views-and-Layouts.dwg  then  click Layout1
   ```

2. Set the page to ISO A3 (420 × 297) landscape in the Page Setup Manager.

   ```bash
   PAGESETUP ▸ DWG To PDF.pc3 ▸ ISO A3
   ```

3. Insert the drawing border and title block for the ISO standard and fill in the title-block fields.

   ```bash
   AMTITLE ▸ A3
   ```

4. Create a rectangular viewport showing the whole model and set its scale to 1:2 from the status bar.

   ```bash
   MVIEW  then  scale 1:2
   ```

5. Add a second viewport showing a detail area at 1:1, then lock both viewport displays.

   ```bash
   MVIEW ▸ lock Display
   ```

6. Plot the layout to an A3 PDF and check the printed scale.

   ```bash
   PLOT ▸ DWG To PDF.pc3 ▸ 1:1
   ```


**Review questions**

- Why is model geometry drawn at 1:1 while viewport scale is set in paper space?
- Which title-block fields must be complete before controlled release?
- What failure can occur when a viewport remains unlocked?

**Evidence to retain**

- Completed Views-and-Layouts.dwg
- A plotted A3 PDF showing the 1:2 main view and 1:1 detail
- A screenshot confirming both viewport displays are locked

**Test it**

The layout plots to an A3 PDF where the main view measures exactly 1:2 and the detail 1:1, and panning inside the locked viewports is impossible.

> **Note:** The same activity is provided in labs/lab-06-layouts-title-blocks-viewports/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


### Lab 7 - Blocks, Attributes & Bill of Materials

Learning outcome mapping: Turn repeated symbols into attributed blocks, add part references and generate a BOM (LO3 · K5 K6 · A6).

**Scenario**

Open the structured assembly drawing, review its mechanical components, attach or edit part references, and generate a Bill of Materials with balloons and a parts list — the complete specification package.

**Drawing files**

Open labs/lab-07-blocks-attributes-bom/BOM-Structure.dwg in AutoCAD Mechanical before you begin. Work on a saved copy so the supplied starter remains reusable.

- BOM-Structure.dwg - Primary structured BOM starter
- Part-References.dwg - Part-reference creation warm-up
- BOM-Parts.dwg - Parts-list and balloon extension
- Configure-BOM.dwg - BOM column and standards configuration extension
- Revision-Lists.dwg - Revision-control documentation challenge
- Drive-Assembly-Mechanical.dwg - Mechanical-structure comparison
- Drive-Assembly-AutoCAD.dwg - Plain AutoCAD comparison for reusable drawing data
- Doorbell-Circuit.dwg - Legacy attributed-block warm-up drawing

**What you'll build**

BOM-Structure.dwg with verified part data, numbered balloons and a generated parts list table.   (Tools: AutoCAD Mechanical · BLOCK · ATTDEF · Part Reference · AMBOM · AMPARTLIST · AMBALLOON.)

**Step-by-step**

1. Open BOM-Structure.dwg and inspect the component hierarchy in the Mechanical Browser.

   ```bash
   OPEN ▸ BOM-Structure.dwg
   ```

2. Review the existing part references and identify any missing part number, description or material values.

   ```bash
   Annotate ▸ BOM ▸ Part Reference ▸ Edit
   ```

3. Create or correct part references for at least three components.

   ```bash
   Annotate ▸ BOM ▸ Part Reference ▸ Create
   ```

4. Compare the structured assembly with BOM-Parts.dwg and note how component structure affects BOM rows.

   ```bash
   OPEN ▸ BOM-Parts.dwg
   ```

5. Create the main Bill of Materials for the drawing and review the collected rows.

   ```bash
   AMBOM ▸ M
   ```

6. Place balloons on the referenced components and insert the parts list onto the drawing.

   ```bash
   AMBALLOON  then  AMPARTLIST
   ```


**Review questions**

- How does mechanical component structure change the BOM compared with plain blocks?
- Which part-reference fields are essential for purchasing and manufacturing?
- What information should be controlled through BOM configuration rather than typed into each row?

**Evidence to retain**

- Completed BOM-Structure.dwg
- A screenshot of the Mechanical Browser and the generated BOM
- A comparison note for Drive-Assembly-Mechanical.dwg versus Drive-Assembly-AutoCAD.dwg

**Test it**

Every component carries a numbered balloon, the parts list rows match the part references one-for-one, and editing a part reference updates the BOM and parts list automatically.

> **Note:** The same activity is provided in labs/lab-07-blocks-attributes-bom/README.md and README.pdf. Save your finished drawing in the same lab folder.

---


## AutoCAD Mechanical Command Reference

These commands recur across the labs and the assessment. Keep this list handy while you draw.

**Drawing setup and standards**

- QNEW - start a new drawing from the default template.
- UNITS - set the display format and precision for measurements.
- LIMITS - set the drawing area to a sheet size (e.g. A3 420x297).
- AMOPTIONS - the mechanical options dialog: drafting standard, layers, dimension and symbol settings.
- AMSETUPDWG - import a drafting standard from a template into the current drawing.

**Mechanical geometry and lines**

- AMCENTLINE / AMCENCROSS / AMCENCRINHOLE / AMCENCRFULLCIRCLE - centerlines and centerline crosses (K1).
- AMCONSTLINES / AMCONSTHOR / AMCONSTVER / AMAUTOCLINES - construction lines for view alignment.
- AMSECTIONLINE / AMZIGZAGLINE / AMBROUTLINE / AMSYMLINE - special mechanical lines.
- AMRECTANG - mechanical rectangle variants (corner, center, midpoint).

**Structure, modify and power commands**

- WORKSPACE -> Structure - display the Mechanical Browser to build components and assemblies.
- MOVE, COPY, ROTATE, MIRROR, STRETCH, SCALE, TRIM, EXTEND, OFFSET - the core modify tools.
- AMPOWERCOPY / AMPOWEREDIT / AMPOWERERASE / AMMANIPULATE - mechanical power-editing commands.
- AMFILLET2D / CHAMFER - round or bevel corners; HATCH - intelligent section hatching.

**Dimensions, documentation and specification**

- AMPOWERDIM / AMAUTODIM - Power Dimensions and automatic multiple/shaft dimensioning (K5).
- AMLAYER - inspect and manage the 31 mechanical AM_ layers.
- BLOCK / ATTDEF / INSERT - reusable symbols carrying data.
- AMTITLE, MVIEW, PAGESETUP, PLOT - sheet setup, viewports and plotting to PDF.
- XREF / AMXREFSET - external references for multi-user projects (K6).
- Part Reference / AMBOM / AMPARTLIST / AMBALLOON - Bills of Materials, parts lists and balloons.

---


## Assessment Preparation

- Complete every lab in AutoCAD Mechanical, saving each finished DWG in its lab folder.
- Redo the labs from memory until the command workflow (setup, draw, dimension, layout, plot) is automatic.
- Written Assessment (WA): revise the command reference above and the 'Key concepts' for each topic - the SAQ tests centerline commands, fillet vs chamfer, balloons, shaft tools, part-list tools and XREF.
- Practical Performance (PP): practise the full workflow end-to-end - set up an ISO drawing, draw a plate with holes, dimension it, create a coordinate table, set up an A3 layout at scale and plot to PDF.
- The assessment is open book - bring these slides and this Learner Guide.


## Glossary

- **Drafting standard** — A named profile (ISO, ANSI, DIN ...) that controls layers, text, dimensions and symbols for the whole drawing.
- **Mechanical structure** — Organising geometry into parts and assemblies (components) managed in the Mechanical Browser.
- **Component / Assembly** — A component groups views of geometry; a component containing other components is an assembly.
- **Folder** — A reusable structure container - edit one instance and every instance updates.
- **Power object / command** — Geometry carrying mechanical information, and the commands (Power Copy/Edit/Erase) that use it intelligently.
- **Centerline (AM_7)** — A symmetry/axis line; AMCENTLINE and the AMCENCR* family create the standard centerline family.
- **Power Dimension** — A manufacturing-focused dimension created by AMPOWERDIM, which recognises the object and applies the right type.
- **Model space / Paper space** — Full-size design environment vs the paper-space layout used to document to scale.
- **Layout viewport** — A paper-space window showing a scaled view of model space (MVIEW).
- **Title block** — The bordered information block on a sheet, inserted with AMTITLE.
- **XREF** — An external reference - another DWG displayed in your drawing without merging it.
- **BOM / Parts list / Balloon** — A Bill of Materials and its on-drawing table and numbered callouts, from AMBOM / AMPARTLIST / AMBALLOON.
