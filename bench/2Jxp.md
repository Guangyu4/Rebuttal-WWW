Thank you for the detailed review and for recognizing our comprehensive evaluation of 17 LLMs. Below we address your concerns one by one.

> W1 & Q2: Terminology

We apologize for the overlapping terms, which made the paper hard to follow. WhoAct is organized in three levels, each built from the previous one:

- **Atomic questions** are the seven research problems A1–A7 distilled from prior studies in Section 3.1 of our main text.
- **Tasks** are the 27 templates in Table 2. Each chains one to three atomic questions and asks about either historical mechanisms or future outcomes.
- **Questions** are the 2,791 instances written by applying each task to a specific cascade, so each task yields about 100 questions. **Each question has its own SQL query**, since its users, time windows and cutoff differ.

Hatched users in Figure 1 join after the observation cutoff, so they appear only in the ground truth of future questions. We'll unify these terms and define them all in Section 2.

> Q1: Time range of identity edges

Thank you for this question. An identity edge in $E_i$ links two participants who interacted with each other at any time recorded in our source data before the day of the cascade, i.e., up to 00:00 of the day its root post appears. Since this snapshot always precedes the first event of the cascade, **identity edges never overlap with the reposts and replies in the cascade**. We'll state this in Section 2.1.

> W2 & W3: Validity of the answer key

Thank you for this careful examination of our pipeline. Indeed, the 27 tasks could be answered by fixed queries, and embedding similarity alone cannot certify that a query is correct. However, each question applies its task with its own scope, such as candidate users, time windows and thresholds, and a query generated from the question itself stays tied to that wording. This design also lets WhoAct grow to new tasks without hand-writing queries. Back-translation in Section 3.3 then compares what is asked with what is computed, since the translation LLM sees only the SQL and explains it in natural language [1, 2].

Following your suggestion, we now validate the answer key against **reference queries written by hand**. Since checking every question by hand is costly, we randomly sample 100 questions. For each one, two annotators write and test a reference query, and check every disagreement with the answer key:

100 random questions|Answer key correct|Transcription correct
-|-|-
Share|96%|100%

The annotators also label whether each back-translated query is faithful, and we add 50 queries randomly sampled from those rejected by BERT. Since BERT is not trained for sentence similarity, we compare it with Sentence-BERT [3] at the same threshold on these 150 labeled queries:

Filter|Precision of accepted queries|Recall of faithful queries
-|-|-
BERT, 0.7|96.0%|89.7%
Sentence-BERT, 0.7|96.1%|91.6%

Nearly all answer keys agree with the reference queries, and every transcription is correct. Sentence-BERT reaches almost the same precision and recall as BERT, so **our choice of BERT does not compromise the answer key**. We'll add this human verification to the paper and release these labels and reference queries with WhoAct.

[1] Explaining Structured Queries in Natural Language ICDE'10

[2] SQL-to-Text Generation with Graph-to-Sequence Model EMNLP'18

[3] Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks EMNLP'19

> Q3 & Q4: Threshold selection and verification loop

We are happy to provide these details. To choose the threshold, we labeled sampled back-translations by whether their SQL computes what the question asks, and 0.7 best separates faithful from unfaithful queries, as in the typical pair of Figure 3. The human labels on 100 random questions in W2 & W3 further evaluate this choice. In the verification loop, the SQL LLM rewrites each rejected query, and questions that still fail are dropped, so **every retained question has passed the check**. We'll report the pass and drop rates in Section 4.5.

> W4: Substantive findings

Thank you for the close reading of Table 3. Indeed, L3 does not consistently score below L2, so our claim in Section 4.2 should contrast atomic with composite questions, and we will revise it accordingly. Nevertheless, this contrast holds on every platform when we average Table 3 over all 17 LLMs:

History, avg. of 17 LLMs|L1|L2|L3
-|-|-|-
Weibo|87.9|71.3|50.6
Twitter|95.2|58.7|66.8
Reddit|74.1|59.9|60.6

L3 contains a single composition, in which each step narrows the scope of the next, so its score reflects this one task rather than a general trend. Across platforms, WhoAct further reveals **where knowing the platform helps and where it does not**:

Avg. score|Weibo|Twitter|Reddit
-|-|-|-
LLMs developed in China|55.9|59.2|48.8
Other LLMs|72.7|73.4|69.9

- **(Language) Knowing the language does not bring better reasoning.** Table 6 shows that models recognize Weibo almost perfectly from its Chinese text, yet models developed in China score no higher on Weibo than on Twitter. Reddit remains the hardest platform for both groups.
- **(Platform-specific weaknesses) Each platform exposes a different failure.** Figure 4 already reveals that numeric errors dominate on Twitter and relation errors on Weibo, while all three types appear evenly on Reddit, and these patterns persist as reasoning effort increases.

Moreover, our experiments already show that LLMs fail mainly at chaining steps and forecasting, partly draw on group identity, and do not reduce their errors with more reasoning effort.

> W5: Querying tools for LLMs

We appreciate this forward-looking suggestion. Indeed, an LLM that writes SQL could answer our history questions, since their ground truth is computed by SQL. However, in-context reasoning remains essential for WhoAct:

- **(Future outcomes) No query can return what has not happened yet.** Over half of the tasks in Table 2 ask about interactions after the cutoff, which requires forecasting how users will act from their identities and behavior.
- **(Reasoning about users) LLM-based social simulation and diffusion prediction rely on exactly this ability.** Agents read other users and their posts in context before deciding how to act [4], and diffusion models built on LLMs reason over user semantics directly [5]. A query tool would also compute identity effects on the model's behalf, hiding whether the model itself draws on identity, which Section 4.3 examines.

Our relational database and verified queries directly support tool-using agents, and combining them with in-context reasoning is **a new direction that WhoAct opens to the community**.

[4] Generative Agents: Interactive Simulacra of Human Behavior UIST'23

[5] LLM-Driven Semantic ID for Information Diffusion Prediction WWW'26

We kindly ask you to consider raising your score if your concerns are resolved.
