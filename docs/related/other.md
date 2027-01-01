<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Other

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=other)

Adjacent research, diagnostics and other relevant recommendation methods.

50 papers · Updated 2027-01-01

<a id="paper-2411-13700"></a>

- **CETNet**: CETNet scales click-through-rate prediction through a collaborating ensemble of distinct models, each with its own embedding table, to capture complementary interaction patterns. Confidence-based fusion gives more weight to reliable predictions while collaborative training refines the members, showing that diversity and coordination can be more effective than simply enlarging a single model. — [Paper](https://arxiv.org/abs/2411.13700) (Meta · 2024). Reading priority: Worth reading.

<a id="paper-2601-02807"></a>

- **COFFEE**: COFFEE studies richer user–ad embeddings along three axes: event-source diversity, history length and event attributes or multimodal content. It evaluates which information sources give better returns and reports strong gains from enriched ad-impression histories, improving representation quality without increasing the online model’s inference or serving complexity. — [Paper](https://arxiv.org/abs/2601.02807) (Meta · WSDM (Workshop) 2026). Reading priority: Worth reading.

<a id="paper-2604-26489"></a>

- **Understanding DNNs in Feature Interaction Models**: This paper offers a different explanation for the usefulness of dense neural networks inside feature-interaction recommenders: they can preserve the dimensional richness of embeddings. Experiments with parallel and stacked networks, component ablations and gradient analysis show how these networks mitigate dimensional collapse, complementing the usual debate about whether they learn explicit high-order interactions. — [Paper](https://arxiv.org/abs/2604.26489) (SIGIR (Short) 2026). Reading priority: Worth reading.

<a id="paper-2607-09696"></a>

- **Mitigating Early Training Collapse in CTR Models**: This empirical study investigates why click-through-rate models can lose validation quality immediately after the first training epoch despite falling training loss. On industrial data, reducing feature sparsity by removing very sparse features and grouping rare values stabilizes later training more effectively than learning-rate reduction alone, improving both offline and online outcomes. — [Paper](https://arxiv.org/abs/2607.09696) (Huawei · 2026). Reading priority: Worth reading.

<a id="paper-2607-24804"></a>

- **Bumblebee**: Bumblebee interleaves sequence personalization, attention encoding and feature crossing inside repeatable recommendation blocks. Each block passes a joint representation onward, enabling early and repeated interaction between behavioral sequences and other features; residual pathways and selectively removable components support better predictions and flexible quality–throughput trade-offs in industrial evaluations. — [Paper](https://arxiv.org/abs/2607.24804) (Industry · 2026). Reading priority: Worth reading.

<a id="paper-2607-27577"></a>

- **HA-MoE**: HA-MoE addresses heterogeneous recommendation feeds by exposing content-type context to both expert gates and expert representations. The case study pairs this specialization mechanism with LENS diagnostics and an evaluation metric covering global and cross-segment ranking, helping monitor negative transfer and majority bias as the production model is continuously retrained. — [Paper](https://arxiv.org/abs/2607.27577) (Google · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2608-07035"></a>

- **MISO**: MISO uses a trained ranker’s parameters, activations, gradients and normalization statistics to decide which components deserve scaling, replacement or removal. It turns those internal signals into a small set of interpretable edits and refreshes them after retraining, reducing expensive trial-and-error while adapting optimization decisions to changing model behavior. — [Paper](https://arxiv.org/abs/2608.07035) (Meta · OARS @ RecSys 2026). Reading priority: Worth reading.

<a id="paper-2609-34083"></a>

- **Beyond One Epoch: Uncertainty-Weighted Sensitivity Regularization for Recommendation Models**: This work explains one-epoch overfitting through self-influence: on later passes, an example can be scored using embedding changes caused by its own earlier label. Uncertainty-weighted sensitivity regularization discourages the shared prediction network from exploiting uncertain embeddings, preserving learned representations while making multi-epoch recommendation training generalize better in the reported benchmarks. — [Paper](https://arxiv.org/abs/2609.34083) (Meta · arXiv 2026). Reading priority: Read first.

<a id="paper-2609-39007"></a>

- **RouteRec: Behavior-Guided Sparse Routing for Sequential Recommendation**: RouteRec uses interaction tempo, item-group focus, repetition/carryover and popularity cues to guide sparse expert allocation at three history scopes. Cue scores select groups and backbone states refine experts within them. Six public datasets and routing ablations support behavior-aware allocation beyond extra capacity. It offers a routing design for sequential recommenders, but does not establish industrial scaling laws or online throughput gains. — [Paper](https://arxiv.org/abs/2609.39007) · [DOI](https://doi.org/10.1145/3799682.3841104) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (Korea Advanced Institute of Science and Technology; Seoul National University · CIKM 2026). Reading priority: Worth reading.

<a id="paper-2609-01431"></a>

- **Efficiently Estimating Optimal Hyperparameter Scaling Laws through Power-Law Entropy Search**: Power-Law Entropy Search chooses training configurations to maximize cost-adjusted uncertainty reduction about optimal-hyperparameter scaling laws. Its cost-aware, multi-fidelity Bayesian optimization targets the law itself rather than the best score at one fixed scale, allowing informative small runs to guide larger configurations. The authors evaluate synthetic tasks, fitted training-data surrogates and actual LLM pretraining, reporting substantially lower search budgets than the compared grid-search and other baselines. Compute is represented by a parameter-count–token-count proxy. The relevant idea for CTR scaling studies is experimental allocation across scales; the assumed law family and cost model still require validation for recommendation workloads. — [Paper](https://arxiv.org/abs/2609.01431) (Meta; National University of Singapore; Atomic Machines · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-14709"></a>

- **Vela: User Behavior as Supervision Sparks LLM Intelligence**: Vela converts anonymized user-behavior records into supervised tasks and training trajectories, combining task templates, difficulty filtering and trajectory acceptance criteria. Fine-tuning a Qwen3.6-35B-A3B model improves the evaluated user-related tasks and general benchmarks, and the authors report further gains when increasing behavior-training data and adding reinforcement learning. For recommendation research, the relevant contribution is a reusable way to turn long-term behavior into user-modeling supervision. Its evidence concerns language-model task evaluations, not industrial CTR lift or a fitted recommendation scaling law, so broader transfer remains to be tested. — [Paper](https://arxiv.org/abs/2610.14709) (AllSpark Team · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-16297"></a>

- **SLDBench v2: Active Scaling Law Discovery**: SLDBench v2 tests experimental planning for scaling-law discovery through historical replay: agents buy recorded experiments, revise fitted laws, and predict hidden larger-scale outcomes. Across eight agent systems on 30 screened scenarios, active acquisition produces worse extrapolation than receiving all observations upfront; favoring cheap experiments can miss informative scale variation. Costs and prediction quality are reported separately, and prices include estimates/proxies rather than uniformly measured compute. CTR engineering inference: replay existing training sweeps to evaluate acquisition policies before funding new runs, preserving held-out scales and within-domain coverage. This is an empirical methodology benchmark, not a new architecture or CTR result. — [Paper](https://arxiv.org/abs/2610.16297) (The Chinese University of Hong Kong, Shenzhen; The University of Hong Kong; University of Electronic Science and Technology of China; Tsinghua University; Peking University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-35695"></a>

- **Towards a Unified Framework of Optimal Input-Side Dimensional Configuration for Deep CTR Prediction**: OptIDC jointly learns sample, feature, and embedding-unit selection for deep CTR prediction. Selection-weighted optimal transport coordinates coarse- and fine-grained decisions while retaining the meaning of each input level. The model-agnostic framework reports higher AUC than existing input-side selection methods on four real-world benchmark datasets. It offers a way to coordinate input configuration before feature interaction; the abstract does not establish a scaling law or quantify computational savings. — [Paper](https://arxiv.org/abs/2610.35695) (Shenzhen University; McGill University; Shenzhen Technology University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-37005"></a>

- **Compote: Collapse-Resistant Multiple Hypothesis Learning For Sequential Recommendation**: COMPOTE represents several plausible next-item continuations with a multi-hypothesis Transformer. An annealed objective moves from uniform supervision to winner-takes-all assignments so hypotheses specialize, while inference uses a normalizer-free maximum-similarity rule. Across three Amazon Reviews 2023 benchmarks, it outperforms evaluated ID-based, generative, and multi-interest baselines; matched-capacity ablations attribute the gains to the training objective rather than added capacity. It offers a way to reduce head collapse in multi-interest modeling, but does not establish a long-history or model-size scaling law. — [Paper](https://arxiv.org/abs/2610.37005) (Criteo AI Lab; Sorbonne Université; CNRS; ISIR · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36000"></a>

- **RELAY: One Query, Two Roles for Sequential Recommendation**: RELAY reuses one learned query for both semantic preference readout and routing behavioral evidence into candidate scores. Candidate-conditioned gates calibrate direct-history and transition memories, and a single catalog-likelihood objective trains the one-pass ranker. Across six full-catalog benchmarks, it reports average Recall@5 and NDCG@5 improvements of 14.22% and 17.88% over the previous best model. Its 2.044M-parameter predictor is 65.12% smaller and runs 1.75–1.79 times faster than that comparator, illustrating compact history-computation reuse rather than proven industrial scaling. — [Paper](https://arxiv.org/abs/2610.36000) (University of Chinese Academy of Sciences · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-35550"></a>

- **Cross-Domain Sequential Recommendation with Representation-Level User Transfer**: Transfers cross-domain information through learned user representations and a lightweight adapter, without sharing raw interactions or item embeddings. Shared and target-only users are trained jointly, with target-only fallback when source representations are unavailable; experiments cover benchmark and deployment-oriented settings. — [Paper](https://arxiv.org/abs/2610.35550) (Skolkovo Institute of Science and Technology; Higher School of Economics; AXXX; Sber AI Lab · CIKM 2026). Reading priority: Unrated.

<a id="paper-2611-01090"></a>

- **Numerical Embeddings for CTR Prediction: A Taxonomy, Unified Benchmark, and Open-Source FuxiCTR Extension**: NumEmbBench compares 18 numerical-embedding configurations across six mechanism families using a shared FuxiCTR interface, three datasets, nine backbones and five seeds. Native-scale evaluation changes the winner in 11 of 27 settings, highlighting dependence on preprocessing and the need to measure both accuracy and inference latency. — [Paper](https://arxiv.org/abs/2611.01090) (Ant Group; Independent Researcher; Alibaba Inc.; Henan Polytechnic University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-07523"></a>

- **OptST: Optimizing Semantic Tokenization for LLM-Enhanced Recommendation**: OptST adapts semantic tokenization of LLM-derived user profiles to downstream recommendation. A regularized low-rank transformation changes token assignments while keeping the pretrained encoder and base codebooks fixed; a straight-through estimator supplies training gradients, and an interaction-conditioned prefix selects semantic detail. It reports the highest AUC among evaluated conventional and LLM-enhanced baselines on four public datasets, with gains across backbones. The transferable idea is a task-aware interface between profile semantics and recommendation features. — [Paper](https://arxiv.org/abs/2611.07523) (Shenzhen Technology University; The Hong Kong Polytechnic University; McGill University; Shenzhen University · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-09294"></a>

- **Orthogonal Norm Growth in Two-Tower Retrieval: A Popularity Mechanism for Unified Discovery**: This study identifies conditions under which cosine-loss updates increase item-vector norms and alter raw-dot-product retrieval exposure. It distinguishes output gradients from actual encoder-induced vector movement, so the result is conditional rather than a general theorem about joint SGD. MovieLens 32M and Amazon Books ablations connect near-tangent movement, popularity-related norm growth and additional head-item exposure. Removing one norm-growth component also reduces recommendation utility. The work provides a diagnostic for shared search/recommendation representations, not a proven mitigation; experiments are recommendation-only, leaving joint-traffic prevalence open. — [Paper](https://arxiv.org/abs/2611.09294) (Wildberries and Russ · RecSys 2026). Reading priority: Unrated.

<a id="paper-2611-09728"></a>

- **SAGE-PAIR: Source-Pretrained Routed Residual Adaptation for Sparse-Feedback Recommendation**: SAGE-PAIR adapts a recommender to a new serving window with only 0.05–1.0% target feedback. It pretrains a low-dimensional residual correction on an adjacent source period and adds user-conditioned routing over residual experts; scarce target outcomes calibrate this existing correction space. On a locked KuaiSAR-v2 test split, the full method reports a 1.77% relative NDCG@10 gain over target-only PAIR. A separate core-protocol comparison isolates a further 0.25% gain from routed experts. It suggests reducing adaptation degrees of freedom before spending scarce labels, with evidence limited to the evaluated protocol. — [Paper](https://arxiv.org/abs/2611.09728) (Southwest Jiaotong University; Peking University; Guangzhou University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-13069"></a>

- **INTENT: Out-of-Sample, Out-of-Time, and Cold-Start Evaluation on User Event Sequences**: INTENT evaluates next-action models across seven cells separating seen and unseen users, past and future periods, and seen and new target items. It audits 59 public dataset families and retains five with usable global timelines and sufficient coverage. Reference results change substantially by cell: a transformer leads on seen future items but fails on new items, where repeating the last item wins on four datasets. The benchmark helps distinguish sequence-model scaling from split artifacts and changes in user behavior. — [Paper](https://arxiv.org/abs/2611.13069) (KTH AI Society; Unbox AI; Massachusetts Institute of Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-08487"></a>

- **User Embeddings are Superpositions of Interpretable Behavioral Modes**: The paper treats user embeddings as superpositions of sparse behavioral modes. Sparse dictionary learning, including sparse autoencoders, recovers modes that can be named and queried in natural language. Synthetic experiments test recovery against known ground truth, while two real datasets cover classical and transformer-based user representations. The labels support zero-shot audience retrieval over embeddings not trained on text. This post-hoc interface may make shared user representations easier to inspect and reuse without changing the upstream model; it does not establish a ranking lift. — [Paper](https://arxiv.org/abs/2611.08487) · [Venue](https://neurips.cc/virtual/2026/poster/155845) (Amazon · NeurIPS 2026). Reading priority: Unrated.

<a id="paper-2611-16795"></a>

- **KuaiRecV2: Benchmarking Large-Scale Continual Learning for Diversified and Multi-task Recommendation**: KuaiRecV2 evaluates recommendation under continual learning, diversity and multi-task demands. Its industrial dataset combines million-scale multimodal items, 30 days of interactions and a changing video candidate pool. The benchmark jointly measures retrieval accuracy, diversity and task performance instead of treating a single offline score as sufficient progress. This provides a more realistic setting for testing scaled recommendation models under distribution shifts; it is a benchmark contribution, not evidence that a particular model improves online outcomes. — [Paper](https://arxiv.org/abs/2611.16795) · [Venue](https://neurips.cc/virtual/2026/poster/139710) (University of Science and Technology of China; Kuaishou Technology · NeurIPS 2026). Reading priority: Unrated.

<a id="paper-2611-31951"></a>

- **User-Adaptive Fusion of Multiple Foundation Models for Recommender Systems**: UF2O maintains separate recommendation views for multiple foundation models and combines their scores adaptively for each user, avoiding direct alignment of heterogeneous embedding spaces. Combining four foundation models on four datasets improves static and sequential recommendation, with gains up to 7% over the strongest fusion baseline. Its contribution is user-specific score fusion of complementary representations; the evidence does not establish industrial serving or scaling-law gains. — [Paper](https://arxiv.org/abs/2611.31951) (KAIST · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-34436"></a>

- **Grounding User Preferences in Shared Multimodal Concepts for Recommendation**: MKGE assigns canonical identities to recurring visual-textual concepts, grounds user histories in those concepts, and combines direct user-item evidence with concept-mediated preferences. On three public benchmarks it outperforms the compared collaborative, knowledge-graph, multimodal and LLM/MLLM recommenders across six metrics; removing or rewiring user-concept links particularly harms low-activity users. Shared semantic coordinates offer a reusable user-modeling component for ranking, but the evidence does not establish a CTR scaling law or production-scale gain. — [Paper](https://arxiv.org/abs/2611.34436) (Fudan University · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-04678"></a>

- **Directed Upstream Learning: Steering Auxiliary Models for Frozen Recommenders**: DUL improves frozen recommenders by steering upstream auxiliary models through a lightweight additive interface. Semantic and geometric anchors retain upstream capability and limit drift while recommendation supervision sets the update direction. Across four frozen recommenders and thirteen datasets, it improves all 52 baseline settings and beats direct fine-tuning in 45. This offers a way to reuse fixed serving models while improving their inputs; the reported tests do not establish production CTR gains. — [Paper](https://arxiv.org/abs/2612.04678) (University of Pennsylvania; Meta; Virginia Polytechnic Institute and State University · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-04785"></a>

- **CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users**: CURE uses an agentic pipeline to generate cross-domain recommendation supervision for users without overlap. User-grouped reward normalization couples cross-domain learning with reliable in-domain signals to calibrate noisy pseudo-supervision. The paper reports Amazon Reviews and MovieLens experiments and a statistically significant 56% CTR increase over existing ML methods in its online A/B test. The transferable idea is joint calibration of heterogeneous supervision; the online gain is specific to the reported deployment. — [Paper](https://arxiv.org/abs/2612.04785) (SK Telecom; KAIST · NeurIPS 2026 Poster 2026). Reading priority: Unrated.

<a id="paper-2612-04936"></a>

- **Copanion: Towards a Trustworthy Autonomous Research Agent**: Autonomous research agents automate hypothesis exploration, machine learning (ML) engineering, and empirical validation from open-ended task specifications. Copanion introduces a trustworthy research agent architecture built on self-improvement, auditability, and human agency, combining experience-driven method evolution, structured evidence contracts, interactive generative user-interface reports, and budget-aware human steering. Across scientific discovery, ML engineering, and large language model (LLM) post-training benchmarks, Copanion improves paper-review scores by 7.0% over the strongest baseline, develops recommender models surpassing human-designed state-of-the-art (SOTA) and Codex-built baselines, achieves 25% higher post-training reasoning accuracy than Codex, and reduces file reads per claim by 51.7% during evidence audits. — [Paper](https://arxiv.org/abs/2612.04936) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-07549"></a>

- **Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks**: Sequential recommenders often rank familiar and new candidates homogeneously without explicit group calibration. This empirical study evaluates validation-selected familiarity score adjustments and group-specific scorers across five benchmarks including KuaiLive, Twitch, and KuaiRec. Explicit score adjustment yields 0.9% to 30.7% mean relative gains in Normalized Discounted Cumulative Gain (NDCG), while a shared encoder with a history-aware output layer matches dual-scorer performance on KuaiLive using roughly one-quarter of the trainable parameters. — [Paper](https://arxiv.org/abs/2612.07549) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-11107"></a>

- **LiveCast: Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction**: Live-streaming watch-time prediction suffers from post-entry state uncertainty because room popularity and interaction intensity evolve rapidly after exposure. LiveCast integrates a multi-scale historical encoder and probabilistic future-state forecaster with discrete-time survival analysis, marginalizing watch-time distributions over candidate latent trajectories via stage-specific exit hazards and asynchronous dual-stream training. — [Paper](https://arxiv.org/abs/2612.11107) (Affiliation: Kuaishou Technology , Beijing , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-11029"></a>

- **DRAFT: Recursive Self-Improvement in Sequential Recommendation via Distribution-Aware Score Adjustment and Rademacher-Sampled Fidelity Testing**: Recursive Self-Improving Recommendation (RSIR) accumulates popularity concentration across synthetic retraining iterations, degrading sequential recommendation accuracy. DRAFT introduces distribution-aware score adjustment to penalize over-generated items relative to training shares, alongside batched fidelity testing via Rademacher-bounded uniform item sampling. Across three datasets and three backbones, DRAFT-exact improves NDCG@20 by up to 4.3%, while DRAFT achieves up to a 7.8x generation speedup. — [Paper](https://arxiv.org/abs/2612.11029) (Affiliation: Kumoh National Institute of Technology, South Korea; Affiliation: University of Minnesota, USA; Affiliation: Kongju National University, South Korea · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-08653"></a>

- **Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation**: Injecting LLM-derived semantic embeddings into sequential recommenders via unrestricted residuals or auxiliary losses often improves tail items while degrading well-calibrated base rankings. Base-Preserving Boundary Calibration (BPBC) learns a detached candidate utility under a bounded score budget, activating adjustments solely through validation-selected frequency and margin gates so large-margin base orders remain strictly intact across sequential backbones. — [Paper](https://arxiv.org/abs/2612.08653) (AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-08441"></a>

- **A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization**: Existing automated research workflows rely on rigid predefined stages and single-lineage exploration. NOVA introduces a self-evolving swarm of AI researchers coordinating via shared experimental state, budget-mediated concurrency selection, and trajectory-distilled Role Evolution. Applied to recommendation and advertising optimization, NOVA placed 1st among 630 preliminary teams in the Tencent Advertising Algorithm Competition and delivered 2.2% and 1.3% online GMV lifts on Weixin Moments. — [Paper](https://arxiv.org/abs/2612.08441) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-06044"></a>

- **Do Search-Augmented Recommenders Use the Latest Search Episode?**: Search-augmented recommendation models incorporate user search histories to rank feed items, yet their sensitivity to the most recent query remains unclear. FocalSwap audits frozen scorers at prediction time by masking or replacing either the latest search episode or full search history with category-matched donor episodes. Across SESRec and UniSAR checkpoints on 66,139 requests, retaining the latest episode yields no consistent ranking gain, while matched full-history replacement alters 44.1% to 44.8% of target ranks. — [Paper](https://arxiv.org/abs/2611.06044) (Affiliation: Huawei Technologies Co., Ltd. , Shanghai , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-12838"></a>

- **RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research**: Autonomous research agents often overfit observed validation metrics while failing on unseen data. RSI-Exam 1.0 introduces an executable benchmark of 80 expert-curated tasks across six domains, giving agents 12 hours to optimize working baselines on visible inputs before evaluating generalization once on hidden test inputs. Across 19 evaluated systems, the top performer achieves 48.7/100, and all agents exhibit performance drops on hidden inputs. — [Paper](https://arxiv.org/abs/2612.12838) · [Code](https://github.com/aiming-lab/RSI-Exam) (University of North Carolina at Chapel Hill · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-10395"></a>

- **AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents**: Evaluating automated research agents typically relies on rigid starter baselines that distort native agent workflows. AutoResearch Arena establishes an end-to-end benchmark featuring four from-scratch tasks and one PPO starter task, coupling final-artifact scores with six-dimensional process audits across plans, traces, and execution logs. Evaluating seven frameworks across 140 conditions yields 125 valid scores while exposing unverified estimator modifications and logging sensitivities. — [Paper](https://arxiv.org/abs/2612.10395) · [Code](https://github.com/agentos-openlab/researchclaweval-arena) (Southern university of science and technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-13650"></a>

- **When Early Offline Evaluation Rejects Better Conversion Models**: Early offline evaluation of conversion rate (CVR) models on recent clicks favors models with lower logits on pending conversions, consistently rejecting superior delayed-feedback models on 30-day Criteo benchmarks. This work proposes a decision rule combining inverse probability of censoring weighting and label imputation that declares a winner only when both agree beyond a bias margin. It cuts 7-day Criteo false decisions from 25.0% to 2.5% and decides 1.4 days faster with zero errors in a 21-week e-commerce replay. — [Paper](https://arxiv.org/abs/2612.13650) (Affiliation: University of Maine at Presque Isle, Maine, USA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-15876"></a>

- **RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling**: Continual Conversion Rate (CVR) training suffers from non-stationary label noise caused by accidental clicks and delayed attribution. Robust Learning with Guardrail-Guided Labeling (RoLGaL) combines label diffusion and guardrail-guided correction to generate adjusted labels exclusively for auxiliary-head supervision, preserving primary-head calibration with zero inference latency. RoLGaL improves AUC by 0.25% on Criteo Attribution and achieves a 0.23% revenue metric lift in online advertising A/B tests. — [Paper](https://arxiv.org/abs/2612.15876) (Affiliation: Meta , Bellevue , WA , USA · AdKDD 2026). Reading priority: Unrated.

<a id="paper-2612-18769"></a>

- **RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement**: Existing autonomous research and self-evolution benchmarks evaluate single-task static outcomes or simplified tasks, failing to verify whether research improvements compound under leakage-free controls. RSI-Compass introduces an open, plug-and-play evaluation framework and verifiable container suite to measure autonomous research, self-improvement, and recursive self-improvement across six frontier systems and three evolution paradigms. Experiments reveal that outer-loop self-improvement reliably boosts long-horizon research for mid-tier agents, while aggressive naive updates trigger negative transfer as target models scale up. — [Paper](https://arxiv.org/abs/2612.18769) · [Code](https://github.com/hypervolve-ai/rsi-compass) (Hypervolve AI · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-21234"></a>

- **PreMortem: Predicting the Payoff of Agentic Code Changes**: Autonomous coding and research agents generate iterative code modifications where most proposals fail to improve target metrics before costly execution. PreMortem evaluates twelve LLM judges on 448 agentic changes across 62 performance engineering, machine learning, and GPU kernel optimization tasks to prune the search space prior to execution. Pointwise evaluation on implementation plans achieves 0.602–0.728 within-task AUROC, while pairwise diff comparisons reach up to 0.753 accuracy. — [Paper](https://arxiv.org/abs/2612.21234) (Salesforce AI Research · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-23625"></a>

- **Finding scientific opportunities for artificial intelligence**: Identifying high-potential scientific problems for artificial intelligence beyond predefined tasks remains difficult across diverse disciplines. This work develops AI Science Navigator to evaluate literature readiness and assemble task-specific evidence for research plan generation across 24,349 question records in 24 fields. The system improves evaluations of model-generated research plans and achieves measurable performance gains in empirical studies on four selected candidate questions. — [Paper](https://arxiv.org/abs/2612.23625) · [Code](https://github.com/Jeryi-Sun/ai-science-navigator) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-22996"></a>

- **What If Recommender Systems Were Circuits?**: Standard recommender systems rely on dot-product interaction heads that prevent tractable probabilistic inference and require negative sampling during training. We introduce Circuit Recommender (CiRe), a plug-in interaction module using a nonnegative squared probabilistic circuit to enable exact maximum likelihood learning and probabilistic user-item queries without altering backbone encoders. Evaluations across nine architectures and five datasets show that CiRe matches or improves top-k ranking performance while eliminating negative sampling. — [Paper](https://arxiv.org/abs/2612.22996) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-26479"></a>

- **Stochastic Generalised Second-Price Auctions**: Deterministic Generalized Second-Price (GSP) auctions create exposure confounding and lack counterfactual log support for training new ranking models. This paper introduces score perturbations via multiplicative Frechet noise, inducing a scale-invariant Plackett-Luce policy with tractable propensities and incentive-compatible critical prices. Replaying 100M production auctions demonstrates that this exploration strategy costs only a few thousandths of a percent of revenue while keeping reserve-price incidence near the deterministic baseline. — [Paper](https://arxiv.org/abs/2612.26479) (Affiliation: Booking.com , Amsterdam , The Netherlands · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-30146"></a>

- **Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research**: Random traffic subsampling thins user-item interaction graphs and degrades evaluation fidelity in autonomous recommender research. Regional Sandbox trains the unchanged production ranking architecture on full traffic from a small self-contained region, accelerating streaming training by an order of magnitude and snapshot training by nearly two orders of magnitude. Paired with a multi-evaluator LLM agent framework on a major short-video platform, it matches live production quality and identifies deployable model improvements. — [Paper](https://arxiv.org/abs/2612.30146) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-33828"></a>

- **When Historical Labels Are Still Pending: Auditing Search-Onset Prediction at Feed Impressions**: Sequential feed impressions preceding the same user search risk label leakage when historical outcomes are supplied before their observation window resolves. Auditing search-onset prediction with resolution-gated label access reduces the mean Average Precision (AP) of NHP-OAM on dense Qilin impressions from 0.571 to 0.252, falling below a timing baseline of 0.302 AP. The study establishes strict cutoff verification rules for delayed historical labels in industrial benchmarks. — [Paper](https://arxiv.org/abs/2612.33828) (Affiliation: Fudan University , Shanghai , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-32244"></a>

- **Coarse-Grained Dynamics and Scaling Laws of Multi-Agent Collective AutoResearch**: Multi-agent autonomous research lacks theoretical modeling of how agents collectively expand knowledge through a shared record of verified results. Using statistical physics on a knowledge hypergraph, this work derives coarse-grained master equations and scaling laws linking group size to knowledge growth and completion time. Experiments with up to 256 language-model agents confirm the predicted linear-speedup conditions and crowding-limit scaling rates calibrated solely from single-agent trajectories. — [Paper](https://arxiv.org/abs/2612.32244) (Affiliation: Department of Applied Mathematics and Theoretical Physics, University of Cambridge · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-31572"></a>

- **Search-Budget Parity Auditing for AutoResearch in Recommender Systems**: Automated recommender-systems research loops repeatedly tune proposed methods while running baselines once at default hyperparameters, inflating reported gains through asymmetric search budgets. Tare audits execution traces to extract trial counts and re-scores baselines at matched search budgets using benchmark reference curves, decomposing improvements into audited gain, tuning deficit, and reporting gap. On MovieLens-1M, Tare reduces 2.48 to 3.20 NDCG@10 placebo gains to within 0.17 points of zero, invalidating 8 of 12 cross-family claims. — [Paper](https://arxiv.org/abs/2612.31572) (WSDM 2027). Reading priority: Unrated.

<a id="paper-2306-17426"></a>

- **Leveraging Watch-time Feedback for Short-Video Recommendations: A Causal Labeling Framework**: Directly using watch time as a supervision label in short-video recommendations fails to capture rich semantics and introduces bias. The proposed Debiased Multi-semantics-extracting Labeling (DML) framework constructs multi-semantic labels from watch-time distribution quantiles to prioritize relative ranking order, while applying causal adjustment to mitigate bias at the label level. Extensive offline and online experiments confirm that DML uncovers genuine user interests and enhances user engagement. — [Paper](https://arxiv.org/abs/2306.17426) (Affiliation: University of Science and Technology of China , Hefei , China; Affiliation: Kuaishou Technology , Beijing , China; Affiliation: University of Science and Technology of China & USTC Beijing Research Institute , Hefei , China · CIKM 2023). Reading priority: Unrated.

<a id="paper-2612-40880"></a>

- **SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback**: Short user behavior sequences limit sequential recommendation in e-commerce, while existing reverse-order pseudo-interaction augmentations lack alignment with downstream task signals. SARAF (Sequence Augmentation with Reasoning and AI Feedback) extracts contextual user-item features via large language models to generate candidate sequences, then applies an automated ranker and Direct Preference Optimization (DPO) for task alignment. Experiments across multiple public datasets demonstrate consistent performance gains over existing augmentation baselines. — [Paper](https://arxiv.org/abs/2612.40880) (Affiliation: National University of Singapore , Singapore; Affiliation: Singapore Management University , Singapore · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-36801"></a>

- **B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems**: Public recommendation benchmarks rarely cover Business-to-Business (B2B) industrial procurement, which exhibits strong seasonality and repeat-purchase dominance. This paper releases B2B-Parts-Rec, an anonymized dataset containing 24,512 orders and 285,919 order lines collected over six years, alongside sequential evaluation protocols. Using a two-stage Feature-Augmented Sequential Ranking (FASER) pipeline that pairs SASRec with LightGBM, the authors show that encoding machine compatibility and purchase recency improves B2B ranking accuracy. — [Paper](https://arxiv.org/abs/2612.36801) · [Code](https://github.com/Infraste03/B2B-Parts-Rec) (Affiliation: University of Parma , Parma , Italy; Affiliation: Universität Klagenfurt , Klagenfurt , Austria · arXiv 2026). Reading priority: Unrated.
