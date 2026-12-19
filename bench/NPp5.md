Thank you for the thorough review and the concrete suggestions on our evaluation. Below we address your concerns one by one.

> W1 & Q1: Model comparability and precision

Thank you for this careful look at model comparability. Indeed, Table 3 groups models only by access to their weights, and our claim on model size in Section 4.2 should rest on documented sizes, and we will revise it accordingly. Nevertheless, **our main findings compare question categories and levels within each model**, so they do not rely on matching models. As Section 4.1 in our main text states, all models run at temperature 0 with low reasoning effort whenever allowed, and the open-weight models document their sizes:

Open-weight model|Total params|Active params|Output tokens per question|Avg
-|-|-|-|-
DeepSeek-V4-Pro|1.6T|49B|12.4K|60.35
DeepSeek-V4.1-Flash|552B|16B\*|5.3K|68.20
GLM-5.3|744B|40B|8.1K|59.93
Kimi-K3|2.8T|104B|5.9K|18.95

\*8B during prefill.

Even among documented sizes, **size does not decide performance**. DeepSeek-V4.1-Flash outperforms the larger V4-Pro at less than half its output length, while the far larger Kimi-K3 trails both. We'll split Table 3 into panels with documented and undisclosed specifications. For precision, we recompute the Avg of Table 3 in a bootstrap that resamples whole cascades, so that questions from the same cascade stay together:

Qwen3.8|Avg|95% CI
-|-|-
Max|62.66|[58.72, 66.42]
Flash|62.68|[58.91, 66.55]
Flash − Max|0.02|[−3.55, 4.05]

The two Qwen models are thus **statistically tied**, and we'll report such intervals for all models.

> W1 & Q2: Validity of the answer key

We appreciate this close check of our pipeline. Indeed, one LLM builds WhoAct and transcribes the answers, and a similarity threshold alone leaves the error rate among retained questions unknown. However, **every ground truth is computed by executing SQL**, so the LLM never judges an answer itself. GPT-6.1 Sol also ranks only ninth among the 17 LLMs in Table 3, with no sign of favoring its own questions. Following your suggestion, we further examine the retained questions:

- **(Corner cases) Ties and repeated posters are handled by the scoring rules.** Indeed, the query in Figure 3 returns nobody when every non-root user is a leaf. We scanned all retained questions of this task, and this case arises in none of them. A user posting repeatedly remains one node holding all its posts, so descendants are counted over users, and NDCG in Section 3.4 already gives tied users the same gain.
- **(Error rate) Human verification confirms the answer key and the transcription.** Since checking every question by hand is costly, we randomly sample 100 retained questions. Two annotators verify each answer key against a reference query written by hand, together with the reader's transcription:

100 random questions|Answer key correct|Transcription correct
-|-|-
Share|96%|100%

Nearly all answer keys agree with the reference queries, and every transcription is correct. We'll add this verification to the paper.

> W1 & Q3: Identity test with fixed user order

Thank you for suggesting this cleaner design. Indeed, Struct. rescores the original answer instead of querying a model that sees only behavior edges, and the random walk follows both edge types, so shuffling identities could also reorder users. Following your suggestion, we hold the user order of the original walk fixed and score each model on the same historical identity questions under three inputs. The original and shuffled inputs are scored against their own ground truth, while the masked input, which removes both identity edges and community labels, is scored against the original one. Within the rebuttal period we report two models here, and we'll extend the test to all models in the paper:

Avg. of three platforms|Original|Shuffled|Masked
-|-|-|-
DeepSeek-V4.1-Flash|90.1|93.9|20.4
GLM-5.3|60.8|63.8|28.2

Both models keep their score under the fixed order after shuffling, yet lose most of it once identity is masked. **Their answers thus follow the identities they read, rather than the order in which users appear.** The masked input also gives the structure-only reference directly, and we'll replace Struct. in Table 4 with it.
