# Explainable Reinforcement Learning (XRL) Resources

[![Cite](https://img.shields.io/badge/cite-10.1007/S10994--023--06479--7-orange)](https://doi.org/10.1007/S10994-023-06479-7) ![Papers: 290](https://img.shields.io/badge/papers-290-blue) ![Last Updated: 2026-11-12](https://img.shields.io/badge/last_updated-2026--11--12-green) [![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

Explainable reinforcement learning (XRL) aims to make the goals, decisions, and learned behavior of RL agents understandable to humans. This repository is a curated, comprehensive bibliography of the field: **18 surveys, 261 articles, 10 PhD theses, and 1 overview** published between 2016 and 2026.

Topics include interpretable policies, saliency and attribution methods, counterfactual explanations, policy and trajectory summarization, reward decomposition, and programmatic or neuro-symbolic agents.

⭐ Star the repo to help others find it. [Open an issue](../../issues) to suggest a paper or report an error, or reach out at contact (at) xrl (dot) ai.

## How to Use This List

New to XRL? Begin with the **General XRL Surveys** under **Survey Papers** for a grounded overview of the field, and see **PhD Theses** for in-depth treatments of individual lines of work. To keep up with current work, skim **Recently Added**. To find work on a specific technique, use the **Table of Contents** to jump to its topic under **Papers**, where each table lists the newest papers first.

## Table of Contents

- [Resources](#resources)
- [Survey Papers](#survey-papers) (18 papers)
  - [General XRL Surveys](#general-xrl-surveys) (9)
  - [Focused Surveys](#focused-surveys) (4)
  - [Application Domains](#application-domains) (3)
  - [Frameworks and Perspectives](#frameworks-and-perspectives) (2)
- [PhD Theses](#phd-theses) (10 theses)
- [Papers](#papers) (261 papers)
  - [Decision Trees and Rules](#decision-trees-and-rules) (39)
  - [Programmatic and Symbolic Policies](#programmatic-and-symbolic-policies) (30)
  - [Concepts and Learned Representations](#concepts-and-learned-representations) (39)
  - [Saliency and Feature Attribution](#saliency-and-feature-attribution) (48)
  - [Counterfactual and Contrastive Explanations](#counterfactual-and-contrastive-explanations) (17)
  - [Policy Summarization and Critical States](#policy-summarization-and-critical-states) (34)
  - [Reward and Value Explanations](#reward-and-value-explanations) (17)
  - [Causal and Outcome Explanations](#causal-and-outcome-explanations) (11)
  - [Natural Language Explanations](#natural-language-explanations) (10)
  - [Visual Analytics](#visual-analytics) (12)
  - [Human Studies and Evaluation](#human-studies-and-evaluation) (4)


## Recently Added

- [A survey of explainable reinforcement learning: targets, methods and needs](https://doi.org/10.1613/jair.1.20550) — J. Artif. Intell. Res., 2026
- [Selecting Decision-Relevant Concepts in Reinforcement Learning](https://doi.org/10.48550/arXiv.2604.04808) — CoRR, 2026
- [Interpretability in Action: Exploratory Analysis of VPT, a Minecraft Agent](https://arxiv.org/abs/2407.12161) — Mechanistic Interpretability Workshop @ ICML, 2024
- [Making Teams and Influencing Agents: Efficiently Coordinating Decision Trees for Interpretable Multi-Agent Reinforcement Learning](https://doi.org/10.1609/aies.v8i1.36571) — AIES, 2025
- [MAVIPER: Learning Decision Tree Policies for Interpretable Multi-agent Reinforcement Learning](https://doi.org/10.1007/978-3-031-26412-2_16) — ECML PKDD, 2023
- [Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning](https://doi.org/10.1609/aies.v8i2.36668) — AIES, 2025
- [LICORICE: Label-Efficient Concept-Based Interpretable Reinforcement Learning](https://openreview.net/forum?id=Mjn53GtMxi) — ICLR, 2025
- [Interpretable Deep Reinforcement Learning Via Concept-Based Policy Distillation](https://doi.org/10.1007/S10994-025-06928-5) — Mach. Learn., 2025
- [Hierarchical Programmatic Option Framework](http://papers.nips.cc/paper_files/paper/2024/hash/e51ec47238fc3e82c269965c5533f9ef-Abstract-Conference.html) — NeurIPS, 2024
- [Interpretable Concept Bottlenecks to Align Reinforcement Learning Agents](http://papers.nips.cc/paper_files/paper/2024/hash/7b76eea0c3683e440c3d362620f578cd-Abstract-Conference.html) — NeurIPS, 2024

## Resources

- [Awesome Explainable Reinforcement Learning](https://github.com/Plankson/awesome-explainable-reinforcement-learning) — curated list of XRL papers and resources
- [AAAI 2024 Workshop on eXplainable AI approaches for Deep Reinforcement Learning (XAI4DRL)](https://openreview.net/group?id=AAAI.org%2F2024%2FWorkshop%2FXAI4DR) — workshop proceedings on OpenReview
- [RLC 2024 Workshop on Interpretable Policies in Reinforcement Learning (InterpPol)](https://openreview.net/group?id=rl-conference.cc/RLC/2024/Workshop/InterpPol) — workshop proceedings on OpenReview
- [RLC 2025 Workshop on Programmatic Reinforcement Learning (PRL)](https://openreview.net/group?id=rl-conference.cc/RLC/2025/Workshop/PRL) — workshop proceedings on OpenReview
- [Explanations for Sequential Decision-Making - an Overview](https://doi.org/10.1609/aaai.v40i48.42129) — AAAI 2026 overview by Baier et al.

## Survey Papers

### General XRL Surveys

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1613/jair.1.20550) | A survey of explainable reinforcement learning: targets, methods and needs | J. Artif. Intell. Res. | 2026 |
| [2](https://doi.org/10.1145/3616864) | Explainable Reinforcement Learning: A Survey and Comparative Review | ACM Comput. Surv. | 2024 |
| [3](https://doi.org/10.1007/S10994-023-06479-7) | Explainable reinforcement learning (XRL): a systematic literature review and taxonomy | Mach. Learn. | 2024 |
| [4](https://doi.org/10.48550/ARXIV.2211.06665) | A Survey on Explainable Reinforcement Learning: Concepts, Algorithms, Challenges | CoRR | 2023 |
| [5](https://doi.org/10.1145/3527448) | Explainable Deep Reinforcement Learning: State of the Art and Challenges | ACM Comput. Surv. | 2022 |
| [6](https://doi.org/10.3389/FRAI.2021.550030) | Explainable AI and Reinforcement Learning - A Systematic Review of Current Approaches and Trends | Frontiers Artif. Intell. | 2021 |
| [7](https://doi.org/10.1016/J.KNOSYS.2020.106685) | Explainability in deep reinforcement learning | Knowl. Based Syst. | 2021 |
| [8](https://doi.org/10.1007/978-3-030-57321-8_5) | Explainable Reinforcement Learning: A Survey | CD-MAKE | 2020 |
| [9](https://doi.org/10.1109/ACCESS.2020.3023394) | Reinforcement Learning Interpretation Methods: A Survey | IEEE Access | 2020 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Focused Surveys

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/ARXIV.2502.06869) | A Survey on Explainable Deep Reinforcement Learning | CoRR | 2025 |
| [2](https://doi.org/10.1145/3648472) | Redefining Counterfactual Explanations for Reinforcement Learning: Overview, Challenges and Opportunities | ACM Comput. Surv. | 2024 |
| [3](https://www.taylorfrancis.com/chapters/edit/10.1201/9781003355281-2/survey-global-explanations-reinforcement-learning-yotam-amitai-ofra-amir) | A Survey of Global Explanations in Reinforcement Learning | Explainable Agency in Artificial Intelligence | 2024 |
| [4](https://doi.org/10.1007/s10994-024-06543-w) | A survey on interpretable reinforcement learning | Mach. Learn. | 2024 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Application Domains

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1007/978-3-031-47518-4) | Explainable and Interpretable Reinforcement Learning for Robotics | SLAIML | 2024 |
| [2](https://doi.org/10.1145/3623377) | Explainability in Deep Reinforcement Learning, a Review into Current Methods and Applications | ACM Comput. Surv. | 2023 |
| [3](https://doi.org/10.1201/9781003324140-5) | Advances in Explainable Reinforcement Learning: An Intelligent Transportation Systems Perspective | Explainable Artificial Intelligence for Intelligent Transportation Systems | 2023 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Frameworks and Perspectives

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1007/S00521-023-08423-1) | Explainable reinforcement learning for broad-XAI: a conceptual framework and survey | Neural Comput. Appl. | 2023 |
| [2](https://doi.org/10.48550/ARXIV.2203.11547) | Explainability in reinforcement learning: perspective and position | CoRR | 2022 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

## PhD Theses

| #/Link | Title | Author | University | Year |
|:---:|:---|:---|:---|:---:|
| [1](https://doi.org/10.1184/R1/30346783.v1) | Human-Centered Reinforcement Learning | Stephanie Milani | Carnegie Mellon University | 2025 |
| [2](https://hdl.handle.net/11250/3188778) | Explainable Reinforcement Learning (XRL): Simplifying Agent Behavior | Yanzhe Bekkemoen | Norwegian University of Science and Technology, Trondheim, Norway | 2025 |
| [3](https://www.tara.tcd.ie/items/aeb43602-e882-49b5-be98-b88f49aa7d02) | Counterfactual and Semifactual Explanations for Reinforcement Learning | Jasmina Gajcin | Trinity College Dublin, School of Computer Science & Statistics | 2025 |
| [4](https://eprints.soton.ac.uk/id/eprint/502074/) | Explaining the future context of deep reinforcement learning agents' decision-making | Mark Towers | University of Southampton | 2025 |
| [5](https://doi.org/10.15126/thesis.901453) | On the Interpretability of Reinforcement Learning | Herman Yau | University of Surrey | 2025 |
| [6](https://doi.org/10.70675/ac52f6fbz6a50z4f8bz803bz8f4fb499d48d) | Interprétabilité, arbres de décision, prise de décision séquentielle | Hector Kohler | Université de Lille | 2025 |
| [7](https://hdl.handle.net/1983/31791fe1-f9b5-464f-973a-6c0ec3319185) | Tree Models for Interpretable Agents | Tom Bewley | University of Bristol | 2024 |
| [8](https://opus.bibliothek.uni-augsburg.de/opus4/116477) | Towards a combined local and global explanation framework for deep reinforcement learning agents with visual input: novel methods and insights from human evaluation | Tobias Huber | Universität Augsburg | 2024 |
| [9](https://minerva-access.unimelb.edu.au/items/5685ee0b-2656-59e4-860d-3f66a9851edd) | Explainable Reinforcement Learning Through a Causal Lens | Prashan Madumal | The University of Melbourne | 2021 |
| [10](https://mediatum.ub.tum.de/1467616) | Interpretable Reinforcement Learning Policies by Evolutionary Computation | Daniel Hein | Technische Universität München | 2019 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

## Papers

**Top venues:** [NeurIPS](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22NeurIPS%22) (19) | [ICLR](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22ICLR%22) (16) | [AAAI](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22AAAI%22) (11) | [ICML](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22ICML%22) (10) | [AAMAS](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22AAMAS%22) (9) | [CoRR](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22CoRR%22) (9) | [XAI Workshop @ IJCAI](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22XAI%20Workshop%20%40%20IJCAI%22) (5) | [AIES](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22AIES%22) (4) | [Artif. Intell.](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22Artif.%20Intell.%22) (4) | [ECML PKDD](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22ECML%20PKDD%22) (4) | [IEEE Robotics Autom. Lett.](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22IEEE%20Robotics%20Autom.%20Lett.%22) (4) | [IJCAI](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22IJCAI%22) (4) | [IROS](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22IROS%22) (4) | [SSCI](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22SSCI%22) (4) | [Eng. Appl. Artif. Intell.](https://github.com/yanzheb/explainable-reinforcement-learning/search?q=%22Eng.%20Appl.%20Artif.%20Intell.%22) (3)

### Decision Trees and Rules

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1609/aies.v8i2.36668) | Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning | AIES | 2025 |
| [2](https://doi.org/10.1609/aies.v8i1.36571) | Making Teams and Influencing Agents: Efficiently Coordinating Decision Trees for Interpretable Multi-Agent Reinforcement Learning | AIES | 2025 |
| [3](https://doi.org/10.48550/ARXIV.2405.14956) | Interpretable and Editable Programmatic Tree Policies for Reinforcement Learning | CoRR | 2024 |
| [4](https://doi.org/10.1007/978-3-031-26412-2_16) | MAVIPER: Learning Decision Tree Policies for Interpretable Multi-agent Reinforcement Learning | ECML PKDD | 2023 |
| [5](https://doi.org/10.1007/978-3-031-40878-6_10) | Inherently Interpretable Deep Reinforcement Learning Through Online Mimicking | EXTRAAMAS | 2023 |
| [6](https://doi.org/10.1109/TCSS.2022.3225362) | Extracting Decision Tree From Trained Deep Reinforcement Learning in Traffic Signal Control | IEEE Trans. Comput. Soc. Syst. | 2023 |
| [7](https://doi.org/10.1016/J.NEUCOM.2022.10.014) | Model tree methods for explaining deep reinforcement learning agents in real-time robotic applications | Neurocomputing | 2023 |
| [8](https://doi.org/10.1016/j.epsr.2022.107932) | Enhanced Oblique Decision Tree Enabled Policy Extraction for Deep Reinforcement Learning in Power System Emergency Control | Electric Power Systems Research | 2022 |
| [9](https://openreview.net/forum?id=AJsI-ymaKn_) | POETREE: Interpretable Policy Learning with Adaptive Decision Trees | ICLR | 2022 |
| [10](https://doi.org/10.1109/TCYB.2022.3180664) | Toward Interpretable-AI Policies Using Evolutionary Nonlinear Decision Trees for Discrete-Action Systems | IEEE Transactions on Cybernetics | 2022 |
| [11](https://doi.org/10.1016/J.NEUNET.2022.03.022) | Mo\"ET: Mixture of Expert Trees and its application to verifiable reinforcement learning | Neural Networks | 2022 |
| [12](https://doi.org/10.15607/RSS.2022.XVIII.068) | Learning Interpretable, High-Performing Policies for Autonomous Driving | Robotics: Science and Systems | 2022 |
| [13](https://doi.org/10.1609/AAAI.V35I11.17192) | Iterative Bounding MDPs: Learning Interpretable Policies via Non-Interpretable Methods | AAAI | 2021 |
| [14](https://doi.org/10.1609/AAAI.V35I13.17360) | TripleTree: A Versatile Interpretable Representation of Black Box Agents and their Environments | AAAI | 2021 |
| [15](https://ojs.aaai.org/index.php/AIIDE/article/view/18894) | Explaining Deep Reinforcement Learning Agents in the Atari Domain through a Surrogate Model | AIIDE | 2021 |
| [16](https://doi.org/10.48550/arXiv.2011.07553) | CDT: Cascading Decision Trees for Explainable Reinforcement Learning | CoRR | 2021 |
| [17](https://doi.org/10.23919/ECC54610.2021.9655007) | Approximating a deep reinforcement learning docking agent using linear model trees | ECC | 2021 |
| [18](https://doi.org/10.1007/978-3-030-79457-6_15) | Explainable Reinforcement Learning with the Tsetlin Machine | IEA/AIE | 2021 |
| [19](https://doi.org/10.1109/TFUZZ.2020.2999776) | Explaining Deep Learning Models Through Rule-Based Approximation and Visualization | IEEE Trans. Fuzzy Syst. | 2021 |
| [20](https://doi.org/10.1109/IROS51168.2021.9636759) | XAI-N: Sensor-based Robot Navigation using Expert Policies and Decision Trees | IROS | 2021 |
| [21](https://doi.org/10.1109/ITSC48978.2021.9565053) | Mixed Autonomous Supervision in Traffic Signal Control | ITSC | 2021 |
| [22](https://doi.org/10.1109/IV48863.2021.9575328) | Can You Trust Your Autonomous Car? Interpretable and Verifiably Safe Reinforcement Learning | IV | 2021 |
| [23](https://doi.org/10.3390/jmse9111178) | Explaining a Deep Reinforcement Learning Docking Agent Using Linear Model Trees with User Adapted Visualization | Journal of Marine Science and Engineering | 2021 |
| [24](https://proceedings.neurips.cc/paper/2021/hash/a35fe7f7fe8217b4369a0af4244d1fca-Abstract.html) | Learning Tree Interpretation from Object Representation for Deep Reinforcement Learning | NeurIPS | 2021 |
| [25](https://doi.org/10.1109/SSCI50451.2021.9660048) | A co-evolutionary approach to interpretable reinforcement learning in environments with continuous action spaces | SSCI | 2021 |
| [26](https://doi.org/10.1109/SSCI50451.2021.9659552) | Interpretable AI Agent Through Nonlinear Decision Trees for Lane Change Problem | SSCI | 2021 |
| [27](http://proceedings.mlr.press/v108/silva20a.html) | Optimization Methods for Interpretable Differentiable Decision Trees Applied to Reinforcement Learning | AISTATS | 2020 |
| [28](https://arxiv.org/abs/2011.09004) | Explaining Conditions for Reinforcement Learning Behaviors from Real and Imagined Data | Challenges of Real-World RL Workshop @ NeurIPS | 2020 |
| [29](https://doi.org/10.1016/J.ENGAPPAI.2020.103559) | Interpretable policies for reinforcement learning by empirical fuzzy sets | Eng. Appl. Artif. Intell. | 2020 |
| [30](https://doi.org/10.1109/IJCNN48605.2020.9207648) | Improved Policy Extraction via Online Q-Value Distillation | IJCNN | 2020 |
| [31](https://doi.org/10.1007/s12008-020-00717-1) | Explainable navigation system using fuzzy reinforcement learning | IJIDeM | 2020 |
| [32](https://doi.org/10.1016/J.ROBOT.2020.103568) | Combining reinforcement learning with rule-based controllers for transparent and general decision-making in autonomous driving | Robotics Auton. Syst. | 2020 |
| [33](https://doi.org/10.1007/978-3-030-73959-1_16) | Modelling Agent Policies with Interpretable Imitation Learning | TAILOR | 2020 |
| [34](https://doi.org/10.1109/ICMLA.2019.00041) | Interpretable Approximation of a Deep Reinforcement Learning Agent as a Set of If-Then Rules | ICMLA | 2019 |
| [35](https://sites.google.com/view/xai2019/home) | Distilling Deep Reinforcement Learning Policies in Soft Decision Trees | XAI Workshop @ IJCAI | 2019 |
| [36](https://doi.org/10.1007/978-3-030-10928-8_25) | Toward Interpretable Deep Reinforcement Learning with Linear Model U-Trees | ECML PKDD | 2018 |
| [37](https://doi.org/10.1145/3205651.3208277) | Generating interpretable fuzzy controllers using particle swarm optimization and genetic programming | GECCO | 2018 |
| [38](https://proceedings.neurips.cc/paper/2018/hash/e6d8545daa42d5ced125a4bf747b3688-Abstract.html) | Verifiable Reinforcement Learning via Policy Extraction | NeurIPS | 2018 |
| [39](https://doi.org/10.1016/J.ENGAPPAI.2017.07.005) | Particle swarm optimization for generating interpretable fuzzy reinforcement learning policies | Eng. Appl. Artif. Intell. | 2017 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Programmatic and Symbolic Policies

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://dl.acm.org/doi/10.5555/3709347.3743538) | Neural DNF-MT: A Neuro-symbolic Approach for Learning Interpretable and Editable Policies | AAMAS | 2025 |
| [2](https://openreview.net/forum?id=kreQkWaOK5) | From Explainability to Interpretability: Interpretable Reinforcement Learning Via Model Explanations | RLC | 2025 |
| [3](https://openreview.net/forum?id=0P3kaNluGj) | End-to-End Neuro-Symbolic Reinforcement Learning with Textual Explanations | ICML | 2024 |
| [4](http://papers.nips.cc/paper_files/paper/2024/hash/e51ec47238fc3e82c269965c5533f9ef-Abstract-Conference.html) | Hierarchical Programmatic Option Framework | NeurIPS | 2024 |
| [5](https://doi.org/10.1609/AIIDE.V19I1.27516) | Learning of Generalizable and Interpretable Knowledge in Grid-Based Reinforcement Learning Environments | AIIDE | 2023 |
| [6](https://doi.org/10.1007/978-3-031-43421-1_13) | Deep Explainable Relational Reinforcement Learning: A Neuro-Symbolic Approach | ECML PKDD | 2023 |
| [7](https://openreview.net/forum?id=PbMBfRpVgU) | Interpretable and Explainable Logical Policies via Neurally Guided Symbolic Abstraction | NeurIPS | 2023 |
| [8](https://doi.org/10.1007/978-3-031-02056-8_18) | Multi-objective Genetic Programming for Explainable Reinforcement Learning | EuroGP | 2022 |
| [9](https://doi.org/10.5220/0010796300003116) | Deep-Learning-based Fuzzy Symbolic Processing with Agents Capable of Knowledge Communication | ICAART | 2022 |
| [10](https://openreview.net/forum?id=6Tk2noBdvxt) | Programmatic Reinforcement Learning without Oracles | ICLR | 2022 |
| [11](https://doi.org/10.1109/TITS.2021.3096998) | Hierarchical Program-Triggered Reinforcement Learning Agents for Automated Driving | IEEE Trans. Intell. Transp. Syst. | 2022 |
| [12](http://papers.nips.cc/paper_files/paper/2022/hash/7dd309df03d37643b96f5048b44da798-Abstract-Conference.html) | GALOIS: Boosting Deep Reinforcement Learning via Generalizable Logic Synthesis | NeurIPS | 2022 |
| [13](https://doi.org/10.1609/AAAI.V35I9.16935) | DeepSynth: Automata Synthesis for Automatic Task Segmentation in Deep Reinforcement Learning | AAAI | 2021 |
| [14](https://doi.org/10.1007/978-3-030-86520-7_38) | Off-Policy Differentiable Logic Reinforcement Learning | ECML PKDD | 2021 |
| [15](https://doi.org/10.18653/V1/2021.EMNLP-MAIN.283) | Neuro-Symbolic Reinforcement Learning with First-Order Logic | EMNLP | 2021 |
| [16](http://proceedings.mlr.press/v139/landajuela21a.html) | Discovering symbolic policies with deep reinforcement learning | ICML | 2021 |
| [17](https://doi.org/10.1109/ACCESS.2021.3119000) | Symbolic Regression Methods for Reinforcement Learning | IEEE Access | 2021 |
| [18](https://doi.org/10.1007/978-3-030-97454-1_11) | Programmatic Policy Extraction by Iterative Local Search | ILP | 2021 |
| [19](https://doi.org/10.1007/S10994-021-05963-2) | Automatic discovery of interpretable planning strategies | Mach. Learn. | 2021 |
| [20](https://proceedings.neurips.cc/paper/2021/hash/d37124c4c79f357cb02c655671a432fa-Abstract.html) | Learning to Synthesize Programs as Interpretable and Generalizable Policies | NeurIPS | 2021 |
| [21](https://dl.acm.org/doi/10.5555/3398761.3398777) | Learning an Interpretable Traffic Signal Control Policy | AAMAS | 2020 |
| [22](https://doi.org/10.1007/s40747-020-00175-y) | Interpretable policy derivation for reinforcement learning based on evolutionary feature synthesis | Complex & Intelligent Systems | 2020 |
| [23](https://doi.org/10.1109/ITSC45102.2020.9294213) | Explainability of Intelligent Transportation Systems using Knowledge Compilation: a Traffic Light Controller Case | ITSC | 2020 |
| [24](https://doi.org/10.1007/978-3-031-04083-2_11) | Interpretable, Verifiable, and Robust Reinforcement Learning via Program Synthesis | xxAI - Beyond Explainable AI | 2020 |
| [25](https://doi.org/10.1609/AAAI.V33I01.33012970) | SDRL: Interpretable and Data-Efficient Deep Reinforcement Learning Leveraging Symbolic Planning | AAAI | 2019 |
| [26](http://proceedings.mlr.press/v97/jiang19a.html) | Neural Logic Reinforcement Learning | ICML | 2019 |
| [27](https://proceedings.neurips.cc/paper/2019/hash/5a44a53b7d26bb1e54c05222f186dcfb-Abstract.html) | Imitation-Projected Programmatic Reinforcement Learning | NeurIPS | 2019 |
| [28](https://doi.org/10.1126/SCIROBOTICS.AAY6276) | A formal methods approach to interpretable reinforcement learning for robotic planning | Sci. Robotics | 2019 |
| [29](https://doi.org/10.1016/J.ENGAPPAI.2018.09.007) | Interpretable policies for reinforcement learning by genetic programming | Eng. Appl. Artif. Intell. | 2018 |
| [30](http://proceedings.mlr.press/v80/verma18a.html) | Programmatically Interpretable Reinforcement Learning | ICML | 2018 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Concepts and Learned Representations

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/arXiv.2604.04808) | Selecting Decision-Relevant Concepts in Reinforcement Learning | CoRR | 2026 |
| [2](https://openreview.net/forum?id=DzGe40glxs) | Interpreting Emergent Planning in Model-Free Reinforcement Learning | ICLR | 2025 |
| [3](https://openreview.net/forum?id=Mjn53GtMxi) | LICORICE: Label-Efficient Concept-Based Interpretable Reinforcement Learning | ICLR | 2025 |
| [4](https://proceedings.mlr.press/v267/soligo25a.html) | Inducing, Detecting and Characterising Neural Modules: A Pipeline for Functional Interpretability in Reinforcement Learning | ICML | 2025 |
| [5](https://doi.org/10.1007/S10994-025-06928-5) | Interpretable Deep Reinforcement Learning Via Concept-Based Policy Distillation | Mach. Learn. | 2025 |
| [6](https://doi.org/10.48550/ARXIV.2402.12939) | Discovering Behavioral Modes in Deep Reinforcement Learning Policies Using Trajectory Clustering in Latent Space | CoRR | 2024 |
| [7](https://doi.org/10.48550/ARXIV.2406.01178) | Deep Reinforcement Learning Behavioral Mode Switching Using Optimal Control Based on a Latent Space Objective | MED | 2024 |
| [8](https://arxiv.org/abs/2407.12161) | Interpretability in Action: Exploratory Analysis of VPT, a Minecraft Agent | Mechanistic Interpretability Workshop @ ICML | 2024 |
| [9](http://papers.nips.cc/paper_files/paper/2024/hash/7b76eea0c3683e440c3d362620f578cd-Abstract-Conference.html) | Interpretable Concept Bottlenecks to Align Reinforcement Learning Agents | NeurIPS | 2024 |
| [10](https://doi.org/10.1038/s41598-024-70701-2) | Information based explanation methods for deep learning agents--with applications on large open-source chess models | Scientific Reports | 2024 |
| [11](https://doi.org/10.1007/S10489-022-03788-7) | Interpreting a deep reinforcement learning model with conceptual embedding and performance analysis | Appl. Intell. | 2023 |
| [12](https://doi.org/10.48550/ARXIV.2310.16410) | Bridging the Human-AI Knowledge Gap: Concept Discovery and Transfer in AlphaZero | CoRR | 2023 |
| [13](https://openreview.net/pdf?id=hWwY_Jq0xsN) | Towards Interpretable Deep Reinforcement Learning with Human-Friendly Prototypes | ICLR | 2023 |
| [14](https://doi.org/10.24963/IJCAI.2023/541) | Unveiling Concepts Learned by a World-Class Chess-Playing Agent | IJCAI | 2023 |
| [15](https://doi.org/10.1016/J.INS.2022.12.080) | Extracting tactics learned from self-play in general games | Inf. Sci. | 2023 |
| [16](https://openreview.net/forum?id=xGz0wAIJrS) | State2Explanation: Concept-Based Explanations to Benefit Agent Learning and User Understanding | NeurIPS | 2023 |
| [17](https://proceedings.mlr.press/v205/zabounidis23a.html) | Concept Learning for Interpretable Multi-Agent Reinforcement Learning | CoRL | 2022 |
| [18](https://doi.org/10.1007/978-3-031-19839-7_22) | InAction: Interpretable Action Decision Making for Autonomous Driving | ECCV | 2022 |
| [19](https://doi.org/10.1109/LRA.2022.3146555) | Interpretable Autonomous Flight Via Compact Visualizable Neural Circuit Policies | IEEE Robotics Autom. Lett. | 2022 |
| [20](https://doi.org/10.1109/TITS.2020.3046646) | Interpretable End-to-End Urban Autonomous Driving With Latent Deep Reinforcement Learning | IEEE Trans. Intell. Transp. Syst. | 2022 |
| [21](https://doi.org/10.1109/TPAMI.2021.3103132) | Continuous Action Reinforcement Learning From a Mixture of Interpretable Experts | IEEE Trans. Pattern Anal. Mach. Intell. | 2022 |
| [22](http://papers.nips.cc/paper_files/paper/2022/hash/ae5bf4f35236240c9460e761c60fa53d-Abstract-Conference.html) | ProtoX: Explaining a Reinforcement Learning Agent via Prototyping | NeurIPS | 2022 |
| [23](https://doi.org/10.1016/J.NEUCOM.2022.04.005) | Analysing deep reinforcement learning agents trained with domain randomisation | Neurocomputing | 2022 |
| [24](https://doi.org/10.1073/pnas.2206625119) | Acquisition of chess knowledge in AlphaZero | Proc. Natl. Acad. Sci. U.S.A. | 2022 |
| [25](https://openreview.net/forum?id=unI5ucw_Jk) | Explaining by Imitating: Understanding Decisions by Interpretable Policy Learning | ICLR | 2021 |
| [26](http://proceedings.mlr.press/v139/danesh21a.html) | Re-understanding Finite-State Representations of Recurrent Policy Networks | ICML | 2021 |
| [27](https://doi.org/10.1109/LRA.2021.3068906) | Efficient Robotic Object Search Via HIEM: Hierarchical Policy Learning With Intrinsic-Extrinsic Modeling | IEEE Robotics Autom. Lett. | 2021 |
| [28](https://doi.org/10.1109/TVT.2021.3098321) | Interpretable Decision-Making for Autonomous Vehicles at Highway On-Ramps With Latent Space Reinforcement Learning | IEEE Trans. Veh. Technol. | 2021 |
| [29](https://doi.org/10.1007/S10458-020-09451-0) | Model primitives for hierarchical lifelong reinforcement learning | Auton. Agents Multi Agent Syst. | 2020 |
| [30](https://doi.org/10.23915/distill.00029) | Understanding RL Vision | Distill | 2020 |
| [31](https://doi.org/10.1587/TRANSINF.2019EDP7170) | Towards Interpretable Reinforcement Learning with State Abstraction Driven by External Knowledge | IEICE Trans. Inf. Syst. | 2020 |
| [32](https://doi.org/10.1109/IJCNN48605.2020.9206675) | Visualization of topographical internal representation of learning robots | IJCNN | 2020 |
| [33](http://proceedings.mlr.press/v101/yang19a.html) | Towards Governing Agent's Efficacy: Action-Conditional \textdollar\(\beta\)\textdollar-VAE for Deep Transparent Reinforcement Learning | ACML | 2019 |
| [34](https://openreview.net/forum?id=HkxaFoC9KQ) | Deep reinforcement learning with relational inductive biases | ICLR | 2019 |
| [35](https://openreview.net/forum?id=S1gOpsCctm) | Learning Finite State Representations of Recurrent Policy Networks | ICLR | 2019 |
| [36](https://doi.org/10.1109/IROS40897.2019.8968488) | Dot-to-Dot: Explainable Hierarchical Reinforcement Learning for Robotic Manipulation | IROS | 2019 |
| [37](https://openreview.net/forum?id=SJJQVZW0b) | Hierarchical and Interpretable Skill Acquisition in Multi-task Reinforcement Learning | ICLR | 2018 |
| [38](https://proceedings.neurips.cc/paper/2018/hash/96f2b50b5d3613adf9c27049b2a888c7-Abstract.html) | Unsupervised Video Object Segmentation for Deep Reinforcement Learning | NeurIPS | 2018 |
| [39](http://proceedings.mlr.press/v48/zahavy16.html) | Graying the black box: Understanding DQNs | ICML | 2016 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Saliency and Feature Attribution

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/arXiv.2408.09841) | Demystifying Reinforcement Learning in Production Scheduling via Explainable AI | CoRR | 2024 |
| [2](https://doi.org/10.1109/TSMC.2023.3312411) | Leveraging Reward Consistency for Interpretable Feature Discovery in Reinforcement Learning | IEEE Trans. Syst. Man Cybern. Syst. | 2024 |
| [3](https://doi.org/10.1109/MED61351.2024.10566218) | Explaining Deep Reinforcement Learning Policies with SHAP, Decision Trees, and Prototypes | MED | 2024 |
| [4](https://proceedings.mlr.press/v202/beechey23a.html) | Explaining Reinforcement Learning with Shapley Values | ICML | 2023 |
| [5](https://doi.org/10.1016/J.NEUNET.2023.01.025) | Achieving efficient interpretability of reinforcement learning via policy distillation and selective input gradient regularization | Neural Networks | 2023 |
| [6](https://doi.org/10.1007/978-3-031-44067-0_13) | Explaining Deep Reinforcement Learning-Based Methods for Control of Building HVAC Systems | xAI | 2023 |
| [7](https://doi.org/10.3390/app12115380) | Energy-Efficient Driving for Adaptive Traffic Signal Control Environment via Explainable Reinforcement Learning | Applied Sciences | 2022 |
| [8](https://doi.org/10.3390/electronics11213599) | Attributation Analysis of Reinforcement Learning-Based Highway Driver | Electronics | 2022 |
| [9](https://doi.org/10.1145/3523111.3523127) | Mean-variance Based Risk-sensitive Reinforcement Learning with Interpretable Attention | ICMVA | 2022 |
| [10](https://doi.org/10.1109/TCSS.2021.3096824) | Explainable AI in Deep Reinforcement Learning Models for Power System Emergency Control | IEEE Trans. Comput. Soc. Syst. | 2022 |
| [11](https://doi.org/10.1109/TPAMI.2020.3037898) | Self-Supervised Discovering of Interpretable Features for Reinforcement Learning | IEEE Trans. Pattern Anal. Mach. Intell. | 2022 |
| [12](https://doi.org/10.1109/TPAMI.2021.3133717) | Temporal-Spatial Causal Interpretations for Vision-Based Reinforcement Learning | IEEE Trans. Pattern Anal. Mach. Intell. | 2022 |
| [13](https://doi.org/10.1109/TNNLS.2022.3184956) | Understanding via Exploration: Discovery of Interpretable Features With Deep Reinforcement Learning | IEEE Transactions on Neural Networks and Learning Systems | 2022 |
| [14](https://doi.org/10.1007/978-3-031-10986-7_16) | Incorporating Explanations to Balance the Exploration and Exploitation of Deep Reinforcement Learning | KSEM | 2022 |
| [15](https://doi.org/10.1007/978-3-031-10986-7_44) | Towards Explainable Reinforcement Learning Using Scoring Mechanism Augmented Agents | KSEM | 2022 |
| [16](https://doi.org/10.1111/TOPS.12573) | Toward a Psychology of Deep Reinforcement Learning Agents Using a Cognitive Architecture | Top. Cogn. Sci. | 2022 |
| [17](https://doi.org/10.1016/j.ast.2021.107052) | Explainable Deep Reinforcement Learning for UAV autonomous path planning | Aerospace Science and Technology | 2021 |
| [18](https://doi.org/10.1145/3459637.3482494) | XPM: An Explainable Deep Reinforcement Learning Framework for Portfolio Management | CIKM | 2021 |
| [19](https://doi.org/10.23919/ECC54610.2021.9654850) | Robotic Lever Manipulation using Hindsight Experience Replay and Shapley Additive Explanations | ECC | 2021 |
| [20](https://doi.org/10.5220/0010256208740881) | Explainable Reinforcement Learning for Longitudinal Control | ICAART | 2021 |
| [21](https://doi.org/10.1145/3490354.3494415) | Explainable deep reinforcement learning for portfolio management: an empirical approach | ICAIF | 2021 |
| [22](https://doi.org/10.1109/ICCV48922.2021.00752) | DRIVE: Deep Reinforced Accident Anticipation with Visual Explanation | ICCV | 2021 |
| [23](https://doi.org/10.1109/ACCESS.2021.3100007) | A Blood Glucose Control Framework Based on Reinforcement Learning With Safety and Interpretability: In Silico Validation | IEEE Access | 2021 |
| [24](https://doi.org/10.1109/LRA.2021.3091885) | Learning to Discover Task-Relevant Features for Interpretable Reinforcement Learning | IEEE Robotics Autom. Lett. | 2021 |
| [25](https://doi.org/10.1016/j.ifacol.2021.10.086) | Explainable AI methods on a deep reinforcement learning agent for automatic docking | IFAC-PapersOnLine | 2021 |
| [26](https://doi.org/10.1109/IJCNN52387.2021.9534363) | Visual Explanation using Attention Mechanism in Actor-Critic-based Deep Reinforcement Learning | IJCNN | 2021 |
| [27](https://doi.org/10.1109/IROS51168.2021.9636594) | Explaining the Decisions of Deep Policy Networks for Robotic Manipulations | IROS | 2021 |
| [28](https://proceedings.neurips.cc/paper/2021/hash/d58e2f077670f4de9cd7963c857f2534-Abstract.html) | Machine versus Human Attention in Deep Reinforcement Learning Tasks | NeurIPS | 2021 |
| [29](https://doi.org/10.1109/SMC52423.2021.9658917) | Feature-Based Interpretable Reinforcement Learning based on State-Transition Models | SMC | 2021 |
| [30](https://ceur-ws.org/Vol-2600/short4.pdf) | Attribution-based Salience Method towards Interpretable Reinforcement Learning | AAAI-MAKE | 2020 |
| [31](https://doi.org/10.1109/BIGDATA50022.2020.9377735) | Methodology for Interpretable Reinforcement Learning Model for HVAC Energy Control | Big Data | 2020 |
| [32](https://doi.org/10.1109/CVPRW50498.2020.00178) | Explaining Autonomous Driving by Learning End-to-End Visual Attention | CVPRW | 2020 |
| [33](https://doi.org/10.1145/3377930.3389847) | Neuroevolution of self-interpretable agents | GECCO | 2020 |
| [34](https://openreview.net/forum?id=SJgzLkBKPB) | Explain Your Move: Understanding Agent Actions Using Specific and Relevant Feature Attribution | ICLR | 2020 |
| [35](https://openreview.net/forum?id=rkl3m1BFDB) | Exploratory Not Explanatory: Counterfactual Analysis of Saliency Maps for Deep Reinforcement Learning | ICLR | 2020 |
| [36](https://doi.org/10.1109/LRA.2020.3011912) | Deep Reinforcement Learning for Safe Local Planning of a Ground Vehicle in Unknown Rough Terrain | IEEE Robotics Autom. Lett. | 2020 |
| [37](https://doi.org/10.1145/3394486.3403186) | xGAIL: Explainable Generative Adversarial Imitation Learning for Explainable Human Decision Analysis | KDD | 2020 |
| [38](https://doi.org/10.1609/AAAI.V33I01.33014561) | Towards Better Interpretability in Deep Q-Networks | AAAI | 2019 |
| [39](https://doi.org/10.1109/CIG.2019.8847950) | Visualization of Deep Reinforcement Learning using Grad-CAM: How AI Plays Atari Games? | CoG | 2019 |
| [40](https://doi.org/10.1109/ICCVW.2019.00522) | Free-Lunch Saliency via Attention in Atari Agents | ICCVW | 2019 |
| [41](https://doi.org/10.1007/978-3-030-37442-6_11) | Visualizing Deep Q-Learning to Understanding Behavior of Swarm Robotic System | IES | 2019 |
| [42](https://doi.org/10.1109/ITSC.2019.8917519) | Reinforcement Learning with Explainability for Traffic Signal Control | ITSC | 2019 |
| [43](https://doi.org/10.1007/978-3-030-30179-8_16) | Enhancing Explainability of Deep Reinforcement Learning Through Selective Layer-Wise Relevance Propagation | KI | 2019 |
| [44](https://proceedings.neurips.cc/paper/2019/hash/e9510081ac30ffa83f10b68cde1cac07-Abstract.html) | Towards Interpretable Reinforcement Learning Using Attention Augmented Agents | NeurIPS | 2019 |
| [45](https://doi.org/10.1145/3278721.3278776) | Transparency and Explanation in Deep Reinforcement Learning Neural Networks | AIES | 2018 |
| [46](https://doi.org/10.1007/978-3-030-31978-6_12) | Visual Rationalizations in Deep Reinforcement Learning for Atari Games | BNAIC | 2018 |
| [47](http://proceedings.mlr.press/v80/greydanus18a.html) | Visualizing and Understanding Atari Agents | ICML | 2018 |
| [48](https://doi.org/10.1109/ICCV.2017.320) | Interpretable Learning for Self-Driving Cars by Visualizing Causal Attention | ICCV | 2017 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Counterfactual and Contrastive Explanations

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/arXiv.2312.11118) | Explaining Reinforcement Learning Agents Through Counterfactual Action Outcomes | AAAI | 2024 |
| [2](http://arxiv.org/abs/2409.05435) | Semifactual Explanations for Reinforcement Learning | Proc. of HAI | 2024 |
| [3](https://dl.acm.org/doi/10.5555/3545946.3598751) | GANterfactual-RL: Understanding Reinforcement Learning Agents' Strategies through Visual Counterfactual Explanations | AAMAS | 2023 |
| [4](https://doi.org/10.48550/ARXIV.2307.13192) | Counterfactual Explanation Policies in RL | Counterfactuals in Minds and Machines Workshop @ ICML | 2023 |
| [5](https://doi.org/10.1007/978-3-031-30047-9_25) | Explaining Black Box Reinforcement Learning Agents Through Counterfactual Policies | IDA | 2023 |
| [6](https://doi.org/10.1016/j.ifacol.2023.10.1328) | Real-Time Counterfactual Explanations For Robotic Systems With Multiple Continuous Outputs | IFAC-PapersOnLine | 2023 |
| [7](https://doi.org/10.24963/IJCAI.2023/7) | Explainable Multi-Agent Reinforcement Learning for Temporal Queries | IJCAI | 2023 |
| [8](https://doi.org/10.1007/978-3-031-44067-0_4) | Contrastive Visual Explanations for Reinforcement Learning via Counterfactual Rewards | xAI | 2023 |
| [9](https://arxiv.org/abs/2201.12462) | Explaining Reinforcement Learning Policies through Counterfactual Trajectories | HILL Workshop @ ICML | 2022 |
| [10](https://openreview.net/forum?id=o-1v9hdSult) | Bridging the Gap: Providing Post-Hoc Symbolic Explanations for Sequential Decision-Making Problems with Inscrutable Representations | ICLR | 2022 |
| [11](http://papers.nips.cc/paper_files/paper/2022/hash/dbef234be68d8b170240511639610fd1-Abstract-Conference.html) | Explainable Reinforcement Learning via Model Transforms | NeurIPS | 2022 |
| [12](https://doi.org/10.1016/J.ARTINT.2021.103455) | Counterfactual state explanations for reinforcement learning agents via generative deep learning | Artif. Intell. | 2021 |
| [13](https://arxiv.org/abs/2112.09462) | Contrastive Explanations for Comparing Preferences of Reinforcement Learning Agents | CoRR | 2021 |
| [14](https://openreview.net/forum?id=Ud3DSz72nYR) | Contrastive Explanations for Reinforcement Learning via Embedded Self Predictions | ICLR | 2021 |
| [15](https://openreview.net/forum?id=h0de3QWtGG) | Learning "What-if" Explanations for Sequential Decision-Making | ICLR | 2021 |
| [16](http://arxiv.org/abs/1909.12969) | Counterfactual States for Atari Agents via Generative Deep Learning | XAI Workshop @ IJCAI | 2019 |
| [17](http://arxiv.org/abs/1807.08706) | Contrastive Explanations for Reinforcement Learning in terms of Expected Consequences | XAI Workshop @ IJCAI | 2018 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Policy Summarization and Critical States

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://proceedings.mlr.press/v222/bekkemoen24a.html) | ASAP: Attention-Based State Space Abstraction for Policy Summarization | ACML | 2024 |
| [2](https://doi.org/10.1016/J.ARTINT.2024.104182) | ASQ-IT: Interactive explanations for reinforcement-learning agents | Artif. Intell. | 2024 |
| [3](https://hdl.handle.net/10125/106551) | Detection of Important States through an Iterative Q-value Algorithm for Explainable Reinforcement Learning | HICSS | 2024 |
| [4](https://openreview.net/forum?id=0BdPwBncot) | ''You just can't go around killing people'' Explaining Agent Behavior to a Human Terminator | MHFAIA Workshop @ ICML | 2024 |
| [5](https://doi.org/10.1609/AAAI.V37I7.26081) | Local Explanations for Reinforcement Learning | AAAI | 2023 |
| [6](https://doi.org/10.1007/s10994-022-06295-5) | Learning state importance for preference-based reinforcement learning | Mach. Learn. | 2023 |
| [7](https://openreview.net/forum?id=pzc6LnUxYN) | StateMask: Explaining Deep Reinforcement Learning through State Mask | NeurIPS | 2023 |
| [8](https://doi.org/10.1007/978-3-031-37616-0_27) | Integrating Policy Summaries with Reward Decomposition for Explaining Reinforcement Learning Agents | PAAMS | 2023 |
| [9](https://doi.org/10.1007/978-3-031-44064-9_20) | IxDRL: A Novel Explainable Deep Reinforcement Learning Toolkit Based on Analyses of Interestingness | xAI | 2023 |
| [10](https://doi.org/10.1609/AAAI.V36I5.20463) | "I Don't Think So": Summarizing Policy Disagreements for Agent Comparison | AAAI | 2022 |
| [11](https://www.ifaamas.org/Proceedings/aamas2022/pdfs/p889.pdf) | CAPS: Comprehensible Abstract Policy Summaries for Explaining Reinforcement Learning Agents | AAMAS | 2022 |
| [12](https://www.ifaamas.org/Proceedings/aamas2022/pdfs/p669.pdf) | Lazy-MDPs: Towards Interpretable RL by Learning When to Act | AAMAS | 2022 |
| [13](https://arxiv.org/abs/2201.07749) | Summarising and Comparing Agent Dynamics with Contrastive Spatiotemporal Abstraction | XAI Workshop @ IJCAI | 2022 |
| [14](https://doi.org/10.1002/ail2.52) | Explaining robot policies | Applied AI Letters | 2021 |
| [15](https://doi.org/10.1016/J.ARTINT.2021.103571) | Local and global explanations of agent behavior: Integrating strategy summaries with saliency maps | Artif. Intell. | 2021 |
| [16](https://arxiv.org/abs/2101.03309) | Identifying Decision Points for Safe and Interpretable Reinforcement Learning in Hypotension Treatment | ML for Health Workshop @ NeurIPS | 2021 |
| [17](https://proceedings.neurips.cc/paper/2021/hash/65c89f5a9501a04c073b354f03791b1f-Abstract.html) | EDGE: Explaining Deep Reinforcement Learning Policies | NeurIPS | 2021 |
| [18](https://doi.org/10.1109/SSCI50451.2021.9660192) | Learning Sparse Evidence- Driven Interpretation to Understand Deep Reinforcement Learning Agents | SSCI | 2021 |
| [19](https://doi.org/10.1016/J.ARTINT.2020.103367) | Interestingness elements for explainable reinforcement learning: Understanding agents' capabilities and limitations | Artif. Intell. | 2020 |
| [20](https://doi.org/10.1007/978-3-030-63710-1_12) | Understanding the Behavior of Reinforcement Learning Agents | BIOMA | 2020 |
| [21](https://doi.org/10.1007/978-3-030-61609-0_29) | Identifying Critical States by the Action-Based Variance of Expected Return | ICANN | 2020 |
| [22](https://ojs.aaai.org/index.php/ICAPS/article/view/6671) | TLdR: Policy Summarization for Factored SSP Problems Using Temporal Abstractions | ICAPS | 2020 |
| [23](https://openreview.net/forum?id=rylvYaNYDH) | Finding and Visualizing Weaknesses of Deep Reinforcement Learning Agents | ICLR | 2020 |
| [24](http://proceedings.mlr.press/v119/gottesman20a.html) | Interpretable Off-Policy Evaluation in Reinforcement Learning by Highlighting Influential Transitions | ICML | 2020 |
| [25](https://doi.org/10.1609/AAAI.V33I01.33012514) | Generation of Policy-Level Explanations for Reinforcement Learning | AAAI | 2019 |
| [26](https://dl.acm.org/doi/10.5555/3306127.3332017) | Toward Robust Policy Summarization | AAMAS | 2019 |
| [27](https://doi.org/10.1007/S10458-019-09418-W) | Summarizing agent strategies | Auton. Agents Multi Agent Syst. | 2019 |
| [28](https://doi.org/10.1007/S10514-018-9771-0) | Enabling robots to communicate their objectives | Auton. Robots | 2019 |
| [29](https://doi.org/10.24963/IJCAI.2019/194) | Exploring Computational User Models for Agent Policy Summarization | IJCA | 2019 |
| [30](https://ceur-ws.org/Vol-2327/IUI19WS-ExSS2019-1.pdf) | Interestingness Elements for Explainable Reinforcement Learning through Introspection | IUI Workshop | 2019 |
| [31](http://dl.acm.org/citation.cfm?id=3237869) | HIGHLIGHTS: Summarizing Agent Behavior to People | AAMAS | 2018 |
| [32](https://doi.org/10.1109/ICMLA.2018.00095) | Deep Reinforcement Learning Monitor for Snapshot Recording | ICMLA | 2018 |
| [33](https://doi.org/10.1109/IROS.2018.8593649) | Establishing Appropriate Trust via Critical States | IROS | 2018 |
| [34](https://doi.org/10.1109/SSCI.2018.8628887) | Visual Sparse Bayesian Reinforcement Learning: A Framework for Interpreting What an Agent Has Learned | SSCI | 2018 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Reward and Value Explanations

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://openreview.net/forum?id=Tk1VQDadfL) | UTILITY: Utilizing Explainable Reinforcement Learning to Improve Reinforcement Learning | ICLR | 2025 |
| [2](https://proceedings.mlr.press/v236/lu24a.html) | Causal State Distillation for Explainable Reinforcement Learning | CLeaR | 2024 |
| [3](https://arxiv.org/abs/2408.08230) | Explaining an Agent's Future Beliefs through Temporally Decomposing Future Reward Estimators | ECAI | 2024 |
| [4](https://ceur-ws.org/Vol-3433/paper5.pdf) | Explainable Reinforcement Learning Based on Q-Value Decomposition by Expected State Transitions | AAAI-MAKE | 2023 |
| [5](https://doi.org/10.1109/ICDL55364.2023.10364407) | A Closer Look at Reward Decomposition for High-Level Robotic Explanations | ICDL | 2023 |
| [6](https://doi.org/10.1007/S00521-022-07280-8) | Hierarchical goals contextualize local reward decomposition explanations | Neural Comput. Appl. | 2023 |
| [7](https://www.ifaamas.org/Proceedings/aamas2022/pdfs/p118.pdf) | Interpretable Preference-based Reinforcement Learning with Tree-Structured Reward Functions | AAMAS | 2022 |
| [8](https://doi.org/10.1109/ACSOS55765.2022.00023) | Explaining Online Reinforcement Learning Decisions of Self-Adaptive Systems | ACSOS | 2022 |
| [9](https://doi.org/10.3390/app122110947) | BEERL: Both Ends Explanations for Reinforcement Learning | Applied Sciences | 2022 |
| [10](https://doi.org/10.1109/ICPR56361.2022.9956245) | Towards Interpretable Deep Reinforcement Learning Models via Inverse Reinforcement Learning | ICPR | 2022 |
| [11](http://papers.nips.cc/paper_files/paper/2022/hash/b157cfde6794e93b2353b9712bbd45a5-Abstract-Conference.html) | Non-Markovian Reward Modelling from Trajectory Labels via Interpretable Multiple Instance Learning | NeurIPS | 2022 |
| [12](https://doi.org/10.1109/ICAR53236.2021.9659472) | Explainable Reinforcement Learning for Human-Robot Collaboration | ICAR | 2021 |
| [13](https://arxiv.org/abs/2012.05862) | Understanding Learned Reward Functions | CoRR | 2020 |
| [14](https://aaai.org/ocs/index.php/FLAIRS/FLAIRS19/paper/view/18275) | Explaining Reward Functions in Markov Decision Processes | FLAIRS | 2019 |
| [15](https://doi.org/10.1109/HRI.2019.8673104) | Explanation-Based Reward Coaching to Improve Human Performance via Reinforcement Learning | HRI | 2019 |
| [16](https://web.engr.oregonstate.edu/~afern/papers/reward_decomposition__workshop_final.pdf) | Explainable Reinforcement Learning via Reward Decomposition | XAI Workshop @ IJCAI | 2019 |
| [17](https://par.nsf.gov/biblio/10096985) | Explaining Deep Adaptive Programs via Reward Decomposition | XAI Workshop @ IJCAI/ECAI | 2018 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Causal and Outcome Explanations

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1609/AAAI.V38I13.29372) | CrystalBox: Future-Based Explanations for Input-Driven Deep RL Systems | AAAI | 2024 |
| [2](https://dl.acm.org/doi/10.5555/3635637.3662930) | Causal Explanations for Sequential Decision-Making in Multi-Agent Systems | AAMAS | 2024 |
| [3](https://doi.org/10.24963/IJCAI.2023/505) | Explainable Reinforcement Learning via a Causal World Model | IJCAI | 2023 |
| [4](https://doi.org/10.1007/S00521-021-06425-5) | Explainable robotic systems: understanding goal-driven actions in a reinforcement learning scenario | Neural Comput. Appl. | 2023 |
| [5](https://doi.org/10.3390/A15030091) | Analysis of Explainable Goal-Driven Reinforcement Learning in a Continuous Simulated Environment | Algorithms | 2022 |
| [6](https://doi.org/10.1080/01691864.2021.1946423) | A framework of explanation generation toward reliable autonomous robots | Adv. Robotics | 2021 |
| [7](https://arxiv.org/abs/2106.03775) | Explainable Artificial Intelligence (XAI) for Increasing User Trust in Deep Reinforcement Learning Driven Autonomous Systems | Deep RL Workshop @ NeurIPS | 2021 |
| [8](https://doi.org/10.1609/AAAI.V34I03.5631) | Explainable Reinforcement Learning through a Causal Lens | AAAI | 2020 |
| [9](https://proceedings.neurips.cc/paper/2020/hash/d5ab8dc7ef67ca92e41d730982c5c602-Abstract.html) | What Did You Think Would Happen? Explaining Agent Behaviour through Intended Outcomes | NeurIPS | 2020 |
| [10](https://doi.org/10.1007/978-3-030-35288-2_6) | Memory-Based Explainable Reinforcement Learning | AI | 2019 |
| [11](https://doi.org/10.1109/ICRA.2019.8794437) | Semantic Predictive Control for Explainable and Efficient Policy Learning | ICRA | 2019 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Natural Language Explanations

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/ARXIV.2509.04809) | TalkToAgent: A Human-centric Explanation of Reinforcement Learning Agents with Large Language Models | CoRR | 2025 |
| [2](https://doi.org/10.1109/ACCESS.2022.3176104) | Explaining Intelligent Agent's Future Motion on Basis of Vocabulary Learning With Human Goal Inference | IEEE Access | 2022 |
| [3](http://papers.nips.cc/paper_files/paper/2022/hash/672e44a114a41d5f34b97459877c083d-Abstract-Conference.html) | Inherently Explainable Reinforcement Learning in Natural Language | NeurIPS | 2022 |
| [4](https://doi.org/10.1016/J.PATCOG.2021.108421) | Driving behavior explanation with multi-level fusion | Pattern Recognit. | 2022 |
| [5](https://doi.org/10.1109/RO-MAN46459.2019.8956301) | Verbal Explanations for Deep Reinforcement Learning Neural Networks with Attention on Extracted Features | RO-MAN | 2019 |
| [6](https://doi.org/10.1145/3278721.3278736) | Rationalization: A Neural Machine Translation Approach to Generating Natural Language Explanations | AIES | 2018 |
| [7](https://doi.org/10.1007/978-3-030-01216-8_35) | Textual Explanations for Self-Driving Vehicles | ECCV | 2018 |
| [8](https://doi.org/10.1145/3125739.3125746) | Autonomous Self-Explanation of Behavior for Interactive Reinforcement Learning Agents | HAI | 2017 |
| [9](https://doi.org/10.1145/2909824.3020233) | Improving Robot Controller Transparency Through Autonomous Policy Explanation | HRI | 2017 |
| [10](https://doi.org/10.1007/978-3-319-70087-8_11) | Application of Instruction-Based Behavior Explanation to a Reinforcement Learning Agent with Changing Policy | ICONIP | 2017 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Visual Analytics

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.1109/CAI59869.2024.00023) | Abstracted Trajectory Visualization for Explainability in Reinforcement Learning | CAI | 2024 |
| [2](https://doi.org/10.1109/DESTION56136.2022.00017) | Comparing Strategies for Visualizing the High-Dimensional Exploration Behavior of CPS Design Agents | DESTION | 2022 |
| [3](https://doi.org/10.1109/TVCG.2021.3076749) | Visual Analytics for RNN-Based Deep Reinforcement Learning | IEEE Trans. Vis. Comput. Graph. | 2022 |
| [4](https://doi.org/10.1007/S12650-021-00793-9) | ACMViz: a visual analytics approach to understand DRL-based autonomous control model | J. Vis. | 2022 |
| [5](https://doi.org/10.1109/PACIFICVIS53943.2022.00020) | Why? Why not? When? Visual Explanations of Agent Behaviour in Reinforcement Learning | PacificVis | 2022 |
| [6](https://doi.org/10.1007/S10270-021-00952-4) | Event-driven temporal models for explanations - ETeMoX: explaining reinforcement learning | Softw. Syst. Model. | 2022 |
| [7](https://doi.org/10.1109/COG52621.2021.9618999) | Interactive Explanations: Diagnosis and Repair of Reinforcement Learning Based Agent Behaviors | CoG | 2021 |
| [8](https://doi.org/10.3837/TIIS.2021.03.003) | Visual Analysis of Deep Q-network | KSII Trans. Internet Inf. Syst. | 2021 |
| [9](https://doi.org/10.1111/CGF.13962) | DRLViz: Understanding Decisions and Memory in Deep Reinforcement Learning | Comput. Graph. Forum | 2020 |
| [10](https://doi.org/10.5220/0008913303700377) | Topological Visualization Method for Understanding the Landscape of Value Functions and Structure of the State Space in Reinforcement Learning | ICAART | 2020 |
| [11](https://doi.org/10.1109/PACIFICVIS48177.2020.7127) | DynamicsExplorer: Visual Analytics for Robot Control Tasks involving Dynamics and LSTM-based Control Policies | PacificVis | 2020 |
| [12](https://doi.org/10.1109/TVCG.2018.2864504) | DQNViz: A Visual Analytics Approach to Understand Deep Q-Networks | IEEE Trans. Vis. Comput. Graph. | 2019 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

### Human Studies and Evaluation

| #/Link | Title | Venue/Journal | Year |
|:---:|:---|:---|:---:|
| [1](https://doi.org/10.48550/ARXIV.2402.12685) | XRL-Bench: A Benchmark for Evaluating and Comparing Explainable Reinforcement Learning Techniques | KDD | 2024 |
| [2](https://doi.org/10.1007/s00521-023-08696-6) | Comparing explanations in RL | Neural Comput. Appl. | 2023 |
| [3](https://doi.org/10.48550/ARXIV.2211.07719) | (When) Are Contrastive Explanations of Reinforcement Learning Helpful? | HiLL Workshop @ NeurIPS | 2022 |
| [4](https://doi.org/10.24963/IJCAI.2019/184) | Explaining Reinforcement Learning to Mere Mortals: An Empirical Study | IJCAI | 2019 |

[Back to top](#explainable-reinforcement-learning-xrl-resources)

## Contributing

Contributions are welcome! To suggest a paper, **open an issue** with the paper title, venue, year, and a link (DOI preferred).

Contact: contact (at) xrl (dot) ai

## Citation

If you use this resource in your research, please cite the following paper. See [CITATION.cff](CITATION.cff) for citation details.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yanzheb/explainable-reinforcement-learning&type=Date)](https://star-history.com/#yanzheb/explainable-reinforcement-learning&Date)
