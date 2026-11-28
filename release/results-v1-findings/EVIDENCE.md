# Evidence for the Results v1 findings

**Adaptive Learning Lab · 28 November 2026** · [Read the findings report](FINDINGS.md)

The tables below describe independent simulation studies. Within each study, the analysis paired methods or policies at the simulated-system level. Answers, learners and related settings within a system did not count as additional independent replications. Classification counts describe the tested settings and cannot be interpreted as probabilities that a method will win elsewhere.

## Paper and source compatibility

The lab evaluated 112 primary comparisons under the paper specification and 24 under the source-compatibility specification. The declared margins were 0.02 logits for bias, 0.02 logit² for variance, and the larger of 10 responses or 10% of the reference for time to first reach the criterion. All 102 available primary point differences were within their margins. Missing reference uncertainty prevented an interval-based equivalence decision for all 136 comparisons. Centering the variance required unavailable reference covariance in 34 of them.

The starting-state discrepancy illustrates the limit of a close numerical match. The parallel Elo simulation using realized states reached the criterion after 217.95 responses on average. A separate source profile using Gaussian starting states gave 240.57, closer to the published 243.2. The two profiles used different entrants and seeds. The closer mean cannot identify which procedure produced the historical result.

Maria Bolsinova, Bence Gergely and Matthieu J. S. Brinkhuis, *Keeping Elo alive: Evaluating and improving measurement properties of learning systems based on Elo ratings*, British Journal of Mathematical and Statistical Psychology, 79(1), 95–110. The authors' implementation is identified as `mrpogge/ELO_distribution`, revision `f92a390e4b43c00e265df1cee291db8cd93862f3`. [Published article](https://doi.org/10.1111/bmsp.12395)

## Prediction and learner uncertainty

