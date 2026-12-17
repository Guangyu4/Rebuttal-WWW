> W1. Unfortunately, besides the claims, the paper is generally poorly written. I had great difficulty following the paper. I had trouble understanding terms like "hatched users," "tasks," etc. I also had trouble following many of the numbers in the Experiments section. For example, Section 4 opens with "WhoAct contains 2,791 questions, with about 100 questions per task." I thought a "task" was a question, at least based on Table 2. So what is a "question" in this context? Many terms overlap, which makes it difficult to keep concepts straight.

> W2. It is unclear why the SQL queries need to be LLM-generated for each question. Table 2 defines 27 task templates. A small set of hand-written, tested queries applied to each cascade would seem to suffice. With a separate, bespoke SQL query generated for each task and each cascade, the benchmark's "answer key" is never validated. Furthermore, the back-translation task does not establish correctness, either. Embedding similarity only measures whether two questions are semantically similar; it does not indicate whether a query computes the quantity you want. BERT is also not trained for sentence-level similarity; alternatives such as Sentence-BERT would likely work better for this task.

> W3. As the author(s) position WebAct as a resource, it is concerning that they wrote bespoke SQL queries without human verification or validation. Besides the manual inspection, which is not described in detail (see my question below), there does not appear to be any human validation or verification in the pipeline.

> W4. The paper presents essentially no substantive findings from this exercise. I understand the paper aims to study LLM behavior on this topic, but even then, the reported results seem thin. For example, for several LLMs, L3 actually scores higher than L2 or even L1, meaning the depth effect is not a general phenomenon. What did this exercise tell us about the three social media platforms? Were there substantive differences between the Chinese platform and the two primarily English-speaking platforms?

> W5. It is not clear to me whether social scientists would simply input a graph and ask an LLM to analyze it directly. Given that LLMs are now very strong coders, most social scientists would ask it to write a SQL query to answer a substantive question of interest. This may be out of scope for this paper as written, but another approach would be to design a query tool for the LLM, allowing it to run as many queries as needed and then submit a structured answer.

> Q1. For an edge E_i, how far back does it go?

> Q2. Were queries generated per question or per task? Again, it is unclear to me what the difference was between a "question" and a "task."

> Q3. It is described in the paper that the 0.7 level was picked using "manual inspection," but what did this manual inspection process look like? Section 4.5 is thin on these details.

> Q4. What were the rejection, retry, and drop statistics like for the verification loop?
