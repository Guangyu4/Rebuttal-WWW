Thank you for recognizing the contribution of a new benchmark and for the constructive suggestions. Below we address your concerns one by one.

> W1: Reliability of the back-translation check

Thank you for raising this question. Indeed, cosine similarity alone cannot prove that a query computes what the question asks. However, **similarity only filters the queries, while the answer itself always comes from executing SQL**. Back-translation exposes a query that asks something else, since the translation LLM sees only the SQL and explains it in natural language [1], and Figure 3 in our main text already shows such a case. To measure how reliable this filter is, we randomly sample 100 retained questions, and two annotators verify each answer key against a reference query written by hand:

100 random questions|Answer key correct|Transcription correct
-|-|-
Share|TBD|TBD

[TBD: one sentence interpreting the table.] We'll add this verification to the paper.

[1] Explaining Structured Queries in Natural Language ICDE'10

> W2: In-context reasoning and agent-based exploration

We appreciate this forward-looking suggestion. Indeed, real social graphs can exceed the context window, and agents with SQL or graph tools would read them more precisely. However, **WhoAct evaluates what tools cannot replace**:

- **(Future outcomes) No tool returns what has not happened yet.** As Table 2 in our main text lists, over half of our tasks ask about interactions after the cutoff. Tools can retrieve the past, yet forecasting how users will act still requires reasoning over their identities and behavior.
- **(Reasoning about users) LLM-based social simulation and diffusion prediction rely on exactly this ability.** Agents read other users and their posts in context before deciding how to act [2], and diffusion models built on LLMs reason over user semantics directly [3]. Our related work already covers such tool-based benchmarks, and even with tools, graph agents remain weakest on open-ended questions [4].

Our cascades are also far smaller than whole platforms. As Table 1 in our main text reports, the largest instance contains 5,411 users, which fits the context windows of all evaluated models. Our relational database and verified queries directly support tool-using agents, and combining tools with in-context reasoning is **a new direction that WhoAct opens to the community**.

[2] Generative Agents: Interactive Simulacra of Human Behavior UIST'23

[3] LLM-Driven Semantic ID for Information Diffusion Prediction WWW'26

[4] GABench: A Comprehensive Benchmark for Evaluating LLM Agents on Graph Analysis Tasks arXiv'26

> W3: Usefulness of the benchmark

Thank you for this candid question. Indeed, WhoAct does not aim to measure general reasoning. However, its focus reflects **a central question of Web research**, namely who users identify with and how they act. As Table 1 in our main text shows, research on group identity and on information cascades increasingly draws on each other, and LLMs now drive both lines:

- **(Real applications) Many Web applications depend on reasoning about users in cascades.** LLM-based diffusion prediction [3] and social simulation [5] require exactly this ability, and WhoAct is the first benchmark to evaluate it on real cascades.
- **(Unique insight) WhoAct reveals what general benchmarks cannot.** Our main text already shows that newer or larger models do not consistently perform better in Section 4.2, and that more reasoning effort does not reduce errors on social graphs in Section 4.7. The identity test in Section 4.3 further shows how much LLMs draw on group identity.

[5] OASIS: Open Agent Social Interaction Simulations with One Million Agents arXiv'24

> W4: Details of the perturbations

We apologize for omitting these details. As Section 4.4 in our main text describes, we randomly sample 300 questions and perturb the answers of GPT-6.1 Sol in the four ways of Table 5, each at strengths of 5%, 10%, 15%, 25% and 50%:

- **Drop entities** removes the given share of entities from the answer.
- **Shuffle order** randomly swaps the given share of positions in a ranking.
- **Shift counts** changes every count by the given share of its value.
- **Fake IDs** replaces the given share of entity IDs with IDs absent from the input.

Only the answer fields change, while the explanation stays the same. We'll add these details to Section 4.4.

> W5: Clarity of LLM roles

Thank you for this helpful suggestion. Indeed, WhoAct is not a text-to-SQL benchmark, since the evaluated LLMs answer in free text, and SQL is used only to compute the ground truth. The five roles fall into two stages:

- **(Construction) Three LLMs build the benchmark offline.** The question LLM writes each question, the SQL LLM computes its answer, and the translation LLM checks the query.
- **(Evaluation) Two LLMs take part in testing.** The evaluated LLM answers each question in free text, and the reader LLM transcribes the answer into fields for exact scoring.

Figure 1 and Section 3 in our main text describe the construction stage, while Section 4.1 introduces the reader LLM. We'll name the five roles in Figure 1, separate the two stages in the Introduction, and move the reader LLM to Section 3.
