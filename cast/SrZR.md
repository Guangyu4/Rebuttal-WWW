Thank you for your thoughtful review and for recognizing the value of modeling propagation structure jointly with event times. Below we address your concerns one by one.

> W1 & Q1: Validity of the probability path in tree space

Following edit-based flow matching [1, 2], Eq. (5) mixes noise and data independently at each position, so a child may indeed switch to data before its parent does. However, **such states need no repair and still remain valid trees**:

- **Flow matching only requires its final samples to be valid.** Intermediate states serve as inputs from which the model learns the edits toward data. Discrete diffusion and flow matching on graphs likewise noise each node and edge independently, so their intermediate graphs need not be valid either [3, 4].
- **Our intermediate states still form valid trees.** A child keeps its recorded parent time and links to the nearest earlier event matching it. An early child thus attaches to an existing predecessor until its data parent arrives and then links to it exactly, so the state converges to the data tree at $s = 1$. At test time, generation only grows new nodes from existing ones through structure-preserving edits.
- **Independent mixing also gives every edit rate a closed form along this path.** Since trees vary in size, noise and data are aligned by position, and each unaligned slot supervises an insertion or deletion with weight $\partial_s \kappa / (1 - \kappa)$, exactly the rate at which Eq. (5) switches it to data. Waiting on parents would couple all positions and lose this closed form, while our depth schedule already brings shallow events in earlier on average, matching how cascades grow stochastically from the root outward.

As for the depth cap $D$, we set it to the maximum depth of each dataset, so **data trees are never truncated** and their recorded depths always match their actual depths. The cap only affects noise trees and generated branches deeper than any observed cascade, where the depth index merely feeds the depth embedding. The output tree is reconstructed solely from parent timestamps, so this bound never distorts the actual tree structure. We'll clarify this in the paper.

[1] Edit Flows: Variable Length Discrete Flow Matching with Sequence-Level Edit Operations NeurIPS'25

[2] Edit-Based Flow Matching for Temporal Point Processes ICLR'26

[3] DiGress: Discrete Denoising Diffusion for Graph Generation ICLR'23

[4] DeFoG: Discrete Flow Matching for Graph Generation ICML'25

> W2 & Q2: Construction of propagation trees

Our pipeline assigns every node a unique parent, and missing links are rare:

- Each comment or repost records a unique parent through reply identifiers or repost chains, so only Citation needs a rule. We run breadth-first search from the root and **select the cited paper closest to the root** as the parent, with ties going to the earliest-published paper and then to the one cited first in the text.
- Missing parents and truncated chains **rarely occur, owing to how each corpus records links**. APS is an archival corpus without deleted papers, and our search only traverses intact in-corpus citations. Weibo embeds the forwarding chain in each repost even if an earlier post is deleted, and Pushshift Reddit keeps deleted comments with their reply links intact. The rare scraping gaps on Reddit are attached to the root.

Moreover, switching among candidates at the same distance preserves every node's depth. CasT$^2$ also remains robust when 20% of parent links are randomly rewired in Appendix C, a far stronger perturbation than any change of tie-breaking, so **different rules would not affect our conclusions**. We'll add these details to the paper.

> W3: Content-based control of propagation structure

Beyond Repost, the CTTP retrieval in Appendix A already tests on all three datasets whether each root text identifies its own generated cascade, where CasT$^2$ comes closest to real cascades. Indeed, the per-root correlations on Repost are modest. However, **root content genuinely steers the structure of each cascade**, and our small-scale simulation effectively guides large trees:

- **(Role of root content) CasT$^2$ is the first to make root content an effective condition for whole propagation trees.** How far content governs propagation has long been debated, as studies at scale report that content features add little beside structural and temporal ones [5], while others attribute virality to the content itself [6]. Our conditioning stands with the second line and turns the root text into a structural signal that drives tree generation.
- **(Per-root control) Table 7 tests whether each cascade follows its own root.** Once shuffled root texts break this pairing, every correlation drops to near zero. The modest absolute values on Repost come from shallow broadcasts within a narrow depth range and a single noisy realization per root [7], while removing the condition clearly hurts the deeper Comment trees in Table 3.
- **(Small to large) Per-domain standardization aligns small simulations with the scale of real cascades.** SV is at most weakly correlated with size in real cascades [8], so it mainly carries branching shape, while the generator learns its remaining link to size from conditions computed on real training trees. With a fixed agent pool, simulated SV differs across roots only in how agents respond, and standardizing it within each domain maps this difference onto the real conditions from which AdaLN learns full-scale insertion and deletion rates. In Figure 5, generated trees thus grow far beyond the agent pool, yet keep a flat broadcast for fake news and a deep chain for real news of similar size.

[5] Can Cascades Be Predicted? WWW'14

[6] What Makes Online Content Viral? JMR'12

[7] Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market Science'06

[8] The Structural Virality of Online Diffusion Management Science'16

> W4 & Q3: Controlled ablations and the role of the agent simulator

A text model can indeed replace the simulation and condition our generator, though without comparable performance. Since existing generation baselines output flat sequences without parent links, every variant below shares the same tree supervision as CasT$^2$. We first isolate the probability path, where w/o Depth Path only replaces the depth-aware schedule with a uniform $\kappa(s, d) = s$, unlike the DDPM variant:

