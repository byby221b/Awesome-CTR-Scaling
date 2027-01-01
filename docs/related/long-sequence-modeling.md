<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Long Sequence Modeling

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=long-sequence-modeling)

Long-history modeling, memory and compression for user behavior sequences.

38 papers · Updated 2027-01-01

<a id="paper-2504-06780"></a>

- **CHIME**: CHIME compresses complete, heterogeneous user histories instead of first selecting a small behavior subset. Adapted language-model encoders learn persistent and short-lived interests through multi-granularity contrastive objectives, then residual vector quantization produces compact representations. The framework seeks broad history coverage with representations cheap enough for downstream recommendation. — [Paper](https://arxiv.org/abs/2504.06780) (Kuaishou · 2025). Reading priority: Worth reading.

<a id="paper-2505-04421"></a>

- **LONGER**: LONGER combines global tokens for stable long-context attention with token merging and hybrid attention to control sequence cost. Training and serving optimizations include mixed precision, activation recomputation and key-value caching. Its contribution is an end-to-end long-history modeling stack that reduces reliance on a separately trained retrieval stage and its consistency problems. — [Paper](https://arxiv.org/abs/2505.04421) (ByteDance · RecSys 2025). Reading priority: Read first.

<a id="paper-2508-13567"></a>

- **ENCODE**: ENCODE divides long-history modeling into offline interest extraction and online target matching. It clusters the complete history in a lower-dimensional space designed to preserve pairwise relevance, then uses the same relevance metric when matching stored interests to candidates. The shared metric aims to avoid a mismatch between efficient compression and target-specific usefulness. — [Paper](https://arxiv.org/abs/2508.13567) (Alibaba · TKDE 2025). Reading priority: Worth reading.

<a id="paper-2508-17125"></a>

- **VQL**: VQL compresses attention keys through vector quantization while preserving the value information used for aggregation. Multiple small codebooks and context injection capture semantic and temporal structure without making cached states candidate-dependent. This supports low-cost attention over long histories, with the paper analyzing how quantization error behaves as sequence length grows. — [Paper](https://arxiv.org/abs/2508.17125) (Kuaishou · 2025). Reading priority: Worth reading.

<a id="paper-2511-06077"></a>

- **Make It Long, Keep It Fast**: This work uses stacked target-to-history cross-attention to read long user histories without quadratic history self-attention. Request-level batching shares the same user's encoding across candidates, while short-window training is evaluated on longer histories. The model and serving design jointly address attention cost, repeated feature transfer and the expense of training on every long sequence. — [Paper](https://arxiv.org/abs/2511.06077) (ByteDance · WWW (Industry) 2026). Reading priority: Read first.

<a id="paper-2512-07216"></a>

- **MUSE**: MUSE distinguishes the roles of multimodal information in two-stage lifelong-interest modeling. It finds simple similarity search effective for coarse behavior retrieval, while the fine-grained stage needs richer multimodal sequence processing and fusion with item IDs. The framework therefore spends modeling complexity after retrieval, where the selected behaviors are interpreted in relation to the target. — [Paper](https://arxiv.org/abs/2512.07216) (Alibaba · CIKM (Applied) 2026). Reading priority: Read first.

<a id="paper-2601-03479"></a>

- **PerSRec**: PerSRec compresses older interactions into learnable personalized tokens and combines them with recent behavior at prediction time. Existing sequential backbones can consume this shorter representation instead of repeatedly processing the full history. The method explores how retaining a compact long-term memory can reduce compute while preserving the value of historical interests. — [Paper](https://arxiv.org/abs/2601.03479) (Meta · ICDM 2025). Reading priority: Worth reading.

<a id="paper-2601-20234"></a>

- **MALLOC**: MALLOC benchmarks the memory cost hidden by long-sequence caching methods. It organizes and integrates compression strategies into sequential recommenders, comparing recommendation quality, efficiency and complexity. The benchmark makes storage overhead an explicit evaluation axis, since caching every user's historical states can become expensive even when it accelerates each request. — [Paper](https://arxiv.org/abs/2601.20234) (2026). Reading priority: Worth reading.

<a id="paper-2604-20858"></a>

- **MoS (Mixture of Sequence)**: Mixture of Sequence addresses histories in which interests stay stable within sessions but shift sharply between them. Theme-aware routing groups related sessions into coherent subsequences, and different experts combine global, recent and theme-specific information. This aims to reduce distraction from unrelated sessions without discarding the broader behavioral context. — [Paper](https://arxiv.org/abs/2604.20858) (Meta · WWW 2026). Reading priority: Worth reading.

<a id="paper-2605-24051"></a>

- **Memento**: Memento treats retained user engagements as a searchable corpus and each ad request as a query. Retrieval balances relevance with diversity, supporting both historical-embedding features and replay of past training examples. Quantization, temporal chunking and asynchronous serving make selective use of old information more practical than repeatedly processing an ever-longer recent-history window. — [Paper](https://arxiv.org/abs/2605.24051) (Meta · 2026). Reading priority: Worth reading.

<a id="paper-2605-25726"></a>

- **SIREN**: SIREN connects multimodal content with collaborative recommendation signals throughout both retrieval and fine-grained history modeling. Coarse retrieval can use content similarity or semantic identifiers; the second stage uses similarity buckets and identifier prefixes to express target relevance. This provides several interaction granularities instead of leaving multimodal information to a final fusion layer. — [Paper](https://arxiv.org/abs/2605.25726) (Tencent · 2026). Reading priority: Worth reading.

<a id="paper-2605-25583"></a>

- **LENS**: LENS restores candidate-specific control in models that read history through compressed latent queries. A target-conditioned gate selects query activity, and a target-conditioned position bias guides which historical positions are read. The study also finds that sparse-item settings benefit from conditioning on both the item and its sequence context, rather than the item representation alone. — [Paper](https://arxiv.org/abs/2605.25583) (2026). Reading priority: Read first.

<a id="paper-2606-07546"></a>

- **Beyond Item IDs**: This short-video framework tackles both weak item-ID semantics and expensive long-history attention. Coarse semantic identifiers let related and new videos share representation structure, while temporal folding and global queries compress long sequences. The combined design studies whether better content representation and cheaper history processing can scale together in production recommendation. — [Paper](https://arxiv.org/abs/2606.07546) (Google · SIGIR 2026). Reading priority: Worth reading.

<a id="paper-2606-09888"></a>

- **SinkRec**: SinkRec identifies a failure of recurrent linear attention: repeated semantic patterns can occupy the state and bias later predictions. It stores recurring patterns in a separate quantized memory, then conditions state updates and readouts to suppress information already covered there. This leaves the recurrent state more room to represent changing interests while keeping linear-time sequence processing. — [Paper](https://arxiv.org/abs/2606.09888) (2026). Reading priority: Worth reading.

<a id="paper-2606-28533"></a>

- **CMSL**: CMSL addresses the difficulty of representing several interests inside one mixed user history, where unrelated behaviors compete for attention. A learnable Sequence Construction Module separates behavior into coherent thematic sequences, which linear attention then models efficiently; the method has been deployed across ranking and retrieval on four major Meta surfaces. — [Paper](https://arxiv.org/abs/2606.28533) (Meta · SIGIR (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2606-29946"></a>

- **POEM**: POEM models rapidly changing interests using partial-order relations derived from real-time ranking scores, including predicted clicks and watch duration. It combines score-conditioned sequence construction, multi-objective score fusion, and hierarchical sample learning, bringing upstream ranking signals into per-request interest modeling; online deployment on Kuaishou improved average viewing time. — [Paper](https://arxiv.org/abs/2606.29946) (Kuaishou · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2607-14331"></a>

- **Long-History User Transformers**: Long-History User Transformers separates expensive history encoding from latency-sensitive ad ranking. An offline Transformer learns feedback and next-item prediction from cross-surface logs, while a lightweight online model combines cached representations with recent events and request context; production experiments improved ranking and revenue without increasing serving latency. — [Paper](https://arxiv.org/abs/2607.14331) (Yandex · 2026). Reading priority: Read first.

<a id="paper-2602-23671"></a>

- **FuXi-Linear**: FuXi-Linear makes long-history recommendation more efficient with separate linear-complexity channels for temporal patterns and position. A Temporal Retention Channel models periodic timing independently of item semantics, while learnable positional kernels preserve ordering information, addressing two weaknesses of existing linear attention without returning to quadratic sequence computation. — [Paper](https://arxiv.org/abs/2602.23671) (KDD 2026). Reading priority: Worth reading.

<a id="paper-2608-03692"></a>

- **SITA**: SITA bridges target-aware recommendation and reusable history compression by organizing compressed interests into semantic structures. Semantic identifiers learned through parallel quantization let the model aggregate the relevant interests according to the target item's identifier, producing a target-specific user representation while retaining the scalability advantages of compressed histories. — [Paper](https://arxiv.org/abs/2608.03692) (Huawei · 2026). Reading priority: Worth reading.

<a id="paper-2608-07055"></a>

- **TM20K**: TM20K makes full-Transformer modeling of 20,000-step e-commerce histories more practical through token merging. A heavily trained full-token teacher transfers knowledge to a merged-token student in a two-stage framework, preserving richer sequential interactions than target-only attention while limiting the additional serving cost in ByteDance's advertising system. — [Paper](https://arxiv.org/abs/2608.07055) (ByteDance · 2026). Reading priority: Read first.

<a id="paper-2609-31045"></a>

- **KuaFu: Compressing Long User Behavior into Understanding at Billion Scale**: KuaFu avoids repeated user-history encoding by caching compressed item representations reusable across users and tasks. A two-axis projector and four-stage training reduce token count and representation width while supporting incremental history updates. The abstract reports up to 15-fold sequence compression, 0.5 KB cached representations per item, and gains up to 17.7 EM and 1.90 AUC points on MRQA and RecBench. Ten months of Tencent deployment report up to 350% higher per-GPU throughput, 190 GPUs saved and GMV +1.37%. — [Paper](https://arxiv.org/abs/2609.31045) (Tencent · arXiv 2026). Reading priority: Read first.

<a id="paper-2609-32215"></a>

- **DP-Rec: Towards Dynamic Patching for Efficient Long-Sequence Recommendation**: DP-Rec avoids spending equal computation on every historical interaction by dividing the sequence at informative behavioral boundaries. Contrastive-entropy surprise determines variable-length patches, which a lightweight encoder compresses before a larger latent Transformer processes them; the approach improves the accuracy-efficiency balance under constrained computation budgets. — [Paper](https://arxiv.org/abs/2609.32215) (Capital One (AI Foundations) · RecSys 2026). Reading priority: Worth reading.

<a id="paper-2609-30576"></a>

- **T-RoPE: Time-Aware Rotary Position Embedding for Sequential Recommendation**: T-RoPE extends rotary position encoding to represent elapsed time and calendar phase rather than only event order. Learnable multiscale temporal frequencies, shifted query alignment, and non-stationary keys let attention distinguish seasonal contexts, while the added encoding cost remains linear in sequence length; experiments include public benchmarks and an online Shop-app test. — [Paper](https://arxiv.org/abs/2609.30576) (Shopify / MIT / Liquid AI · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-12375"></a>

- **ChronicleRec: Pre-training Temporally Anchored Tokens for Lifelong User Modeling**: ChronicleRec compresses long user histories into target-independent tokens that preserve chronological anchors and can be cached across candidates. Recency-aware merging, causally interleaved query tokens and multi-horizon reconstruction pretraining organize complementary long-range interests. KuaiRand and Tencent AdLive experiments plus a reported seven-day online test support the design; affiliation and formal venue remain unverified in the rendered source. — [Paper](https://arxiv.org/abs/2609.12375) (arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-12556"></a>

- **Preference-Drift-Aware Subsequence Learning and Hierarchical Context Fusion for Long-Sequence Generative Recommendation**: This generative recommender learns soft subsequence boundaries from preference drift, aggregates each subsequence with weighted linear attention, then fuses recent-item and global contexts. It reduces long-history attention cost while accounting for changes in user intent. Public-data experiments report accuracy and efficiency gains; the benefit depends on the subsequence count and recent-window size remaining small relative to history length. — [Paper](https://arxiv.org/abs/2609.12556) (Northeastern University; Tencent · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-07505"></a>

- **MARS: Multi-resolution Adaptive Routing for Sequential Recommendation**: MARS organizes long histories into recurrent memory tracks with different retention times, then sparsely selects tracks to build reusable user memories. Three public-dataset experiments find gains that grow with history length and support both temporal diversity and selective routing. At 1,000 candidates per user, warm-cache serving latency is about 1.02 times its interface-matched baseline; this is not a latency guarantee for arbitrary candidate counts. — [Paper](https://arxiv.org/abs/2610.07505) (Duke University; Meta; Independent · NeurIPS 2026). Reading priority: Read first.

<a id="paper-2610-11501"></a>

- **Beyond Sequences: Distilling Structured Decision Memory for LLM Recommendation**: MARI builds a Decision Memory Bank of structured user goals, constraints, and trade-offs distilled offline from heterogeneous behaviors and user-generated content. Retrieved memories then augment LLM recommendation without repeatedly processing full raw histories. The paper reports improvements in offline next-item prediction and its newly introduced Difficult Choice Prediction task, with interpretable memory records and low reported latency overhead. This is direct recommendation research, but its purchase-target Hit@1 evidence should not be described as online CTR improvement. — [Paper](https://arxiv.org/abs/2610.11501) (Alibaba Group, Hangzhou, China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-06050"></a>

- **MATE: Adaptive Long- and Short-Term User Memory for LLM-Based Recommendation**: MATE uses temporal evidence to update separate long- and short-term user memories, then reads them according to recent context while keeping shared model parameters fixed during adaptation. Experiments on filtered MovieLens-10M, Luxury Beauty, and KuaiRec user cohorts support the memory design. However, freezing further online writes matches its aggregate accuracy, so incremental test-time adaptation is not established; user-state storage and update computation also increase. — [Paper](https://arxiv.org/abs/2610.06050) (Yonsei University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2602-21009"></a>

- **HiSAC: Hierarchical Sparse Activation Compression for Ultra-long Sequence Modeling in Recommenders**: HiSAC compresses ultra-long behavior histories with a hierarchical semantic codebook. Sparse hierarchical voting selects personalized interest agents, and soft-routing attention aggregates behaviors by semantic similarity to reduce quantization error and retain long-tail preferences. Taobao homepage A/B tests report a 1.65% CTR lift. The work offers a structured compression path for long-sequence ranking; deployment efficiency also depends on request reuse and caching, rather than the compression mechanism alone. — [Paper](https://arxiv.org/abs/2602.21009) · [DOI](https://doi.org/10.1145/3799682.3840124) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (Alibaba; Renmin University of China · CIKM (Applied) 2026). Reading priority: Unrated.

<a id="paper-2610-30128"></a>

- **Think Harder Where It Matters: Item-Level Adaptive Recursion for Sequential Recommendation**: LoopRec allocates different amounts of recurrent computation to individual history items. A shared block and binary exit gate learn item-level depth without auxiliary depth labels. Across four sequential recommendation backbones on public benchmarks, adaptive recursion improves the quality-efficiency trade-off; analyses associate deeper computation with rare and recent items. The evidence does not establish industrial serving gains. — [Paper](https://arxiv.org/abs/2610.30128) (Renmin University of China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36239"></a>

- **BehaveRec: When Does Long-Term Behavioral History Help Sequential Recommendation? A Study with Session, History, and Community Signals**: BehaveRec gates together a causal session transformer, a 90-day history encoder and a behavioral-similarity user graph. On an industrial dataset with 137 million sequences from 12.6 million users, it reports a 3.2% R@5 gain over SASRec, with benefits increasing as histories become richer. Its roughly 20-interaction deployment rule concerns category-level intent prediction; item-level findings are mixed and history-sparse settings may favor session-only models. — [Paper](https://arxiv.org/abs/2610.36239) (Walmart Global Tech · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-34192"></a>

- **MIDA: Multi-Interest Decoding with Adaptive Aggregation for Session-based Recommendation**: Uses raw-embedding interest clustering and cluster-size-conditioned aggregation to improve session recommendation with longer histories. The encoder-agnostic decoder separates semantic grouping from contextual aggregation; reported gains are on benchmark datasets, not industrial online traffic. — [Paper](https://arxiv.org/abs/2610.34192) (University of Technology Sydney; City University of Macau; Education University of Hong Kong · TKDE 2026). Reading priority: Unrated.

<a id="paper-2611-03068"></a>

- **PACERec: Progressive Adaptation of LLM Item Embeddings with Collaborative Evidence for Recommendation**: PACERec uses frequency-weighted flow matching to adapt static LLM item embeddings toward collaborative behavioral targets. A shared velocity field transfers preceding-interaction patterns from frequent to long-tail items, with improvements reported across three datasets and three sequential backbones. — [Paper](https://arxiv.org/abs/2611.03068) (Northeastern University; Ant Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-06521"></a>

- **Deliberate Latent Reasoning for Sequential Recommendation**: DESRec adapts latent reasoning to different user histories in sequential recommendation. During training it selects each sequence's most informative reasoning step and self-distills that state into the final step used for ranking. Progressive preference extraction also segments histories into a variable number of periods and summarizes them into latent milestones. Experiments span six public datasets, four backbone recommenders and eight baselines; the paper reports improved recommendation performance rather than an industrial scaling-law result. — [Paper](https://arxiv.org/abs/2611.06521) (Renmin University of China; Beijing Normal University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-11675"></a>

- **Query- and Candidate-Aware Long User Sequence Modeling for Sponsored Product Ranking in Search**: This sponsored-product ranking framework supplements recent actions with long-term history retrieved through two channels: nearest neighbors of the current query and of the candidate product. Dedicated query/candidate tokens and candidate-aware early fusion condition the selected behavior sequence. Offline ablations improve ranking metrics over the production baseline, and an online A/B test increases CTR, attributed conversion rate and orders per impression. It offers a practical way to select relevant portions of long histories before applying a more expressive ranking model. — [Paper](https://arxiv.org/abs/2611.11675) (Wayfair LLC · RecSys (Workshop) 2026). Reading priority: Unrated.

<a id="paper-2609-37311"></a>

- **ReMem: Rethinking Perception and Memory in Long-Context Recommendation Agents**: ReMem combines screenshot/OCR-based item perception with a bounded textual memory that updates sequentially over chunks of long recommendation histories. With fixed chunk and memory budgets, update calls grow linearly with history length. A multi-memory group-relative policy optimization variant trains the updater using recommendation-specific and end-task rewards. On three Amazon-derived datasets under a controlled post-retrieval protocol, the authors report an average relative 7.58% gain over the strongest reported baseline across search, ranking and judging. It offers a bounded-memory history-processing idea, with results limited to that experimental protocol. — [Paper](https://arxiv.org/abs/2609.37311) (The Hong Kong Polytechnic University; Nanyang Technological University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-40045"></a>

- **Explainability-Guided History Distillation for Efficient Sequential Recommendation**: This retraining-free method scores historical interactions with post-hoc attribution and retains the most predictive positions offline, allowing the unchanged recommender to serve shorter histories. Across four dataset configurations and four backbone paradigms, Integrated Gradient-based selection outperformed recency truncation by an average of 11.5% while reducing inference GFLOPs. It suggests compressing ranking inputs using model-specific contribution estimates; the evidence does not include a production online test. — [Paper](https://arxiv.org/abs/2611.40045) (Capital One, AI Foundations · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-48366"></a>

- **CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation**: Reading thousands of user historical interactions incurs high latency, while catalog-bound item IDs fail to transfer across catalog updates. Content-Anchored Selective Memory Retrieval (CMR) enforces a fixed readout memory budget B and anchors selective retrieval on offline-rebuilt, frozen content keys to prevent learned identifier key degeneration. Evaluated on Amazon Books and Yelp18, CMR outperforms sequential recommendation baselines while keeping catalog transitions restricted to offline key rebuilding. — [Paper](https://arxiv.org/abs/2612.48366) (Affiliation: Zhejiang University of Technology , Hangzhou , China; Affiliation: Zhejiang University of Technology , Zhejiang Key Laboratory of Visual Information Intelligent Processing , Hangzhou , China · arXiv 2026). Reading priority: Unrated.
