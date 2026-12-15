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

Last update: 2026-12-15 00:08 UTC

Last update: 2025-08-12 22:37 UTC

<!-- TRENDING-START -->
### Overall (All Types)

Overall (all types) — window last 10 days; topic: All topics. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [SciPy 1.0: fundamental algorithms for scientific computing in Python](https://doi.org/10.1038/s41592-019-0686-2) | 2020 | 32 | 56745 | Nature Methods | Pauli Virtanen, Ralf Gommers, Travis E. Oliphant, et al. |
| 2 | [Matplotlib: A 2D Graphics Environment](https://doi.org/10.1109/mcse.2007.55) | 2007 | 22 | 47656 | Computing in Science & Engineering | John D. Hunter |
| 3 | [Array programming with NumPy](https://doi.org/10.1038/s41586-020-2649-2) | 2020 | 21 | 36755 | Nature | Charles R. Harris, KJ Millman, Stefan Johann Van Walt, et al. |
| 4 | [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://doi.org/10.1007/978-3-319-24574-4_28) | 2015 | 21 | 119560 | Lecture notes in computer science | Olaf Ronneberger, Philipp Fischer, Thomas Brox |
| 5 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://doi.org/10.1145/3600006.3613165) | 2023 | 19 | 12182 | ACM SIGOPS Symposium on Operating Systems Principles (SOSP) | Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, et al. |
| 6 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 19 | 58068 | arXiv | OpenAI, Joshua Achiam, Steven Adler, et al. |
| 7 | [Deep Residual Learning for Image Recognition](https://doi.org/10.1109/cvpr.2016.90) | 2016 | 19 | 294453 | IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings | Kaiming He, Xiangyu Zhang, Shaoqing Ren, et al. |
| 8 | [Attention Is All You Need](https://doi.org/10.48550/arxiv.1706.03762) | 2017 | 18 | 132206 | neural information processing systems | Ashish Vaswani, Noam Shazeer, Niki Jitendra Parmar, et al. |
| 9 | [Generalized Gradient Approximation Made Simple](https://doi.org/10.1103/physrevlett.77.3865) | 1996 | 18 | 229205 | Physical Review Letters | John P. Perdew, Kieron Burke, Matthias Ernzerhof |
| 10 | [Planck 2018 results: VI. Cosmological parameters](https://doi.org/10.1051/0004-6361/201833910) | 2020 | 17 | 27368 | Astronomy and Astrophysics | N. Aghanim, Y. Akrami, M. Ashdown, et al. |

### Topic: machine learning

Topic: machine learning — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 220 | 175084 | Machine Learning | Leo Breiman |
| 2 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 163 | 60376 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 3 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 157 | 80014 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |
| 4 | [Scikit-learn: Machine Learning in Python](https://openalex.org/W2997591727) | 2011 | 95 | 73522 | Journal of Machine Learning Research | PedregosaFabian, VaroquauxGaël, GramfortAlexandre, et al. |
| 5 | [Greedy function approximation: A gradient boosting machine.](https://doi.org/10.1214/aos/1013203451) | 2001 | 76 | 41222 | The Annals of Statistics | Jerome H. Friedman |
| 6 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 61 | 14738 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 7 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 56 | 8849 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 8 | [Cross‐validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure](https://doi.org/10.1111/ecog.02881) | 2017 | 55 | 6302 | Ecography | David R. Roberts, Volker Bahn, Simone Ciuti, et al. |
| 9 | [Support-Vector Networks](https://doi.org/10.1007/bf00994018) | 1995 | 52 | 75638 | Machine Learning | Corinna Cortes, Vladimir N. Vapnik |
| 10 | [LightGBM: A Highly Efficient Gradient Boosting Decision Tree](https://openalex.org/W2768348081) | 2017 | 47 | 24804 | neural information processing systems | Guolin Ke, Qi Meng, Thomas Finley, et al. |

#### Recent Movers in machine learning

Papers from the last 3 years (2023-2026) with most recent citations in **machine learning**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods](https://doi.org/10.1136/bmj-2023-078378) | 2024 | 56 | 8849 | BMJ | Gary S. Collins, Karel G.M. Moons, Paula Dhiman, et al. |
| 2 | [Leakage and the reproducibility crisis in machine-learning-based science](https://doi.org/10.1016/j.patter.2023.100804) | 2023 | 38 | 3937 | Patterns | Sayash Kapoor, Arvind Narayanan |
| 3 | [PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods](https://doi.org/10.1136/bmj-2024-082505) | 2025 | 21 | 2146 | BMJ | Karel G.M. Moons, Johanna AAG Damen, Tabea Kaul, et al. |
| 4 | [Global cancer statistics 2022: GLOBOCAN estimates of incidence and mortality worldwide for 36 cancers in 185 countries](https://doi.org/10.3322/caac.21834) | 2024 | 14 | 45676 | CA A Cancer Journal for Clinicians | Freddie Bray, Mathieu Laversanne, Hyuna Sung, et al. |
| 5 | [A foundation model for atomistic materials chemistry](https://doi.org/10.1063/5.0297006) | 2025 | 11 | 1503 | The Journal of Chemical Physics | Ilyes Batatia, Philipp Benner, Yuan Chiang, et al. |
| 6 | [CHGNet as a pretrained universal neural network potential for charge-informed atomistic modelling](https://doi.org/10.1038/s42256-023-00716-3) | 2023 | 11 | 1723 | Nature Machine Intelligence | Bowen Deng, Peichen Zhong, KyuJung Jun, et al. |
| 7 | [Conformal Prediction: A Gentle Introduction](https://doi.org/10.1561/2200000101) | 2023 | 9 | 4134 | Foundations and Trends® in Machine Learning | Anastasios N. Angelopoulos, Stephen Bates |

### Topic: large language models

Topic: large language models — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://doi.org/10.48550/arxiv.2005.11401) | 2020 | 97 | 31182 | neural information processing systems | Patrick Lewis, Ethan Perez, Aleksandra Piktus, et al. |
| 2 | [Chain-Of-Thought Prompting Elicits Reasoning in Large Language Models](https://doi.org/10.52202/068431-1800) | 2022 | 87 | 41207 | neural information processing systems | Jason Wei, Xuezhi Wang, Dale Schuurmans, et al. |
| 3 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 85 | 32566 | HAL | Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, et al. |
| 4 | [LoRA: Low-Rank Adaptation of Large Language Models](https://doi.org/10.48550/arxiv.2106.09685) | 2022 | 84 | 41803 | International Conference on Learning Representations | J. Edward Hu, Yelong Shen, Phillip Wallis, et al. |
| 5 | [Language Models are Few-Shot Learners](https://doi.org/10.48550/arxiv.2005.14165) | 2020 | 78 | 63934 | neural information processing systems | Brown, Tom B., Benjamin Mann, Nick Ryder, et al. |
| 6 | [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://doi.org/10.18653/v1/n19-1423) | 2019 | 75 | 157942 | Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) | Jacob Devlin, Ming-Wei Chang, Kenton Lee, et al. |
| 7 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 70 | 21600 | arXiv | An Yang, A. Li, Baosong Yang, et al. |
| 8 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 61 | 58068 | arXiv | OpenAI, Joshua Achiam, Steven Adler, et al. |
| 9 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://doi.org/10.48550/arxiv.2210.03629) | 2023 | 55 | 15645 | International Conference on Learning Representations | Shunyu Yao, Jeffrey W. Zhao, Dian Yu, et al. |
| 10 | [Qwen2.5 Technical Report](https://doi.org/10.48550/arxiv.2412.15115) | 2024 | 52 | 12929 | arXiv | Qwen, :, Yang An, et al. |

#### Recent Movers in large language models

Papers from the last 3 years (2023-2026) with most recent citations in **large language models**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [The Llama 3 Herd of Models](https://doi.org/10.48550/arxiv.2407.21783) | 2024 | 85 | 32566 | HAL | Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, et al. |
| 2 | [Qwen3 Technical Report](https://doi.org/10.48550/arxiv.2505.09388) | 2025 | 70 | 21600 | arXiv | An Yang, A. Li, Baosong Yang, et al. |
| 3 | [GPT-4 Technical Report](https://doi.org/10.48550/arxiv.2303.08774) | 2023 | 61 | 58068 | arXiv | OpenAI, Joshua Achiam, Steven Adler, et al. |
| 4 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://doi.org/10.48550/arxiv.2210.03629) | 2023 | 55 | 15645 | International Conference on Learning Representations | Shunyu Yao, Jeffrey W. Zhao, Dian Yu, et al. |
| 5 | [Qwen2.5 Technical Report](https://doi.org/10.48550/arxiv.2412.15115) | 2024 | 52 | 12929 | arXiv | Qwen, :, Yang An, et al. |
| 6 | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) | 2025 | 52 | 20324 | Nature | Daya Guo, Dejian Yang, Haowei Zhang, et al. |
| 7 | [Survey of Hallucination in Natural Language Generation](https://doi.org/10.1145/3571730) | 2023 | 49 | 12464 | ACM Computing Surveys | Ziwei Ji, Nayeon Lee, Rita Frieske, et al. |
| 8 | [Lost in the Middle: How Language Models Use Long Contexts](https://doi.org/10.1162/tacl_a_00638) | 2024 | 42 | 7595 | Transactions of the Association for Computational Linguistics | Nelson F. Liu, Kevin Lin, John Hewitt, et al. |
| 9 | [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://doi.org/10.52202/075280-2020) | 2023 | 42 | 16369 | neural information processing systems | Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. |
| 10 | [Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2) | 2023 | 41 | 7869 | Nature | Karan Singhal, Shekoofeh Azizi, Tao Tu, et al. |

### Topic: game theory

Topic: game theory — window last 10 days. Sampled up to 2000 recent works. Showing top 10.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [A Unified Approach to Interpreting Model Predictions](https://doi.org/10.48550/arxiv.1705.07874) | 2017 | 47 | 60376 | neural information processing systems | Scott Lundberg, Su‐In Lee |
| 2 | [Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being.](https://doi.org/10.1037/0003-066x.55.1.68) | 2000 | 36 | 76349 | American Psychologist | Richard M. Ryan, Edward L. Deci |
| 3 | [Using thematic analysis in psychology](https://doi.org/10.1191/1478088706qp063oa) | 2006 | 34 | 311797 | Qualitative Research in Psychology | Virginia Braun, Victoria Clarke |
| 4 | [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71) | 2021 | 32 | 167599 | BMJ | Matthew James Page, Joanne E. McKenzie, Patrick M. Bossuyt, et al. |
| 5 | [From game design elements to gamefulness: defining "gamification"](https://doi.org/10.1145/2181037.2181040) | 2011 | 28 | 18279 | International Academic Mindtrek Conference (Mindtrek) | Sebastian Deterding, Dan Dixon, Rilla Khaled, et al. |
| 6 | [Governing the Commons: The Evolution of Institutions for Collective Action](https://doi.org/10.1017/cbo9780511807763) | 1990 | 24 | 42043 | Cambridge University Press eBooks | Elinor Ostrom |
| 7 | [Foundations of Game-Based Learning](https://doi.org/10.1080/00461520.2015.1122533) | 2015 | 20 | 3646 | Educational Psychologist | Jan L. Plass, Bruce D. Homer, Charles K. Kinzer |
| 8 | [Random Forests](https://doi.org/10.1023/a:1010933404324) | 2001 | 20 | 175084 | Machine Learning | Leo Breiman |
| 9 | [From local explanations to global understanding with explainable AI for trees](https://doi.org/10.1038/s42256-019-0138-9) | 2020 | 18 | 14738 | Nature Machine Intelligence | Scott Lundberg, Gabriel Erion, Hugh Chen, et al. |
| 10 | [XGBoost: A Scalable Tree Boosting System](https://doi.org/10.1145/2939672.2939785) | 2016 | 18 | 80014 | ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) | Tianqi Chen, Carlos Guestrin |

#### Recent Movers in game theory

Papers from the last 3 years (2023-2026) with most recent citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | [The Past, Present, and Future of the Cognitive Theory of Multimedia Learning](https://doi.org/10.1007/s10648-023-09842-1) | 2024 | 11 | 2285 | Educational Psychology Review | Richard E. Mayer |
| 2 | [Examining the effectiveness of gamification as a tool promoting teaching and learning in educational settings: a meta-analysis](https://doi.org/10.3389/fpsyg.2023.1253549) | 2023 | 9 | 722 | Frontiers in Psychology | Minzi Li, Siyu Ma, Yuyang Shi |
| 3 | ["Qiutong Cunyi" in Diplomacy: Invariance in the Topology and Geometry of Coupled Generative Systems](https://doi.org/10.2139/ssrn.7221019) | 2026 | 8 | 29 | SSRN Electronic Journal | Wanhong HUANG |
| 4 | [Gamification enhances student intrinsic motivation, perceptions of autonomy and relatedness, but minimal impact on competency: a meta-analysis and systematic review](https://doi.org/10.1007/s11423-023-10337-7) | 2024 | 8 | 702 | Educational Technology Research and Development | Liuyufeng Li, Khe Foon Hew, Jiahui Du |
| 5 | [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | 2023 | 8 | 9071 | ACM Symposium on User Interface Software and Technology (UIST) | Joon-Sung Park, Joseph C. O'Brien, Carrie Jun Cai, et al. |
| 6 | [The Strategic Relocation of Generativity in the AI Era with an Evolutionary Algorithm, and the Debt of Generativity](https://doi.org/10.17613/ray4p-ark28) | 2026 | 7 | 29 | Zenodo (CERN European Organization for Nuclear Research) | Wanhong HUANG |
| 7 | [Effectiveness of digital educational game and game design in STEM learning: a meta-analytic review](https://doi.org/10.1186/s40594-023-00424-9) | 2023 | 7 | 326 | International Journal of STEM Education | Yang Gui, Zhihui Cai, Yajiao Yang, et al. |

#### Future Hits in game theory

Papers with high recency ratio but < 100 total citations in **game theory**. Window last 10 days. Sampled up to 2000 recent works.

| # | Title | Year | Recent | Total | Venue | Authors |
|---:|---|---:|---:|---:|---|---|
| 1 | ["Qiutong Cunyi" in Diplomacy: Invariance in the Topology and Geometry of Coupled Generative Systems](https://doi.org/10.2139/ssrn.7221019) | 2026 | 8 | 29 | SSRN Electronic Journal | Wanhong HUANG |
| 2 | [The Strategic Relocation of Generativity in the AI Era with an Evolutionary Algorithm, and the Debt of Generativity](https://doi.org/10.17613/ray4p-ark28) | 2026 | 7 | 29 | Zenodo (CERN European Organization for Nuclear Research) | Wanhong HUANG |
<!-- TRENDING-END -->
