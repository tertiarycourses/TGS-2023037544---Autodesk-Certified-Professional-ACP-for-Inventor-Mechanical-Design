# Learner Guide - Autodesk Certified Professional (ACP) Inventor Mechanical Design

> Course: Autodesk Certified Professional (ACP) for Inventor Mechanical Design  
> Course Code: TGS-2023037544  
> Registration: https://www.tertiarycourses.com.sg/wsq-autodesk-certified-professional-acp-for-inventor-mechanical-design.html

This learner guide supports a practical Autodesk Inventor mechanical design course aligned to Autodesk Certified Professional preparation. The labs focus on mechanical drawing accuracy, parametric modeling, assemblies, documentation, and standards-based review.

## Learning Outcomes

By the end of the labs, you should be able to:

- Set up an Inventor project with correct templates and units.
- Create named parameters for mechanical design intent.
- Build fully constrained sketches.
- Create and edit parametric part features.
- Assemble components using constraints and joints.
- Check assembly motion and interference.
- Produce production drawings with dimensions, notes, parts lists, and balloons.
- Create sheet metal flat patterns and use standard mechanical components.
- Prepare exploded views and reusable design variants.
- Export, package, and review design deliverables.

## Recommended Setup

1. Use Autodesk Inventor on a classroom computer or licensed workstation.
2. Create a working folder named `TGS-2023037544-Inventor-Labs`.
3. Set up an Inventor project before creating model files.
4. Save one file set per lab so you can return to earlier milestones.
5. Keep exported PDFs, STEP files, and package folders in `08-Final-Deliverables`.

## Naming Convention

Use clear filenames:

```text
TGS-2023037544-Lab01-Setup-YourName.ipt
TGS-2023037544-Lab04-Assembly-YourName.iam
TGS-2023037544-Lab05-Drawing-YourName.idw
```

For final output:

```text
TGS-2023037544-Final-Drawing-YourName.pdf
TGS-2023037544-Final-Package-YourName.zip
```

## Lab 1 - Project Setup, Templates, Units, and Parameters

### Objectives

- Create an Inventor project.
- Configure folders, units, and templates.
- Review materials and appearances.
- Create named design parameters.

### Procedure

1. Create the course lab folder.
2. Create subfolders for source data, parts, assemblies, drawings, and deliverables.
3. Launch Inventor.
4. Create a new single-user project.
5. Set the project workspace to the course folder.
6. Create a standard part file.
7. Set document units in Document Settings.
8. Open Parameters.
9. Create named parameters for length, width, thickness, and hole diameter.
10. Assign material and appearance.
11. Save the part file.
12. Create a quick test drawing to confirm drawing templates are available.

### Checkpoint

The project should be active, and the test part should contain named parameters with correct units.

### Review

- Why should a project file be created before modeling?
- What problem do named parameters solve?
- Why should templates and units be checked early?

## Lab 2 - Sketches, Constraints, Dimensions, and Design Intent

### Objectives

- Create accurate 2D sketches.
- Apply geometric constraints.
- Dimension a sketch fully.
- Edit a dimension to test design intent.

### Procedure

1. Start a new part.
2. Create a sketch on the XY plane.
3. Project the origin.
4. Draw the main mechanical profile.
5. Add holes, arcs, or reference geometry as required.
6. Apply geometric constraints.
7. Add dimensions.
8. Use named parameters where appropriate.
9. Confirm the sketch is fully constrained.
10. Edit one major dimension.
11. Observe whether the sketch updates predictably.
12. Save the part.

### Checkpoint

The sketch should be fully constrained and should preserve design intent after dimension edits.

### Review

- What is the difference between geometric constraints and dimensions?
- Why should sketches be fully constrained?
- What does design intent mean in parametric modeling?

## Lab 3 - Parametric Part Modeling and Feature Editing

### Objectives

- Create features from sketches.
- Use core modeling tools.
- Add work features and patterns.
- Check physical properties.

### Procedure

1. Open the constrained sketch part.
2. Save a Lab 3 copy.
3. Extrude the base profile.
4. Create secondary sketches on faces or work planes.
5. Add boss, cut, hole, fillet, chamfer, shell, or pattern features.
6. Create work planes, work axes, or work points where needed.
7. Rename important browser features.
8. Edit a named parameter.
9. Confirm the model updates correctly.
10. Review physical properties.
11. Save the part.

### Checkpoint

The part should have clean feature history and update without errors.

### Review

- Why should feature order be reviewed?
- When are work planes useful?
- What should you check after changing parameters?

## Lab 4 - Assemblies, Constraints, Joints, and Interference Checks

### Objectives

- Build an Inventor assembly.
- Apply constraints and joints.
- Review degrees of freedom.
- Run interference analysis.

### Procedure

