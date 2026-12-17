> W1. One LLM generates and evaluates the whole benchmark. GPT-6.1 Sol creates the questions, SQL answers, and back-translated ones, and transcribes each model answer as well (Section 4.1). It is also among the evaluated models.

> W2. Human validation of ground truth is not conducted. The only verification is BERT similarity of SQL answer and question above 0.7 threshold, determined from a single example (Section 4.5, Fig 3)

> W3. the identity test does not prove what is claimed in the title. the shuffle of identity edges changes the input, hence any model that reads the input should provide a new response (Section 4.3). Here 'identity' includes prior-interactions edges and Louvain communities, that also belong to the graph structure.

> W4. Difficulty levels do not stand in results. L3 questions often get a higher score than L2 or L1. For instance, Claude-Opus-5.5 on Twitter history: 64.5 and 100.0 respectively (Table 3). There are roughly 100 questions per cell, a single test run without confidence intervals.

> W5. There is not a single non-LLM baseline. Future tasks are cascade prediction, however neither any graph-based cascade model from Table 1a nor a simple heuristic is evaluated.

> W6. Overall, the idea of the benchmark seems to be good, however the ground truth validation is done based on one unverified LLM pipeline, and the main claim related to identity is not much different from the statement by definition.

> Q1. How many SQL answers are right according to the verification by a human?

> Q2. How a simple heuristic baseline performs on the future tasks?

> Q3. Why L3 tasks usually get a higher score than L1 or L2, despite the growth in the number of reasoning steps?

> S1. Human verification of a sample of SQL answers and question should be done, along with an error rate.

> S2. A different model should be used for the reading answer part or parsing with rules should be applied.

> S3. Simple baselines should be introduced for future tasks, e.g., "most descendants so far", or a trained cascade predictor. - Confidence interval and rationale of L3 being easier than L1 should be reported.

> S4. The identity test should be redesigned to make the test independent from it, then compare its contribution.
