<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Knowledge Distillation & Compression

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=knowledge-distillation-compression)

Transferring, compressing and deploying larger recommendation models.

23 papers · Updated 2026-12-30

<a id="paper-2411-16122"></a>

- **KDEF**: KDEF studies why adding more subnetworks can destabilize CTR ensembles rather than reliably improve them. Knowledge distillation counters representation collapse and supports scaling, while deep mutual learning reduces disagreement and variance among subnetworks; their combination forms a model-agnostic framework for making larger ensembles more consistent and useful. — [Paper](https://arxiv.org/abs/2411.16122) (2024). Reading priority: Read first.

<a id="paper-2605-29280"></a>

- **LoopFM**: LoopFM complements scalar distillation by feeding compressed historical foundation-model embeddings into downstream recommenders, avoiding live foundation-model inference at serving. Public and industrial experiments support a richer transfer channel; the revised abstract explicitly reports scaling with sequence length, embedding dimension and upstream model size. Storage, embedding compression and downstream sequence-processing costs remain, and the public-scale evidence is not equivalent to the trillion-parameter production setting. — [Paper](https://arxiv.org/abs/2605.29280) (Meta · 2026). Reading priority: Read first.

<a id="paper-2605-29755"></a>

- **Rec-Distill**: Rec-Distill turns gains from large recommendation teachers into deployable lightweight students through an industrial distillation pipeline. Decoupled training, black-box knowledge transfer, debiasing, and hybrid batch-streaming updates address both model-size and data-freshness constraints, connecting offline scaling improvements to online business outcomes under strict serving-latency limits. — [Paper](https://arxiv.org/abs/2605.29755) (ByteDance · 2026). Reading priority: Read first.

<a id="paper-2608-08627"></a>

- **UniMoMo**: UniMoMo compresses a trained recommendation mixture-of-experts model into a smaller expert bank under an explicit deployment budget. It merges experts with similar responses on unlabeled calibration data and protects heavily used experts differently across layers, producing standard MoE checkpoints that improve serving speed while largely preserving recommendation quality after conversion and adaptation. — [Paper](https://arxiv.org/abs/2608.08627) (2026). Reading priority: Worth reading.

<a id="paper-2610-16569"></a>

- **From a Large-Scale Teacher to Efficient Multimodal Students for Search Relevance Prediction**: This search-relevance framework uses a small human-labeled set to refine an LLM judge, then distills its large-scale labels into compact multimodal student models. The students approach teacher quality while improving serving cost and throughput, offering a route to scale query–item relevance supervision. Evaluation distinguishes a test set used during teacher-prompt refinement from a separate cleaner test set; this is relevance-label distillation, not evidence of an online CTR gain. — [Paper](https://arxiv.org/abs/2610.16569) (eBay; Tooploox · arXiv 2026). Reading priority: Unrated.

<a id="paper-2606-26277"></a>

- **From Clicks to Intent: Cross-Platform Session Embeddings with LLM-Distilled Taxonomy for Financial Services Recommendations**: The framework turns web clickstreams into compact self-supervised Transformer session embeddings and separately distills an LLM-generated intent taxonomy into interpretable labels. In the reported mobile-homepage ranking task, session embeddings improve macro Recall@1 by 1.88% and reduce log loss by 13.38% against production baselines. The two outputs serve prediction and explanation under different latency constraints. For recommendation scaling, the useful separation is dense behavioral representation versus inexpensive intent labeling; cross-channel identity resolution and financial-services evaluation limit direct generalization. — [Paper](https://arxiv.org/abs/2606.26277) (Capital One · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-21220"></a>

- **RecSoup: Efficient Model Merging Approach for Controllable Multi-Objective Recommendation**: RecSoup reuses objective-specific recommendation models to adjust serving-time trade-offs without joint retraining. It first prunes parameters using objective-specific importance and cross-objective relevance, then learns a mapping from desired preferences to merging coefficients. Experiments report improved Pareto-front quality and substantially lower parameter-construction latency than the evaluated parameter-generating approaches; this comparison is not a general speedup over ordinary rankers. For multi-objective CTR systems, it offers a model-reuse and deployment option, rather than evidence of a recommendation scaling law. — [Paper](https://arxiv.org/abs/2610.21220) · [DOI](https://doi.org/10.1145/3799682.3840938) (Renmin University of China · CIKM 2026). Reading priority: Unrated.

<a id="paper-2610-26143"></a>

- **FLMNet: Self-Ensemble Distillation from Masks to Seeds for Single-Tower CTR Prediction**: FLMNet explains dropout self-distillation as a label loss plus a disagreement penalty in the infinite-mask limit. When dropout leaves feature gating unchanged, the penalty admits a closed-form approximation, enabling sampling-free training; distilling models trained from different seeds recovers part of the ensemble gain in one network. On five CTR benchmarks against seventeen baselines, the resulting models occupy the top two accuracy positions. The evidence concerns benchmark accuracy with single-network inference, not industrial scaling laws. — [Paper](https://arxiv.org/abs/2610.26143) (National University of Singapore; University of Science and Technology of China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-32943"></a>

- **Knowledge Distillation across Item and Code Spaces for Parallel Generative Recommendation**: This work distills an item-space teacher into parallel semantic-ID generation, which avoids conditioning on previously generated codes. Item Distribution Matching reconstructs item probabilities, while Code Marginal Matching projects teacher distributions onto code marginals. Reported mean gains are 15.39% in Recall@10 for the former and 8.28% in NDCG@10 for the latter. The methods connect item-level knowledge with parallel code prediction. — [Paper](https://arxiv.org/abs/2610.32943) (The Hong Kong University of Science and Technology; University of Science and Technology of China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-35218"></a>

- **MuSID-KD: Multigranularity Knowledge Distillation for Generative Recommendation with Semantic IDs**: MuSID-KD transfers semantic-ID recommendation knowledge to lightweight students at multiple granularities. It aligns candidate distributions aggregated by shared prefixes and allocates token-level supervision according to estimated ranking impact. Experiments with three student architectures report better recommendation accuracy and closer prefix and pairwise ranking alignment without changing online inference architecture. This is a training-side method for preserving ranking quality in compact generative recommenders. — [Paper](https://arxiv.org/abs/2610.35218) (East China Normal University; Fudan University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36267"></a>

- **Preserving rare-item recall under a storage budget: quantization, distillation, and the limits of teacher fidelity**: Under a fixed embedding-storage budget, the study compares low-dimensional models, distilled students and higher-rank low-precision factorizations across seven dataset-backbone cells. A rank-300 4-bit factorization uses 13% of teacher storage while retaining 95–103% of tail recall@20 and 93–97% of NDCG@20, at 7.5 times the arithmetic per score. Teacher-hit retention can misrank candidates, so the authors recommend assessing total rare-item recall directly. — [Paper](https://arxiv.org/abs/2610.36267) (University of Texas at Austin; Unaffiliated · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-03272"></a>

- **Diverse-Teacher On-Policy Distillation for Generative Recommendation**: HERO routes popular and long-tail training examples to specialized teachers and supplements rare student-generated semantic-ID paths. Only the student serves inference; the authors report offline improvements and a 3.412% GMV increase in a 15-day 1688 A/B test. — [Paper](https://arxiv.org/abs/2611.03272) (University of Science and Technology of China; National University of Singapore; Alibaba Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-02457"></a>

- **Multi-Teacher Reasoning Distillation for LLM Recommendation with Self-Exploration**: MUSE combines reasoning from multiple teachers with student self-exploration and scores trajectories by full-catalog rank improvement. Dual-level contrastive objectives teach the generator to prefer useful reasoning and the recommendation encoder to exploit it; experiments cover three datasets. — [Paper](https://arxiv.org/abs/2611.02457) (The Hong Kong Polytechnic University; Nanyang Technological University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-01568"></a>

- **Search-Aware On-Policy Self-Distillation with Sibling Alignment for Generative Recommendation**: SA-OPSD distills the preferences of a privileged self-teacher at the student's own beam-search states. Within a fixed budget, it prioritizes states near pruning and separates target-token calibration from preferences among competing sibling branches. The experiments use three public Amazon Reviews 2018 categories: Industrial and Scientific, Office Products, and Musical Instruments. SA-OPSD leads the reported metrics on Industrial and Scientific and Musical Instruments. On Office Products it leads three of four metrics, but V-STAR scores slightly higher on NDCG@10 (0.1340 vs 0.1334). — [Paper](https://arxiv.org/abs/2611.01568) (Kuaishou Technology; University of Amsterdam; Huazhong University of Science and Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-01129"></a>

- **HiGenTrans: Hierarchical LLM Knowledge Transfer for Generative Recommendation**: HiGenTrans transfers LLM knowledge into semantic-ID recommendation through a user semantic prior, depth-aligned hidden representations and a lightweight MoE beam-output calibrator. Prefix-only semantic features can be cached offline; three benchmarks show up to 12.9% Recall@10 and 33.7% NDCG@10 improvements over the strongest baselines. — [Paper](https://arxiv.org/abs/2611.01129) (The Hong Kong Polytechnic University; Kuaishou Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-15137"></a>

- **Serving-Aligned Entire-Space Conversion Modeling via Click-Through Rate Knowledge Distillation**: Serving-time click and conversion models can be trained separately, so the auxiliary click predictor used to train ESMM may disagree with the predictor used at deployment. This paper distills logged serving click scores into ESMM’s auxiliary tower to align the product used for ranking. Ali-CCP experiments report improved conversion and joint click-conversion metrics, including a setting retaining only 5% of nonclicks. The useful idea is to make the deployed model’s outputs part of the training target when independently developed ranking components are combined; these offline results do not establish online business gains or a scaling law. — [Paper](https://arxiv.org/abs/2611.15137) (Arizona State University; Reddit · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-18244"></a>

- **RACE: Ranking-Uncertainty Aware Capacity-Adaptive Customization for Efficient Sequential Recommendation**: RACE uses the stability of top-K prediction distributions as a proxy for instance complexity, then predicts this ranking uncertainty from early-layer features. It adapts both model channels and input-history length through channel sensitivity estimation and progressive sequence filtering. Experiments on four datasets report better accuracy, efficiency and adaptability than the evaluated baselines. This suggests a way to allocate recommendation inference capacity by request difficulty; the abstract does not establish production-scale CTR gains. — [Paper](https://arxiv.org/abs/2611.18244) (Zhejiang University; Huawei Technologies Co., Ltd. · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-29094"></a>

- **HME-PFD: Heterogeneous Mixture-of-Experts Privileged Feature Distillation**: HME-PFD addresses incomplete, heterogeneous training-only features in advertising distillation. It uses these privileged features in hard-coded or learned routing for a mixture-of-experts student, differentiating samples by available training signal. Experiments on two post-click conversion tasks outperform the compared baselines, with no numerical gains specified in the abstract. The transferable idea is to adapt how teacher knowledge is assigned across heterogeneous samples when compressing recommendation models. — [Paper](https://arxiv.org/abs/2611.29094) (Meta; University of Toronto · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-03849"></a>

- **Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs**: RESELL distills an LLM teacher’s serendipitous-intent reasoning into a student, then uses reinforcement learning to align a lightweight sequential recommender with that guidance. Serving uses only the lightweight recommender, with no heavy LLM computation. Four datasets show improved serendipity while retaining strong overall accuracy. The transferable idea is moving exploratory semantic guidance into training; this is not an independently verified conference acceptance. — [Paper](https://arxiv.org/abs/2612.03849) (Shandong University; Kuaishou Technology; University of Amsterdam · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-03208"></a>

- **Intent-guided Semantic Regularization for LLM-enhanced Sequential Recommendation**: IntReg builds a domain intent pool and represents each history as a contextual mixture of intents. Its frozen semantic distribution regularizes collaborative predictions with sequence-adaptive strength, limiting semantic drift during behavior-based training. On four datasets, gains reach 14.5% in overall N@10 and 22.4% in tail-item H@10 over existing LLM-as-Extractor models. This suggests preserving semantic supervision beyond embedding initialization; the maxima are benchmark-specific. — [Paper](https://arxiv.org/abs/2612.03208) (Sungkyunkwan University; Hankuk University of Foreign Studies · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-30726"></a>

- **LLM2VM: Constrained Distillation of LLM Recommenders into Value Models**: Industrial multi-objective value models rely on manual formula tuning, whereas holistic LLM rankers are too slow for millisecond-level serving. LLM2VM post-trains an LLM teacher via listwise SFT and RankDAgger or RL rollouts, then applies constraint-guided GuardedDistillation to fit a lightweight CPU student serving in microseconds while preserving guardrail metrics. Recovering over 90% of teacher gains, online A/B tests on a billion-user platform improve watch time by up to 0.96% and sharing by up to 3.17%. — [Paper](https://arxiv.org/abs/2612.30726) (Affiliation: Meta · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-34193"></a>

- **DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation**: Compressing LLM text embeddings prior to behavioral learning discards fine-grained semantic directions critical for rare tail items in sequential recommendation. DualSpec trains a linear teacher to jointly predict next items and reconstruct full language embeddings, then distills these scores into a context-aware neural student. Across three Amazon categories, combining teacher and student improves NDCG@10 by 71.6%-89.5%, while the student alone retains 84%-91% of the gains. — [Paper](https://arxiv.org/abs/2612.34193) (Affiliation: School of Computer Science and Technology , University of Chinese Academy of Sciences , Beijing , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-41739"></a>

- **AMScale-D Technical Report**: Serving constraints limit direct online deployment of scaled advertising recommendation models. AMScale-D constructs In-Domain, Multi-Scenario Streaming, and Multi-Epoch Stationary teachers, transferring their capabilities via decoupled multi-teacher auxiliary towers, teacher logit debiasing, adaptive Jensen-Shannon divergence (A-JSD), and hidden-state distillation. This raises the knowledge transfer rate from 37% to 73% and delivers 0.6%–4.3% online GMV gains across five advertising scenarios. — [Paper](https://arxiv.org/abs/2612.41739) (arXiv 2026). Reading priority: Unrated.
