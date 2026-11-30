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

Last update: 2026-11-30 17:59 UTC

Last update: 2025-08-12 22:37 UTC

<!-- TRENDING-START -->
### Overall (All Types)

Overall (all types) — window last 10 days; topic: All topics. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Learning Transferable Visual Models From Natural Language Supervision](https://doi.org/10.48550/arxiv.2103.00020) | 2021 | 21 | 65380 | International Conference on Machine Learning | Alec Radford, Jong Wook Kim, Chris Hallacy, et al. |
| 2 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 21 | 96853 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 3 | [Wan: Open and Advanced Large-Scale Video Generative Models](https://doi.org/10.48550/arxiv.2503.20314) | 2025 | 20 | 4012 | arXiv | WanTeam, Ang Wang, Baole Ai, et al. |
| 4 | [Neocortex size as a constraint on group size in primates](https://doi.org/10.1016/0047-2484(92)90081-j) | 1992 | 19 | 3109 | Journal of Human Evolution | Robin Dunbar |
| 5 | [SciPy 1.0: fundamental algorithms for scientific computing in Python](https://doi.org/10.1038/s41592-019-0686-2) | 2020 | 19 | 55226 | Nature Methods | Pauli Virtanen, Ralf Gommers, Travis E. Oliphant, et al. |
| 6 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 19 | 57714 | arXiv | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 7 | [Language Models are Few-Shot Learners](https://doi.org/10.48550/arxiv.2005.14165) | 2020 | 19 | 62649 | neural information processing systems | Brown, Tom B., Benjamin Mann, Nick Ryder, et al. |
| 8 | [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I](https://doi.org/10.1007/bf01700692) | 1931 | 18 | 4648 | Monatshefte für Mathematik | Kurt Gödel |
| 9 | [Flow Matching for Generative Modeling](https://doi.org/10.48550/arxiv.2210.02747) | 2023 | 18 | 9156 | International Conference on Learning Representations | Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, et al. |
| 10 | [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://doi.org/10.1145/3592433) | 2023 | 17 | 12856 | ACM Transactions on Graphics | Bernhard Kerbl, Georgios Kopanas, Thomas Leimkühler, et al. |

### Topic: machine learning

Topic: machine learning — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 206 | 171900 | Machine Learning | Leo Breiman |
| 2 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 144 | 58101 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 3 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 133 | 77648 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 4 | [Scikit-learn: Machine Learning in Python](https://doi.org/10.5555/1953048.2078195) | 2011 | 79 | 71156 | Journal of Machine Learning Research | PedregosaFabian, VaroquauxGaël, GramfortAlexandre, et al. |
| 5 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 65 | 14352 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 6 | [Greedy function approximation: A gradient boosting machine.](https://doi.org/10.1214/aos/1013203451) | 2001 | 62 | 40363 | The Annals of Statistics | Jerome H. Friedman |
| 7 | [Support-Vector Networks](https://doi.org/10.1007/bf00994018) | 1995 | 54 | 74142 | Machine Learning | Corinna Cortes, Vladimir N. Vapnik |
| 8 | [LightGBM: A Highly Efficient Gradient Boosting Decision Tree](https://openalex.org/W2768348081) | 2017 | 52 | 24092 | neural information processing systems | Guolin Ke, Qi Meng, Thomas Finley, et al. |
| 9 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 49 | 7948 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 10 | [CatBoost: unbiased boosting with categorical features](https://doi.org/10.48550/arxiv.1706.09516) | 2018 | 32 | 9843 | neural information processing systems | Liudmila Prokhorenkova, Gleb Gusev, Aleksandr Vorobev, et al. |

#### Recent Movers in machine learning

Papers from the last 3 years (2023-2026) with most recent citations in **machine learning**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 49 | 7948 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 2 | [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804) | 2023 | 19 | 3308 | Patterns | Sayash Kapoor, Arvind Narayanan |
| 3 | [PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods](https://doi.org/10.1136/bmj-2024-082505) | 2025 | 13 | 1862 | BMJ | Karel G.M. Moons, Johanna AAG Damen, Tabea Kaul, et al. |
| 4 | [Accurate predictions on small data with a tabular foundation model](https://doi.org/10.1038/s41586-024-08328-6) | 2025 | 11 | 2399 | Nature | Noah Hollmann, Samuel Müller, Lennart Purucker, et al. |
| 5 | [Conformal Prediction: A Gentle Introduction](https://doi.org/10.1561/2200000101) | 2023 | 11 | 3771 | Foundations and Trends® in Machine Learning | Anastasios N. Angelopoulos, Stephen Bates |
| 6 | [Practical guide to SHAP analysis: Explaining supervised machine learning model predictions in drug development](https://doi.org/10.1111/cts.70056) | 2024 | 9 | 1190 | Clinical and Translational Science | Ana Victoria Ponce Bobadilla, Vanessa Schmitt, Corinna Maier, et al. |
| 7 | [Global cancer statistics 2022: GLOBOCAN estimates of incidence and mortality worldwide for 36 cancers in 185 countries](https://doi.org/10.3322/caac.21834) | 2024 | 8 | 43776 | CA A Cancer Journal for Clinicians | Freddie Bray, Mathieu Laversanne, Hyuna Sung, et al. |

### Topic: large language models

Topic: large language models — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Language Models are Few-Shot Learners](https://doi.org/10.48550/arxiv.2005.14165) | 2020 | 89 | 62649 | neural information processing systems | Brown, Tom B., Benjamin Mann, Nick Ryder, et al. |
| 2 | [Chain-Of-Thought Prompting Elicits Reasoning in Large Language Models](https://doi.org/10.52202/068431-1800) | 2022 | 81 | 40693 | neural information processing systems | Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. |
| 3 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 72 | 30894 | arXiv | Aaron Grattafiori, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 4 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 68 | 57714 | arXiv | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 5 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 67 | 20926 | arXiv | Yang, An, A. Li, Baosong Yang, et al. |
| 6 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://openalex.org/W3098425262) | 2020 | 61 | 21381 | neural information processing systems | Patrick Lewis, Ethan Perez, Aleksandra Piktus, et al. |
| 7 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 61 | 96853 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 8 | [LoRA: Low-Rank Adaptation of Large Language Models](https://doi.org/10.48550/arxiv.2106.09685) | 2022 | 56 | 39808 | International Conference on Learning Representations | J. Edward Hu, Yelong Shen, Phillip Wallis, et al. |
| 9 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2023 | 55 | 11927 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 10 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 50 | 19965 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |

#### Recent Movers in large language models

Papers from the last 3 years (2023-2026) with most recent citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 72 | 30894 | arXiv | Aaron Grattafiori, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 2 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 68 | 57714 | arXiv | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 3 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 67 | 20926 | arXiv | Yang, An, A. Li, Baosong Yang, et al. |
| 4 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2023 | 55 | 11927 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 5 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 50 | 19965 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 6 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 43 | 7666 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |
| 7 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 38 | 15875 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |
| 8 | [Qwen2.5 Technical Report](https://doi.org/10.48550/arxiv.2412.15115) | 2024 | 35 | 12501 | arXiv | Qwen, :, Yang An, et al. |
| 9 | [Large language models in medicine](https://doi.org/10.1038/s41591-023-02448-8) | 2023 | 34 | 5981 | Nature Medicine | Arun James Thirunavukarasu, Darren Shu Jeng Ting, Kabilan Elangovan, et al. |
| 10 | [LLaMA: Open and Efficient Foundation Language Models](https://doi.org/10.48550/arxiv.2302.13971) | 2023 | 33 | 30192 | arXiv | Hugo Touvron, Thibaut Lavril, Gautier Izacard, et al. |

### Topic: game theory

Topic: game theory — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 51 | 58101 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 2 | [Using thematic analysis in psychology](https://doi.org/10.1191/1478088706qp063oa) | 2006 | 49 | 308528 | Qualitative Research in Psychology | Virginia Braun, Victoria Clarke |
| 3 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 41 | 164710 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 4 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 37 | 171900 | Machine Learning | Leo Breiman |
| 5 | [From game design elements to gamefulness: defining "gamification"](https://doi.org/10.1145/2181037.2181040) | 2011 | 30 | 17720 | International Academic Mindtrek Conference (Mindtrek) | Sebastian Deterding, Dan Dixon, Rilla Khaled, et al. |
| 6 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 29 | 77648 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 7 | [The Gamification of Learning: a Meta-analysis](https://doi.org/10.1007/s10648-019-09498-w) | 2019 | 25 | 3467 | Educational Psychology Review | Michael Sailer, Lisa Homner |
| 8 | [Evaluating Structural Equation Models with Unobservable Variables and Measurement Error](https://doi.org/10.1177/002224378101800104) | 1981 | 24 | 135289 | Journal of Marketing Research | Claes Fornell, David F. Larcker |
| 9 | [Intrinsic and extrinsic motivation from a self-determination theory perspective: Definitions, theory, practices, and future directions](https://doi.org/10.1016/j.cedpsych.2020.101860) | 2020 | 23 | 12520 | Contemporary Educational Psychology | Richard M. Ryan, Edward L. Deci |
| 10 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 23 | 14352 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |

#### Recent Movers in game theory

Papers from the last 3 years (2023-2026) with most recent citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [The Past, Present, and Future of the Cognitive Theory of Multimedia Learning](https://doi.org/10.1007/s10648-023-09842-1) | 2024 | 10 | 2106 | Educational Psychology Review | Richard E. Mayer |
| 2 | [ChatGPT for good? On opportunities and challenges of large language models for education](https://doi.org/10.1016/j.lindif.2023.102274) | 2023 | 9 | 16067 | Learning and Individual Differences | Enkelejda Kasneci, Kathrin Seßler, Stefan Küchemann, et al. |
| 3 | [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | 2023 | 7 | 8761 | ACM Symposium on User Interface Software and Technology (UIST) | Joon-Sung Park, Joseph O'Brien, Carrie Jun Cai, et al. |
<!-- TRENDING-END -->
