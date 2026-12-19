We appreciate your detailed feedback and constructive questions. Below we address each point in turn.

> W1 & Q2: Per-root control and direct text conditioning

Indeed, Table 2 compares cascades only at the distribution level, so its metrics stay unchanged when conditions are shuffled across roots. However, Appx. A and B are designed precisely to test per-root alignment. The CTTP retrieval in Appx. A checks whether each root text identifies its own generated cascade among distractors, and **CasT² comes closest to the real-cascade bound on all three datasets**. In Appx. B, every correlation drops to near zero once shuffled conditions break this pairing. The modest absolute values on Repost come from shallow broadcasts within a narrow depth range and a single noisy realization per root [1].

Following your suggestion, we condition the same tree generator directly on BERT embeddings of the root text (w/ Text Emb.) or on $\mathrm{SV}_G$ and $\mathrm{SV}_L$ regressed from it (w/ Predicted SV):

Variant|Cite MMD↓|Cite W₁(ℓ)↓|Cite W₁(Δ)↓|Comm MMD↓|Comm W₁(ℓ)↓|Comm W₁(Δ)↓|Repo MMD↓|Repo W₁(ℓ)↓|Repo W₁(Δ)↓
-|-|-|-|-|-|-|-|-|-
w/o Condition|0.0180|0.0854|0.0005|0.0629|0.2837|0.0101|0.0377|0.2877|0.0089
w/ Text Emb.|0.0226|0.2267|0.0014|0.0559|0.1562|0.0120|0.0873|0.5631|0.0275
w/ Predicted SV|0.0228|0.2399|0.0015|0.0581|0.1102|0.0119|0.0862|0.5588|0.0268
CasT²|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043

Both variants fall far behind CasT², and even trail w/o Condition on Citation and Repost. This gap reflects what root content offers and how it has to be encoded:

- **(Role of root content) Our simulate-then-generate paradigm is the way to make root content an effective driver of tree structure.** How far content governs propagation has long been debated: studies at scale find that content features add little beside structural and temporal ones [2], while others attribute virality to content itself [3]. CasT² stands with the second line and generates whole propagation trees from the root text alone.
- **(Compact condition) Dense text embeddings mix in surface phrasing unrelated to propagation shape.** $\mathrm{SV}_G$ and $\mathrm{SV}_L$ instead distill the root text into a structural signal aligned with tree topology.
- **(Multi-round dynamics) Both indicators emerge from intermediate replies across rounds.** A brief open question carries few structural cues in its wording alone, and deep branches form only after early replies take stances that draw follow-ups. A text model cannot foresee these replies, while our simulation generates them explicitly.

[1] Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market Science'06

[2] Can Cascades Be Predicted? WWW'14

[3] What Makes Online Content Viral? JMR'12

> W2 & Q3: Agent pool scaling and Figure 4

Indeed, the wording in Section 4.5 and the Conclusion should be more precise, and we will revise it to match Figure 4. Nevertheless, Figure 4 is designed to test whether enlarging the agent society keeps improving generation, not to tune the pool size, and its trend still supports **keeping the simulation small**:

- **Enlarging the pool yields diminishing returns and eventually degrades quality.** MMD improves up to 200 to 300 agents on Citation and Repost and then reverses, as oversized pools converge onto homogeneous responses, while Comment improves only marginally throughout. Meanwhile, token consumption grows sharply with every increase.
- **With 50 agents, CasT² already surpasses every baseline on all datasets and metrics in Table 2.** Figure 4 also reports the MMD of Table 2 with 200 and 300 agents, which drops further and widens this lead, yet at several times the token cost per root. We therefore choose 50 agents as the most economical setting and leave full-size cascades to the generator.

> W3 & Q1: Training conditions and simulation cost

Training conditions are **computed directly from observed training trees**, which avoids LLM calls over 1.15M roots whose trees are already known. Indeed, simulated trees are much smaller than real ones. However, **this causes no train/test mismatch**:

- **SV depends only weakly on tree size.** Real cascades show at most a weak correlation between the two [4], so SV mainly carries branching shape. With a fixed agent pool, simulated SV also differs across roots only in how agents respond.
- **Per-domain standardization aligns simulated conditions with the training scale.** The generator thus reads where each root ranks among others in its domain, and the cascades in Figure 5 reach over a hundred events while still following their root content.

As for the overall cost, the simulation runs only once per test root with 50 agents on a local Qwen3-8B, taking roughly 0.06M tokens per root on Comment, 0.15M on Repost, and 0.7M on Citation in Figure 4.

[4] The Structural Virality of Online Diffusion Management Science'16

> W3: Explicit loss and baseline adaptation

We are happy to clarify:

- The training objective is $\mathcal{L} = -\mathcal{L}_{\mathrm{edit}} + \alpha_p \mathcal{L}_{\mathrm{pen}} + \mathcal{L}_{\mathrm{aux}}$, with $\mathcal{L}_{\mathrm{edit}} = \sum_{i:\,z_1^{(i)} \neq z_s^{(i)}} w(s, d_i)[\mathbf{1}[z_1^{(i)}=\epsilon]\log\lambda_i^{\mathrm{del}} + \mathbf{1}[z_s^{(i)}=\epsilon](\log\lambda_i^{\mathrm{ins}} + \log q_{i, b_i})]$, $w(s, d) = \partial_s \kappa(s, d) / (1 - \kappa(s, d))$, and $\mathcal{L}_{\mathrm{pen}} = \sum_i (\lambda_i^{\mathrm{ins}} + \lambda_i^{\mathrm{del}})$. Here $w(s, d)$ **is exactly the edit rate of the depth-aware path**, $\mathcal{L}_{\mathrm{pen}}$ limits excessive edits, and $\mathcal{L}_{\mathrm{aux}}$ supervises depth, parent time, and insertion type with cross-entropy, MSE, and binary cross-entropy.
- Since no early observations exist at test time, we **replace the early-subgraph encoder of each cascade prediction baseline with a linear projection of the root BERT CLS embedding**. Each baseline then decodes inter-event times and a stop probability autoregressively under MSE and binary cross-entropy, so all baselines receive the same root-text input while keeping their core temporal modules intact.

We'll add these details and equations to the paper.

We kindly ask you to consider raising your score if your concerns are resolved.
