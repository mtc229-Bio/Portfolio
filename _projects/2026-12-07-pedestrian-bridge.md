---
layout: project
title: Lightweight Pedestrian Truss Bridge Design
description: Structural analysis and weight reduction of a 12-meter pedestrian bridge using a six-panel Pratt truss.
technologies:
  - Structural Analysis
  - Truss Design
  - Buckling Analysis
  - Excel
  - Design Optimization
featured: true
image: /assets/images/pedestrian-bridge.png
imagealt: Dimensioned six-panel Pratt truss with pedestrian joint loads
---

## Executive Summary

This ENGRD 2020 Statics coursework project evaluates a conceptual lightweight pedestrian bridge across a narrow gorge. A symmetric six-panel Pratt truss was selected and analyzed under the specified pedestrian loading and longitudinal truss self-weight. Three member-sizing iterations were compared to reduce structural mass while meeting the prescribed safety factor and vertical deflection limits.

The selected design has an estimated combined longitudinal truss mass of **289.14 kg**, a minimum modeled factor of safety of **2.69**, and a maximum vertical joint deflection of **2.89 mm**. This represents a **51.61% mass reduction** relative to the initial uniform-section design. These are results for an idealized planar model, not a construction-ready bridge.

## Design Requirements

| Parameter | Requirement | Selected design |
|---|---:|---:|
| Span | 12 m | 12 m |
| Height | 2–3 m | 2.5 m |
| Width | 2 m | 2 m |
| Pedestrian load | 30 kN total | 15 kN per truss |
| Minimum factor of safety | 2.0 | 2.69 |
| Maximum vertical deflection | 25 mm | 2.89 mm |
| Supports | Pin and roller | Pin and roller |

## Truss Geometry and Loading

![Dimensioned Pratt truss and pedestrian loads]({{ '/assets/images/pedestrian-bridge.png' | relative_url }})

*Figure 1. Side elevation of one longitudinal truss. The six panels are each 2 m long; the two longitudinal trusses are spaced 2 m apart.*

The truss consists of 21 straight members, 12 joints and three support reaction components. Its triangulated geometry is stable in plane, and the determinacy condition is satisfied: 21 + 3 = 2(12). Under the specified gravity loading, the interior diagonals act in tension, while the upper chord and end posts act in compression.

The 30 kN pedestrian load is shared equally between the two trusses. The corresponding line load is 1.25 kN/m per truss, represented by 2.50 kN at each interior bottom joint and 1.25 kN at each end joint. Each member's self-weight is distributed equally between its two end joints. The initial geometry and final centerline geometry are identical; the design iterations change the member sections.

## Structural Analysis

The support reactions and axial member forces are calculated using horizontal and vertical joint equilibrium. A matrix of 24 equilibrium equations for 24 unknowns provides the force influence coefficients, which are combined with the actual joint loads. Positive axial forces denote tension and negative forces denote compression.

For the final design, each vertical support reaction is 8.209 kN, including longitudinal truss self-weight. The governing end posts each carry approximately 8.806 kN in compression. The complete member-force table, joint equilibrium residuals and representative hand calculations are included in the supporting files below.

## Material and Cross-Section Selection

The candidate material is ASTM A500 Grade C structural steel square tubing. The model adopts an elastic modulus of 200 GPa, yield strength of 345 MPa and density of 7,850 kg/m³. Hollow sections provide bending stiffness for compression-member buckling resistance while limiting mass. Idealized sharp-corner tube properties are calculated using a design thickness of 0.93 times nominal thickness for strength and stiffness, and nominal thickness for mass.

### Final Member Schedule

| Member group | Joint/member identification | Nominal square tube (mm) |
|---|---|---:|
| Bottom chord | B0–B1 through B5–B6 | 25 × 25 × 3 |
| Top chord | T1–T2 through T4–T5 | 35 × 35 × 3 |
| Verticals | B1–T1 through B5–T5 | 35 × 35 × 3 |
| Interior diagonals | T1–B2, T2–B3, T4–B3, T5–B4 | 30 × 30 × 3 |
| End posts | B0–T1, T5–B6 | 45 × 45 × 3 |