The lab's fixed-K and adaptive-K Elo observers update the ability estimate after each answer in proportion to the prediction error. The responsive adaptive-K schedule discounts the accumulated answer count by half every 16 answers. The responsive original-Glicko observer uses a diffusion setting of 0.05 logits per square-root answer. It adds uncertainty per observed answer. The primary comparisons score the point predictions from identical histories. Glicko's interval coverage is a separate outcome. [Mark E. Glickman, *The Glicko system*](https://www.glicko.net/glicko/glicko.pdf)

In the recency confirmation, adaptive Elo improved on fixed-K Elo under sudden loss from an initial mean of −1. The difference in log loss was −0.006350 nats, with an adjusted interval of [−0.006877, −0.005823]. The entire interval favored adaptive Elo by more than the 0.005-nat practical margin. In that same setting the direct comparison between responsive Glicko and adaptive Elo was practically equivalent.

In the calibration pilot, nominal 95% learner intervals covered the simulated ability in 49.26–55.89% of observations across reported early conditions after a one-logit jump in either direction. After two-logit jumps the corresponding range was 0.75–5.62%. These early summaries cover the first 40 answers following the jump. Exploratory corrections in Stages 7–9 failed their broader screens. For example, the Stage 9 correction retained 85 adverse and 26 unresolved comparisons on measures intended to detect deterioration.

## Delayed unseen performance

Each of the Stage 4, 5 and 6 confirmations used 96 independent simulated systems and its own comparison family. The outcome was the expected percentage of correct responses on unseen items 30 days after practice. For a targeted policy minus the random fixed-K reference, benefit required the entire family-adjusted bootstrap and paired-t interval envelope above +1 percentage point. Harm required the entire envelope below −1 point. Equivalence required the envelope strictly inside ±1 point. Crossing a boundary left the result inconclusive.

One Stage 4 comparison illustrates why the boundaries matter. The estimated advantage was +0.9451 percentage points. Its interval of [+0.8828, +1.0074] crossed the benefit threshold, so the study classified the result as inconclusive. Stage 5 found all 108 core comparisons with a seven-day forgetting half-life equivalent. In Stage 6 the settings that retained a benefit under both clean and combined-error conditions used 512 items, a 28-day half-life and learning curves peaking at success probabilities of 0.70 or 0.85. These are assumptions of the learning models.

## Reuse and transfer

The Stage 12 pilot studied whether a policy that first uses fresh items and then permits repeats improved performance on unseen items. It used marginal exploratory intervals. The largest upper endpoint among the 24 focal comparisons was +0.3433 percentage points, below the +1-point benefit threshold. The 480 no-harm checks addressed a different question, whether the lower endpoint met the −1-point limit. Passing those checks did not satisfy the benefit criterion. Earlier Stage 10 and 11 pilots also closed after their reuse/spacing and bank-curation rules missed their focal benefit criteria.

## Item uncertainty and sensitivity

The Stage 13 pilot compared held-out predictions on unseen items. In the six predeclared settings used for its focal average, the model received independently calibrated item difficulties. The following marginal exploratory intervals use log loss in nats. Negative differences favor Glicko supplied with item uncertainty.

| Comparator | Mean difference | 95% interval envelope |
| --- | ---: | --- |
| Ordinary responsive adaptive Elo | −0.00047689 | [−0.00057429, −0.00037950] |
| Adaptive Elo weighted by item reliability | −0.00028841 | [−0.00036277, −0.00021405] |
| Responsive Glicko ignoring item uncertainty | −0.00100552 | [−0.00110957, −0.00090148] |

All three intervals lie inside the ±0.005-nat equivalence margin. A separate calibration condition with no prior calibration responses favored supplying item uncertainty over ordinary adaptive Elo in 12 of 18 settings. One comparison with 50 prior calibration responses remained unresolved against ordinary adaptive Elo. Across seven one-parameter changes, all 12 perturbed focal mixture comparisons stayed equivalent. Lowering diffusion from 0.05 to 0.025 reversed the direction of the small mean differences against both adaptive Elo variants.

## Evidence access and attribution

The public files contain the report, this companion with selected aggregate results, and the lab's [Apache License 2.0](LICENSE). The paper, original Glicko specification and authors' implementation retain their own attribution and terms. The report distributes original lab prose and synthetic aggregate findings. It includes no third-party code, article copies or downloaded reference data.

The following SHA-256 fingerprints identify the retained lab records underlying each section. The records are cited by project-relative name for readers who hold a matching copy. Full simulation archives, raw response paths and validation records are outside this distribution. This report offers no public download or fulfillment service for those materials. Reproducing the historical runs requires additional inputs.

**Paper reproduction and source compatibility**

- `reports/m2.md` — `f72a96d1ea15ba98bf974dc11156f46977e6d9dbefd127cf7f10f170169d2e4b`
- `reports/m2-discrepancy-investigation.md` — `4aa889fe8d9fbf29b304feaa3d77f651e764f8f8fdd90d6d8a265a2eee0e136a`

**Prediction and learner uncertainty**

- `docs/results-v1-methods.md` — `fca1be710a51cffff29b682136da640eeb02570411bcb2b5a12a9166360e2557`
- `reports/stage3-confirmation.md` — `67be3695645ab20f5c7b10ad9e97a98d0f1ede028f0b2985f3bcd82489cbb28e`
- `reports/stage3-drift-confirmation.md` — `b12f1117de0008982c55a386b5169c388f3cfd18a72e8c28ba19b8cb81d57a40`
- `reports/stage3-recency-confirmation.md` — `04417dbf4a3aee0be8c97573be2569e756e68e1a9b64837f59ee867423dd373c`
- `reports/stage3-item-difficulty-confirmation-final.md` — `b0f9b1a3271d325daf87f694fa7673e80963d208f5ff147e402f08110b9a0470`
- `reports/stage3-response-model-confirmation-final.md` — `97ecd2ebf101ac53165b8b37c1dd4cc58597db78f95c4033ef1fafbd40820b8c`
- `reports/stage3-calibration-pilot.md` — `19c2faa94dbafe5633479c5beb45b73914f9ad7141cf120d3350453aafffc0e0`
- `reports/stage7-pilot.md` — `01a3dfc281bad3dc56e37fe356235d7f37109fcf61124638a078bed498a9408b`
- `reports/stage8-pilot.md` — `30c39a0d0b28bebf31de3a63ba42e7d7fbe8a1dd8787aa11096778056db3038f`
- `reports/stage9-pilot.md` — `ed9d0ee753751d84e6c399dda6140b144338d771543f8daf1cf26369407d80e1`

**Delayed unseen performance**

- `reports/stage4-confirmation-final.md` — `0fd734860ac933d6f29dde38d0d137dbebb78a0c82f90d44399bbc28f0d6c81d`
- `reports/stage5-confirmation-final.md` — `b45d3bc76d6f12aac9afffad0cb54ab7e744a5afebb494b36c7f6fd73f39467e`
- `reports/stage6-confirmation-final.md` — `b2b5470359a24310fd6391b47e348e83d9ca67a84a9892f94575501f76ad07bd`
- `reports/stage4-confirmation-artifacts/review.json` — `65f373bd2fae91a5507a920714e4f9cc710004b6fe8a06c53e862e16d077e4ef`
- `reports/stage5-confirmation-artifacts/review.json` — `0ee47f1fe3b9ccd3ce61207f3623d24e596f432b2dd195674106f044d0ae8cdc`
- `reports/stage6-confirmation-artifacts/review.json` — `c3f9dcf8cc43324806ff869fb34549c2fe7c964fe5ec7e0d0f7c69a9e932bad9`

**Reuse and transfer**

- `reports/stage3-selection-pilot.md` — `7ae489f152c07382273afaa28efeb483b4a85dc3f39ecde00b4cad0506762d68`
- `reports/stage10-pilot.md` — `7ef2c4c48353a305423f8c0da36943a9ce97e618a9f4a3a0f003a19f01a3ea39`
- `reports/stage11-pilot.md` — `e1b62867b1f7a6fe56da8af3d593aeca8b0f9d6d196f32a2353fe0e3b6373e83`
- `reports/stage12-pilot.md` — `9436d49ed2dd1ebbe381a0e5bfc7b937e280ab813223f1e5f5cde8eb5ff312c6`
- `reports/stage12-focal-table.md` — `43b6dadeab61291744adad58ded3e831190b63d5c78c7e16bfd2c7250a0dbf68`

**Item uncertainty and sensitivity**

- `reports/stage13-pilot.md` — `867941ab3eef87ffb09c40167bf4246ed8a3922be8d9468dc872b8858b478eba`
- `reports/stage13-scientific-review.json` — `5abb1be76cad9d33ab438ceb0e1a84e3cae53b0e2ba6d23d8cb4000219ce3784`

The scientific claim review is `reports/results-v1-scientific-decision-414.md` (22 November 2026), SHA-256 `739c971eac182f5408a6575de73b6f51a4b35df91edb24edef07a746811a2a6f`. The frozen scientific source selection is identified by the review 399 manifest, SHA-256 `dd5c35891cf224bb6c8c9ac996651c94182924f4cde60b769ba7ce460cbf194b`. The review checked retained numerical evidence. This report introduces no new fit or simulation.
