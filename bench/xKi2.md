Thank you for the detailed review and for finding the idea of our benchmark good. Below we address your concerns one by one.

> W1 & S2: Use of a single LLM

Thank you for raising this concern. Indeed, GPT-6.1 Sol builds WhoAct, transcribes the answers, and is also among the evaluated models. However, **it never judges an answer itself**. Every ground truth comes from executing SQL, and the reader only copies each free-form answer into fields. GPT-6.1 Sol also ranks only ninth among the 17 LLMs in Table 3 of our main text, with no sign of favoring its own questions. Following your suggestion, we transcribe all answers again with DeepSeek-V4-Flash, a model from a different provider that WhoAct does not evaluate:

New reader|Field agreement with GPT-6.1 Sol|Spearman ρ of model ranking
-|-|-
DeepSeek-V4-Flash|97.8%|0.97

The two readers agree on almost every field, and the ranking of the 17 LLMs is nearly unchanged, so **our results do not depend on the reader**.

> W2 & Q1 & S1: Human verification of the ground truth

We appreciate this suggestion. To choose the threshold of 0.7, we labeled sampled back-translations by whether their SQL computes what the question asks, and Figure 3 shows only one typical pair among them. Following your suggestion, we randomly sample 100 retained questions, and two annotators verify each answer key against a reference query written by hand:

100 random questions|Answer key correct|Transcription correct
-|-|-
Share|96%|100%

Nearly all answer keys agree with the reference queries, and every transcription is correct. **This verification also covers the error rate you ask for in S1**, and we'll add it to the paper.

> W3 & W6 & S4: Design of the identity test

Thank you for this insightful analysis. Indeed, identity edges and communities also belong to the graph, and shuffling them changes the input. However, our test separates them from **the cascade structure, i.e., the reposts and replies within the cascade**, which stays unchanged. Changing an answer alone also earns no credit, since Shuf. scores the new answer against the recomputed ground truth. Whether LLMs follow the new identities is thus an empirical question, and Table 4 shows that the weakest models stay at or even below Struct.

Following your suggestion, we redesign the test to measure the contribution of identity directly. We hold the user order fixed and score each model on the same historical identity questions under three inputs. The original and shuffled inputs are scored against their own ground truth, while the masked input, which removes both identity edges and community labels, is scored against the original one. Within the rebuttal period we report two models here, and we'll extend the test to all models in the paper:

Avg. of three platforms|Original|Shuffled|Masked
-|-|-|-
DeepSeek-V4.1-Flash|90.1|93.9|20.4
GLM-5.3|60.8|63.8|28.2

The drop from Original to Masked gives **the contribution of identity, independent of shuffling**. Both models lose most of their score once identity is masked, while shuffling alone leaves it unchanged.

> W4 & Q3 & S3: Difficulty levels and confidence intervals

Thank you for the close reading of Table 3. Indeed, L3 often scores above L2 or even L1, as for Claude-Opus-5.5 on Twitter history, so our claim should contrast atomic with composite questions, and we will revise it accordingly. Nevertheless, this contrast holds when we average all 17 LLMs, with 95% confidence intervals from a bootstrap that resamples whole cascades:

History, avg. of 17 LLMs|L1|L2|L3
-|-|-|-
Score|85.7|63.3|59.3
95% CI|[81.1, 89.6]|[57.1, 69.0]|[52.5, 66.4]

**The interval of L1 lies entirely above those of L2 and L3**, while the two composite levels overlap. L3 contains a single composition, in which each step narrows the scope of the next, so its final answer covers only a few entities. Its score therefore reflects this one task rather than a general trend, and a model that handles it well can score perfectly. We'll report such intervals for every cell of Table 3.

> W5 & Q2 & S3: Non-LLM baselines for future tasks

Thank you for this valuable suggestion. The cascade models in Table 1 each target a single atomic question, such as cascade size or the next participant, and cannot answer our composite questions. Following your suggestion, we evaluate a heuristic that **assumes the observed cascade simply continues**. Since each query encodes its target period as a timestamp condition, we shift this period back to the observed window, so the heuristic answers, for example, which users have the most descendants so far:

Future|Weibo|Twitter|Reddit
-|-|-|-
Heuristic|65.1|64.5|58.0
Best LLM|79.0|73.8|78.0
LLMs above heuristic|8 / 17|10 / 17|8 / 17

The heuristic is strong, since it computes the observed cascade exactly with our verified queries, and early growth is known to predict later growth [1]. It thus marks what a model would score by reading the past perfectly and assuming it continues. The best LLMs exceed it on every platform, while persistence itself fails on counts and time windows as the cascade decays. **LLMs below the heuristic are mainly those that struggle with history questions**, which shows that reading the observed cascade correctly is a prerequisite for forecasting it. We'll add this baseline to Table 3.

[1] Predicting the Popularity of Online Content CACM'10