The sections are proposed analytical dimensions; commercial availability has not been verified. Figure 1 and this member schedule together define the final planar layout.

## Strength and Deflection Verification

Axial stress is calculated as member force divided by cross-sectional area. Compression members are also checked against Euler buckling and an adopted AISC column-strength curve, assuming an effective length factor of 1.0 and lateral restraint at the joints. The governing factor of safety is based on the reduced compression capacity or tensile yield capacity, as applicable.

For the governing end post, the modeled Euler critical load is 27.06 kN and the reduced column capacity is 23.73 kN. Dividing by the actual compressive force of 8.806 kN gives a factor of safety of 2.69, exceeding the prescribed 2.0.

The unit-load method evaluates vertical joint displacement by summing the products of actual and virtual member forces multiplied by member length and divided by axial rigidity. The center bottom joint deflects 2.889 mm downward. The maximum vertical joint displacement is 2.892 mm at T3, below the 25 mm limit.

## Design Iterations

| Iteration | Both trusses (kg) | Min. FoS | Max. deflection (mm) | Result |
|---|---:|---:|---:|---|
| 1 — Uniform 50 × 50 × 4 mm | 597.51 | 4.31 | 1.53 | Pass |
| 2 — Uniform 40 × 40 × 3 mm | 360.46 | 1.80 | 2.36 | Fail — strength |
| 3 — Targeted member sizing | 289.14 | 2.69 | 2.89 | Pass |


The uniform reduction in Iteration 2 did not meet the safety factor requirement. Iteration 3 assigns larger sections to the governing compression end posts and smaller sections to members with lower demands. The final configuration is the lightest of the three evaluated designs meeting both prescribed constraints; global minimum mass has not been established.

Mass reduction = (597.51 − 289.14) / 597.51 × 100 = **51.61%**. The baseline mass used here and in the spreadsheet is 597.51 kg; this clarifies the handwritten numerator on page 2 if read as 567.51 kg.

## Engineering Recommendations

Use targeted member sizing rather than a uniform section throughout the truss. End-post buckling governs the selected design. The reported results assume a planar pin-jointed truss with lateral restraint; mass includes only the longitudinal trusses. Commercial sections, connections and lateral stability would need to be checked before construction.

## Supporting Engineering Calculations

- [Handwritten analysis, dimensioned sketches and free-body diagrams (PDF)]({{ '/assets/documents/Pedestrian_Bridge_Analysis.pdf' | relative_url }})
- [Complete member-force, strength, deflection and iteration spreadsheet (XLSX)]({{ '/assets/documents/ENGRD2020_Truss_Analysis.xlsx' | relative_url }})

The spreadsheet contains six worksheets: Summary, Inputs, Influence, Baseline, Reduced and Final. The Final worksheet contains the complete member calculations (rows 11–31), joint displacement results (row 7), and reaction and equilibrium checks (rows 35 onward). The handwritten calculations illustrate the method using representative members.

## AI Assistance
AI assistance was utilized in developing the computational spreadsheet, organizing the structural analysis, and evaluating design iterations. The spreadsheet implements equilibrium equations, stress analysis, buckling calculations, and the unit-load method. Supporting handwritten calculations demonstrate the analytical methodology and provide representative verification checks.

## References

- ENGRD 2020 Fall 2026 Portfolio Problem, Cornell University.
- [Steel Tube Institute — ASTM A500](https://steeltubeinstitute.org/resources/astm-a500/), material and design wall thickness reference recorded in workbook.
- [AISC 360-16, Specification for Structural Steel Buildings](https://www.aisc.org/globalassets/aisc/publications/standards/a360-16w-rev-june-2019.pdf), adopted column-strength method, Section E3.
- Virtual work / unit-load method reference recorded in the workbook's Inputs worksheet.
