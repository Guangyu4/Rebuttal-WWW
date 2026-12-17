> W1. The root text reaches the generator only through SV_G and SV_L. Table 2's metrics don't change when these are shuffled across roots (Appendix B), so they can't tell whether a given post gets the right cascade. The per-root results are also weak (Table 7: ρ = 0.09 for SV). A baseline that predicts SV_G and SV_L directly from the text is missing.

> W2. Figure 4 contradicts Section 4.5 and the Conclusion. Going from 50 to 200–300 agents, MMD drops by roughly 3–4× on Citation and Repost and keeps falling on Comment. That makes the 50 agents used in the main experiments look like the worst setting.

> W3. Some key details are missing. It's not clear whether the training conditions are simulated for all ~1.15M training roots or computed from the real cascades. If it's the latter, there's a train/test mismatch, since SV depends on tree size. The loss is never written out, and it's also unclear how the cascade prediction baselines were run without early observations.

> Q1. Where do the training conditions come from, and what does the simulation cost overall?

> Q2. How does CasT² do if SV_G and SV_L come from a simple text model, or if it's conditioned on a text embedding instead?

> Q3. Why 50 agents, given Figure 4? What do the Table 2 results look like with 200–300?
