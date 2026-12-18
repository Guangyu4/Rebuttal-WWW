Thank you for the thorough review and the concrete suggestions on our evaluation. Below we address your concerns one by one.

> W1 & Q1: Model comparability and precision

Thank you for this careful look at model comparability. Indeed, Table 3 groups models only by access to their weights, and our claim on model size in Section 4.2 should rest on documented sizes, and we will revise it accordingly. Nevertheless, **our main findings compare question categories and levels within each model**, so they do not rely on matching models. All models run at temperature 0 with low reasoning effort whenever allowed, and the open-weight models document their sizes:

Open-weight model|Total params|Active params|Output tokens per question|Avg
-|-|-|-|-
DeepSeek-V4-Pro|1.6T|49B|TBD|60.35
DeepSeek-V4.1-Flash|552B|16B\*|TBD|68.20
GLM-5.3|744B|40B|TBD|59.93
GLM-5.2|744B|40B|TBD|32.55
Kimi-K3|2.8T|104B|TBD|18.95

\*8B during prefill.

Even among documented sizes, **size does not decide performance**. DeepSeek-V4.1-Flash outperforms the larger V4-Pro, and GLM-5.3 and GLM-5.2 share the same base model yet differ widely. We'll split Table 3 into panels with documented and undisclosed specifications. For precision, we recompute the Avg of Table 3 in a bootstrap that resamples whole cascades, so that questions from the same cascade stay together:

Qwen3.8|Avg|95% CI
-|-|-
Max|62.66|TBD
Flash|62.68|TBD
Flash − Max|0.02|TBD

The two Qwen models are thus **statistically tied**, and we'll report such intervals for all models.

> W1 & Q2: Validity of the answer key

We appreciate this close check of our pipeline. Indeed, one LLM builds WhoAct and transcribes the answers, and a similarity threshold alone leaves the error rate among retained questions unknown. However, **every ground truth is computed by executing SQL**, so the LLM never judges an answer itself. GPT-6.1 Sol also ranks only in the middle of the 17 LLMs in Table 3, showing no sign of favoring its own questions. Following your suggestion, we further examine the retained questions:

- **(Corner cases) Ties and repeated posters are handled by the scoring rules.** Indeed, the query in Figure 3 returns nobody when every non-root user is a leaf. [TBD: We scanned all retained questions of this task, and this case arises in none of them.] A user posting repeatedly remains one node holding all its posts, so descendants are counted over users, and NDCG gives tied users the same gain.
- **(Error rate) Human verification confirms the answer key and the transcription.** Since checking every question by hand is costly, we randomly sample 100 retained questions. Two annotators verify each answer key against a reference query written by hand, together with the reader's transcription:

100 random questions|Answer key correct|Transcription correct
-|-|-
Share|TBD|TBD

[TBD: one sentence interpreting the table.] We'll add this verification to the paper.

> W1 & Q3: Identity test with fixed user order

Thank you for suggesting this cleaner design. Indeed, Struct. rescores the original answer instead of querying a model that sees only behavior edges, and the random walk follows both edge types, so shuffling identities could also reorder users. Following your suggestion, we hold the user order of the original walk fixed and score each model on the same historical identity questions under three inputs. The original input reuses the answers in Table 3, and only the other two are rerun. The original and shuffled inputs are scored against their own ground truth, while the masked input, which removes both identity edges and community labels, is scored against the original one:

Avg. of three platforms|Original|Shuffled|Shuf. in Table 4|Masked
-|-|-|-|-
GPT-6.1 Sol|TBD|TBD|67.3|TBD
Claude-Opus-5.5|TBD|TBD|82.5|TBD
Gemini-3.8-Flash|TBD|TBD|75.4|TBD
Grok-4.7|TBD|TBD|71.4|TBD
Qwen3.8-Max|TBD|TBD|51.0|TBD
DeepSeek-V4.1-Flash|TBD|TBD|90.6|TBD
GLM-5.3|TBD|TBD|56.9|TBD
Kimi-K3|TBD|TBD|16.1|TBD

A model that draws on identity **keeps its score after shuffling but loses it once identity is masked**. [TBD, if confirmed: Fixing the user order barely changes the shuffled scores in Table 4, while masking identity sharply lowers them.] The masked input thus gives the structure-only reference directly, and we'll replace Struct. in Table 4 with it.
