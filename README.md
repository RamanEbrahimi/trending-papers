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

Last update: 2026-11-16 14:28 UTC

Last update: 2025-08-12 22:37 UTC

<!-- TRENDING-START -->
### Overall (All Types)

Overall (all types) — window last 10 days; topic: All topics. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen3-VL Technical Report](https://doi.org/10.48550/arxiv.2511.21631) | 2025 | 49 | 5253 | arXiv (Cornell University) | Bai, Shuai, Yuxuan Cai, Ruizhe Chen, et al. |
| 2 | [High-Resolution Image Synthesis with Latent Diffusion Models](https://doi.org/10.1109/cvpr52688.2022.01042) | 2022 | 47 | 20739 | IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings | Robin Rombach, Andreas Blattmann, Dominik Lorenz, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 46 | 55729 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 4 | [Qwen2.5-VL Technical Report](https://doi.org/10.48550/arxiv.2502.13923) | 2025 | 45 | 8551 | arXiv (Cornell University) | Bai, Shuai, Keqin Chen, Xuejing Liu, et al. |
| 5 | [The Unreasonable Effectiveness of Deep Features as a Perceptual Metric](https://doi.org/10.1109/cvpr.2018.00068) | 2018 | 32 | 16329 | IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings | Richard Zhang, Phillip Isola, Alexei A. Efros, et al. |
| 6 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 31 | 18918 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 7 | [Learning Transferable Visual Models From Natural Language Supervision](https://doi.org/10.48550/arxiv.2103.00020) | 2021 | 30 | 19274 | arXiv (Cornell University) | Alec Radford, Jong Wook Kim, Chris Hallacy, et al. |
| 8 | [SciPy 1.0: fundamental algorithms for scientific computing in Python](https://doi.org/10.1038/s41592-019-0686-2) | 2020 | 30 | 47096 | Nature Methods | Pauli Virtanen, Ralf Gommers, Travis E. Oliphant, et al. |
| 9 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 29 | 17885 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 10 | [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://doi.org/10.48550/arxiv.2402.03300) | 2024 | 28 | 11187 | arXiv (Cornell University) | Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. |

### Topic: machine learning

Topic: machine learning — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 173 | 143241 | Machine Learning | Leo Breiman |
| 2 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 124 | 63290 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 3 | [Greedy function approximation: A gradient boosting machine.](https://doi.org/10.1214/aos/1013203451) | 2001 | 75 | 32984 | The Annals of Statistics | Jerome H. Friedman |
| 4 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 53 | 6530 | BMJ | Professor Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 5 | [Support-Vector Networks](https://doi.org/10.1007/bf00994018) | 1995 | 51 | 62518 | Machine Learning | Corinna Cortes, Vladimir N. Vapnik |
| 6 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 48 | 12391 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 7 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 33 | 25423 | arXiv (Cornell University) | Scott Lundberg, Su‐In Lee |
| 8 | [Cross‐validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure](https://doi.org/10.1111/ecog.02881) | 2016 | 31 | 4631 | Ecography | David R. Roberts, Volker Bahn, Simone Ciuti, et al. |
| 9 | [SMOTE: Synthetic Minority Over-sampling Technique](https://doi.org/10.1613/jair.953) | 2002 | 25 | 35148 | Journal of Artificial Intelligence Research | Nitesh V. Chawla, Kevin W. Bowyer, Lawrence Hall, et al. |
| 10 | [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) | 1997 | 25 | 109241 | Neural Computation | Sepp Hochreiter, Jürgen Schmidhuber |

#### Recent Movers in machine learning

Papers from the last 3 years (2023-2026) with most recent citations in **machine learning**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 53 | 6530 | BMJ | Professor Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 2 | [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804) | 2023 | 24 | 2412 | Patterns | Sayash Kapoor, Arvind Narayanan |
| 3 | [PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods](https://doi.org/10.1136/bmj-2024-082505) | 2025 | 11 | 1540 | BMJ | Karel G.M. Moons, Johanna AAG Damen, Tabea Kaul, et al. |
| 4 | [A foundation model for atomistic materials chemistry](https://doi.org/10.1063/5.0297006) | 2025 | 8 | 1289 | The Journal of Chemical Physics | Ilyes Batatia, Philipp Benner, Yuan Chiang, et al. |
| 5 | [PubChem 2025 update](https://doi.org/10.1093/nar/gkae1059) | 2024 | 7 | 1754 | Nucleic Acids Research | Sunghwan Kim, Jie Chen, Tiejun Cheng, et al. |
| 6 | [Learning skillful medium-range global weather forecasting](https://doi.org/10.1126/science.adi2336) | 2023 | 7 | 2510 | Science | Rémi Lam, Álvaro Sánchez‐González, Matthew Willson, et al. |
| 7 | [Global cancer statistics 2022: GLOBOCAN estimates of incidence and mortality worldwide for 36 cancers in 185 countries](https://doi.org/10.3322/caac.21834) | 2024 | 7 | 39689 | CA A Cancer Journal for Clinicians | Freddie Bray, Mathieu Laversanne, Hyuna Sung, et al. |

### Topic: large language models

Topic: large language models — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 78 | 17885 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 2 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 66 | 23975 | arXiv (Cornell University) | Grattafiori, Aaron, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 60 | 55729 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 4 | [Socratic guiding questions in synthetic arithmetic data: matched LoRA runs (revision v2)](https://doi.org/10.48550/arxiv.2110.14168) | 2021 | 45 | 11470 | arXiv (Cornell University) | Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, et al. |
| 5 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 42 | 18918 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 6 | [Chain-Of-Thought Prompting Elicits Reasoning in Large Language Models](https://doi.org/10.52202/068431-1800) | 2022 | 37 | 14100 | neural information processing systems | Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. |
| 7 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 37 | 57890 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 8 | [Evaluating Large Language Models Trained on Code](https://doi.org/10.48550/arxiv.2107.03374) | 2021 | 36 | 12210 | arXiv (Cornell University) | Mark I-Cheng Chen, Jerry Tworek, Heewoo Jun, et al. |
| 9 | [Qwen2.5-VL Technical Report](https://doi.org/10.48550/arxiv.2502.13923) | 2025 | 35 | 8551 | arXiv (Cornell University) | Bai, Shuai, Keqin Chen, Xuejing Liu, et al. |
| 10 | [Qwen3-VL Technical Report](https://doi.org/10.48550/arxiv.2511.21631) | 2025 | 34 | 5253 | arXiv (Cornell University) | Bai, Shuai, Yuxuan Cai, Ruizhe Chen, et al. |

#### Recent Movers in large language models

Papers from the last 3 years (2023-2026) with most recent citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 78 | 17885 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 2 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 66 | 23975 | arXiv (Cornell University) | Grattafiori, Aaron, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 60 | 55729 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 4 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 42 | 18918 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 5 | [Qwen2.5-VL Technical Report](https://doi.org/10.48550/arxiv.2502.13923) | 2025 | 35 | 8551 | arXiv (Cornell University) | Bai, Shuai, Keqin Chen, Xuejing Liu, et al. |
| 6 | [Qwen3-VL Technical Report](https://doi.org/10.48550/arxiv.2511.21631) | 2025 | 34 | 5253 | arXiv (Cornell University) | Bai, Shuai, Yuxuan Cai, Ruizhe Chen, et al. |
| 7 | [Qwen2.5 Technical Report](https://doi.org/10.48550/arxiv.2412.15115) | 2024 | 32 | 11888 | arXiv (Cornell University) | Qwen, :, Yang An, et al. |
| 8 | [LLaMA: Open and Efficient Foundation Language Models](https://doi.org/10.48550/arxiv.2302.13971) | 2023 | 30 | 23799 | arXiv (Cornell University) | Hugo Touvron, Thibaut Lavril, Gautier Izacard, et al. |
| 9 | [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://doi.org/10.48550/arxiv.2402.03300) | 2024 | 29 | 11187 | arXiv (Cornell University) | Zhihong Shao, Peiyi Wang, Qihao Zhu, et al. |
| 10 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 28 | 5337 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |

### Topic: game theory

Topic: game theory — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Using thematic analysis in psychology](https://doi.org/10.1191/1478088706qp063oa) | 2006 | 57 | 240837 | Qualitative Research in Psychology | Virginia Braun, Victoria Clarke |
| 2 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 45 | 145884 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 3 | [Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being.](https://doi.org/10.1037/0003-066x.55.1.68) | 2000 | 27 | 55580 | American Psychologist | Richard M. Ryan, Edward L. Deci |
| 4 | [Perceived Usefulness, Perceived Ease of Use, and User Acceptance of Information Technology](https://doi.org/10.2307/249008) | 1989 | 24 | 82022 | MIS Quarterly | Fred D. Davis |
| 5 | [The Gamification of Learning: a Meta-analysis](https://doi.org/10.1007/s10648-019-09498-w) | 2019 | 18 | 2676 | Educational Psychology Review | Michael Sailer, Lisa Homner |
| 6 | [Institutions, Institutional Change and Economic Performance](https://doi.org/10.1017/cbo9780511808678) | 1990 | 18 | 34390 | Cambridge University Press eBooks | Douglass C. North |
| 7 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 18 | 63290 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 8 | [The Ceiling Below the Floor: The Containment Fallacy and AGI Non-Safety](https://doi.org/10.67291/sctm1058) | 2026 | 17 | 19 |  | Forrest Landry |
| 9 | [Why AGI Cannot Be Made Safe](https://doi.org/10.67291/uibt8862) | 2026 | 17 | 21 |  | Forrest Landry |
| 10 | [Proximal Policy Optimization Algorithms](https://doi.org/10.48550/arxiv.1707.06347) | 2017 | 17 | 31561 | arXiv (Cornell University) | John Schulman, Filip Wolski, Prafulla Dhariwal, et al. |

#### Recent Movers in game theory

Papers from the last 3 years (2023-2026) with most recent citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [The Ceiling Below the Floor: The Containment Fallacy and AGI Non-Safety](https://doi.org/10.67291/sctm1058) | 2026 | 17 | 19 |  | Forrest Landry |
| 2 | [Why AGI Cannot Be Made Safe](https://doi.org/10.67291/uibt8862) | 2026 | 17 | 21 |  | Forrest Landry |
| 3 | [Ape Trap: The Runaway Artificialization of Our Planet](https://doi.org/10.67291/fqer8044) | 2026 | 12 | 15 |  | Forrest Landry |
| 4 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 12 | 17885 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 5 | [ChatGPT for good? On opportunities and challenges of large language models for education](https://doi.org/10.1016/j.lindif.2023.102274) | 2023 | 11 | 12010 | Learning and Individual Differences | Enkelejda Kasneci, Kathrin Seßler, Stefan Küchemann, et al. |
| 6 | [Minesweeper Madness: Why Even Infinite Intelligence Does Not Solve the World. A companion to The Ceiling Below the Floor](https://doi.org/10.67291/dlrm7000) | 2026 | 10 | 12 |  | Forrest Landry |
| 7 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 10 | 55729 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 8 | [Why No Control Suffices](https://doi.org/10.67291/mzqs9079) | 2026 | 9 | 10 |  | Forrest Landry |
| 9 | [Artificial intelligence in higher education: the state of the field](https://doi.org/10.1186/s41239-023-00392-8) | 2023 | 8 | 3726 | International Journal of Educational Technology in Higher Education | Helen Crompton, Diane Burke |
| 10 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 7 | 18918 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |

#### Future Hits in game theory

Papers with high recency ratio but < 100 total citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Why No Control Suffices](https://doi.org/10.67291/mzqs9079) | 2026 | 9 | 10 |  | Forrest Landry |
| 2 | [The Ceiling Below the Floor: The Containment Fallacy and AGI Non-Safety](https://doi.org/10.67291/sctm1058) | 2026 | 17 | 19 |  | Forrest Landry |
| 3 | [Minesweeper Madness: Why Even Infinite Intelligence Does Not Solve the World. A companion to The Ceiling Below the Floor](https://doi.org/10.67291/dlrm7000) | 2026 | 10 | 12 |  | Forrest Landry |
| 4 | [Why AGI Cannot Be Made Safe](https://doi.org/10.67291/uibt8862) | 2026 | 17 | 21 |  | Forrest Landry |
| 5 | [Ape Trap: The Runaway Artificialization of Our Planet](https://doi.org/10.67291/fqer8044) | 2026 | 12 | 15 |  | Forrest Landry |
<!-- TRENDING-END -->
