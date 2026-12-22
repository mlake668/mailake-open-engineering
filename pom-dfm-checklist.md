# POM CNC machining: DFM and inspection planning checklist

Use this checklist before releasing a drawing or requesting a quote for an acetal component such as a locating block, bushing, contour block or inspection fixture base. It is intended to turn ambiguous drawing notes into engineering decisions, not to prescribe universal manufacturing limits.

## 1. Material definition

| Check | Decision or information to record |
|---|---|
| Grade | Specify POM-C or POM-H and the exact grade where performance depends on it. Do not treat a trade name as an interchangeable specification. |
| Stock | Identify plate, rod or other required stock form; note orientation if dimensional behaviour is direction-sensitive. |
| Substitution | State whether equivalent grades may be proposed and who approves them. |
| Environment | State expected operating temperature, loads, chemical contact, wear, electrical requirements or other application-specific conditions. |
| Documentation | Identify required material identification, batch traceability or certificates before quoting. |

## 2. Drawing and functional requirements

| Check | Decision or information to record |
|---|---|
| Critical dimensions | Separate functional hole spacing, mating fits and datums from non-critical envelope dimensions. |
| Datum scheme | Define how the part is located, oriented and measured. For a fixture part, ensure the inspection setup represents the functional location scheme where appropriate. |
| Flatness and parallelism | Specify only where needed for support, assembly or repeatable positioning. Record whether the requirement applies in a free or assembled condition. |
| Internal corners | Identify the permissible corner geometry and whether mating parts require a relief feature. The tool radius, reach and design determine feasibility. |
| Blind and threaded holes | Define thread type and usable full-thread length, hole depth, bottom clearance and adjacent wall geometry. Do not assume thread length equals drill depth. |
| Flexible features | Identify thin ribs, walls, slots or long unsupported spans that may deflect under clamping or measurement. |
| Surface and edges | Specify functional contact surfaces, deburring and finish requirements; avoid prescribing cosmetic requirements for non-functional surfaces unless necessary. |

## 3. Manufacturing review

- Confirm the relationship between primary datums and the planned workholding strategy.
- Review large or asymmetric material removal for possible release of residual stress. Where justified, discuss rough machining, stabilization and finishing as separate operations.
- Review whether the selected stock grade requires a supplier-approved stress-relief procedure. Do not assume one annealing cycle applies to all acetal materials.
- Discuss chip evacuation and heat management for the actual cutter engagement and part geometry. Use validated tooling and process data rather than a generic feeds-and-speeds table.
- Anticipate possible workholding deformation; compare the functional dimension in the agreed measurement condition after release when relevant.
- Agree the inspection approach before manufacture for tolerance-critical features. Do not rely on a blanket supplier accuracy claim.

## 4. Temperature-sensitive dimensions

For a long dimension, estimate whether thermal expansion could consume a meaningful portion of the allowable dimensional variation:

```text
thermal_change_mm ≈ reference_length_mm × CLTE_per_K × temperature_change_K
```

Use the exact grade's source coefficient in its stated temperature interval and direction. For a freely expanding 200 mm spacing in the longitudinal direction of TECAFORM AH natural POM-C, the illustrative 5 K rise from 23°C to 28°C gives 0.13 mm. See [calculation details](README.md) and [CSV](pom-thermal-expansion.csv).

A useful decision sequence:

1. Identify which dimensions affect fit, positioning or inspection.
2. Compare the estimated thermal contribution with the permitted deviation, not just the nominal size.
3. If it is significant, agree the reference temperature, acceptable inspection environment, stabilization approach and use condition.
4. Account separately for measurement uncertainty, workholding effects and possible residual-stress distortion.
5. Do not use the approximate free-expansion equation to certify constrained assemblies, parts with thermal gradients or other complex geometries.

The example is a calculation, not a guaranteed tolerance or an acceptance decision.

## 5. Inspection record template

For a critical dimension, the buyer and manufacturer can agree which fields are necessary:

| Field | Entry |
|---|---|
| Part identifier and drawing revision | |
| Material designation, stock form and batch (if required) | |
| Feature identifier and datum scheme | |
| Nominal dimension and limits | |
| Agreed reference temperature and inspection conditions | |
| Measured part temperature / ambient temperature | |
| Stabilization method or criterion | |
| Measurement instrument and relevant uncertainty | |
| Free or constrained measurement condition | |
| Measurement results, units and repeat count | |
| Acceptance decision and responsible reviewer | |

The template is intentionally blank. It is not a completed inspection report or evidence of an actual Mailake production run.

## Source and interpretation

The dimensional-stability considerations are informed by Ensinger's [Engineering Plastics Manual, processing plastics](https://www.ensingerplastics.com/en-us/-/media/ensinger/files/document-teaser-files/brochures/shapes/engineering-plastics-manual-english.ashx#page=76). The grade-specific thermal example uses the [TECAFORM AH natural technical data sheet](https://www.ensinger-online.com/modules/public/sheet/createsheet.php?FILENAME=HZ_TECAFORM_AH_natural_GB_DE_202603.pdf&FL=7&SID=1344&ZOOM=1.2). The checklist synthesizes design-review questions; it is not an Ensinger inspection procedure, a certified standard, or project-specific engineering approval.