1. Create a new assembly.
2. Place and ground the base component.
3. Place additional components.
4. Apply Mate, Flush, Insert, Angle, or Tangent constraints.
5. Use joints where motion needs to be represented.
6. Drag components gently to test motion.
7. Review the browser structure.
8. Add fasteners if Content Center is available.
9. Run interference analysis.
10. Resolve one fit issue if present.
11. Save the assembly.

### Checkpoint

The assembly should be stable, organized, and free of unintended interference.

### Review

- Why is one component often grounded?
- What is the difference between a constraint and a joint?
- How does interference checking support design review?

## Lab 5 - 2D Drawings, Views, Dimensions, Parts Lists, and BOM

### Objectives

- Create production drawing views.
- Add dimensions, notes, and center marks.
- Create balloons and a parts list.
- Export a drawing PDF.

### Procedure

1. Create a new drawing file.
2. Place a base view.
3. Add projected views.
4. Add section or detail views where needed.
5. Retrieve model dimensions where appropriate.
6. Add drawing dimensions and notes.
7. Add center marks and centerlines.
8. For assemblies, add balloons.
9. Insert a parts list.
10. Complete title block fields.
11. Export the drawing to PDF.
12. Review the PDF.

### Checkpoint

The drawing should communicate the design clearly enough for review or manufacture.

### Review

- What information belongs in a drawing title block?
- When should section views be used?
- Why should model changes trigger drawing review?

## Lab 6 - Sheet Metal, Frame Tools, and Design Accelerator

### Objectives

- Create sheet metal geometry.
- Generate a flat pattern.
- Explore frame or standard component workflows.
- Use Design Accelerator or Content Center.

### Procedure

1. Create a new sheet metal part.
2. Review the sheet metal rule.
3. Create a base face.
4. Add flanges, cutouts, and reliefs.
5. Generate a flat pattern.
6. Review bend lines.
7. Save the part.
8. Create a simple frame or structural layout if available.
9. Insert a standard member or fastener.
10. Use Design Accelerator for a bolted connection, shaft, or related mechanical element.
11. Save generated files.

### Checkpoint

The folded sheet metal part and flat pattern should both be understandable.

### Review

- Why are sheet metal rules important?
- What does a flat pattern represent?
- Why use standard hardware libraries?

## Lab 7 - Presentations, Exploded Views, iParts, and Reuse

### Objectives

- Create presentation files.
- Produce exploded views.
- Capture snapshots.
- Create reusable part variants.

### Procedure

1. Open the assembly.
2. Create a presentation file.
3. Insert the assembly.
4. Use tweaks to create an exploded view.
5. Capture a snapshot.
6. Export an image or place the view into a drawing.
7. Open a suitable parameterized part.
8. Create an iPart table or parameter-driven variants.
9. Add at least two design sizes.
10. Generate or place a variant.
11. Save the files.

### Checkpoint

The exploded view should communicate assembly order, and the design variant should update correctly.

### Review

- What is a presentation file used for?
- Why are exploded views useful?
- When should reusable part families be created?

## Lab 8 - Analysis, Export, Packaging, and Certification Review

### Objectives

- Check model and assembly properties.
- Export deliverable formats.
- Package project files.
- Complete timed review tasks.

### Procedure

1. Open the final part and assembly.
2. Confirm material assignments.
3. Review mass properties.
4. Check the browser for failed features.
5. Run assembly interference analysis.
6. Run a basic stress analysis if available and assigned.
7. Export the part to STEP.
8. Export the drawing to PDF.
9. Use Pack and Go to package the project.
10. Confirm all referenced files are included.
11. Complete a timed practice task covering sketching, part modeling, assembly, and drawing output.
12. Record weak areas for revision.

### Checkpoint

You should be ready to demonstrate the core Inventor mechanical design workflow without step-by-step prompts.

### Review

- What should be checked before sending a model package?
- Which export formats are useful for review or manufacturing?
- Which Inventor tasks require more practice before certification?

## Final Submission Checklist

- Inventor project file
- IPT part files
- IAM assembly files
- IDW or DWG drawing files
- PDF drawing export
- STEP export
- Presentation or exploded view
- Pack and Go package
- Timed review notes

## Suggested Course Flow

| Segment | Focus | Labs |
| --- | --- | --- |
| Segment 1 | Setup, sketches, constraints, parameters | Labs 1-2 |
| Segment 2 | Part modeling and assemblies | Labs 3-4 |
| Segment 3 | Drawings and advanced design tools | Labs 5-6 |
| Segment 4 | Presentations, exports, packaging, certification review | Labs 7-8 |

## Clean Up

1. Save all Inventor files.
2. Export required PDFs and STEP files.
3. Place deliverables in `08-Final-Deliverables`.
4. Use Pack and Go if submission requires a complete package.
5. Keep a backup copy for revision practice.
