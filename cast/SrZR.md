Thank you for your thoughtful review. Our responses are below.

> W1 & Q1: Validity of the probability path in tree space

Although Eq. (5) lets a child switch to data before its parent, **the resulting states require no repair**.

- **Flow matching only requires its final samples to be valid.** Intermediate states serve to learn edits toward data, and discrete diffusion [1] and flow matching on graphs [2] likewise noise nodes and edges independently.
- **Nevertheless, our intermediate states remain valid trees.** Each child links to the predecessor closest to its recorded parent time until its true parent appears, recovering the exact data tree at s=1.
- Enforcing an explicit order of switches would instead **break noise independence across positions** and the closed-form edit rates with it.

D is each dataset's maximum observed depth, so **data trees are never truncated**; beyond it the cap only shifts the embedding index.

[1] DiGress: Discrete Denoising Diffusion for Graph Generation ICLR'23

[2] DeFoG: Discrete Flow Matching for Graph Generation ICML'25

> W2 & Q2: Construction of propagation trees

Our construction guarantees a unique parent for every non-root node.

- The initial APS release [3] **already maps each reference to its cited paper**, and breadth-first search selects the cited paper closest to the root, breaking ties by publication date and then by reference order. Weibo and Reddit give parents directly through repost chains and reply IDs.
- All three datasets are archival, and **cascades with missing root content were filtered out before our preprocessing**. Weibo and Pushshift retain forwarding chains and reply links even after deletion, and rare gaps arise only in Reddit scraping, where affected nodes attach to the root.

Randomly rewiring 20% of parent links moreover **leaves our conclusions unchanged (Appx. C)**. We'll add these details to the paper.

[3] APS Data Sets for Research

> W3: Content-based control of propagation structure

How far content governs propagation has long been debated: studies at scale find that content features add little beside structural and temporal ones [4], while others attribute virality to content itself [5]. CasT² stands with the second line, and its simulate-then-generate paradigm is **the way to make root content an effective driver of whole propagation trees**:

- **(Per-root alignment)** Appx. A tests whether each root text retrieves its own generated cascade, where CasT² comes closest to the real-cascade bound on all three datasets, and shuffling root texts drops every correlation in Table 7 to near zero. The modest values on Repost reflect the narrow depth range of shallow broadcasts and a single realization per root.
- **(Small to large)** We standardize SV within each domain, so the generator reads where each root ranks rather than the absolute scale of the simulation. SV correlates only weakly with size [6] and mainly carries branching shape, while the cascades in Figure 5 reach over a hundred events and still follow their root content.

[4] Can Cascades Be Predicted? WWW'14

[5] What Makes Online Content Viral? JMR'12

[6] The Structural Virality of Online Diffusion Management Science'16

> W4 & Q3: Controlled ablations and the role of the agent simulator

We first **isolate the probability path**: w/o Depth Path replaces the depth-aware schedule with a uniform κ(s,d)=s, unlike the DDPM variant:

Variant/MMD↓|Cite|Comm|Repo
-|-|-|-
EditTPP|0.051|0.360|0.138
w/o Depth Path|0.026|0.068|0.125
CasT²|**0.009**|**0.023**|**0.030**

Our tree generator surpasses its flat-sequence counterpart EditTPP, and a uniform schedule is worse everywhere, so **bringing shallow events in earlier matches how cascades grow**. We then ask whether text-derived signals can replace the simulation:

Variant/MMD↓|Cite|Comm|Repo
-|-|-|-
w/o Condition|0.018|0.063|0.038
w/ Text Emb.|0.023|0.056|0.087
w/ Predicted SV|0.023|0.058|0.086
CasT²|**0.009**|**0.023**|**0.030**

The simulation improves over w/o Condition everywhere, while both text variants trail even that baseline on Citation and Repost, because **our agent society models audience interactions** beyond the root text.

> W5: Cross-domain generalization

Transfer depends on how well the source domain covers the target in our **shared latent space**, which is weaker for Repost → Comment and between Citation and Comment. Between Comment and Repost we compare both directions with sequence baselines:

Zero-shot|MMD↓|W₁(SV)↓
-|-|-
**Comm→Repo**|||
IFLTPP+G-R|0.162|0.78
PSDiff+G-R|0.076|2.24
EditTPP+G-R|0.228|5.23
CasT²|**0.031**|**0.39**
**Repo→Comm**|||
IFLTPP+G-R|0.124|0.46
PSDiff+G-R|0.055|1.03
EditTPP+G-R|0.146|2.24
CasT²|0.178|**0.43**

CasT² leads on every metric from Comment to Repost. In reverse, some baselines match the event distribution more closely, yet **CasT² preserves the tree structure best**.

We kindly ask you to consider raising your score if your concerns are resolved.
