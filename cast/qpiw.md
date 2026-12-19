Thank you for your positive assessment and for recognizing both our framework and our benchmark. Below we address your concerns one by one.

> W1: Analysis of the collected cascades

Our main text mainly compares CasT²-1.4M with existing datasets in Table 1. However, its three domains also differ markedly from one another, since each follows its own propagation mechanism:

Domain|Corpus|Cascades|Mean size|Mean max depth|Mean SV|Median window|Mean root length
-|-|-|-|-|-|-|-
Citation|APS|229,610|2,957|5.93|6.70|4,006 d|889 chars
Comment|Pushshift Reddit|456,602|30.2|4.35|3.00|22.6 h|391 chars
Repost|Weibo-COV|752,549|63.6|2.24|2.10|1.2 d|179 chars

The three domains thus span cascades from tens to thousands of events, from shallow repost broadcasts to deep citation trees, and from hours to years, with root texts in English and Chinese. Beyond these statistics, we examine individual cascades and the quality of their trees:

- **(Representative examples) Appx. D already presents a representative root text from each domain.** Each cascade pairs such a real root text with its complete tree, as below:

Domain|Root content, abridged|Size|Max depth|SV
-|-|-|-|-
Citation|Curvature corrections to the Casimir–Polder interaction near a gently curved surface|5,000|9|11.22
Comment|"WORSE THAN NDAA AND SOPA, this needs attention NOW."|57|6|3.16
Repost|A post argues against prescribing amoxicillin for a three-day sore throat|97|1|1.98

- **(Tree quality) Our trees are built from links recorded by each platform, i.e., citations, reply identifiers and repost chains.** Table 5 shows why this matters: even on true event times, inferring parents from timing alone loses much of the tree structure.
- **(Content alignment) Root texts and their trees are strongly aligned.** In Appx. A, real cascades are retrieved from their root texts far more accurately than LLM-annotated text–series pairs in prior work [1].

We'll add these statistics and examples to the appendix.

[1] VerbalTS: Generating Time Series from Texts ICML'25

> W2 & Q1: More capable LLMs for simulation

Figure 4 in our main text already examines how the simulation scales with Qwen3-8B. Following your suggestion, we further replace Qwen3-8B with the frontier GPT-6.3-Astra through its API on Comment, and keep the generator and all other settings unchanged:

Comment|MMD↓|W₁(ℓ)↓|W₁(Δ)↓
-|-|-|-
Qwen3-8B|0.0232|0.0488|0.0011
GPT-6.3-Astra|0.0230|0.0467|0.0010

The frontier LLM brings only a marginal gain, so **CasT² does not depend on a frontier LLM**. This follows from where the LLM enters our framework:

- **(Performance and ablations) The LLM only needs to place each root in the space of $\mathrm{SV}_G$ and $\mathrm{SV}_L$.** The generator learns full-scale cascades from conditions computed on observed trees, so a stronger LLM only refines this position and requires no retraining. The backbone ablations in Table 3 do not involve the LLM at all, and most condition ablations replace the simulated conditions with none or random values, so **their conclusions do not change with the LLM**.
- **(Simulation, not text understanding) The gain comes from the interactions, not from reading the root more closely.** Conditioning the same generator directly on BERT embeddings of the root text, or on $\mathrm{SV}_G$ and $\mathrm{SV}_L$ regressed from it, falls far behind CasT² and even trails no condition at all on Citation and Repost.
- **(Agent scaling) Larger pools would still bring diminishing returns.** Oversized pools converge onto homogeneous responses as agents read and imitate earlier ones, and such conformity persists even in frontier LLMs [2]. Meanwhile, API pricing makes every additional agent more costly, so a compact pool remains the most economical choice.

[2] Do as We Do, Not as You Think: the Conformity of Large Language Models ICLR'25
