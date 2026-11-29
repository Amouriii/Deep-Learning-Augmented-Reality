# Evidence — Applications

> Agent: agent-applications
> Format: `guidelines/research-standards.md` §3
> Status: complete — 18 claims

## 1. Clinical

| # | Claim | Value | Unit | Context | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| A-01 | Surgical AR weighted mean positional error | 2.58 (range 0.8–13.0) | mm | 27 studies, 186 participants | R52 | 1 | VERIFIED |
| A-02 | Surgical AR weighted mean angular error | 1.26 (range 0.59–7.3) | ° | 8 studies, 175 participants | R52 | 1 | VERIFIED |
| A-03 | Certainty of evidence | all but 2 positional studies "very low"; 3 of 8 angular studies not very low | — | GRADE-style rating | R52 | 1 | VERIFIED |
| A-04 | Low-certainty exceptions | 2.3 mm and 1.35 mm | mm | low certainty | R52 | 1 | VERIFIED |
| A-05 | Markerless HoloLens 2 median per-point error | 3.9 | mm | 7 intraoperative trials | R53 | 1 | VERIFIED |
| A-06 | Error by anatomy | 3.2 feet / 4.3 ear / 5.3 lower leg | mm | same | R53 | 1 | VERIFIED |
| A-07 | 5 mm coverage by anatomy | 92–95% feet / 84–90% ear / 72–86% lower leg | % | same | R53 | 1 | VERIFIED |
| A-08 | Preclinical AR-traced vs CT agreement | median 0.78–0.80 mm, RMSE 0.97–1.20 mm | mm | leg/foot models | R53 | 1 | VERIFIED |

## 2. Industrial

| # | Claim | Value | Unit | Context | Source | Tier | Status |
|---|---|---|---|---|---|---|---|
| A-09 | Mean process-time saving | 23.61 (sd 10.21) | % | 9 companies | R54 §5.1.1 | 1 | VERIFIED |
| A-10 | Sites reporting improvement | 8 of 9 | count | 4 quantified | R54 | 1 | VERIFIED |
| A-11 | Quantified individual savings | 18.34 / 28.21 / 10.39 / 37.50 | % | 4 companies | R54 | 1 | VERIFIED |
| A-12 | ITODD best AR (industrial-hard) | 0.765 | AR | BOP | R30 | 1 | PARTIAL (hardware unstated) |
| A-13 | TUD-L best AR (easy) | 0.988 | AR | BOP | R30 | 1 | PARTIAL |

## 3. Datasets

| # | Claim | Value | Unit | Source | Tier | Status |
|---|---|---|---|---|---|---|
| A-14 | ARKitScenes | 5,048 captures / 1,661 scenes | count | R25 | 1 | VERIFIED |
| A-15 | ScanNet++ | 460 scenes / 280 K DSLR / 3.7 M+ frames | count | R26 | 1 | VERIFIED |
| A-16 | HOT3D | 833 min / 1.5 M frames | count | R27 | 1 | VERIFIED |
| A-17 | Objectron | 15 K clips / 4 M images | count | R28 | 1 | VERIFIED |
| A-18 | Ego-Exo4D | 1,286 h / 740 participants | count | R29 | 1 | VERIFIED |

## 4. Unverified verticals (deliberately left as gaps)

| Vertical | What was searched | Why no number |
|---|---|---|
| Automotive HUD | peer-reviewed outcome studies | No quantitative safety/usability study at tier 1 located |
| Retail | A/B deployment results | Vendor case studies only; not reproducible |
| Education | meta-analyses | Many small studies; no pooled estimate comparable to [R52] located |
| Spatial collaboration | productivity studies | No controlled study with reported effect size located |

## 5. Gaps

- **No end-to-end AR pipeline benchmark** exists on fixed headset hardware scoring drift,
  occlusion and MTP together. This is the central methodological gap of the field.
- Clinical evidence is dominated by very-low-certainty studies [R52]; the strong-sounding 2.58 mm
  must always be published with that caveat.
- No safety-certification literature review was attempted; it is out of ML scope.
