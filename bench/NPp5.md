Thank you for the thorough review and the concrete suggestions on our evaluation. Below we address your concerns one by one.

> W1 & Q1: Model comparability and precision

Thank you for this careful look at model comparability. Indeed, Table 3 groups models only by access to their weights, and the claim in Section 4.2 that larger models do not consistently perform better should be limited to documented sizes. We will revise it accordingly. Nevertheless, **our main findings compare question categories and levels within each model**, so they do not rely on matching models. Among the evaluated models, only the open-weight ones document their sizes, and we report them together with the measured inference budget:

Open-weight model|Total params|Active params|Output tokens per question|Avg
-|-|-|-|-
DeepSeek-V4-Pro|TBD|TBD|TBD|60.35
DeepSeek-V4.1-Flash|TBD|TBD|TBD|68.20
GLM-5.3|TBD|TBD|TBD|59.93
GLM-5.2|TBD|TBD|TBD|32.55
Kimi-K3|TBD|TBD|TBD|18.95

Smaller models in these families have context windows shorter than our inputs, so a size sweep at comparable settings is not yet possible. We'll split Table 3 into panels with documented and undisclosed specifications. For precision, we resample whole cascades in a bootstrap, so that questions from the same cascade stay together:

Qwen3.8|Avg|95% CI
-|-|-
Max|62.66|TBD
Flash|62.68|TBD
Max − Flash|−0.02|TBD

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

Thank you for suggesting this cleaner design. Indeed, Struct. rescores the original answer instead of querying a model that sees only behavior edges, and the random walk follows both edge types, so shuffling identities could also reorder users. Following your suggestion, we hold the user order fixed and score each model on the same historical identity questions under three inputs. The original and identity-shuffled inputs are scored against their own ground truth, while the input with identity edges masked is scored against the original one:

Avg. of three platforms|Original|Shuffled|Masked
-|-|-|-
GPT-6.1 Sol|TBD|TBD|TBD
Claude-Opus-5.5|TBD|TBD|TBD
Gemini-3.8-Flash|TBD|TBD|TBD
Grok-4.7|TBD|TBD|TBD
Qwen3.8-Max|TBD|TBD|TBD
DeepSeek-V4.1-Flash|TBD|TBD|TBD
GLM-5.3|TBD|TBD|TBD
Kimi-K3|TBD|TBD|TBD

A model that draws on identity **keeps its score after shuffling but loses it once identity edges are masked**. [TBD: one sentence on what the table shows.] We'll replace the design of Table 4 with this one.