Variant|Cite MMD↓|Cite $W_1(\ell)$↓|Cite $W_1(\Delta)$↓|Comm MMD↓|Comm $W_1(\ell)$↓|Comm $W_1(\Delta)$↓|Repo MMD↓|Repo $W_1(\ell)$↓|Repo $W_1(\Delta)$↓
-|-|-|-|-|-|-|-|-|-
EditTPP|0.0506|0.3384|0.0008|0.3595|1.4987|0.0235|0.1381|0.9373|0.0130
w/o Depth Path|0.0258|0.3096|0.0020|0.0679|0.2702|0.0121|0.1248|0.6694|0.0347
CasT$^2$|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043

Our tree generator surpasses its flat-sequence counterpart EditTPP, while a uniform schedule degrades every metric, so **bringing shallow events in earlier matches how cascades actually grow**. We then keep this generator and replace the simulated condition, either with no condition at all (w/o Condition), with BERT embeddings of the root text (w/ Text Emb.), or with $\mathrm{SV}_G$ and $\mathrm{SV}_L$ regressed from it (w/ Predicted SV):

Variant|Cite MMD↓|Cite $W_1(\ell)$↓|Cite $W_1(\Delta)$↓|Comm MMD↓|Comm $W_1(\ell)$↓|Comm $W_1(\Delta)$↓|Repo MMD↓|Repo $W_1(\ell)$↓|Repo $W_1(\Delta)$↓
-|-|-|-|-|-|-|-|-|-
w/o Condition|0.0180|0.0854|0.0005|0.0629|0.2837|0.0101|0.0377|0.2877|0.0089
w/ Text Emb.|0.0226|0.2267|0.0014|0.0559|0.1562|0.0120|0.0873|0.5631|0.0275
w/ Predicted SV|0.0228|0.2399|0.0015|0.0581|0.1102|0.0119|0.0862|0.5588|0.0268
CasT$^2$|0.0089|0.0720|0.0002|0.0232|0.0488|0.0011|0.0304|0.1934|0.0043

The simulation improves every metric over w/o Condition, while both text-based variants fall far behind CasT$^2$ and even trail w/o Condition on Citation and Repost. This gap reflects how **our agent society models explicit audience interactions** beyond the root text:

- **(Multi-round dynamics) $\mathrm{SV}_G$ and $\mathrm{SV}_L$ emerge from intermediate replies across rounds.** A brief open question carries few structural cues in its own wording, and deep branches form only after an early reply takes a concrete stance that draws follow-up replies. By generating these early replies explicitly, the simulator captures branching signals that the root text alone cannot reveal.
- **(Cost) This benefit comes at a modest cost, together with interpretable outputs.** Since training conditions are computed from observed trees, the simulation runs only once per test root, and a compact persona pool keeps its token cost low in Figure 4. Grounded in real user personas and Hawkes-excited exposure, the agents also produce inspectable micro-trees with actual replies, and swapping the persona bank adapts CasT$^2$ to new audiences without retraining the generator.

> W5: Cross-domain generalization

Indeed, zero-shot transfer without retraining the generator is naturally bounded by how close the propagation mechanisms of two domains are. However, our $(\mathrm{SV}_G, \mathrm{SV}_L)$ space provides **a shared bridge wherever these mechanisms align**. On Comment and Repost, we compare zero-shot transfer against sequence generation baselines and report tree structure metrics after transfer:

Zero-shot transfer|MMD↓|$W_1(\ell)$↓|$W_1(\Delta)$↓|$W_1(\mathrm{SV})$↓|$W_1(\Delta t)$↓
-|-|-|-|-|-
Comment→Repost, IFLTPP + G-R|0.1617|0.6645|0.0230|0.777|0.042
Comment→Repost, PSDiff + G-R|0.0759|0.4609|0.0229|2.244|0.055
Comment→Repost, EditTPP + G-R|0.2279|1.1240|0.0193|5.227|0.070
Comment→Repost, CasT$^2$|0.0305|0.2358|0.0015|0.392|0.037
Repost→Comment, IFLTPP + G-R|0.1235|0.3482|0.0105|0.459|0.155
Repost→Comment, PSDiff + G-R|0.0550|0.2324|0.0061|1.028|0.120
Repost→Comment, EditTPP + G-R|0.1463|0.7276|0.0061|2.239|0.133
Repost→Comment, CasT$^2$|0.1780|0.4405|0.0079|0.428|0.095

- **Target-domain persona simulation bridges platform and language differences.** Even from English Comment to Chinese Repost, simulating target-domain personas maps each post into the shared, language-agnostic $(\mathrm{SV}_G, \mathrm{SV}_L)$ space, where **CasT$^2$ leads on every metric**.
- **Distant propagation regimes should not be transferred blindly.** In Figure 3, cascades form a nearly linear band ordered by their mechanisms, from shallow citations near the origin to deeper social cascades further along. Citation and social cascades also differ greatly in scale and timescale, and a generator trained on single-branch reposts rarely learns multi-branch comments. From Repost to Comment, some baselines thus match the event sequences more closely, yet CasT$^2$ still preserves the tree structure best.

We kindly ask you to consider raising your score if your concerns are resolved.
