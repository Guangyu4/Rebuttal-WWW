Thank you for your thoughtful review and for recognizing the value of modeling propagation structure jointly with event times. Below we address your concerns one by one.

> W1 & Q1: Validity of the probability path in tree space

Thank you for raising this question. Following edit-based flow matching [1, 2], we adopt independent position-wise sampling in Eq. (5) because **it matches the inductive bias of stochastic cascade propagation, and even independent mixing causes no structural issue**:

- Since trees vary in size, flow matching aligns noise and data sequences by position. Waiting on parents would couple all positions without closed-form rates, whereas **independent mixing yields a closed-form edit rate at every position**. Each unaligned slot transitions with weight $\partial_s \kappa / (1 - \kappa)$ to supervise deletion or insertion, while our depth schedule still brings shallow nodes in earlier on average.
- Even when a child switches before its data parent during training, **the intermediate state stays a valid tree without repair**. Since each event links to the closest earlier timestamp matching its parent, an early child temporarily attaches to an existing predecessor until its data parent arrives. At test time, generation only grows new nodes from existing ones through structure-preserving edits.

As for the depth cap $D$, it is set to each dataset's maximum depth as an engineering bound on the depth embedding table. Even if a sampled branch exceeds $D$ and caps its recorded depth index, the output tree is reconstructed solely from parent timestamps, so this bound never distorts the actual tree structure. We'll clarify this in the paper.

[1] Edit Flows: Variable Length Discrete Flow Matching with Sequence-Level Edit Operations NeurIPS'25

[2] Edit-Based Flow Matching for Temporal Point Processes ICLR'26

> W2 & Q2: Construction of propagation trees and parent-selection rules

We apologize for omitting these construction details. Our pipeline assigns every node a unique parent by **distance to the root and citation order**, and changing this tie-breaking rule does not affect our conclusions:

- On Citation, we run breadth-first search from the root and **select the cited paper closest to the root** as the parent. Among cited papers at the same distance, we pick the earliest-published one, and if published on the same date, **the one cited first in the text**.
- **Missing parents and truncated chains rarely occur due to how each corpus records links.** APS is an archival corpus without deleted papers, and search from the root only traverses intact in-corpus citations. Weibo embeds the forwarding chain in each repost even if an earlier post is deleted, while Pushshift Reddit keeps `[deleted]` comments with intact `id` and `parent_id` links, attaching only rare scraping gaps to the root.
- **Different parent-selection rules would not change our conclusions.** Switching among cited papers at the same level does not change any node's depth in the tree. Even under a much stronger change where Appendix C randomly rewires 20% of parent links during training, CasT$^2$ still outperforms clean-data EditTPP because our depth-aware path settles the shallow structure near the root first.

We'll add these details to the paper.

> W3: Content-based control of propagation structure

We appreciate this close check of our conditioning analysis. **Root content genuinely steers the structure of each cascade**, and our small-scale simulation guides large trees without confounding shape with size:

- **Root text drives per-cascade structure, while Repost narrows structural rank variance.** Repost consists mostly of shallow broadcasts within a narrow depth range, and each test cascade is only one noisy realization [3], which naturally compresses rank correlations for depth and SV relative to size. Even so, shuffling root texts drops all correlations to zero, and removing root conditioning on deeper Comment trees causes a clear drop in generation quality.
- **A fixed 50-agent pool isolates branching shape.** Bounding the simulation at 50 agents keeps simulated size within a narrow range, so $\mathrm{SV}_G$ and $\mathrm{SV}_L$ directly measure how responses organize into direct replies or multi-hop chains. Thus, even for two similarly sized large cascades in Figure 5, CasT$^2$ produces a flat broadcast tree for fake news and a deep chain for real news.
- **AdaLN learns a cross-scale mapping from 50-agent simulations to large cascades.** AdaLN translates this small-group branching signature into full-scale insertion and deletion rates, allowing generated trees to grow far beyond 50 nodes while following the simulated structure.

[3] Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market Science'06

> W4 & Q3: Role of the agent simulator and controlled ablations

**Our agent society models explicit audience interactions** that enrich conditioning and pair naturally with our tree-space generator:

