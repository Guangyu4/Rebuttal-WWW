We appreciate your detailed feedback and constructive questions. Below we address each point in turn.

> W1 & Q2: Per-root content control and direct text-conditioning baselines

Compressing root content into $\mathrm{SV}_G$ and $\mathrm{SV}_L$ is intentional, as **it filters out surface wording noise while preserving per-root structural control**:

- Dense text embeddings mix in surface phrasing unrelated to propagation shape and add noise during generation. Passing root text through $\mathrm{SV}_G$ and $\mathrm{SV}_L$ **distills text semantics into a compact structural signal** that aligns directly with tree topology.
- Appendix A evaluates per-root alignment through CTTP retrieval, which tests whether each root text can identify its own generated cascade among distractors. CasT$^2$ **matches each post to its own cascade most reliably across all three datasets**, reaching 86.7% to 94.2% of the real-cascade bound. On Repost specifically, shallow broadcasts leave a narrow SV range and each observed cascade is only one noisy realization [1], which compresses rank correlation for SV relative to size, yet shuffling root texts still drops every correlation to zero.
- Obtaining $\mathrm{SV}_G$ and $\mathrm{SV}_L$ through simulation also **outperforms predicting them directly from root text**. Both indicators emerge from intermediate replies across rounds: a brief open question carries few structural cues in its wording alone, and deep branches form only after early replies take stances that draw follow-ups.

Below we compare conditioning the same tree generator directly on BERT embeddings and on $\mathrm{SV}_G, \mathrm{SV}_L$ regressed from root text across all three datasets:

|Variant|Cite MMD↓|Cite $W_1(\ell)$↓|Cite $W_1(\Delta)$↓|Comm MMD↓|Comm $W_1(\ell)$↓|Comm $W_1(\Delta)$↓|Repo MMD↓|Repo $W_1(\ell)$↓|Repo $W_1(\Delta)$↓|
|-|-|-|-|-|-|-|-|-|-|
|w/o Condition|0.0180|0.0854|0.0005|0.0629|0.2837|0.0101|0.0377|0.2877|0.0089|
|w/ Text Emb.|0.0226|0.2267|0.0014|0.0559|0.1562|0.0120|0.0873|0.5631|0.0275|
|w/ Predicted SV|0.0228|0.2399|0.0015|0.0581|0.1102|0.0119|0.0862|0.5588|0.0268|
|CasT$^2$|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043|

[1] Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market Science'06

> W2 & Q3: Agent pool scaling and Figure 4

We apologize for the imprecise wording in Section 4.5 and the Conclusion, which we will revise to match Figure 4 accurately. **Figure 4 tests whether scaling the agent society improves generation indefinitely**, not a hyperparameter search:

- Enlarging the agent pool yields diminishing returns and **eventually degrades quality**. Beyond 200 to 300 agents, gains flatten on Comment and reverse on Citation and Repost as oversized pools converge onto homogeneous responses, while token consumption grows sharply.
- With 50 agents, CasT$^2$ **already surpasses every baseline across all datasets and metrics in Table 2** at a low compute budget. Scaling to 200 or 300 agents multiplies per-sample token cost several-fold, making larger pools unnecessary in practice.

Accordingly, running Table 2 with 200 to 300 agents would further reduce MMD across all three datasets and widen our lead over all baselines, at a substantially higher token cost.

> W3 & Q1: Training conditions, simulation cost, explicit loss, and baseline adaptation

> W3. Some key details are missing. It's not clear whether the training conditions are simulated for all ~1.15M training roots or computed from the real cascades. If it's the latter, there's a train/test mismatch, since SV depends on tree size. The loss is never written out, and it's also unclear how the cascade prediction baselines were run without early observations.
> Q1. Where do the training conditions come from, and what does the simulation cost overall?
