We appreciate your detailed feedback and constructive questions. Below we address each point in turn.

> W1 & Q2: Per-root content control and direct text-conditioning baselines

Root content genuinely steers each generated cascade, and **explicit multi-round audience simulation provides richer structural signals than direct text encoding or SV regression**:

- **Contrastive retrieval confirms faithful per-root matching across all three datasets.** Distribution-level metrics in Table 2 compare marginal cascade distributions, whereas the CTTP score in Appendix A directly evaluates whether each root text retrieves its own generated cascade tree from a candidate set. Across Citation, Comment, and Repost, CasT$^2$ attains the highest retrieval accuracy among all methods and reaches 86.7% to 94.2% of the real-cascade upper bound.
- **Repost's shallow broadcast regime naturally compresses rank variance for SV.** Most repost cascades form shallow broadcasts within a narrow depth range, and each observed cascade is a single noisy realization [1], which compresses rank correlations for SV relative to size. Even so, shuffling root texts drops all correlations in Appendix B to zero, and Figure 5 shows that for two cascades of similar size, root content steers fake news into a flat broadcast and real news into a deep chain.
- **Global and local virality emerge from intermediate replies across rounds.** Both indicators depend on pairwise paths among responses as a thread unfolds. For instance, a brief open question carries few structural cues in its own wording, and deep branches form only after an early reply stakes out a concrete stance that draws follow-up replies beneath it. By generating these early replies explicitly, our simulator captures multi-round branching signals that static root-text embeddings or direct SV regressors miss.

To support this analysis across all three datasets, we compare conditioning our same tree generator on direct BERT text embeddings as w/ Text Emb. and on $\mathrm{SV}_G, \mathrm{SV}_L$ regressed from root text as w/ Predicted SV:

|Variant|Cite MMD↓|Cite $W_1(\ell)$↓|Cite $W_1(\Delta)$↓|Comm MMD↓|Comm $W_1(\ell)$↓|Comm $W_1(\Delta)$↓|Repo MMD↓|Repo $W_1(\ell)$↓|Repo $W_1(\Delta)$↓|
|-|-|-|-|-|-|-|-|-|
|w/o Condition|0.0180|0.0854|0.0005|0.0629|0.2837|0.0101|0.0377|0.2877|0.0089|
|w/ Text Emb.|0.0226|0.2267|0.0014|0.0559|0.1562|0.0120|0.0873|0.5631|0.0275|
|w/ Predicted SV|0.0228|0.2399|0.0015|0.0581|0.1102|0.0119|0.0862|0.5588|0.0268|
|CasT$^2$|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043|

[1] Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market Science'06

> W2 & Q3: Agent pool scaling and Figure 4

> W2. Figure 4 contradicts Section 4.5 and the Conclusion. Going from 50 to 200–300 agents, MMD drops by roughly 3–4× on Citation and Repost and keeps falling on Comment. That makes the 50 agents used in the main experiments look like the worst setting.
> Q3. Why 50 agents, given Figure 4? What do the Table 2 results look like with 200–300?

> W3 & Q1: Training conditions, simulation cost, explicit loss, and baseline adaptation

> W3. Some key details are missing. It's not clear whether the training conditions are simulated for all ~1.15M training roots or computed from the real cascades. If it's the latter, there's a train/test mismatch, since SV depends on tree size. The loss is never written out, and it's also unclear how the cascade prediction baselines were run without early observations.
> Q1. Where do the training conditions come from, and what does the simulation cost overall?
