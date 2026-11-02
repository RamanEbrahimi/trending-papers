# Citation Trend Finder

Find papers that are gaining traction recently, regardless of original publication date. Powered by OpenAlex.

## Usage

- Install deps:
  ```bash
  pip install -r requirements.txt
  ```
- Run weekly (or on demand):
  ```bash
  python trending.py --days 90 --max-citing-works 2000 --top-k 50
  ```
- Search a specific topic:
  ```bash
  python trending.py --topic "graph neural networks" --days 120 --top-k 50
  ```
- Optional: set your contact email for OpenAlex etiquette
  ```bash
  export OPENALEX_MAILTO="you@example.com"
  ```

You can also set defaults in `config.yaml` (see that file for fields).

### Project structure

- **`trending.py`**: Main script. Fetches recently published works from OpenAlex, aggregates which prior works they reference in the last N days, ranks trending papers, and updates `README.md`.
- **`config.yaml`**: Default parameters (days window, per-page, top-k, topic/concept filters, mailto). CLI flags override these.
- **`requirements.txt`**: Python dependencies.
- **`.github/workflows/trending.yml`**: Weekly GitHub Actions workflow that runs the script and commits README updates.
- **`README.md`**: Usage docs and an auto-updated section with the current trending table between markers.

### What’s included

- **Automated weekly refresh**: The workflow runs every Monday 06:00 UTC and commits changes to `README.md`.
- **Topic-specific search**: `--topic "..."` biases the recent citing works to that topic. You can also scope by **`--concept-id`** (OpenAlex concept) for stricter scoping.
- **Robust fetching**: Retries with exponential backoff; polite usage via `OPENALEX_MAILTO`.
- **Ranking logic**:
  - Counts how many times each prior work is referenced by works published in the last N days.
  - Sorts by recent citation count, then recency ratio (recent/total), then total citations.
  - Includes venue, authors, DOI/OpenAlex links.
- **Fallback broadening**: If no references are collected with a restrictive `--work-type`, it retries without a type filter.
- **Dry run**: `--no-readme` prints a compact ranking to stdout; `--debug` adds diagnostics.

### Notes

- **Trending definition**: A paper is trending if many recent works cite it, regardless of when it was originally published.
- **Topic vs concept**:
  - **`--topic`** applies OpenAlex full-text search to recent works and is broad.
  - **`--concept-id`** restricts the pool of recent works to a specific concept taxonomy node.
- **Window size (`--days`)**: Larger windows smooth volatility; smaller windows make the list more reactive.
- **API etiquette**: Set `OPENALEX_MAILTO` (or `--mailto`) to identify your requests.
- **Reproducibility**: The README shows the current window and sampling size used for the table.

---

## Weekly Trending Papers (auto-updated)

Last update: 2026-11-02 14:28 UTC

Last update: 2025-08-12 22:37 UTC

<!-- TRENDING-START -->
### Overall (All Types)

