<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Retrieval & Reranking Scaling

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=retrieval-reranking-scaling)

Scaling retrieval and reranking stages of recommendation pipelines.

91 papers · Updated 2026-12-31

<a id="paper-2603-04816"></a>

- **Scaling Laws for Cross-Encoder Reranking**: This study finds predictable scaling relationships for cross-encoder reranking across model size, training exposure and pointwise, pairwise or listwise objectives. Fits from smaller runs forecast larger rerankers and guide compute allocation, with results often favoring more training data but also showing that the preferred allocation depends on the chosen ranking objective. — [Paper](https://arxiv.org/abs/2603.04816) (Academic · 2026). Reading priority: Worth reading.

<a id="paper-2605-27810"></a>

- **LRanker**: LRanker combines K-means aggregation of offline candidate embeddings with graph-based test-time ensembling of partition-conditioned query embeddings. Cached inner-product scoring handles millions of candidates, while extra inference computation improves quality. Across seven RBench tasks, the revised abstract reports task-specific results, including a 27.0% improvement over Tiger on a recommendation task with over 6.8 million candidates; ablations support both aggregation and ensembling. — [Paper](https://arxiv.org/abs/2605.27810) (UIUC · TMLR 2026). Reading priority: Worth reading.

<a id="paper-2604-12965"></a>

- **Efficient Retrieval Scaling with Hierarchical Indexing**: The paper jointly learns a hierarchical retrieval index with cross-attention and residual quantization so larger recommendation models can search efficiently. Instead of treating indexing as a detached serving step, the learned hierarchy organizes model memory; the authors also find that its intermediate nodes identify useful data for further fine-tuning, improving deployed retrieval performance. — [Paper](https://arxiv.org/abs/2604.12965) · [DOI](https://doi.org/10.48786/EDBT.2026.57) · [Official venue](https://openproceedings.org/html/pages/2026_edbt.html) (Meta · EDBT (Industrial & Applications) 2026). Reading priority: Worth reading.

<a id="paper-2606-13533"></a>

- **OneRetrieval**: OneRetrieval aims to replace fragmented e-commerce retrieval branches while preserving operators’ ability to add new search terms quickly. Its keyword-aligned item codes reserve positions that can be bound to new words after deployment, combining generative retrieval quality with index-like editability and reducing reliance on hand-tuned merging across separate retrieval systems. — [Paper](https://arxiv.org/abs/2606.13533) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2606-18379"></a>

- **RankGraph-2**: RankGraph-2 co-designs graph construction, representation learning and serving for billion-node recommendation retrieval. Bias-corrected edge sampling and precomputed neighborhoods create self-contained training data, while a jointly learned residual-quantization cluster index avoids expensive online nearest-neighbor computation, showing how lifecycle-wide decisions can simplify infrastructure and improve retrieval quality together. — [Paper](https://arxiv.org/abs/2606.18379) (Meta · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2607-12392"></a>

- **MESH**: MESH addresses a scaling imbalance in retrieval: more model capacity often benefits popular content more than fresh or sparse items. It separates feature domains and uses gated bias correction to protect weak signals from dominant engagement features, combining a unified model with asynchronous serving to improve sparse-content retrieval without maintaining many specialized retrievers. — [Paper](https://arxiv.org/abs/2607.12392) (Pinterest · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2607-10096"></a>

- **Scaling and Stabilizing Large-Scale EBR**: This production retrieval pipeline improves both training signals and the transition to a stronger encoder. It combines diverse online cross-batch negatives with offline hard negatives selected using cross-encoder scores and metadata, then warm-starts the larger backbone through legacy-model distillation, preserving established domain knowledge while improving large-catalog discrimination. — [Paper](https://arxiv.org/abs/2607.10096) (Walmart · SIGIR (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2607-27475"></a>

- **OneShot**: OneShot aligns retrieval indexing directly with the ranking objective rather than learning an index from embedding proximity alone. Its end-to-end, in-model index supports richer neural user–item scoring beyond dot products, reducing the mismatch between fast candidate search and accurate relevance estimation and improving the recall–efficiency trade-off in production recommendation. — [Paper](https://arxiv.org/abs/2607.27475) (2026). Reading priority: Read first.

<a id="paper-2608-25528"></a>

- **TransRetrieval**: TransRetrieval diagnoses heterogeneous feature-token norms as a reason that deeper Transformers can scale poorly in recommendation retrieval. Weighted aggregation stabilizes the token representation, target-token compression reduces candidate-side computation, and lightweight domain embeddings incorporate cross-domain data, enabling more effective scaling of retrieval quality under practical latency constraints. — [Paper](https://arxiv.org/abs/2608.25528) (Alibaba · CIKM (Applied) 2026). Reading priority: Read first.

<a id="paper-2609-39327"></a>

- **Generative End-to-end Ad Retrieval at Douyin**: GEAR jointly trains the tokenizer, generator and reranker for advertising retrieval, addressing the linked problems of collapsed codebooks and items sharing the same code. Orthogonal-basis parameterization stabilizes codebook learning, a prefix-aware extension increases expressiveness, and context-conditioned reranking disambiguates collisions, making end-to-end generative retrieval more robust at large catalog scale. — [Paper](https://arxiv.org/abs/2609.39327) (ByteDance · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-29180"></a>

- **X-Rec Technical Report**: X-Rec learns a recommendation distribution directly in continuous item-embedding space and generates vectors for approximate nearest-neighbor retrieval. Anchor conditioning separates coarse interest selection from refinement, geometry-aware flow matching respects the embedding sphere, and late interaction reduces repeated computation, offering diverse retrieval without discrete-code quantization and sequential token-generation overhead. — [Paper](https://arxiv.org/abs/2609.29180) (ByteDance (TikTok) · arXiv 2026). Reading priority: Read first.

<a id="paper-2609-30601"></a>

- **Embedding Subspace Partitioning for Dynamic Multi-Objective Retrieval**: Embedding Subspace Partitioning separates retrieval objectives into isolated portions of an embedding and scores candidates through a weighted sum of their similarities. Serving-time weights can change the objective balance without retraining, while segment-aware attention produces the subspaces in one pass and a shared GPU search index avoids maintaining separate retrieval infrastructure for each objective. — [Paper](https://arxiv.org/abs/2609.30601) (LinkedIn · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2609-23718"></a>

- **UNIQUE: A Unified Retrieval and Ranking System for Large-Scale Feed Recommendation**: UNIQUE unifies generative code-based retrieval and target-aware ranking in an early-fusion architecture, using balanced single-layer flat quantization to address unstable code allocation and cross-stage information loss. Offline evaluation examines retrieval, ranking and codebook balance, while Mobile Baidu A/B tests report gains of 0.96% in total watch duration and 1.08% in total distribution volume. The reported production serving configuration achieves 89 ms P99 latency and 44.23% inference MFU. — [Paper](https://arxiv.org/abs/2609.23718) · [Venue](https://recsys.acm.org/recsys26/posters-2/) (Baidu; Beihang University; Hong Kong Institute of AI for Science, City University of Hong Kong · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2609-12270"></a>

- **Recommendation Retrievers Need Verifiers: Universal Generative Reranking for Sequential Recommendations**: This work improves coverage within the short prefix passed from a retriever to expensive downstream rankers by adding a post-hoc generative verifier without retraining or replacing the retriever. The verifier scores candidate identifier-token likelihoods, trains with next-token cross entropy without sampled negatives or a training candidate pool, and reranks only the retriever’s top-K candidates at inference. The same training recipe improves Recall@10 for SASRec, GRU4Rec, NextItNet and MiniOneRec across the reported Amazon and YaMBDa recommendation evaluations, with ablations supporting an effect beyond content-feature injection alone. — [Paper](https://arxiv.org/abs/2609.12270) (Meta MRS · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-23677"></a>

- **MuSeR: Scalable Long-sequence Recommendation with Multi-interest Modeling**: MuSeR integrates hierarchical temporal compression, disentangled multi-interest queries and LLM-derived semantic features in a long-history retrieval system. Asynchronous user-state refresh, adaptive caching and hierarchical beam search address serving cost. Public and industrial evaluations and Baidu online tests support the integrated system. Its contribution is deployment-oriented integration rather than a new primitive, so gains should not be attributed to compression alone. — [Paper](https://arxiv.org/abs/2609.23677) (Baidu; City University of Hong Kong; Chinese University of Hong Kong · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-10483"></a>

- **Two-Level Softmax Sampling Done Right: Correcting Bias from Size Imbalance and Dispersion**: Two-level softmax sampling is biased when cluster sizes and within-cluster similarity dispersion are ignored. Size-only and size-plus-dispersion corrections improve fidelity to exact softmax with little additional computation; experiments cover five large embedding datasets. — [Paper](https://arxiv.org/abs/2610.10483) (Spotify; SJTU Paris Elite Institute of Technology · NeurIPS 2026). Reading priority: Read first.

<a id="paper-2610-12300"></a>

- **Compact and Efficient Indexes for Learned Sparse Retrieval**: This work compresses learned sparse-retrieval indexes at both candidate-selection and scoring stages. It replaces block summaries with document medoids and combines vocabulary reordering, fused decompression/dot products, and per-component 4-bit value codebooks. On MS MARCO with three sparse encoders, experiments compare speed and memory at matched retrieval accuracy. The techniques offer a systems-level reference for scaling sparse candidate retrieval; they do not establish gains in downstream CTR ranking. — [Paper](https://arxiv.org/abs/2610.12300) (ISTI–CNR; University of Pisa; Linkup · ICDE 2027). Reading priority: Unrated.

<a id="paper-2610-08716"></a>

- **Disentangling Paradigm, Identifier, and Decoding in Generative Retrieval**: This study varies document identifiers and decoding across autoregressive, masked-diffusion, and block-diffusion retrieval on NQ320K and MS300K. Changing decoding alone moves diffusion Hit@1 by 6.6–13.7 points; one fully masked forward pass followed by corpus-code probability scoring matches or beats generate-and-match in 11 of 12 settings. Backbone sizes, pretraining data, and training recipes remain different, so cross-paradigm gaps do not isolate architecture alone. It informs controlled evaluation of generative retrieval rather than establishing CTR or serving gains. — [Paper](https://arxiv.org/abs/2610.08716) (Artefact Research Center · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-08732"></a>

- **A Systematic Study of Semantic ID Spaces for Generative Information Retrieval**: The study puts product quantization, residual quantization, and hybrid document identifiers in one design space, varying code length and codebook size on MS MARCO 300K and NQ320K. Training-free metrics diagnose collisions and structural properties, but do not reliably rank the downstream quality of otherwise usable identifier spaces. The practical lesson for semantic-ID scaling is to use intrinsic checks for screening, then validate retrieval performance; fixed encoders, model size, and decoding limit generalization, and recommendation transfer is untested. — [Paper](https://arxiv.org/abs/2610.08732) (Artefact Research Center; LERIA, Angers University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2606-01782"></a>

- **More Efficient LLM Reranking with Whole-Pool, Setwise, Long-Context Language Models**: When all retrieved candidates fit the context window, DualEnd Setwise selects the most and least relevant candidates together and fills a complete ranking from both ends. It ranks 100 candidates in 50 comparisons; experiments with nine open-weight LLMs and six BEIR datasets approximately halve tokens and ranking time versus single-end whole-pool ranking. This is an output-depth-specific efficiency tradeoff: top-10 quality can decline and main timings omit retry generations. It offers a test-time-compute design for reranking, not an established online CTR improvement. — [Paper](https://arxiv.org/abs/2606.01782) (The University of Queensland · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-17467"></a>

- **Computed, not Memorized: Bit-Factorized Identifiers for Efficient Generative Retrieval**: This generative-retrieval design factorizes numeric document identifiers into bits whose scores derive from the language model's representations, allowing new documents to remain scorable without retraining identifier embeddings. Across three benchmarks it improves unseen-document retrieval while maintaining comparable seen-document results; reported latency comparisons concern numeric-ID baselines. The approach is relevant to reducing index-refresh training costs in dynamic retrieval systems, with transfer to recommendation still untested. — [Paper](https://arxiv.org/abs/2610.17467) (Leiden University; Shandong University; Radboud University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-16979"></a>

- **WeGR: Towards Unified Generative Retrieval via Behavior-aware Tokenization and Preference Alignment**: WeGR addresses weak collaborative signals and sparse exact-ID rewards in generative retrieval. CoCo-VAE injects behavioral information before quantization and combats codebook collapse; DHPO progressively expands reward and optimization horizons. A six-week industrial e-commerce A/B test reports relative gains of 2.539% in orders, 1.508% in CTR and 1.381% in CVR, alongside 25.5% CPU and 26.1% GPU savings. These are system-level deployment results, not isolated generator-kernel speedups. — [Paper](https://arxiv.org/abs/2610.16979) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2604-05379"></a>

- **Retrieve-then-Adapt: Retrieval-Augmented Test-Time Adaptation for Sequential Recommendation**: ReAd retrieves collaboratively similar items from a memory database and integrates them through a lightweight retrieval module to refine a sequential recommender’s predictions. The backbone stays frozen at inference; retrieved signals adapt the prediction without online parameter updates. Five benchmark datasets show improvements over the tested sequential methods. This offers a retrieval-based route to handle shifted or rare preferences, but requires extra retrieval/fusion work and does not establish production CTR or latency gains. — [Paper](https://arxiv.org/abs/2604.05379) · [DOI](https://doi.org/10.1145/3799682.3841085) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (Shenzhen Technology University; City University of Hong Kong; McGill University; Shenzhen University; Kuaishou Technology · CIKM 2026). Reading priority: Unrated.

<a id="paper-2610-19065"></a>

- **Revisiting Generative vs. Dense Retrieval: A Static Value Prior Reverses the Gap**: This study compares generative and dense retrieval on two Amazon Toys datasets using exact-target recall, best-item value among jointly covered users and value across the full ranked list. Their ordering changes with the metric, and adding the same static item-value prior to dense retrieval reverses the generative method’s measured best-item-value lead. A separate internal e-commerce test uses LLM-judged relevance. For recommendation scaling, it motivates matching evaluation populations, objectives and simple priors before attributing gains to larger generative models; it does not prove universal dense-retrieval superiority. — [Paper](https://arxiv.org/abs/2610.19065) (Shopify; University of Toronto · arXiv 2026). Reading priority: Unrated.

<a id="paper-2607-29606"></a>

- **QASP: Query-Adaptive Robust Vector Search Policy**: QASP predicts each query’s recall-progress curve with one upfront regression, then derives search depth for different recall targets. A lightweight reactive step adjusts depth from observed deviations without invoking the predictor again. The authors report lower per-query recall variance and reduced data access, including transfer across tested datasets and index configurations. This offers a way to allocate retrieval compute by query difficulty instead of a fixed search budget; extrapolation to production recommendation traffic requires calibration and validation. — [Paper](https://arxiv.org/abs/2607.29606) (Amazon; Tel Aviv University · ICDE 2027). Reading priority: Unrated.

<a id="paper-2610-21877"></a>

- **Aligning LLMs with Sparse Retrieval via Adaptive Sparse Supervision**: This framework trains an LLM-based sparse retriever using input-adaptive supervision from SPLADE. A cumulative-activation threshold selects salient lexical supports for each input instead of imposing a fixed support count; contrastive learning, distillation and sparsity regularization then refine retrieval. On MS MARCO and six selected BEIR datasets, the authors report a favorable effectiveness–efficiency trade-off against the evaluated sparse retrievers. The transferable idea for large retrieval stages is to adapt the sparsity budget to the input while measuring index size and end-to-end query cost; the evidence concerns text retrieval, not CTR prediction. — [Paper](https://arxiv.org/abs/2610.21877) (Soochow University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-21030"></a>

- **Learning When to Think: Utility-Guided Adaptive Reasoning for Efficient Text Retrieval**: AURA supervises intermediate query-reasoning states by their ability to separate relevant documents from hard distractors, then uses a lightweight utility estimator to decide when to stop reasoning. On BRIGHT, the reported 4B model obtains 34.7 average nDCG@10 with 2.8 reasoning steps and 96 generated tokens per query. Under matched deployment conditions, adaptive stopping lowers latency from 4.6 to 0.76 seconds relative to full-trajectory reasoning. For retrieval and ranking pipelines, the useful design principle is to allocate test-time computation according to predicted retrieval utility; these results do not establish CTR gains. — [Paper](https://arxiv.org/abs/2610.21030) (Carnegie Mellon University; University of Pittsburgh · EMNLP (Findings) 2026). Reading priority: Unrated.

<a id="paper-2610-23510"></a>

- **LSNR: Learned Sparse News Recommendations with Attentive User Modeling**: LSNR separately encodes news articles, then combines attention-weighted sparse article vectors with a dense-projected user expansion. This avoids flattening and truncating concatenated histories. On MIND and EBNeRD it outperforms STAR, remains competitive with dense recommenders in standard settings, and performs better with short histories. Its serving index is an order of magnitude smaller than the evaluated uncompressed dense baseline. — [Paper](https://arxiv.org/abs/2610.23510) (University of Amsterdam; Johns Hopkins University · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2610-14196"></a>

- **Simple Linear Corrections for Compression in Late Interaction**: A lightweight linear correction distills uncompressed late-interaction retrieval scores after document-vector compression, leaving the encoder and compressor frozen. Across ColBERTv2, Jina v4 and ColPali2 experiments, it improves 154 of 160 in-domain BEIR settings; transfer from MS MARCO is more variable. The correction can be applied at query time or to stored vectors offline, recovering some quality without retraining encoders or recompressing documents. — [Paper](https://arxiv.org/abs/2610.14196) (Microsoft Research India · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-25172"></a>

- **RemoteANN: A Native Vector Search Engine for Cloud Object Storage**: RemoteANN co-designs vector indexing and querying for cloud object storage, combining IVF and RaBitQ with locality-aware reordering, cluster pruning, Range-GET merging and NVMe caching. QGKMeans reduces index construction latency. At 97% target recall, evaluations report up to 5.9x throughput and 16.1x fewer object-storage requests than representative baselines. This supports infrastructure choices for large vector retrieval; recommendation-quality gains are not established. — [Paper](https://arxiv.org/abs/2610.25172) (Nanyang Technological University; ByteDance · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-27273"></a>

- **FLINT: Fixed-budget Late Interaction**: FLINT reduces multi-vector retrieval storage and comparison costs by attention-pooling both queries and documents into fixed vector budgets. It retains comparable BEIR effectiveness and improves several long-query benchmarks across BERT and ModernBERT backbones. On long-query corpora, end-to-end retrieval is 1.5–2.8 times faster than ConstBERT; index size is 5.3–9.3 times smaller than token-level late-interaction models such as ColBERTv2. — [Paper](https://arxiv.org/abs/2610.27273) (University of Illinois Urbana-Champaign; University of California, Berkeley · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-27195"></a>

- **UIBK-Embedding: Effective Text Retrieval by Unifying Dense and Late-Interaction Retrieval**: UIBK-Embedding combines dense and token-level retrieval in one 179M-parameter encoder and one unchanged MaxSim index. Three extra vectors encode the dense representation, with a tag preventing cross-type matching; shared layers and fused-score distillation train both heads together. BEIR nDCG@10 reaches 59.79, exceeding LateOn by 2.10 points under matched document lengths. On decontaminated BEIR it leads on average and on eight of twelve datasets. — [Paper](https://arxiv.org/abs/2610.27195) (University of Innsbruck · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-27306"></a>

- **SweepANN: A GPU-Accelerated Large-K Approximate Vector Search for Drug Discovery**: SweepANN targets large-K vector retrieval, where conventional ANN indexes lose much of their advantage at high recall. It scans compressed GPU-resident partitions with batched matrix multiplication and selective top-K merging. Four RTX PRO 6000 GPUs process 26,562 drug-discovery queries in about 61 seconds at 99.6% mean recall, excluding library loading. The application is drug discovery; cross-hardware campaign comparisons do not isolate an algorithmic speedup. — [Paper](https://arxiv.org/abs/2610.27306) (Arizona State University; Independent Researcher · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-28435"></a>

- **Multimodal Reranking Is a System One Decision**: This study casts multimodal reranking as one multiple-choice decision over sixteen candidates, ranking label probabilities from a single VLM forward pass. It outperforms per-candidate yes/no scoring; text-only decision tuning further improves page reranking by 0.6–1.1 points while leaving natural images unchanged. Comparisons with supervised rerankers are confounded by model size and generation, so they do not isolate the proposed formulation’s effect. — [Paper](https://arxiv.org/abs/2610.28435) (Aalto University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-26938"></a>

- **GRaSP: Latency-Aware Optimization for Geo-Distributed Retrieval-Augmented Generation**: GRaSP reranks retrieval candidates using relevance, network latency and optional transfer cost under regional caps, without retraining. Its benefit depends on content placement. On a five-node testbed, a moderate setting reduces P90 fetch latency by 41% while retaining 78% of relevance-only recall. End-to-end QA reduces context-fetch latency by 43% while staying within 0.062 absolute EM of relevance-only retrieval; this is a quality-latency trade-off. — [Paper](https://arxiv.org/abs/2610.26938) (Independent Researcher; The Pennsylvania State University · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2610-30941"></a>

- **PAIR: Preference-Aligned Intent Retrieval for Premium People Recommendation at LinkedIn**: PAIR models complementary professional intent rather than profile similarity for people retrieval. An exposure-conditioned multi-negative contrastive objective learns preferences, while position-aware click-history aggregation permits constant-cost updates within a fixed history window. A 0.6B-parameter model reaches MAR@100 of 0.45 on LinkedIn Premium retrieval. Lightweight CPU updates avoid repeated language-model inference during personalization; the abstract reports no online business lift. — [Paper](https://arxiv.org/abs/2610.30941) (LinkedIn · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-35256"></a>

- **Octen-WebGR: Scaling Generative Retrieval to 200 Million Web Pages**: Octen-WebGR retrieves web pages by generating a two-token semantic identifier constrained to real URLs. Its 4B model indexes 201 million pages and reaches 59.6% top-1 accuracy on subsequent navigational traffic, versus 46.5% for a click-enhanced dense retriever. It is strongest on new queries for well-exposed pages; dense retrieval retains an advantage on rarely visited pages. Experiments up to 32 million URLs link capacity requirements to index size and exposure, offering evidence for large-scale generative retrieval rather than CTR ranking. — [Paper](https://arxiv.org/abs/2610.35256) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-37176"></a>

- **Lossless Compression of Proximity Graph Indexes for Efficient Approximate Nearest Neighbors Search**: This work reduces HNSW graph-edge storage by permuting nodes offline to create locality and applying SIMD-accelerated integer compression during online traversal. It reports compression ratios up to 52.7% with negligible latency penalties; an eBay deployment reduces edge storage by up to 44.3% without query-latency degradation. The savings concern graph edges rather than the entire retrieval service. — [Paper](https://arxiv.org/abs/2610.37176) · [Conference](https://cikm2026.diag.uniroma1.it/program/) (eBay; ISTI-CNR; University of Pisa · CIKM (Applied Research) 2026). Reading priority: Unrated.

<a id="paper-2610-37364"></a>

- **EmbeddingGemma 2: Unified and Efficient Multimodal Representations**: EmbeddingGemma 2 places text, images, audio, video and mixed inputs in one embedding space. Simplified per-layer embeddings and a staged modality/objective curriculum support quality across modalities. The reported benchmarks outperform specialist and 2–12x larger models; selective encoder loading, adjustable visual-token budgets, truncatable dimensions and quantized weights provide deployment tradeoffs. — [Paper](https://arxiv.org/abs/2610.37364) (Google · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-40122"></a>

- **xPRT: Cross-Passage Retrieval Pretraining**: xPRT learns unsupervised dense-retrieval representations from information distributed across a document and the links between its passages. Controlled continual-pretraining comparisons with five objectives on MTEB English v2 report improvements over the strongest baseline. Its cross-passage supervision offers a possible way to use unlabeled text for retrieval pretraining; CTR gains are not established. — [Paper](https://arxiv.org/abs/2610.40122) (Microsoft Research · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-39610"></a>

- **GistRank: Gist-Compressed Listwise Ranking with Large Language Models**: GistRank compresses each passage into four learned gist tokens for LLM listwise ranking. Semi-bidirectional compression training is followed by pairwise comparison and listwise adaptation. On TREC DL19/20 and five BEIR subsets, the abstract reports a 14-fold speedup over one-shot full-text ranking and average nDCG@10 of 59.17, within 0.89 of the strongest full-context baseline. The design is relevant to reducing reranking input cost, rather than a demonstrated CTR improvement. — [Paper](https://arxiv.org/abs/2610.39610) (Southwest University; Tencent; Renmin University of China; Institute of Computing Technology, Chinese Academy of Sciences · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-37707"></a>

- **Relevance-Guided Residual Calibration for Spectral Compression of Dense Retrieval Embeddings**: RRC uses relevance judgments to calibrate individual spectral-compression directions while preserving the compressor’s overall spectral trend. Its closed-form residual correction is folded into the existing query–document transformation, requiring neither iterative training nor an extra inference stage. Across three encoders and nine retrieval datasets, SpecTemp + RRC achieves the best mean effectiveness among tested compressors at every evaluated target dimension; on five BRIGHT datasets, the average gain is 2.34 nDCG@10 points at 768 dimensions. Gains also persist with scalar and product quantization, informing storage-efficient retrieval embeddings. — [Paper](https://arxiv.org/abs/2610.37707) (University of Amsterdam · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-40454"></a>

- **Glance: The Generator Is Its Own Reranker**: Glance equips a generation backbone with a lightweight decision adapter and pointer head to rerank passages from one shared prefill, avoiding separate encoding of every query-passage pair. A single resident 9B model supports generation and reranking, with about 0.1 GiB of additional memory per decision skill. Initial evaluations on two retrieval datasets and one QA dataset report gains over the evaluated cross-encoder baselines; a scaling study scores up to 200 candidates from the shared context. This provides a computation-reuse design for reranking, with evidence limited to one backbone family. — [Paper](https://arxiv.org/abs/2610.40454) (Airun Intelligence Labs · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-34124"></a>

- **Decision-Native Recommendation with Large Language Models**: DICE directly estimates a next-item distribution and confidence over supplied candidates instead of expressing the choice as generated text. Tree-structured attention shares history computation while isolating candidate branches, enabling order-consistent scoring in one forward pass. On three recommendation datasets, it reports the highest top-one accuracy among evaluated baselines, unchanged choices under tested reorderings, and up to roughly sixfold end-to-end speedup over evaluated generation-based methods. Confidence supports selective recommendation and offline allocation of extra compute, offering a candidate-scoring design rather than a demonstrated full-catalog or online result. — [Paper](https://arxiv.org/abs/2610.34124) (University of Science and Technology of China; Independent Researcher · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-42128"></a>

- **DecisionRank: On-Policy Distillation for Decision-Model Rerankers**: Sorts student first-token document scores into a ranking and obtains conditional feedback from a generative teacher for item-space on-policy distillation. A 1.7B student surpasses its 27B teacher on TREC DL19–23; the 8B model runs 24.5x faster on TREC DL and 16.7x faster on BRIGHT than its generative listwise counterpart, supporting efficient reranking. — [Paper](https://arxiv.org/abs/2610.42128) (Meta; Purdue University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-00530"></a>

- **WeSearch: A Unified Model-Centric Retrieval Framework for WeChat Search**: WeSearch retrieves query-relevant clusters before ranking atomic documents, decoupling candidate pruning from document relevance. Compact representations and incremental updates support frequent refreshes; the authors report full deployment in WeChat Search, with a month-long test showing +0.68% CTR, +2.27% per-user article clicks, 41% lower retrieval resource cost and 19 ms lower graphic-text retrieval latency. — [Paper](https://arxiv.org/abs/2611.00530) (Tencent · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-04979"></a>

- **Scaling Laws For Data-Constrained Dense Retrieval**: Studies scaling when supervised retrieval data are limited and reused across epochs. Across 35 BERT-family retrievers fine-tuned on MS MARCO subsets, minimum achievable evaluation loss (MAEL) follows a multiplicative power law in non-embedding parameters and unique samples more closely than additive alternatives. The paper also models steps to MAEL and relates optimal weight decay to an approximately invariant EMA timescale. In the observed regime, increasing pretrained model size is approximately 1.46 times as fine-tuning-compute-efficient as increasing unique in-domain data for reducing MAEL. CTR scaling takeaway: test joint model/data/optimization scaling under repeated-data training; the reported law and efficiency ratio are retrieval-specific findings, not established CTR results. — [Paper](https://arxiv.org/abs/2611.04979) (Tsinghua University; Xi’an Jiaotong University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-05908"></a>

- **Optimal Re-Ranking Depth**: This study treats reranking depth as query-dependent rather than fixed. Dense LLM relevance judgments reveal saturation or degradation beyond each query's preferred depth, while common query-performance predictors transfer poorly. An IR-DCG@10 predictor based on LLM-assessed first-stage quality reduces mean reranking depth by up to 3x while preserving effectiveness in the evaluated pipelines. Larger oracle improvements are upper bounds, and the judgments introduce a dependency on LLM assessment quality. — [Paper](https://arxiv.org/abs/2611.05908) · [Venue](https://sigir2026.org/en-AU/pages/program/accepted-papers) (University of Waterloo; University of Glasgow · SIGIR (Short) 2026). Reading priority: Unrated.

<a id="paper-2611-08306"></a>

- **GINGER: Spicing Up Graph-Based Vector Search**: GINGER improves the speed and memory use of graph-based approximate nearest-neighbor search. Nested TurboQuant stores low-precision navigation and high-precision reranking information in one code, while graph reordering and AdaptiveGap compress graph links. The quantized representation approaches floating-point precision with 2.6x less memory. At 95% recall, query throughput averages 1.8x that of each dataset's fastest competing library. The combination of compact navigation and more precise reranking is directly relevant to large recommendation retrieval indexes; the abstract does not specify benchmark hardware. — [Paper](https://arxiv.org/abs/2611.08306) (Google Research; Karlsruhe Institute of Technology; University of Maryland; Carnegie Mellon University; EPFL · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-07591"></a>

- **Beyond Independent Predictions: Learning the Browsing Journey for Sequence-Level Re-ranking**: ICE evaluates candidate recommendation lists by modeling display, impression and click jointly. It predicts browsing depth, uses impression probabilities to reduce context from unseen items, and matches the click distribution across the list. A 14-day Taobao A/B test reports 0.70% more clicks and 3.67% more revenue. This improves the evaluator in a generator–evaluator reranking pipeline; it addresses sequence utility rather than establishing a model-size scaling law. — [Paper](https://arxiv.org/abs/2611.07591) · [Venue](https://cikm2026.diag.uniroma1.it/program/) (Alibaba; Xi’an Jiaotong University · CIKM (Applied Research) 2026). Reading priority: Unrated.

<a id="paper-2611-07298"></a>

- **Reducing Representational Interference in Retrieval Embeddings with Trainable Prefix Tokens**: The method prepends trainable \[DUMP\] tokens during embedding-model training to reduce residual, low-information token signals in the final retrieval representation. The backbone, pooling and loss remain unchanged; the added prefixes learn through the standard contrastive retrieval objective. Tests on standard and long-context retrieval benchmarks improve over fine-tuned baselines for both encoder and decoder embedding models. The approach provides a lightweight retrieval-representation intervention, rather than a scaling law or a demonstrated recommendation-system gain. — [Paper](https://arxiv.org/abs/2611.07298) · [DOI](https://doi.org/10.1145/3799682.3840002) (Korea University; Soongsil University · CIKM (Short) 2026). Reading priority: Unrated.

<a id="paper-2611-09040"></a>

- **MV-IVF: Multi-Vector Retrieval via Multi-Vector Clustering**: MV-IVF builds an inverted-file index directly over multi-vector representations. Its MV-Lloyd clustering turns center updates into ordinary clustering over flattened embeddings, producing a hierarchical tree of point-cloud centers. Search traverses promising leaves, with low-bit quantization, query compression and cache-efficient batching reducing cost. On BEIR and LoTTE, the reported comparisons show strong latency–recall and batched-throughput tradeoffs. The transferable idea is to index the multi-vector scoring structure itself rather than only using a single-vector proxy; benefits for recommendation retrieval require separate validation. — [Paper](https://arxiv.org/abs/2611.09040) (University of Maryland; Google Research · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-09680"></a>

- **SPARSEUP: Towards Better Recipes for Training Modern Learned Sparse Retrievers**: SPARSEUP combines logit-distribution-aware training, a cap on vocabulary fan-out per position and redundant-vocabulary merging to stabilize learned sparse encoders. The v2 revision adds large-scale contrastive pre-training, distillation and Matryoshka-style training. SPARSEUP-v2 reports 57.2 average nDCG@10 on BEIR-15, matching LateOn while being an order of magnitude more efficient according to the authors. This supports scalable sparse candidate retrieval; the earlier BEIR-13 score is not directly comparable because the benchmark set changed. — [Paper](https://arxiv.org/abs/2611.09680) (Linkup · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-10405"></a>

- **Yuanbao-Reranker: Document-Grounded Synthesis and Preference Distillation for Text Reranking**: Yuanbao-Reranker combines document-grounded synthetic supervision, quality filtering and teacher-margin negative selection to train 0.6B, 4B and 8B dense rerankers. A joint pointwise and bounded pairwise loss transfers preferences across candidate tiers, followed by adaptive layer merging. Across five text-retrieval benchmark groups, the authors report strong results at every tested scale, including a 4B model outperforming its 8B teacher on the aggregate score. Its relevance to CTR scaling is a data-curation and distillation recipe for smaller ranking models; the reported evaluations concern text retrieval rather than CTR prediction. — [Paper](https://arxiv.org/abs/2611.10405) (Yuanbao Search, Tencent Inc. · arXiv 2026). Reading priority: Unrated.

<a id="paper-2608-00916"></a>

- **Tevatron Meets Megatron: Expert-Parallel LLM Reranker Training on an Academic Budget**: Tevatron 3.0 adds Megatron-Core as a reranker training backend while retaining existing data/evaluation pipelines and checkpoint format. Expert parallelism enables training of a 30B MoE reranker on two nodes. A controlled BEIR-15 study reports dense-8B-level quality with less than half the activated parameters and higher inference throughput. Dense-8B training trades roughly twice the peak memory for approximately 4% lower epoch time under matched settings, or about 22% in the recommended configuration. The lesson for scalable ranking is to evaluate training and serving trade-offs jointly rather than equate sparsity with automatic efficiency. — [Paper](https://arxiv.org/abs/2608.00916) (University of Utah; University of Waterloo; The University of Queensland; Carnegie Mellon University; University of Virginia · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2608-08809"></a>

- **Tevatron-Elastic: A Unified Abstraction for Training Elastic Retrievers and Rerankers**: Tevatron-Elastic trains one retriever or reranker checkpoint to support multiple layer counts, upper-layer token budgets and embedding dimensions. A shared configuration/schedule abstraction covers existing elastic methods and a new Matryoshka token-compression variant across encoder and decoder backbones. Tests of 20 checkpoints on three backbones and two tasks report smooth quality trade-offs, full-size quality close to single-size training and measured wall-clock gains. It provides a practical approach to adapting ranking cost to deployment budgets without maintaining a separate model for every operating point. — [Paper](https://arxiv.org/abs/2608.08809) (University of Utah; The University of Queensland; University of Waterloo; The Pennsylvania State University · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2611-02556"></a>

- **OctEx: Billion-Scale Vector Search by Precomputed Lattice Neighbor Lists on GPUs**: OctEx trades index memory and preprocessing for parallel vector search. Multiple random projections map vectors into lattice cells with precomputed neighbor lists; queries read candidate lists in parallel, rank their union with an int8 sketch and perform one exact rerank. Four-H100 experiments include billion-vector datasets and compare throughput at high recall against graph and inverted-file indexes. It offers a retrieval-stage scaling option when the index-memory budget is large enough, without establishing downstream recommendation gains. — [Paper](https://arxiv.org/abs/2611.02556) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-15434"></a>

- **SurvEval: Listwise Re-Ranking Evaluator via Survival-Based Exposure and Multi-Objective Value Modeling**: SurvEval estimates listwise utility by multiplying each position’s reaching probability by its conditional item value, then summing across the list. A discrete-time survival model captures sequential browsing; separate objective heads and uncertainty-based loss weights balance heterogeneous feedback on a shared transformer. KuaiRand and Avito experiments compare evaluation performance against existing baselines. This offers a structured reward or evaluation component for scaled reranking pipelines, while the browsing model remains an assumption and no online lift is demonstrated. — [Paper](https://arxiv.org/abs/2611.15434) (Intuit Credit Karma · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-16488"></a>

- **Active Learning of Approximate LLM Ranking for Energy-Efficient Retrieval of Long Queries**: LAAM uses active learning to approximate expensive LLM relevance judgments with a lightweight predictor. It requests labels for informative documents rather than reranking every candidate with the large model. On TREC Robust 2004 with verbose queries, it reaches 87% of DeepSeek v3’s P@10 with 3.3% of its per-query energy use; comparisons vary by ranking metric. The framework exposes a retrieval quality-energy tradeoff useful for compute allocation, but its evidence is limited to the evaluated retrieval setup rather than recommendation deployment. — [Paper](https://arxiv.org/abs/2611.16488) (Bar Ilan University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-22163"></a>

- **Cluster-Guided Decoding with Trust-Region Constraints for Personalized Recommendation**: CG2R learns hierarchical semantic clusters and inserts a cluster prior directly into item scoring, rather than using clusters only to select candidates. Centroid-based priors remain defined for users without interaction history. Three benchmarks show improved Recall and nDCG against the evaluated classical, neural and LLM baselines, with millisecond serving. The transferable idea is to incorporate coarse semantic structure into low-latency retrieval scoring; production CTR gains are not established. — [Paper](https://arxiv.org/abs/2611.22163) (Amazon · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-22392"></a>

- **Deal With It: On Better Schedules for Listwise Reranking**: DealRank distributes retriever-ranked candidates round-robin across parallel listwise reranking calls, reducing good candidates lost to per-group quotas. Under a simple retriever model, this minimizes expected top-ten cuts among equal-quota splits. Across six LLMs it is within 0.1 nDCG@10 points of the best schedules on average and is 1.1–1.4× faster than BlitzRank. This offers a scheduling technique for scaling candidate reranking without changing the underlying ranker; the optimality claim depends on the stated model. — [Paper](https://arxiv.org/abs/2611.22392) (Mixedbread; National Institute of Informatics; University of Tsukuba · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-22309"></a>

- **Efficient Wide-Beam Generative Retrieval with Model-Native Trie Decoding and Shared-Context Attention**: Trie-Head stores the semantic-ID prefix tree as validated GPU tensors, scores compact codebook candidates, and streams the full-vocabulary normalizer without retraining. Shared-context attention reuses prompt KV blocks across beams while keeping private decode tails. On the Qualification Retrieval Platform at beam width 200, the combined SGLang implementation reports up to 5.57x throughput over a Python constraint processor and 2.63x over BF16 FlashRec. It provides a serving design for wide-beam generative retrieval with score-preserving constraints. — [Paper](https://arxiv.org/abs/2611.22309) (LinkedIn · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-20721"></a>

- **CARE: Contrastive-Anchored Residual Encoding with Listwise Reconstruction for Retrieval-Oriented Semantic IDs**: CARE-SID learns a query-document contrastive alignment before semantic-ID quantization, using anchors and fixed reconstruction targets to limit drift. CARE-LR additionally distills query-conditioned candidate-list similarities into ID reconstructions. Industrial video-search evaluation measures partition and reconstruction recall without training a generator; listwise distillation improves reconstruction recall, and the source embedding matters more than the quantizer. CARE-SID is deployed in generative video search. It motivates retrieval-aware tokenizer evaluation before expensive generator training. — [Paper](https://arxiv.org/abs/2611.20721) (Tencent · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-25527"></a>

- **Learning Generative Ranking Policies for Whole-Page Optimization**: Whole-page policy improvement decomposes a local page-level objective into position-specific targets that compare candidates at the same partial page by the complete pages they induce. This trains a generator to account for item competition and complementarity without enumerating all pages. It outperforms evaluated generative reranking baselines on two public datasets and industrial logs. The relevance to ranking scaling is tractable optimization of combinatorial page decisions rather than isolated item scores. — [Paper](https://arxiv.org/abs/2611.25527) (Meta · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-20702"></a>

- **When the Bill Falls: Reusing the Old Index Defers,Never Avoids, Re-encoding in Complete Embedding-Model Migration**: This study audits adapters and window reranking when upgrading a vector index to a new embedding model. If migration must finish, reusing the old index only postpones corpus re-encoding; it does not remove that work. Experiments across passage, code and Natural Questions corpora motivate rules for choosing reuse strategies and reranking depth, with cost predictions checked in pre-registered replays. Quality gaps transfer less reliably across corpus scales and must be measured on the serving index. The findings inform capacity and rollout planning for large retrieval systems rather than demonstrating ranking-model gains. — [Paper](https://arxiv.org/abs/2611.20702) (Northwestern Polytechnical University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-26919"></a>

- **ERA: Embed, Route, Adapt for Cold-Start Cross-Model Latent Retrieval**: ERA adapts a new query encoder to an existing document index using a small set of diverse anchor documents, a geometry-preserving adapter and a router that escalates difficult queries. Across five BEIR datasets it matches or improves the tested conversion baselines. With a 20% nominal escalation budget, reported latency falls from about 160 ms to 38–86 ms, including 1.2 ms adapter/router overhead. This is relevant to retrieval-model migration and serving budgets; recommendation ranking gains are not evaluated. — [Paper](https://arxiv.org/abs/2611.26919) (Google · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-28555"></a>

- **The abc index: Exact Retrieval for Learned Sparse Representations**: The abc index combines term-at-a-time evaluation, Block-Max MaxScore, binary packing and document-ID reordering for exact learned-sparse retrieval on CPUs. Across four MS MARCO encoders, it is faster than the tested exact indexes. Approximate indexes remain up to 4.3x faster at k=10, while abc is up to 7.4x faster at k=1000. This offers a candidate-generation option when ranking needs large, exact candidate sets; the advantage depends on retrieval depth. — [Paper](https://arxiv.org/abs/2611.28555) (University of Pisa · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-28645"></a>

- **PROSPER: LLMs as Sparse Retrievers for First-Stage Product Search**: PROSPER uses LLMs for sparse first-stage product retrieval while preserving literal matches such as brands and model identifiers. A residual component reinforces underweighted literal terms, and a top-k lexical window encourages early sparsification. Offline evaluations and online A/B tests report retrieval improvements and revenue gains in industrial hybrid retrieval, without numerical magnitudes in the abstract. Its relevance to scaling is combining semantic expansion with deployable sparse recall while protecting exact product intent. — [Paper](https://arxiv.org/abs/2611.28645) (Alibaba; Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences; University of Amsterdam · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-33844"></a>

- **When Rerankers Work Together: Better and Faster Reranking without Joint Training**: This study composes independently trained rerankers using cacheable lightweight semantic coarse scorers, cascades and rank fusion. With matched candidates and budgets on NoLiMa 32K/Gemma, coarse scoring before CrossEncoder or Provence raises answer accuracy by 4.02–9.43 percentage points and accelerates online pruning by 1.57–1.88x versus the corresponding reranker alone. A cascade can still underperform its coarse selector alone, and gains vary with reader, pairing and stage configuration. The transferable lesson for ranking is to evaluate stage-removal controls and end-to-end quality/cost; the reported metrics are RAG answer accuracy and pruning speed, not CTR. — [Paper](https://arxiv.org/abs/2611.33844) (Southern University of Science and Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-35508"></a>

- **From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions for VLM Ranking in E-commerce Multimodal Search**: This industrial visual reranker distills search and filter behavior into a product encoder that needs only product content at serving time. A retrieval-augmented vision-language model reads query attributes in the same catalog schema; an offline ranking policy weighs attribute agreement by intent. On the disclosed e-commerce platform, human-judged top-1 exact match improved by 5.54 points; online transactions and GMV rose 2.16% and 4.11%. The reusable idea is training from privileged behavior signals without requiring them in serving. — [Paper](https://arxiv.org/abs/2611.35508) (Taobao & Tmall Group of Alibaba · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-00706"></a>

- **SiftMax: Progressive MaxSim Reranking with Quantization Bounds for Multi-vector Retrieval**: SiftMax starts MaxSim reranking with inexpensive 1-bit codes and combines quantization bounds into token- and document-level score bounds. It adds precision selectively, skips vector pairs and terminates uncompetitive candidates early, without retaining original document vectors. On Science at 0.90 MaxSim-ranking recall, dense retrieval plus SiftMax achieved 9.1× PLAID’s and 10.1× LEMUR’s QPS. The transferable idea is spending precision on candidates that can affect ranking; these ratios are tied to that recall target, dataset and pipeline. — [Paper](https://arxiv.org/abs/2612.00706) (University of Electronic Science and Technology of China; Nanyang Technological University; Zilliz; LIPADE, Université Paris Cité · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-02602"></a>

- **ColPiPNN: Lifting Partition-Based Graph Construction for Scalable Multi-Vector Retrieval**: ColPiPNN builds a native multi-vector proximity graph by lifting token-partition matches into document shortlists. Queries navigate 1-bit pooled codes and reserve full-precision Chamfer scoring for final candidates. Against re-engineered baselines across 12 datasets, builds average 2.2× faster and query throughput is 4.5× higher at 90% recall. On the tested 7.95B-token MSMARCOv2 setup, one machine builds in 18.6 minutes and serves 7,500 QPS at 90% recall. This is relevant to scaling multi-vector retrieval. — [Paper](https://arxiv.org/abs/2612.02602) (University of Maryland; Google Research · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-04332"></a>

- **FlashRetrieve: Ultrafast and High-Throughput Sparse Retrieval using GPU Acceleration**: FlashRetrieve combines dynamic block-max pruning, shared-memory accumulation and a global top-k threshold for exact sparse retrieval on GPUs. BM25 over MS MARCO takes 39 microseconds per query on one consumer GPU, 14× faster than the strongest exact baseline; batched throughput approaches 150k QPS. The engine also supports SPLADE and host-offloaded postings. It offers exact retrieval efficiency rather than a ranking-quality improvement, under the reported hardware and workload. — [Paper](https://arxiv.org/abs/2612.04332) (University of Glasgow; Bauhaus-Universität Weimar; Seltz; University of Pisa · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-01429"></a>

- **Yuanbao-Reranker v1.5: Joint Pruning of FFN Width, Attention Heads, and Layer**: Yuanbao-Reranker v1.5 jointly prunes FFN width, optional grouped-query attention groups and decoder depth with ranking-aware recovery training, retaining dense inference. Across ten targets, parameter counts fall 31.16–41.07% and analytical 2,048-token decoder FLOPs fall 39.35–49.25%, with mean-score drops no larger than 2.06 points. The 2.370B model gives a 1.49× median end-to-end speedup on 100-candidate FiQA2018 queries at candidate batch size one in eager PyTorch. These results evaluate pruning plus recovery, not pruning alone. — [Paper](https://arxiv.org/abs/2612.01429) (Yuanbao Search, Tencent Inc. · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-04106"></a>

- **Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning**: This 51job study post-trains a no-chain-of-thought Qwen3-4B model for extraction, dimension matching and overall job-person matching using supervised learning followed by GSPO. Benefits depend on reward verifiability. Online reranking gains concentrate within a pCVR band; positive HR feedback rises for soft-semantic job families but falls for hard-skill families, canceling globally. It supports selective ranking intervention by score band and job family rather than claiming a global online gain. — [Paper](https://arxiv.org/abs/2612.04106) (51job, Inc. · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-02850"></a>

- **Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval**: The Nemotron retrieval family supplies 8B and 1B embedding and reranking models. Its multimodal extension preserves text embeddings so existing indexes can be reused, while retrieval-aware pruning and distillation reduce serving cost. Reported leaderboard results are dated November 30, 2026; adding reranking improves retrieval and reduces agent token use in the experiments. The reusable ideas are index-compatible modality expansion and compact retrieval models, not an undated ranking claim. — [Paper](https://arxiv.org/abs/2612.02850) (NVIDIA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-02056"></a>

- **Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking**: GloP groups candidates by query during training and combines RankNet preferences with token cross-entropy, then deploys independent pointwise scoring. Across three backbones on BEIR, BRIGHT and TREC-DL it improves ranking while preserving pointwise inference efficiency; as an added objective it improves 11 of 12 aggregate results for already fine-tuned rerankers. It shows how cross-candidate supervision can be separated from deployment-time listwise computation. — [Paper](https://arxiv.org/abs/2612.02056) (Meituan · AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-05551"></a>

- **Bit-Aware Scaling Laws for Memory-Bounded Dense Retrieval**: This study models dense-retrieval scaling under a fixed index-memory budget by jointly accounting for embedding width and numerical precision. Effective capacity and a low-bit distortion floor explain why wider embeddings need not be memory-optimal. Experiments examine budget allocation and transfer across domains and corpus sizes. It informs retrieval-stage capacity planning, rather than establishing a CTR scaling law. — [Paper](https://arxiv.org/abs/2612.05551) (Nanjing University; Nanjing University of Finance & Economics; Baidu Inc. · AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-08068"></a>

- **Theoretical Grounds for Popularity Bias in Two-Tower Models Trained with Cosine-Based Loss**: In two-tower retrieval models trained with cosine-based losses, item frequency often correlates positively with embedding norm, causing magnitude to dominate dot-product retrieval scores over directional similarity. This work proves sufficient conditions—combining InfoNCE loss, asymmetric two-tower encoders, and plain Stochastic Gradient Descent (SGD) on items—under which embedding updates remain orthogonal to current embeddings and monotonically inflate norms. Geometry-first empirical analyses confirm strict frequency-norm coupling whenever all theoretical premises hold. — [Paper](https://arxiv.org/abs/2612.08068) (Affiliation: Wildberries and Russ Moscow, Russia atamanyuk.andrey@rwb.ru · ICDM 2026). Reading priority: Unrated.

<a id="paper-2612-13864"></a>

- **Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec**: Offline tuning of diversity or calibration re-ranking weights on sparse interaction logs assumes accuracy budgets generalize to unseen exposures. Auditing 14 recommenders with Maximal Marginal Relevance (MMR) and calibrated re-ranking on KuaiRec's dense feedback matrix under a 2% NDCG@10 loss budget shows log-selected weights exceed the budget in 38% of held-out checks. Understatement is severest when calibrated re-ranking shifts exposure toward longer videos. — [Paper](https://arxiv.org/abs/2612.13864) (Affiliation: University of Maine at Presque Isle · arXiv 2026). Reading priority: Unrated.

<a id="paper-2609-12842"></a>

- **MIMA: Multi-Interest Recommendation via Multi-Positive Exclusive Assignment**: Multi-interest retrieval often assigns multiple clicked items from one request to the same user interest vector, causing interest collapse. Multi-Interest Recommendation via Multi-positive Exclusive Assignment (MIMA) encodes user history with a causal Transformer decoder, applies Hungarian matching during training for exclusive positive-to-interest assignment, and routes channel scores during inference. MIMA outperforms baselines across four datasets and increases transaction count and amount in online A/B tests. — [Paper](https://arxiv.org/abs/2609.12842) (Affiliation: Alibaba International Digital Commerce Group , Beijing, China; Affiliation:; Affiliation: alin.fal@alibaba-inc.com, maoxingyuan.mxy@alibaba-inc.com, nsc383441@alibaba-inc.com, sichu.zjf@alibaba-inc.com yanwei.xy@alibaba-inc.com, jianan.yjn@alibaba-inc.com, luotao.lt@alibaba-inc.com, yuanhan@alibaba-inc.com · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-18101"></a>

- **CEMA: Cross-Entity Multimodal Alignment for Local-Life Note Retrieval at AMAP**: Local-service retrieval routes typically separate multimodal note matching from geographic and collaborative POI signals. CEMA (Cross-Entity Multimodal Alignment) unifies notes, POIs, and products via six generative adaptation tasks on a vision-language backbone followed by weighted contrastive alignment with geographic and category negatives for millisecond ID-based retrieval. In AMAP production A/B tests, CEMA delivers +2.94% card PV_CTR, +2.25% UV_CTR, and +2.51% clicks per user. — [Paper](https://arxiv.org/abs/2612.18101) (Affiliation: AMAP, Alibaba Group, Beijing, China {chuhuan.zy,tuolei.wsy,yanzhuang.yz,pengjie.wpj}@alibaba-inc.com · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-17676"></a>

- **Fix the Code, Tune the Gain: A Gain--Shape Family for Embedding Quantization**: Existing gain-shape embedding quantizers fix scalar gains using reconstruction or unbiased inner-product criteria without directly optimizing retrieval recall. This paper proves that RaBitQ, projection gain, and stored norm belong to a single anisotropic loss family sharing the identical cosine-optimal discrete code, enabling one-time encoding and post-hoc gain tuning. Across 16 VIBE datasets up to 21M vectors, post-hoc gain tuning beats Lucene's OSQ at 2 bits by 1.6 recall@10 points on average and surpasses RaBitQ at 1 bit by up to 1.9 points. — [Paper](https://arxiv.org/abs/2612.17676) (Affiliation: Elastic · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-17664"></a>

- **Configuring Project-then-Quantize Embedding Compression: An Exact Distortion-Rate Law and Recall Prediction**: Configuring subspace projection, random rotation, and bitwidth for vector search compression typically requires exhaustive database re-encoding sweeps. This paper derives an exact parameter-free distortion-rate law from a single eigendecomposition and builds a training-free recall estimator from candidate score error distributions. Across 16 embedding datasets, it predicts distortion with 0.3% median error and estimates recall within 0.6 percentage points on average, identifying minimal-bit configurations without quantizing the database. — [Paper](https://arxiv.org/abs/2612.17664) (Affiliation: Elastic · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-22932"></a>

- **FiGen: Fine-Grained Generation for Interaction-Enhanced Pre-Ranking in Short-Video Search**: Two-tower pre-ranking models in short-video search lack early cross-side interactions, while discriminative alignment obscures fine-grained semantic diversity across relevant candidates. FiGen formulates cross-tower alignment as conditional generation using bidirectional query-to-video and video-to-query generators paired with target-aware cross-attention for late interaction. Offline benchmarks and online A/B tests on Kuaishou Search confirm significant gains in user satisfaction at daily hundreds-of-millions user scale. — [Paper](https://arxiv.org/abs/2612.22932) (AAAI 2026). Reading priority: Unrated.

<a id="paper-2612-21696"></a>

- **Return of the Graph: Cost-Effective Large-k ANNS for Production Search and Recommendation**: Production search and recommendation retrieval requires large-k approximate nearest neighbor search, where disk-based graph indexes waste I/O bandwidth fetching full-precision candidate vectors. RevANN retains vectors in DRAM while packing adjacency lists of nearby vectors into shared SSD pages. At 90% recall, it delivers 4.8x to 10x higher QPS per dollar than Helmsman and PipeANN while matching in-memory HNSW throughput using 4x to 10x less DRAM. — [Paper](https://arxiv.org/abs/2612.21696) (Affiliation: Sun Yat-sen University; Affiliation: Pengcheng Laboratory · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-26242"></a>

- **Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search**: Ambiguous queries in music search make intent resolution challenging without risking filter bubbles. This work proposes a relevance-gated personalization mechanism for Apple Music search using mean-pooled historical item embeddings without an extra user tower, combining taste similarity and play-count affinity. Deployed globally after US storefront A/B tests, it achieves +0.26% overall conversion and +0.56% conversion on affected sessions. — [Paper](https://arxiv.org/abs/2612.26242) (Affiliation: Apple · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-27573"></a>

- **N-best Verifier for Semantic-ID Generative Retrieval**: Teacher-forced next-token prediction in Semantic-ID (SID) generative retrieval misaligns with multi-positive item ranking under finite beam search and SID collisions. The proposed N-best Verifier (NBV) trains a lightweight 3.23-4.82M parameter post-ranker over a frozen generator's N-best candidate pool using history states, SID embeddings, and sequence scores. On OpenOneRec short-video tasks, NBV boosts Recall@32 by 13.7-14.6% and Pass@32 by 14.2-16.2%, while improving Ads Rec and lifting YaMBDa-5B mean R@100 by up to 9.39%. — [Paper](https://arxiv.org/abs/2612.27573) (Affiliation: Meta · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-31943"></a>

- **Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives**: Training sequential recommenders on million-item catalogs makes full softmax prohibitively slow, while fixed-distribution negative sampling rarely selects informative hard negatives. This paper introduces pool-and-resample training with a rank-band proposal, scoring a large candidate pool without gradient backpropagation and applying importance resampling to approximate full softmax. On OTTO and MegaMarket, it improves Recall@20 over tuned gBCE by 18% and 32%, while beating full softmax by 4% to 5% in under one-quarter of training time. — [Paper](https://arxiv.org/abs/2612.31943) (Affiliation: Amazon , Seattle , WA , USA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-36574"></a>

- **BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking**: Pointwise neural rerankers suffer from cross-query score scale drift under shift-invariant listwise objectives, degrading global score thresholding. BandRank couples ListMLE relative ordering with a smooth two-sided softplus penalty anchored over query-shared grade intervals to enforce cross-query score consistency. On MultiVENT 2.0, BandRank improves nDCG@5 by 7.6 points and Recall@5 by 5.1 points while boosting full-pool candidate filtering transferred balanced accuracy by 6.1 points over pointwise BCE. — [Paper](https://arxiv.org/abs/2612.36574) (ICLR 2027). Reading priority: Unrated.

<a id="paper-2612-45997"></a>

- **After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List**: Items appearing after model training cutoffs often fail to enter recommendation candidate lists even after accumulating interactions. Replaying 575,488 daily requests across six domains reveals that 54.62% of post-cutoff targets with at least 20 interactions miss the top-120 list under two-hop neighbor retrieval. Selectively expanding neighbor ranks 33 to 64 exclusively for post-cutoff items improves user-averaged target coverage by 0.393 to 4.127 percentage points across domains. — [Paper](https://arxiv.org/abs/2612.45997) (Tongji University; Hunan University · arXiv 2026). Reading priority: Unrated.
