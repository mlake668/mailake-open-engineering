# Mailake Open Engineering Resources

## FR4/G10 machined plate geometry checker

[Launch the FR4/G10 Machined Plate DFM Checker](https://mlake668.github.io/mailake-open-engineering/fr4-g10-plate-dfm-checker.html)

A browser-based geometry screening tool for flat insulating plates with circular through-holes and single-sided counterbores. It calculates nominal and worst-case remaining axial thickness, radial seating width, edge ligament and hole-to-hole ligament from supplied dimensions and symmetric deviations. It supports metric and imperial units, optional project-specific minimums and a copyable RFQ review summary.

The results are theoretical geometry estimates, not measured production data or evidence of machinability, mechanical strength, electrical insulation, flammability rating or part acceptance. No universal material-specific acceptance limits are assumed. See the calculator for formulas, assumptions, limitations and technical background references.

Source: [fr4-g10-plate-dfm-checker.html](fr4-g10-plate-dfm-checker.html) (v0.1.0).

## POM-C dimensional planning for CNC-machined parts

A technical resource for design engineers, manufacturing engineers, quality teams and buyers preparing drawings or RFQs for custom-machined acetal components. The first release focuses on a practical question: **how much of a dimensional tolerance can be consumed by temperature change alone?**

A typical application is a machined locating block, inspection fixture component or mounting base with a long, tolerance-sensitive hole spacing. The thermal contribution should be considered separately from machining variation, geometric distortion and measurement uncertainty.

### Interactive thermal expansion calculator

[Launch the POM CNC Thermal Expansion Calculator](https://mlake668.github.io/mailake-open-engineering/pom-thermal-expansion-calculator.html)

Estimate free linear thermal expansion or contraction using material-specific coefficients, temperature changes and dimensional budgets. The calculator supports metric and imperial units and custom grade-specific coefficients.

All results are theoretical estimates, not physical measurements or part acceptance decisions.

### Worked example: hole spacing on a POM-C fixture base

Consider an unconstrained 200 mm nominal distance along the longitudinal direction of TECAFORM AH natural (unfilled POM-C). The supplier's technical data sheet lists a linear thermal expansion coefficient of 130 µm/(m·K) over 23–60°C.

For a uniform temperature rise from 23°C to 28°C:

```text
ΔL ≈ L_ref × α × ΔT
   = 200 mm × 0.00013 K⁻¹ × 5 K
   = 0.13 mm
```

If the drawing specifies a ±0.10 mm dimensional deviation at the reference condition, the calculated expansion alone is greater than that one-sided allowance. This does **not** prove the part is out of tolerance at its specified inspection temperature; it indicates that inspection temperature, temperature equilibration and actual use conditions need to be considered before comparing measurements.

Working backwards, a 0.05 mm allocation for thermal expansion on the same 200 mm dimension corresponds to an approximate temperature rise of 1.92 K. That allocation is an illustrative engineering choice, not a recommended universal inspection limit.

### Reference calculation table

| Reference length at 23°C | Rise of 2 K | Rise of 5 K | Rise of 10 K | Rise of 20 K |
|---:|---:|---:|---:|---:|
| 50 mm | 0.013 mm | 0.0325 mm | 0.065 mm | 0.130 mm |
| 100 mm | 0.026 mm | 0.065 mm | 0.130 mm | 0.260 mm |
| 200 mm | 0.052 mm | 0.130 mm | 0.260 mm | 0.520 mm |
| 300 mm | 0.078 mm | 0.195 mm | 0.390 mm | 0.780 mm |

The CSV contains these scenarios and additional calculations up to the upper end of the published temperature interval. Extra decimal places preserve the arithmetic, not the accuracy of a real measurement.

### Files

| File | Purpose |
|---|---|
| [pom-thermal-expansion.csv](pom-thermal-expansion.csv) | Machine-readable calculated dimensional changes for a named POM-C grade. |
| [pom-dfm-checklist.md](pom-dfm-checklist.md) | Drawing, RFQ, machining and inspection questions, with a decision example and a reusable measurement record. |
| [CITATION.cff](CITATION.cff) | Citation metadata for this resource. |

### Calculation scope and limitations

- Reference material: Ensinger TECAFORM AH natural, unfilled POM-C; longitudinal average CLTE, 23–60°C, according to the material supplier's datasheet.
- Reference temperature: 23°C, chosen to match the source interval, not as a universal dimensional inspection reference.
- Model: free, approximately linear, uniform thermal expansion in one direction. It is not a finite-element analysis, a temperature correction certificate, or a dimensional inspection report.
- Actual behaviour depends on material grade, stock orientation, part geometry, temperature distribution, residual stress, moisture, constraints, loading and measurement method.
- All CSV results are calculated values, not physical measurements. They do not establish Mailake's manufacturing tolerances or certify any material supplied by Mailake.
- For design release and acceptance inspection, agree the material, reference conditions, tolerances, procedure and uncertainty with the responsible engineering team.

### Sources

1. Ensinger, [TECAFORM AH natural — stock shapes technical data sheet, English, 19 July 2023, Version AF](https://www.ensinger-online.com/modules/public/sheet/createsheet.php?FILENAME=HZ_TECAFORM_AH_natural_GB_DE_202603.pdf&FL=7&SID=1344&ZOOM=1.2), thermal properties, longitudinal CLTE for 23–60°C. Refer to the named revision rather than assuming a coefficient applies to all acetal grades or stock forms.
2. Ensinger, [Engineering Plastics Manual](https://www.ensingerplastics.com/en-us/-/media/ensinger/files/document-teaser-files/brochures/shapes/engineering-plastics-manual-english.ashx#page=76), processing plastics and dimensional stability.

### About the maintainer

Mailake (Kunshan Mailake Intelligent Equipment Co., Ltd.) is a CNC machining company in Kunshan, China. Its services include drawing-based custom CNC milling, turning and precision machined components in metals, engineering plastics and electrical insulation materials. Material grade, geometry, inspection requirements and feasibility are reviewed for each project.

Official website: https://www.made-in-miracle.com/

### Version and citation

Version 0.1.0. The resource is publicly readable. No general reuse or redistribution licence is granted by this release; third-party sources remain subject to their respective terms. Cite the original material source for the material properties, and this repository for the derived calculation table and checklist.