Overall (all types) — window last 10 days; topic: All topics. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Accurate structure prediction of biomolecular interactions with AlphaFold 3](https://doi.org/10.1038/s41586-024-07487-w) | 2024 | 14 | 15861 | Nature | Josh Abramson, Jonas Adler, Jack Dunger, et al. |
| 2 | [Agentic AI Assurance Test Taxonomy v1](https://doi.org/10.5281/zenodo.23587406) | 2026 | 13 | 16 | Zenodo (CERN European Organization for Nuclear Research) | Srinivas Padmanabhuni |
| 3 | [The Frohmanian Symplectic Tether: A Canonical Minimal Metric Correction to the Arnold Lie–Poisson Bracket on the Coadjoint Orbit](https://doi.org/10.5281/zenodo.21856429) | 2026 | 13 | 24 | Zenodo (CERN European Organization for Nuclear Research) | Benjamin Frohman |
| 4 | [Agentic AI Assurance Test Catalogue — Day 1 Addendum (Tests T1-001–T1-007)](https://doi.org/10.5281/zenodo.23592356) | 2026 | 12 | 14 | Zenodo (CERN European Organization for Nuclear Research) | Srinivas Padmanabhuni |
| 5 | [Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2](https://doi.org/10.1186/s13059-014-0550-8) | 2014 | 12 | 95142 | Genome biology | Michael I. Love, Wolfgang K. Huber, Simon Anders |
| 6 | [Agentic AI Assurance Test Catalogue — Day 2 Addendum (Tests T1-008–T1-014)](https://doi.org/10.5281/zenodo.23593960) | 2026 | 11 | 13 | Zenodo (CERN European Organization for Nuclear Research) | Srinivas Padmanabhuni |
| 7 | [The Triangular Lattice and Universal Optimality: human proofs, Lean 4 verification, numerical validation in Python and Rust, and physics from fluids to plasmas (a textbook for students)](https://doi.org/10.5281/zenodo.23295141) | 2026 | 11 | 13 | Zenodo (CERN European Organization for Nuclear Research) | Xavier Callens |
| 8 | [508(c)(1)(A) Religious University Explained: What It Means for Ifa Education in America](https://doi.org/10.5281/zenodo.23618072) | 2026 | 11 | 14 | Zenodo (CERN European Organization for Nuclear Research) | Oluwo Jolaoso Osainbola |
| 9 | [Integrated analysis of multimodal single-cell data](https://doi.org/10.1016/j.cell.2021.04.048) | 2021 | 11 | 15523 | Cell | Yuhan Hao, Stephanie Hao, Erica Andersen‐Nissen, et al. |
| 10 | [STAR: ultrafast universal RNA-seq aligner](https://doi.org/10.1093/bioinformatics/bts635) | 2012 | 11 | 51628 | Bioinformatics | Alexander Dobin, Carrie Davis, Felix J. Schlesinger, et al. |

### Topic: machine learning

Topic: machine learning — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 149 | 133171 | Machine Learning | Leo Breiman |
| 2 | [XGBoost](https://doi.org/10.1145/2939672.2939785) | 2016 | 95 | 54285 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 3 | [Greedy function approximation: A gradient boosting machine.](https://doi.org/10.1214/aos/1013203451) | 2001 | 54 | 30567 | The Annals of Statistics | Jerome H. Friedman |
| 4 | [Support-Vector Networks](https://doi.org/10.1007/bf00994018) | 1995 | 39 | 59474 | Machine Learning | Corinna Cortes, Vladimir N. Vapnik |
| 5 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 27 | 10590 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 6 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 23 | 4718 | BMJ | Professor Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 7 | [Cross‐validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure](https://doi.org/10.1111/ecog.02881) | 2016 | 20 | 3739 | Ecography | David R. Roberts, Volker Bahn, Simone Ciuti, et al. |
| 8 | [Extremely randomized trees](https://doi.org/10.1007/s10994-006-6226-1) | 2006 | 18 | 9327 | Machine Learning | Pierre Geurts, Damien Ernst, Louis A. Wehenkel |
| 9 | [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) | 1997 | 18 | 102398 | Neural Computation | Sepp Hochreiter, Jürgen Schmidhuber |
| 10 | [Deep learning](https://doi.org/10.1038/nature14539) | 2015 | 16 | 84170 | Nature | Yann LeCun, Yoshua Bengio, Geoffrey E. Hinton |

#### Recent Movers in machine learning

Papers from the last 3 years (2023-2026) with most recent citations in **machine learning**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 23 | 4718 | BMJ | Professor Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 2 | [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804) | 2023 | 10 | 1387 | Patterns | Sayash Kapoor, Arvind Narayanan |
| 3 | [PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods](https://doi.org/10.1136/bmj-2024-082505) | 2025 | 8 | 1069 | BMJ | Karel G.M. Moons, Johanna AAG Damen, Tabea Kaul, et al. |
| 4 | [A foundation model for atomistic materials chemistry](https://doi.org/10.1063/5.0297006) | 2025 | 7 | 609 | The Journal of Chemical Physics | Ilyes Batatia, Philipp Benner, Yuan Chiang, et al. |
| 5 | [Practical guide to SHAP analysis: Explaining supervised machine learning model predictions in drug development](https://doi.org/10.1111/cts.70056) | 2024 | 7 | 871 | Clinical and Translational Science | Ana Victoria Ponce Bobadilla, Vanessa Schmitt, Corinna S. Maier, et al. |
| 6 | [Evaluation of clinical prediction models (part 2): how to undertake an external validation study](https://doi.org/10.1136/bmj-2023-074820) | 2024 | 6 | 454 | BMJ | Richard D Riley, Lucinda Archer, Kym I E Snell, et al. |
| 7 | [The ChEMBL Database in 2023: a drug discovery platform spanning multiple bioactivity data types and time periods](https://doi.org/10.1093/nar/gkad1004) | 2023 | 5 | 1466 | Nucleic Acids Research | Barbara Zdrazil, Eloy Félix, Fiona M. I. Hunter, et al. |
| 8 | [Interpreting Black-Box Models: A Review on Explainable Artificial Intelligence](https://doi.org/10.1007/s12559-023-10179-8) | 2023 | 5 | 2135 | Cognitive Computation | Vikas Hassija, Vinay Chamola, Atmesh Mahapatra, et al. |
| 9 | [Global cancer statistics 2022: GLOBOCAN estimates of incidence and mortality worldwide for 36 cancers in 185 countries](https://doi.org/10.3322/caac.21834) | 2024 | 5 | 27064 | CA A Cancer Journal for Clinicians | Freddie Bray, Mathieu Laversanne, Hyuna Sung, et al. |

### Topic: large language models

Topic: large language models — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2022 | 26 | 5025 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 2 | [Large language models in medicine](https://doi.org/10.1038/s41591-023-02448-8) | 2023 | 22 | 3929 | Nature Medicine | Arun James Thirunavukarasu, Darren Shu Jeng Ting, Kabilan Elangovan, et al. |
| 3 | [Chain-Of-Thought Prompting Elicits Reasoning in Large Language Models](https://doi.org/10.52202/068431-1800) | 2022 | 20 | 4505 | neural information processing systems | Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. |
| 4 | [Training Language Models to Follow Instructions with Human Feedback](https://doi.org/10.52202/068431-2011) | 2022 | 19 | 3117 | neural information processing systems | Long Ouyang, Jeffrey Wu, Xu Jiang, et al. |
| 5 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 18 | 4088 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |
| 6 | [On the Dangers of Stochastic Parrots](https://doi.org/10.1145/3442188.3445922) | 2021 | 18 | 6988 | ACM Conference on Fairness, Accountability, and Transparency (FAccT) | Emily M. Bender, Timnit Gebru, Angelina McMillan-Major, et al. |
| 7 | [Comparing Physician and Artificial Intelligence Chatbot Responses to Patient Questions Posted to a Public Social Media Forum](https://doi.org/10.1001/jamainternmed.2023.1838) | 2023 | 15 | 2614 | JAMA Internal Medicine | John W. Ayers, Adam Poliak, Mark H. Dredze, et al. |
| 8 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 15 | 48541 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 9 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 15 | 108283 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 10 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 14 | 1888 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |

#### Recent Movers in large language models

Papers from the last 3 years (2023-2026) with most recent citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Large language models in medicine](https://doi.org/10.1038/s41591-023-02448-8) | 2023 | 22 | 3929 | Nature Medicine | Arun James Thirunavukarasu, Darren Shu Jeng Ting, Kabilan Elangovan, et al. |
| 2 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 18 | 4088 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |
| 3 | [Comparing Physician and Artificial Intelligence Chatbot Responses to Patient Questions Posted to a Public Social Media Forum](https://doi.org/10.1001/jamainternmed.2023.1838) | 2023 | 15 | 2614 | JAMA Internal Medicine | John W. Ayers, Adam Poliak, Mark H. Dredze, et al. |
| 4 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 14 | 1888 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |
| 5 | [Evaluation and mitigation of the limitations of large language models in clinical decision-making](https://doi.org/10.1038/s41591-024-03097-1) | 2024 | 11 | 798 | Nature Medicine | Paul Hager, Friederike Jungmann, Robbie Holland, et al. |
| 6 | [Lost in the Middle: How Language Models Use Long Contexts](https://doi.org/10.1162/tacl_a_00638) | 2024 | 11 | 1612 | Transactions of the Association for Computational Linguistics | Nelson F. Liu, Kevin Lin, John Hewitt, et al. |
| 7 | [Adapted large language models can outperform medical experts in clinical text summarization](https://doi.org/10.1038/s41591-024-02855-5) | 2024 | 10 | 891 | Nature Medicine | Dave Van Veen, Cara Van Uden, Louis Blankemeier, et al. |
| 8 | [A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions](https://doi.org/10.1145/3703155) | 2024 | 10 | 2525 | ACM Transactions on Information Systems | Lei Huang, Weijiang Yu, Weitao Ma, et al. |
| 9 | [Performance of ChatGPT on USMLE: Potential for AI-assisted medical education using large language models](https://doi.org/10.1371/journal.pdig.0000198) | 2023 | 10 | 4122 | PLOS Digital Health | Tiffany H. Kung, Morgan Cheatham, ChatGPT, et al. |
| 10 | [A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation](https://doi.org/10.1038/s41746-025-01670-7) | 2025 | 9 | 423 | npj Digital Medicine | Elham Asgari, Nina Montaña-Brown, Magda Dubois, et al. |

#### Future Hits in large language models

Papers with high recency ratio but < 100 total citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [An LLM chatbot to facilitate primary-to-specialist care transitions: a randomized controlled trial](https://doi.org/10.1038/s41591-025-04176-7) | 2026 | 5 | 27 | Nature Medicine | Xinge Tao, Shuya Zhou, Kai Ding, et al. |
| 2 | [Assessment of Large Language Models in Clinical Reasoning: A Novel Benchmarking Study](https://doi.org/10.1056/aidbp2500120) | 2025 | 4 | 64 | NEJM AI | Liam G. McCoy, Rajiv Swamy, Nidhish Sagar, et al. |
| 3 | [Expert-Guided Large Language Models for Clinical Decision Support in Precision Oncology](https://doi.org/10.1200/po-24-00478) | 2024 | 4 | 67 | JCO Precision Oncology | Jacqueline Lammert, Tobias F. Dreyer, Sonja Mathes, et al. |
| 4 | [Scientific Evidence for Clinical Text Summarization Using Large Language Models: Scoping Review](https://doi.org/10.2196/68998) | 2025 | 4 | 84 | Journal of Medical Internet Research | Lydie Bednarczyk, Daniel Reichenpfader, Christophe Gaudet-Blavignac, et al. |

### Topic: game theory

Topic: game theory — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Using thematic analysis in psychology](https://doi.org/10.1191/1478088706qp063oa) | 2006 | 41 | 194414 | Qualitative Research in Psychology | Virginia Braun, Victoria Clarke |
| 2 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 22 | 108283 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 3 | [Evaluating Structural Equation Models with Unobservable Variables and Measurement Error](https://doi.org/10.1177/002224378101800104) | 1981 | 20 | 109190 | Journal of Marketing Research | Claes Fornell, David F. Larcker |
| 4 | [Perceived Usefulness, Perceived Ease of Use, and User Acceptance of Information Technology](https://doi.org/10.2307/249008) | 1989 | 19 | 68483 | MIS Quarterly | Fred D. Davis |
| 5 | [A new criterion for assessing discriminant validity in variance-based structural equation modeling](https://doi.org/10.1007/s11747-014-0403-8) | 2014 | 18 | 38556 | Journal of the Academy of Marketing Science | Jörg Henseler, Christian M. Ringle, Marko Sarstedt |
| 6 | [Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being.](https://doi.org/10.1037//0003-066x.55.1.68) | 2000 | 17 | 46906 | American Psychologist | Richard M. Ryan, Edward L. Deci |
| 7 | [Common method biases in behavioral research: A critical review of the literature and recommended remedies.](https://doi.org/10.1037/0021-9010.88.5.879) | 2003 | 17 | 82194 | Journal of Applied Psychology | Philip M. Podsakoff, SCOTT B. MACKENZIE, Jeong Yeon Lee, et al. |
| 8 | [Cutoff criteria for fit indexes in covariance structure analysis: Conventional criteria versus new alternatives](https://doi.org/10.1080/10705519909540118) | 1999 | 15 | 108802 | Structural Equation Modeling A Multidisciplinary Journal | Li‐tze Hu, Peter M. Bentler |
| 9 | [The "What" and "Why" of Goal Pursuits: Human Needs and the Self-Determination of Behavior](https://doi.org/10.1207/s15327965pli1104_01) | 2000 | 12 | 34210 | Psychological Inquiry | Edward L. Deci, Richard M. Ryan |
| 10 | [User Acceptance of Information Technology: Toward A Unified View1](https://doi.org/10.2307/30036540) | 2003 | 12 | 45077 | MIS Quarterly | Viswanath Venkatesh, Michael G. Morris, Gordon B. Davis, et al. |

#### Recent Movers in game theory

Papers from the last 3 years (2023-2026) with most recent citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [ChatGPT for good? On opportunities and challenges of large language models for education](https://doi.org/10.1016/j.lindif.2023.102274) | 2023 | 5 | 7590 | Learning and Individual Differences | Enkelejda Kasneci, Kathrin Seßler, Stefan Küchemann, et al. |
| 2 | [Examining the effectiveness of gamification as a tool promoting teaching and learning in educational settings: a meta-analysis](https://doi.org/10.3389/fpsyg.2023.1253549) | 2023 | 4 | 236 | Frontiers in Psychology | Minzi Li, Siyu Ma, Yuyang Shi |
<!-- TRENDING-END -->
