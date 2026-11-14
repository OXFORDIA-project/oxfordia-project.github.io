# Data Plugins

A Data Plugin describes a domain-specific shape of data. It tells OXFORDIA what the data means, how it is structured, how it is uploaded, and how researchers refer to it in queries.

## Components

### Data schema

A formal contract the data must satisfy, written in **ShEx** (Shape Expressions). Typed code for reading and writing the data is generated from the schema, so the dashboard, the node and the statistics all agree on its structure.

### Graph shortcuts

Research questions rarely line up directly with the underlying RDF graph. "Baseline age" is not a single column: it is a path through related concepts. A `Person` has a `Magnitude` with the aspect "baseline age", which has a numeric value and a unit.

Graph shortcuts give each such path a stable, human-meaningful name, such as `BaselineAge`. Data administrators use them when writing access rules, and researchers use them in R, without either needing to spell out the full path.

### Dashboard view and importer

The plugin adds a dataset view and an upload form (a CSV importer) to the node's admin dashboard. When a dataset of this plugin's type is opened, the dashboard uses the plugin's view to display it. The importer also writes a sensible default [Statistic Access Rule](../provide-data.md#4-review-the-statistic-access-rule) for each new dataset.

### R package

An R package, `oxfordiar.data.{name}`, that exposes the plugin's graph shortcuts so researchers can write `ox_nemaline_shortcut("BaselineAge")` instead of a full graph path.

---

## Nemaline

Models the **Nemaline Myopathy Data Federation pilot analysis (2026/2027)** template. Each participant is one row of the template, describing their baseline visit.

| | |
|---|---|
| Dashboard upload | **Nemaline Pilot CSV Upload** |
| Dataset view | **Nemaline Pilot Participants** |
| R package | `oxfordiar.data.nemaline` |
| R lookup | `ox_nemaline_shortcut(name)`, `ox_nemaline_shortcuts()` |

### Upload format

Fill in the *Pilot Run NM Data fed XLSX file for pod upload V1.0* template, following the *Guidance for pilot analysis data entry* V1.0 (13 Oct 2026), and save it as a plain CSV.

- Columns are read **by position**, because several headers repeat. Do not add, remove or reorder columns.
- Formula columns are ignored; decimal ages are recomputed from the years and months columns.
- Blank rows are skipped. Unrecognised values are skipped and listed in the upload report.
- The template deliberately has **no participant ID column**. Participants are identified only by their row number.

### Fields derived at upload

The importer computes these fields so that every site derives them the same way:

| Shortcut | Description |
|---|---|
| `ZScoreH`, `ZScoreW` | Height- and weight-for-age Z-scores at baseline, from the UK-WHO growth reference. Not computed for participants over 20 or without a recorded sex |
| `CurrentFN` | Functional status at baseline: `Walker`, `Sitter` or `Non-Sitter` |
| `AmbGainEvent`, `AmbGainTime` | Kaplan–Meier event and time for attaining ambulation. Time is the age ambulation was achieved (18 if achieved but not recorded); otherwise censored at baseline age |

### Graph shortcuts

There is one shortcut per template field, plus `Participant` and the derived fields above.

| Group | Shortcuts |
|---|---|
| Everyone | `Participant` (use with Count for totals and breakdowns) |
| Demographics and genetics | `GenderAssignedAtBirth`, `CausativeGene`, `Zygosity`, `NumberOfVariants`, `FamilyHistory`, `MuscleBiopsy`, `BiopsyResult` |
| Variants | `Variant1HGVS`, `Variant1Type`, `Variant1Consequence`, `Variant1LossOfFunction`, `Variant1Pathogenicity`, and the same for `Variant2…` |
| Ages and history | `BaselineAge`, `AgeAtFirstSymptom`, `AgeAtPresentation`, `AgeAtDiagnosis`, `NatureOfFirstSymptoms` |
| Motor milestones | `EverAchievedAmbulation`, `AmbulantAtBaseline`, `AgeAmbulationAchieved`, `AgeAmbulationLost`, `EverAchievedIndependentSitting`, `IndependentSittingAtBaseline`, `AgeIndependentSittingAchieved`, `AgeIndependentSittingLost` |
| Respiratory and feeding | `VentilationType`, `PreviousVentilation`, `VentilationHoursOn`, `VentilationHoursOff`, `TubeFeedingAtBaseline`, `PreviousTubeFeeding`, `AgeTubeFeedingCommenced` |
| Growth and spine | `Weight`, `Height`, `ScoliosisAtBaseline`, `CobbAngle`, `AgeCobbAngleMeasured`, `EverHadSpinalSurgery`, `AgeSpinalSurgery` |
| Function scores | `CEDASScore`, `CHOPINTENDTotal`, `MFM32Total`, `MFM32D1`, `MFM32D2`, `MFM32D3` |
| Strength | `GripStrengthRight`, `GripStrengthLeft`, `PinchStrengthRight`, `PinchStrengthLeft`, `GripDeviceMake`, `GripDeviceModel`, `PinchDeviceMake`, `PinchDeviceModel` |
| Derived | `ZScoreH`, `ZScoreW`, `CurrentFN`, `AmbGainEvent`, `AmbGainTime` |

