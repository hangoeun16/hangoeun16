# Hi, I'm Summer!

I'm an AI Development Engineer at American Technology Initiative, with an M.S. in Computational Analysis and Public Policy from the **University of Chicago** and a B.A. in Mathematics from **Grinnell College**. I build AI-powered systems, machine learning pipelines, and evaluation frameworks, with a particular interest in LLM behavior and long-horizon human–AI interaction.

[Website](https://hangoeun16.github.io/) · [Research Blog](https://hangoeun16.github.io/blog/) · [LinkedIn](https://www.linkedin.com/in/goeun-summer-han/) · [Email](mailto:han.goeun16@gmail.com)

---

### Research & Publications

- [**Clinical Graph-JEPA**](https://arxiv.org/abs/2608.22583) *(Co-author, Chicago Booth 2026 Workshop on World Models — Accepted)*  
  Co-authored a paper on a JEPA model that refines clinical knowledge graphs from MIMIC-IV, where entity-grounded note injection improved leave-one-out MRR from 0.364 to 0.477 (+31%). Led downstream evaluation design, prototyped a RAGAS LLM-as-a-judge harness with a binary hallucination check, and audited 16 candidate metrics from six papers, excluding three that lacked evidence of measuring graph correctness.

- **Correct at First: Within-Response Name Inconsistency in Long-Form Human–AI Storytelling** *(Independent Research, Under Review — LaTeCH-CLfL at EACL 2027)*  
  Investigated entity consistency across ~2 million characters of bilingual storytelling. Designed an exact permutation test for within-response name drift, finding the established spelling first in 93 of 100 mixed-spelling responses against an expectation of 62.48, while all 759 English mentions remained error-free. [Related Blog Post](https://hangoeun16.github.io/blog/2026/henry-henzy/)

- [**Independent LLM Behavior Research**](https://hangoeun16.github.io/blog/)  
  Investigating numerical repetition, entity drift, linguistic consistency, and temporal reasoning across 1,400+ Korean-language storytelling conversations. Recent work includes [numerical convergence](https://hangoeun16.github.io/blog/2026/the-curious-case-of-827/), [local numerical dependence](https://hangoeun16.github.io/blog/2026/numbers-have-neighbours/), and multilingual script intrusion across [38,542 responses](https://hangoeun16.github.io/blog/2026/after-the-screenshots/) and [4,061 conversation titles](https://hangoeun16.github.io/blog/2026/after-the-screenshots-part-ii/). Currently developing a Korean–Chinese–Japanese language-mixing benchmark.

---

### Featured Projects

- [**Clinical Knowledge Graph Extraction**](https://datascience.uchicago.edu/news/2026-ai-science-hackathon-tackles-real-world-scientific-challenges-using-ai/) *(Schmidt AI in Science Hackathon, 1st Place)*  
  Led the knowledge-base-free track, benchmarking prompts and combinations of six LLMs via OpenRouter with best-of-three majority voting and token cost and latency tracking, improving the composite score by 39% and entity F1 from 0.428 to 0.538. Co-built the winning 13-agent system using specialist agents, curator-guided prompts, and BGE-M3 canonicalization, achieving a 0.93 composite score.

- [**GunmanduParty (군만두파티)**](https://github.com/hangoeun16/gunmanduparty) *(UChicago Writing with AI Poster Session, 2nd Place)*  
  Built a Korean web novel reader simulator using BGE-M3 embeddings, KMeans clustering, and retrieval-augmented persona generation grounded in 804 real reader comments. Improved cross-work cosine similarity from 0.771 to 0.862 and validated persona generalization against a held-out novel. Built with FastAPI, React, and the Claude API. [Demo](https://www.youtube.com/watch?v=TWx_ACFiBuI)

- [**numerical-repertoire**](https://github.com/hangoeun16/numerical-repertoire) *([PyPI](https://pypi.org/project/numerical-repertoire/))*  
  Published an open-source Python package for extracting and testing numerical repetition in long LLM conversations using magnitude-controlled comparisons and conditional permutation tests. Screened 75,950 replies and found that nearby engagement counts were 2.22× and 2.64× as likely to match as distant counts across two long storytelling conversations.

- [**Sure for Sure**](https://github.com/hangoeun16/sure_for_sure) *(Abridge Hackathon)*  
  Built a 10-stage, FHIR-linked medication reconciliation pipeline with structured LLM extraction, deterministic evidence linking, contradiction detection, and a FastAPI human-review interface. Achieved 25/25 successful end-to-end live runs and 1.00 evidence-linking F1 on author-annotated claim fixtures. Includes 130 tests, including 16 runtime acceptance tests.

- [**KinGraph**](https://github.com/hangoeun16/kgraph-chatbot)  
  Built a temporal knowledge-graph chatbot that extracts characters, relationships, and attributes from natural language dialogue while preserving relationship histories across narrative time shifts. Refactored the original Neo4j architecture from ~12,600 to ~1,300 lines of Python using single-pass structured extraction, path-based kinship inference, FastAPI, and D3.js, with 135 offline tests.

- [**Monetary Tightening and U.S. Bank Fragility**](https://github.com/hangoeun16/p08_jiang_et_al_2024)  
  Built a dual-source pipeline over WRDS Call Reports and FFIEC CDR filings for 4,844 U.S. banks, replicating Jiang et al. (2024) mark-to-market loss and uninsured-deposit exposure estimates and extending them through 2025. Automated data retrieval and PDF reporting with PyDoit, Selenium, SQL, and LaTeX, validating outputs against published estimates through 21 tolerance-based pytest tests.

---

### Experience Highlights

- **American Technology Initiative — AI Development Engineer**  
  Built an automated evaluation harness for an LLM vendor search assistant using FastAPI, SearXNG, Ollama, and Qwen3. Designed a controlled 15-question × 3-run experiment where numbered citations reduced suspect claims from 38% to 24% (paired bootstrap 95% CI excluding zero). Audited 90 search experiments and prototyped a source-authority check matching 44 of 45 manual judgments.

- [**Data Science Clinic — Promega Corporation**](https://clinic.ds.uchicago.edu/projects/)  
  Built multimodal ML workflows for organoid quality control through an 18-step ETL pipeline integrating microscopy, metabolites, and survey data. Worked with ViT, CNN, LSTM, and LightGBM models on an A100 GPU cluster using SLURM and identified three root causes of replication gaps across four inherited models, including label inversion and inconsistent classification thresholds.

- [**Healthcare Analytics Lab — UChicago Medicine**](https://www.chicagobooth.edu/research/tolan/curriculum/healthcare-analytics-laboratory/2026-project-announcement/)  
  Queried and visualized 250+ GB of HIPAA-compliant Epic EHR data using SQL and Tableau. Co-developed the methodology for selecting approximately 30 representative oncologists, built scenario datasets for a Gurobi mixed-integer linear programming capacity model, and presented recommendations to clinical and executive stakeholders.

- **Procedural Equity in Chicago Building Code Enforcement — Lead Researcher**  
  Designed a study across 77 Chicago community areas, linking 2.9M+ inspection, 311, and hearing records into 225K case episodes in Python. Developed an absorbing Markov-chain metric to quantify disparities by enforcement stage, benchmarked Bayesian priors across 136,800 synthetic sparse-data evaluations, and encoded audit thresholds in an OWL 2 DL ontology.

- [**UChicago Data Science Institute — Research Mentor**](https://datascience.uchicago.edu/outreach/data-science-for-social-impact-network/summer-experience/2025/)  
  Led 25+ students across five applied NLP projects covering annotation design, prompt engineering, RAG, and cost-accuracy benchmarking. Guided a four-student team benchmarking 25 models on SEC Form 8-K debt classification, where a 1,000+ row blind test set exposed an F1 decline from 92–95% to 73–74% among top fine-tuned models and caught Phi misclassifying all 880 negatives.