- **Our simulator provides interpretable dynamics and cross-domain flexibility.** Grounded in real user personas and Hawkes-excited exposure, agents read both the root post and emerging replies to produce inspectable micro-trees with actual reply texts and links. Simulating 50 local personas keeps the token cost modest, and swapping the persona bank directly adapts the model to new audiences without retraining the generator.
- **Global and local virality emerge from intermediate replies across rounds.** Both indicators are computed from pairwise paths among responses as a discussion unfolds. For instance, a brief open question carries few structural cues in its own wording, and deep branches form only after an early reply stakes out a concrete stance that draws follow-up replies beneath it. By generating these early replies explicitly, the simulator captures multi-round branching signals that our depth-aware tree generator then expands into a full cascade.

To support this analysis under identical tree supervision across all three datasets, we compare conditioning our same generator on direct BERT text embeddings (w/ Text Emb.), on $\mathrm{SV}_G$ and $\mathrm{SV}_L$ regressed from root text (w/ Predicted SV), and on a uniform flow schedule $\kappa(s, d) = s$ (w/o Depth Path):

|Variant|Cite MMD↓|Cite $W_1(\ell)$↓|Cite $W_1(\Delta)$↓|Comm MMD↓|Comm $W_1(\ell)$↓|Comm $W_1(\Delta)$↓|Repo MMD↓|Repo $W_1(\ell)$↓|Repo $W_1(\Delta)$↓|
|-|-|-|-|-|-|-|-|-|-|
|EditTPP|0.0506|0.3384|0.0008|0.3595|1.4987|0.0235|0.1381|0.9373|0.0130|
|w/o Condition|0.0180|0.0854|0.0005|0.0629|0.2837|0.0101|0.0377|0.2877|0.0089|
|w/ Text Emb.|0.0226|0.2267|0.0014|0.0559|0.1562|0.0120|0.0873|0.5631|0.0275|
|w/ Predicted SV|0.0228|0.2399|0.0015|0.0581|0.1102|0.0119|0.0862|0.5588|0.0268|
|w/o Depth Path|0.0258|0.3096|0.0020|0.0679|0.2702|0.0121|0.1248|0.6694|0.0347|
|CasT$^2$|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043|

> W5: Cross-domain generalization

**Zero-shot generator transfer without retraining is naturally bounded by domain similarity, while our $(\mathrm{SV}_G, \mathrm{SV}_L)$ space provides a shared bridge where propagation mechanisms align**:

- **Distant propagation regimes should not be transferred blindly.** In Figure 3, cascades across domains form a nearly linear band ordered by their underlying mechanisms: academic citations cluster near the origin as short, shallow, star-shaped links around the root, whereas social cascades extend further along the band through nested discussions or repost chains. Directly applying a frozen generator across distant regimes with very different scales and timescales is therefore inherently inappropriate, while aligned social domains transfer effectively.
- **Target-domain persona simulation bridges platform and language differences.** Even across English Comment and Chinese Repost, simulating target-domain personas maps each post into the shared, language-agnostic $(\mathrm{SV}_G, \mathrm{SV}_L)$ space.

To support this point, we compare zero-shot transfer against sequence generation baselines and include post-transfer tree structure metrics on Comment and Repost:

|Zero-shot transfer|MMD↓|$W_1(\ell)$↓|$W_1(\Delta)$↓|$W_1(\mathrm{SV})$↓|$W_1(\Delta t)$↓|
|-|-|-|-|-|-|
|Comment $\to$ Repost, IFLTPP + G-R|0.1617|0.6645|0.0230|0.777|0.042|
|Comment $\to$ Repost, PSDiff + G-R|0.0759|0.4609|0.0229|2.244|0.055|
|Comment $\to$ Repost, EditTPP + G-R|0.2279|1.1240|0.0193|5.227|0.070|
|Comment $\to$ Repost, CasT$^2$|0.0305|0.2358|0.0015|0.392|0.037|
|Repost $\to$ Comment, IFLTPP + G-R|0.1235|0.3482|0.0105|0.459|0.155|
|Repost $\to$ Comment, PSDiff + G-R|0.0550|0.2324|0.0061|1.028|0.120|
|Repost $\to$ Comment, EditTPP + G-R|0.1463|0.7276|0.0061|2.239|0.133|
|Repost $\to$ Comment, CasT$^2$|0.1780|0.4405|0.0079|0.428|0.095|

We kindly ask you to consider raising your score if your concerns are resolved.
