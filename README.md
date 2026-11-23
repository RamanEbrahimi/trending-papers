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

Last update: 2026-11-23 17:02 UTC

Last update: 2025-08-12 22:37 UTC

<!-- TRENDING-START -->
### Overall (All Types)

Overall (all types) — window last 10 days; topic: All topics. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 36 | 56700 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 2 | [Deep Residual Learning for Image Recognition](https://doi.org/10.1109/cvpr.2016.90) | 2016 | 30 | 292680 | IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings | Kaiming He, Xiangyu Zhang, Shaoqing Ren, et al. |
| 3 | [Learning Transferable Visual Models From Natural Language Supervision](https://doi.org/10.48550/arxiv.2103.00020) | 2021 | 29 | 62735 | International Conference on Machine Learning | Alec Radford, Jong Wook Kim, Chris Hallacy, et al. |
| 4 | [Review of Particle Physics](https://doi.org/10.1103/physrevd.110.030001) | 2024 | 25 | 6601 | Physical review. D/Physical review. D. | Sergio Navas, C. Amsler, Th. Gutsche, et al. |
| 5 | [High-Resolution Image Synthesis with Latent Diffusion Models](https://doi.org/10.1109/cvpr52688.2022.01042) | 2022 | 25 | 37803 | IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings | Robin Rombach, Andreas Blattmann, Dominik Lorenz, et al. |
| 6 | [SciPy 1.0: fundamental algorithms for scientific computing in Python](https://doi.org/10.1038/s41592-019-0686-2) | 2020 | 25 | 54632 | Nature Methods | Pauli Virtanen, Ralf Gommers, Travis E. Oliphant, et al. |
| 7 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 24 | 100828 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 8 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://doi.org/10.1145/3600006.3613165) | 2023 | 23 | 11194 | ACM SIGOPS Symposium on Operating Systems Principles (SOSP) | Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, et al. |
| 9 | [PyTorch: An Imperative Style, High-Performance Deep Learning Library](https://doi.org/10.48550/arxiv.1912.01703) | 2019 | 23 | 66845 | neural information processing systems | Adam Paszke, Sam Gross, Francisco Massa, et al. |
| 10 | [Adam: A Method for Stochastic Optimization](https://doi.org/10.48550/arxiv.1412.6980) | 2015 | 23 | 140919 | UvA-DARE (University of Amsterdam) | D.P. Kingma, L.J. Ba |

### Topic: machine learning

Topic: machine learning — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 219 | 170419 | Machine Learning | Leo Breiman |
| 2 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 162 | 78290 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 3 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 146 | 56145 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 4 | [Scikit-learn: Machine Learning in Python](https://doi.org/10.5555/1953048.2078195) | 2011 | 90 | 69672 | Journal of Machine Learning Research | PedregosaFabian, VaroquauxGaël, GramfortAlexandre, et al. |
| 5 | [Greedy function approximation: A gradient boosting machine.](https://doi.org/10.1214/aos/1013203451) | 2001 | 88 | 40011 | The Annals of Statistics | Jerome H. Friedman |
| 6 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 59 | 7562 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 7 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 55 | 14016 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 8 | [Support-Vector Networks](https://doi.org/10.1007/bf00994018) | 1995 | 48 | 73678 | Machine Learning | Corinna Cortes, Vladimir N. Vapnik |
| 9 | [LightGBM: A Highly Efficient Gradient Boosting Decision Tree](https://openalex.org/W2768348081) | 2017 | 46 | 23650 | HAL | Guolin Ke, Qi Meng, Thomas Finley, et al. |
| 10 | [Extremely randomized trees](https://doi.org/10.1007/s10994-006-6226-1) | 2006 | 35 | 11488 | Machine Learning | Pierre Geurts, Damien Ernst, Louis A. Wehenkel |

#### Recent Movers in machine learning

Papers from the last 3 years (2023-2026) with most recent citations in **machine learning**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 59 | 7562 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 2 | [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804) | 2023 | 32 | 3088 | Patterns | Sayash Kapoor, Arvind Narayanan |
| 3 | [PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods](https://doi.org/10.1136/bmj-2024-082505) | 2025 | 18 | 1761 | BMJ | Karel G.M. Moons, Johanna AAG Damen, Tabea Kaul, et al. |
| 4 | [Practical guide to SHAP analysis: Explaining supervised machine learning model predictions in drug development](https://doi.org/10.1111/cts.70056) | 2024 | 12 | 1160 | Clinical and Translational Science | Ana Victoria Ponce Bobadilla, Vanessa Schmitt, Corinna S. Maier, et al. |
| 5 | [Accurate predictions on small data with a tabular foundation model](https://doi.org/10.1038/s41586-024-08328-6) | 2025 | 11 | 2323 | Nature | Noah Hollmann, Samuel Müller, Lennart Purucker, et al. |

### Topic: large language models

Topic: large language models — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 101 | 20241 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 2 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 101 | 30098 | arXiv (Cornell University) | Grattafiori, Aaron, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 3 | [Chain-Of-Thought Prompting Elicits Reasoning in Large Language Models](https://doi.org/10.52202/068431-1800) | 2022 | 85 | 39078 | neural information processing systems | Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. |
| 4 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 74 | 56700 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 5 | [Language Models are Few-Shot Learners](https://doi.org/10.48550/arxiv.2005.14165) | 2020 | 74 | 63280 | neural information processing systems | Brown, Tom B., Benjamin Mann, Nick Ryder, et al. |
| 6 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 69 | 100828 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 7 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 67 | 14797 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |
| 8 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://openalex.org/W3098425262) | 2020 | 60 | 19976 | neural information processing systems | Patrick Lewis, Ethan Perez, Aleksandra Piktus, et al. |
| 9 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2023 | 59 | 11485 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 10 | [Training Language Models to Follow Instructions with Human Feedback](https://doi.org/10.52202/068431-2011) | 2022 | 58 | 20351 | neural information processing systems | Long Ouyang, Jeffrey Wu, Xu Jiang, et al. |

#### Recent Movers in large language models

Papers from the last 3 years (2023-2026) with most recent citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 101 | 20241 | arXiv (Cornell University) | Yang, An, A. Li, Baosong Yang, et al. |
| 2 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 101 | 30098 | arXiv (Cornell University) | Grattafiori, Aaron, Abhimanyu Dubey, Jauhri, Abhinav, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 74 | 56700 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 4 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 67 | 14797 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |
| 5 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2023 | 59 | 11485 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 6 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 52 | 7484 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |
| 7 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 50 | 19306 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 8 | [Qwen2.5 Technical Report](https://doi.org/10.48550/arxiv.2412.15115) | 2024 | 47 | 12218 | arXiv (Cornell University) | Qwen, :, Yang An, et al. |
| 9 | [Lost in the Middle: How Language Models Use Long Contexts](https://doi.org/10.1162/tacl_a_00638) | 2024 | 36 | 7026 | Transactions of the Association for Computational Linguistics | Nelson F. Liu, Kevin Lin, John Hewitt, et al. |
| 10 | [LLaMA: Open and Efficient Foundation Language Models](https://doi.org/10.48550/arxiv.2302.13971) | 2023 | 34 | 29912 | arXiv (Cornell University) | Hugo Touvron, Thibaut Lavril, Gautier Izacard, et al. |

### Topic: game theory

Topic: game theory — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Using thematic analysis in psychology](https://doi.org/10.1191/1478088706qp063oa) | 2006 | 57 | 292956 | Qualitative Research in Psychology | Virginia Braun, Victoria Clarke |
| 2 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 45 | 56145 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 3 | [Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being.](https://doi.org/10.1037/0003-066x.55.1.68) | 2000 | 39 | 71645 | American Psychologist | Richard M. Ryan, Edward L. Deci |
| 4 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 38 | 163310 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 5 | [From game design elements to gamefulness: defining "gamification"](https://doi.org/10.1145/2181037.2181040) | 2011 | 35 | 17176 | International Academic Mindtrek Conference (Mindtrek) | Sebastian Deterding, Dan Dixon, Rilla Khaled, et al. |
| 6 | [Perceived Usefulness, Perceived Ease of Use, and User Acceptance of Information Technology](https://doi.org/10.2307/249008) | 1989 | 32 | 102668 | MIS Quarterly | Fred D. Davis |
| 7 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 30 | 78290 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 8 | [Cognitive Load During Problem Solving: Effects on Learning](https://doi.org/10.1207/s15516709cog1202_4) | 1988 | 26 | 17940 | Cognitive Science | John Sweller |
| 9 | [Evaluating Structural Equation Models with Unobservable Variables and Measurement Error](https://doi.org/10.1177/002224378101800104) | 1981 | 26 | 134745 | Journal of Marketing Research | Claes Fornell, David F. Larcker |
| 10 | [The Gamification of Learning: a Meta-analysis](https://doi.org/10.1007/s10648-019-09498-w) | 2019 | 24 | 3323 | Educational Psychology Review | Michael Sailer, Lisa Homner |

#### Recent Movers in game theory

Papers from the last 3 years (2023-2026) with most recent citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [ChatGPT for good? On opportunities and challenges of large language models for education](https://doi.org/10.1016/j.lindif.2023.102274) | 2023 | 14 | 15365 | Learning and Individual Differences | Enkelejda Kasneci, Kathrin Seßler, Stefan Küchemann, et al. |
| 2 | [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | 2023 | 10 | 8509 | ACM Symposium on User Interface Software and Technology (UIST) | Joon-Sung Park, Joseph O'Brien, Carrie Jun Cai, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 10 | 56700 | arXiv (Cornell University) | OpenAI, Achiam, Josh, Adler, Steven, et al. |
| 4 | [The Past, Present, and Future of the Cognitive Theory of Multimedia Learning](https://doi.org/10.1007/s10648-023-09842-1) | 2024 | 9 | 2003 | Educational Psychology Review | Richard E. Mayer |
<!-- TRENDING-END -->
