# How Elo and Glicko respond when the answers change

A learner answers 20 questions correctly, then misses the next 20. Every question has the same difficulty. Before answer 21, all three rating methods expect another correct answer. How far does one miss move each rating?

This is a worked example with a scripted sequence. Its purpose is to let you follow an update or check your own implementation. The [research findings](https://github.com/hkit99394/adaptive-learning-lab/blob/a295da3ca85bea4828fe227561d9eed9a8f8c7d9/release/results-v1-findings/FINDINGS.md) describe comparisons across simulated learners.

## Follow the first correct answer

All three methods start the learner at a rating of zero. Question difficulty is also zero, so each predicts a **50%** chance of success. The learner answers correctly. Fixed-step Elo assigns the correct answer a value of 1 and scales the prediction error by 0.1. Its new rating is **0 + 0.1 × (1 − 0.5) = 0.050**.

Adaptive Elo starts with a larger step and moves to **0.400**. It gives older answers progressively less weight, with a half-life of 16 answers. Glicko starts with a wide range of plausible ratings. Its first update takes the rating to about **1.000**. On the second question, their chances of a correct answer are already different. Fixed-step Elo predicts **51.2%**, adaptive Elo **59.9%**, and Glicko **73.1%**.

## Follow the reversal

Read each cell from left to right. The percentage is the prediction **before** the answer. The number after the arrow is the rating **after** the answer. Ratings use logits. On these zero-difficulty questions, a positive rating predicts better than even odds on the next question, and a negative rating predicts less than even odds.

| Answer | Outcome | Fixed-step Elo | Adaptive Elo | Glicko |
| ---: | --- | ---: | ---: | ---: |
| 1 | Correct | 50.0% → +0.050 | 50.0% → +0.400 | 50.0% → +1.000 |
| 2 | Correct | 51.2% → +0.099 | 59.9% → +0.671 | 73.1% → +1.387 |
| 10 | Correct | 60.1% → +0.448 | 81.6% → +1.553 | 90.5% → +2.314 |
| 20 | Correct | 68.3% → +0.800 | 87.3% → +1.962 | 93.6% → +2.710 |
| 21 | Incorrect | 69.0% → +0.731 | 87.7% → +1.756 | 93.8% → +2.290 |
| 22 | Incorrect | 67.5% → +0.663 | 85.3% → +1.559 | 90.8% → +1.895 |
| 30 | Incorrect | 55.8% → +0.176 | 60.9% → +0.320 | 52.8% → −0.029 |
| 40 | Incorrect | 43.4% → −0.310 | 37.3% → −0.589 | 30.9% → −0.860 |

At answer 21, Glicko expected success with probability **93.8%**. After the first miss, its rating fell from **2.710 to 2.290**. Fixed-step Elo had predicted **69.0%** and moved from **0.800 to 0.731**. By answer 30, Glicko’s rating had crossed below zero while both Elo ratings were still positive. All three saw the same answers. Their starting uncertainty and update rules determined how quickly they changed their estimates. This sequence alone cannot tell us which method predicts best across learners.

## Check an implementation

The [full answer trace](answer-trace.json) gives all 40 answers, the three methods’ parameters, and the expected prediction and updated rating for every answer at the precision stored in the original example. The table above rounds predictions to one decimal place as percentages and ratings to three decimal places.

For each method, start the rating at zero. Before each answer, calculate the probability of success as `p = 1 / (1 + exp(difficulty − rating))`. Set the error to `outcome − p`, using 1 for correct and 0 for incorrect. Each method then adds `step × error` to its own rating.

| Method | How to obtain the step for this answer |
| --- | --- |
| Fixed-step Elo | Use 0.1 every time. |
| Adaptive Elo | Start the effective count at zero. Before the update, multiply the count by `2^(−1/16)`. Use `step = 0.02 + 0.78 / (1 + count / 5)`, then add one to the count after the answer. |
| Original Glicko with answer-based aging | Start the learner variance at 4 (a standard deviation of 2 logits). Before the update, use `prior = min(variance + 0.05², (350 × ln(10) / 400)²)`. Update the variance to `1 / (1 / prior + p × (1 − p))` and use that new variance as the step. This example treats item difficulty as known. |

Compare your prediction before applying the outcome, then compare your updated rating. The original fixture uses absolute and relative tolerances of 10⁻¹² against the full-precision values.

The source is the lab’s frozen Stage 3 example `reversal_and_exhaustion`. The JSON identifies the source fixture by SHA-256 and gives the zero-based operation index of every answer. The original also includes read-only probes and opportunities with no answer. Those operations leave the ratings and counts unchanged. The scripted inputs use no random draws. Glicko follows Mark E. Glickman’s original system with the lab’s answer-based settings. [Method attribution and evidence](https://github.com/hkit99394/adaptive-learning-lab/blob/a295da3ca85bea4828fe227561d9eed9a8f8c7d9/release/results-v1-findings/EVIDENCE.md#prediction-and-learner-uncertainty) · [Apache License 2.0](LICENSE)
