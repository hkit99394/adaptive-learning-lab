# When do Elo and Glicko help in adaptive practice?

**Adaptive Learning Lab · Results v1 findings · 28 November 2026**

Elo and Glicko update an estimate of a learner’s skill after each answer. We asked two questions. How well did those estimates predict the next answer? And did using them to choose practice questions help simulated learners answer new questions a month later?

When skill changed and the other methods were slow to update, fixed-step Elo gave better predictions. When both adaptive Elo and Glicko could respond to recent answers, their predictions were **practically equivalent** in three studies. Before comparing the methods, the researchers defined how small a difference in prediction scores would be too small to matter. In every direct comparison, the full uncertainty range for the difference fell inside those limits.

Choosing practice questions helped in some simulations with ample content and lasting learning gains. In a small question bank, repeating questions fell short of the prespecified benefit.

These findings concern synthetic learners practising a single skill. The studies specify how ability changes, how quickly learning fades and how answers are generated. They provide no direct evidence of human retention, mastery or assessment validity. Scientific review is complete for the findings reported here. Validation of the executable package is pending.

## Reproducing the published Elo pattern

Bolsinova, Gergely and Brinkhuis studied what happens when an adaptive system both chooses questions from current ratings and updates the ratings of learners and items. In the lab's paper-reproduction simulations, the spread of ratings continued to grow during the observed run while comparison curves flattened. That supports the qualitative pattern in the paper. Numerical equivalence remains inconclusive. [Paper and reproduction evidence](EVIDENCE.md#paper-and-source-compatibility)

The lab also ran a separate source-compatibility study using settings from the authors' implementation. One consequential difference was how the two specifications counted elapsed practice. The paper counted sweeps through learners, while the code tracked each item's administrations. The historical warm-start procedure remains unresolved, and some reference uncertainty is missing. Across the two sets of comparisons, all 102 available primary point differences fell within the declared margins, but none of the 136 primary comparisons had the interval needed to establish equivalence.

## Predicting the next response

In the prediction studies, every method saw the same simulated answer histories. Fixed-K Elo used a constant update factor of 0.1. The lab's adaptive-K Elo reduced the update as it accumulated answers. Its responsive version gave old answers progressively less weight, with a half-life of 16 answers. Glicko tracked uncertainty in the learner rating. Its responsive version added uncertainty before each observed answer. Prediction was scored by held-out log loss, where a smaller value means a better prediction. [Prediction evidence](EVIDENCE.md#prediction-and-learner-uncertainty)

| Situation | What the paired comparisons showed |
| --- | --- |
| Stable ability, starting with little learner information | Seven of nine comparisons were practically equivalent. The two remaining Glicko versus fixed-K comparisons were inconclusive. |
| Gradual or sudden ability changes, with cumulative-count adaptive Elo and zero-diffusion Glicko | Fixed-K Elo predicted better in all 24 changing-ability comparisons against those two methods. |
| Responsive adaptive Elo and Glicko | All direct comparisons fell within the ±0.005-nat equivalence margin in each confirmation (15 of 15 for answer recency, 63 of 63 with item-difficulty errors and 63 of 63 with response-model mismatch). |

Uncertainty about a question's difficulty sometimes helped prediction. In an exploratory pilot with **no calibration answers per item**, supplying item uncertainty to Glicko gave it a practical advantage over ordinary adaptive Elo in 12 of 18 settings. Across the prespecified mixture of settings, all three focal method comparisons were practically equivalent. One known-item control favored both adaptive Elo variants over Glicko. Another comparison remained unresolved at the harm threshold, and the broader screen failed. Reducing Glicko's diffusion reversed two small mean advantages while both differences stayed within the equivalence margin. [Item-uncertainty comparisons](EVIDENCE.md#item-uncertainty-and-sensitivity)

Glicko also gives a range intended to contain the learner’s true skill 95% of the time. After a large, sudden rise or drop in simulated skill, that range contained the true skill only about 1% to 6% of the time over the next 40 answers, depending on the setting. A system using those ranges to judge mastery could therefore be far too confident after a sudden change. Later exploratory corrections for elapsed time and model error also failed to establish a broadly reliable fix. [Coverage and correction studies](EVIDENCE.md#prediction-and-learner-uncertainty)

## Choosing what to practise

Three confirmation studies compared policies that targeted a 70% chance of a correct answer against random item selection using fixed-K Elo. The outcome was expected success on **unseen questions 30 days after the last session**. A practical benefit required the entire adjusted interval to exceed one percentage point. The counts below describe comparisons within each study. Several comparisons share simulated systems. [Targeting evidence and decision rules](EVIDENCE.md#delayed-unseen-performance)

| Study | Benefit | Equivalent | Inconclusive | Harm | Where benefits appeared |
| --- | ---: | ---: | ---: | ---: | --- |
| Learning law and challenge (Stage 4) | 18 | 161 | 1 | 0 | All 18 occurred when easier challenges produced more learning, with ample content and equal active practice time. |
| Forgetting and content supply (Stage 5) | 67 | 358 | 7 | 0 | 64 benefits occurred with 512 items. Only three occurred with 200 items. |
| Difficulty and response-model errors (Stage 6) | 85 | 477 | 14 | 0 | 77 benefits occurred with 512 items and eight with 200 items. |

Stage 6 found a benefit in **85 of 576 individual comparisons** across all error conditions. The researchers also asked whether a benefit persisted when they introduced both errors together. They matched each setting without errors to the same setting with both item-difficulty errors and a mismatch in how learners answered. In **18 of 144 matched settings**, targeting cleared the benefit threshold both times. All 18 used the 512-item bank.

**Can repeats make up for scarce content?** In a separate exploratory pilot with 200 items and equal *offered* time, a fixed-K targeting policy used fresh items first and allowed repeats. Against a policy that prohibited repeats, its mean advantage on the delayed unseen test ranged from **+0.0173 to +0.3227 percentage points**. Zero of 24 focal comparisons cleared the one-point benefit threshold. All 480 unseen-item reuse comparisons passed the prespecified no-harm check. The pilot closed with a negative benefit screen. [Reuse and transfer evidence](EVIDENCE.md#reuse-and-transfer)

Repeats sometimes filled time that would otherwise have been idle. In the setting with the largest focal mean gain, the reuse policy produced 4,800 seconds of active practice versus about 4,326. The comparison therefore measures the whole policy, including the extra practice. An earlier selection pilot also found that reducing the bank from 512 to 200 items reversed the observed prediction advantage of targeting after a sudden ability loss. That pilot failed its precision criterion for confirmation. A gain on familiar questions alone cannot establish transfer. Earlier exploratory studies of spacing repeats and curating the bank also missed their focal benefit thresholds.

## How to use these results

For predicting the next answer, the relevant distinction was often how quickly a rating could respond after ability changed. For selecting the next question, the result depended on the available questions and the assumed learning process. For judging mastery, the learner intervals need separate evidence of calibration. Each conclusion concerns its own outcome and simulated conditions.

The [evidence companion](EVIDENCE.md) gives the interval rules, selected numerical comparisons, source identities and access terms. The lab-authored report and companion are distributed under the [Apache License 2.0](LICENSE).