Shortcut lookup in R is case-insensitive and ignores spaces, underscores and hyphens, so `"CurrentFN"` and `"current fn"` are the same. Run `names(ox_nemaline_shortcuts())` for the full list.

### Default access rule

A new Nemaline dataset gets a Statistic Access Rule that follows the pilot guidance (minimum count 3, the UK default):

| Statistic | Allowed on | Group by | Threshold |
|---|---|---|---|
| Count | `Participant` | any one or two categorical fields | `minCount` 3 per cell |
| Mean | every numeric and derived numeric field | `CausativeGene`, `GenderAssignedAtBirth`, `Zygosity`, `CurrentFN` | `minCount` 3 per cell |
| Standard deviation | every numeric and derived numeric field | same as Mean | `minCount` 3, `minDistinctValues` 2 |
| Kaplan–Meier | `AmbGainTime` / `AmbGainEvent` | same as Mean | `k-anonymity` 3 per curve |

---

## Legacy Nemaline

The original nemaline data format (clusters, MFM visits, Kaplan–Meier observations), superseded by the Nemaline plugin above. It is kept so that existing datasets and access rules keep working.

| | |
|---|---|
| Dashboard upload | **Legacy Nemaline CSV Upload** |
| Dataset view | **Legacy Nemaline Assessments** |
| R package | `oxfordiar.data.legacynemaline` |
| R lookup | `ox_legacy_nemaline_shortcut(name)`, `ox_legacy_nemaline_shortcuts()` |

### Graph shortcuts

| Shortcut | Description |
|---|---|
| `PersonId` | Participant identifier |
| `ClusterCategory` | Nemaline cluster category |
| `GeneticGroup` | Genetic variant grouping |
| `AmbulationStatus` | Ambulant vs non-ambulant |
| `DominantHand` | Dominant hand |
| `BelowAverageFlag` | Below-average performance flag |
| `BaselineAge` | Age at enrollment |
| `LoAAge` | Age at loss of ambulation |
| `TotalMFM` | Total MFM32 score |
| `KaplanMeierEvent` | Kaplan–Meier event indicator |
| `KaplanMeierTime` | Kaplan–Meier time to event |
| `MFMVisitTimeFromBaseline` | Time from enrollment to an MFM visit |
| `MFMVisitScore` | MFM32 score at a visit |

### Upload format

| Column | Type | Description |
|---|---|---|
| `ID` | integer | Participant identifier |
| `CLUSTER` | string | Cluster assignment |
| `GENETIC_GROUP` | string | Genetic variant group |
| `BASELINE_AGE` | number | Age at enrollment (years) |
| `AMBULATION` | string | Ambulant / Non-ambulant |
| `TOTAL_MFM` | integer | Total MFM score |
| `KM_EVENT` | 0 or 1 | Event indicator |
| `KM_TIME_YR` | number | Time to event or censoring (years) |

---

## Angelman

Models Angelman syndrome study participants and their PedsQL family-impact and adult quality-of-life assessments across study visits.

| | |
|---|---|
| Dashboard upload | **Angelman CSV Upload** |
| Dataset view | **Angelman Study Participants** |
| R package | not yet available |

Angelman datasets can be uploaded and viewed in the dashboard. Its shortcuts include `PersonId`, `Gender`, `DominantHand`, `BaselineAge`, `VisitType`, `VisitAge`, the `FIMYoung_*` and `FIM7_*` domain scores, and `AdultQoL_*`. Federated querying from R is not yet supported for this plugin.

---

## Writing a new Data Plugin

A Data Plugin is three packages in the [OXFORDIA-node monorepo](https://github.com/OXFORDIA-project/OXFORDIA-node), plus an R package:

1. **`data-plugin-{name}_core`**: the ShEx schema (`src/shapes/`), the generated LDO types (`src/generated/`), and the graph shortcut catalog (`src/shortcuts.json`). It exports a `DataPlugin` object with the plugin's `name`, `schema`, JSON-LD `context`, `shapeTypes` and `graphPathShortcuts`.
2. **`data-plugin-{name}_ui`**: the dashboard view and CSV importer (`resourceView`, `resourceCreator`), and the default Statistic Access Rule the importer writes.
3. **`oxfordiar.data.{name}`**: an R package exporting `ox_{name}_shortcuts()` and `ox_{name}_shortcut(name)`, with a copy of the shortcut catalog.

Register the core plugin in `packages/pod-server/src/index.ts` and the UI plugin in `packages/pod-ui/src/index.ts`. Use the Nemaline plugin as the reference implementation.
