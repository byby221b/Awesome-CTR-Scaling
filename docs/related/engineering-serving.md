<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Engineering & Serving

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=engineering-serving)

Systems, serving infrastructure and hardware-aware optimization.

64 papers · Updated 2026-12-30

<a id="paper-2510-18239"></a>

- **LIME**: LIME targets the cost of scoring many candidates against long user histories. Low-rank link embeddings separate user-side and candidate-side interactions so attention can be precomputed, while LIME-XOR makes history processing linear in sequence length; together they make larger candidate sets and longer histories more practical without giving up most of a Transformer’s recommendation quality. — [Paper](https://arxiv.org/abs/2510.18239) (NeurIPS 2026). Reading priority: Read first.

<a id="paper-2605-27450"></a>

- **Context Features Are Cheap**: This work removes repeated user-and-context computation when a ranker scores many candidates for the same request. Exact block decompositions reuse context-only terms in common interaction operators without changing predictions, while a separate rDCN architecture preserves this separation across layers; the distinction matters because exact reuse in ordinary cross networks and self-attention is limited to their first layer. — [Paper](https://arxiv.org/abs/2605.27450) (2026). Reading priority: Read first.

<a id="paper-2603-11486"></a>

- **Quantized Inference for OneRec-V2**: The paper investigates why low-precision inference is more workable for OneRec-V2 than for traditional recommenders. Its more controlled weight and activation distributions, together with a compute-intensive workload, motivate an FP8 post-training quantization pipeline co-optimized with serving infrastructure; deployment evaluations report better latency and throughput without degradation in the measured core online metrics. — [Paper](https://arxiv.org/abs/2603.11486) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2604-12110"></a>

- **SOLARIS**: SOLARIS makes expensive recommendation foundation-model representations usable within real-time serving budgets. It predicts user–item pairs likely to occur in future requests and asynchronously computes their interaction embeddings ahead of time, moving heavy inference away from the critical path; production results show that this speculative preparation can improve advertising outcomes at large scale. — [Paper](https://arxiv.org/abs/2604.12110) (Meta · SIGIR 2026). Reading priority: Worth reading.

<a id="paper-2604-24073"></a>

- **FreeScale**: FreeScale addresses wasted GPU time in distributed sequence-recommendation training, where uneven examples create stragglers and embedding communication stalls computation. It balances input workloads, prioritizes and overlaps embedding communication, and uses communication techniques that avoid competing for GPU streaming multiprocessors, reducing idle bubbles in large production-scale training jobs. — [Paper](https://arxiv.org/abs/2604.24073) (Meta · MLSys 2026). Reading priority: Read first.

<a id="paper-2604-24806"></a>

- **Versioned Late Materialization**: This system avoids storing a full user-history sequence in every training example, a redundancy that becomes costly for ultra-long histories and shared datasets. It stores histories once and reconstructs each example through versioned pointers at training time, combining leakage-prevention protocols with prefetching and locality optimizations to preserve consistency without turning data loading into the bottleneck. — [Paper](https://arxiv.org/abs/2604.24806) (Meta · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2605-00324"></a>

- **Intelligent Elastic Feature Fading**: Intelligent Elastic Feature Fading reduces the operational cost of retiring expensive ranking features. Instead of waiting for a dedicated retraining rollout, it gradually changes serving-time feature coverage while routine training adapts the model, with monitoring, rollback and safety controls; production evaluations find this gradual transition less disruptive than removing features abruptly. — [Paper](https://arxiv.org/abs/2605.00324) (2026). Reading priority: Worth reading.

<a id="paper-2605-13433"></a>

- **TurboGR**: TurboGR adapts generative-recommendation training to Ascend NPUs, whose dense-compute design struggles with irregular sequence and sparse operations. It combines jagged-operator acceleration and load balancing with communication overlap and cheaper negative sampling, improving device utilization and scaling efficiency while expanding the useful negative-sample space without extra embedding lookups. — [Paper](https://arxiv.org/abs/2605.13433) (2026). Reading priority: Worth reading.

<a id="paper-2601-01712"></a>

- **RelayGR**: RelayGR moves candidate-independent user-history computation earlier in a multi-stage recommendation pipeline. It selectively precomputes prefixes, keeps their key–value caches in accelerator memory and routes later ranking requests to the same instance, using admission control and local-memory reuse to support longer histories while respecting tail-latency and memory budgets. — [Paper](https://arxiv.org/abs/2601.01712) (Huawei · 2026). Reading priority: Read first.

<a id="paper-2606-21101"></a>

- **DPIFrame**: DPIFrame accelerates click-through-rate model inference by exposing parallelism both within modules and between modules. A workload-aware multi-table embedding lookup and breadth-first GPU stream scheduler reduce serialized work, showing that adapting execution to the model’s parallel structure can substantially cut inference latency relative to conventional frameworks. — [Paper](https://arxiv.org/abs/2606.21101) (2026). Reading priority: Worth reading.

<a id="paper-2607-10044"></a>

- **FlashTrie**: FlashTrie removes the CPU bottleneck in trie-constrained beam search for generative retrieval. A compressed, integer-oriented trie stays in GPU memory while cooperative kernels expand, validate and prune beams on-device, allowing wider searches over very large valid-identifier catalogs without the latency of repeated CPU traversal and host coordination. — [Paper](https://arxiv.org/abs/2607.10044) (Microsoft · EMNLP (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2602-22647"></a>

- **STATIC**: STATIC makes strict output constraints affordable for accelerator-based generative retrieval. It converts a trie of allowed item identifiers into a compressed sparse-row transition matrix, replacing irregular tree traversal with vectorized sparse operations; this supports business-rule filtering with little decoding overhead and also improves cold-start retrieval in the reported benchmark evaluations. — [Paper](https://arxiv.org/abs/2602.22647) (Google / YouTube · KDD (ADS) 2026). Reading priority: Worth reading.

<a id="paper-2607-27744"></a>

- **ROCS**: ROCS avoids repeatedly processing shared request features for every candidate by delaying request–candidate interaction and keeping candidate-dependent representations separate. It introduces masking and cross-attention designs for different recommendation backbones, plus a GPU broadcast optimization, turning request-level reuse into better serving efficiency while maintaining or improving prediction quality. — [Paper](https://arxiv.org/abs/2607.27744) (Meta · 2026). Reading priority: Read first.

<a id="paper-2608-00938"></a>

- **GRACE**: GRACE tackles both ad eligibility and wide-beam decoding cost in real-time generative retrieval. It filters semantic-ID prefixes using targeting-derived bitmasks and Bloom filters, then optimizes attention, key–value caches and beam search for short output sequences with many beams, improving the fraction of eligible generated ads while bringing decoder cost within serving budgets. — [Paper](https://arxiv.org/abs/2608.00938) (Meta · 2026). Reading priority: Worth reading.

<a id="paper-2508-04711"></a>

- **Context Parallelism for HSTU**: This work extends context parallelism to HSTU recommendation models with variable-length, jagged user histories. By distributing sequence-dimension computation and activation storage across GPUs, it addresses the memory pressure of longer histories while handling the irregular inputs that make language-model implementations unsuitable without adaptation. — [Paper](https://arxiv.org/abs/2508.04711) (Meta · RecSys (Industry) 2025). Reading priority: Worth reading.

<a id="paper-2605-04450"></a>

- **RACER**: RACER jointly manages the GPU memory used by embedding caches and key–value caches, whose competing needs change with the workload. An adaptive controller adjusts their allocation while a cache-aware scheduler routes requests using both kinds of locality and node load, reducing tail latency without the critical-path refill penalties of naive reallocation. — [Paper](https://arxiv.org/abs/2605.04450) (HKBU / Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2609-30656"></a>

- **Component Benchmark: Hierarchical Model Profiling for Large-scale Recommendation Systems**: Component Benchmark fills the gap between whole-model throughput measurements and low-level operator traces for heterogeneous recommendation models. It independently benchmarks submodules and presents their performance in an interactive hierarchy, helping practitioners locate costs at the architectural level where they actually make modeling and optimization decisions. — [Paper](https://arxiv.org/abs/2609.30656) (Meta · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-02057"></a>

- **Optimizing Effective Training Time for Large-Scale Recommendation Systems**: Withdrawn by the authors on 29 October 2026 because data relating to the Effective Training Time experiments were incomplete and incorrect. The retained abstract describes the earlier study; its reported gains should not be treated as validated evidence. No PDF is available for the withdrawn version. — [Paper](https://arxiv.org/abs/2610.02057) (Meta Platforms, Inc. · arXiv 2026). Reading priority: Read first.

<a id="paper-2609-39350"></a>

- **HAPMoE: Heterogeneity-Aware Automatic Parallelism Planning for Mixture-of-Experts Models Training**: HAPMoE addresses automatic parallelization when mixture-of-experts models and heterogeneous accelerator clusters occur together, using a lightweight MoE-aware cost model and a six-dimensional parallelism search that emits Megatron-LM-deployable plans. The abstract reports end-to-end training throughput up to 3.2× that of baselines across heterogeneous clusters, with up to 78% additional gains from non-uniform pipeline partitioning. Its pruning-enhanced dynamic-programming search completes within one minute in the reported experiments. — [Paper](https://arxiv.org/abs/2609.39350) (Peking University / Infinigence AI / Tsinghua University · Findings of EMNLP 2026). Reading priority: Worth reading.

<a id="paper-2609-36070"></a>

- **Mixture-of-Kittens: MoE Megakernel for NVL72s**: Mixture-of-Kittens fuses MoE dispatch, expert computation and combine into a deterministic training megakernel tailored to NVL72 scale-up fabrics. Communication direction, overlap granularity and device-side execution yield up to 2.37x layer throughput and 1.41x end-to-end training throughput in a production run on 512 GPUs. — [Paper](https://arxiv.org/abs/2609.36070) (Department of Computer Science, Stanford University; Cursor Research · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-00671"></a>

- **MegaFlux: Skew-Resilient MoE Megakernels via Pipelined Expert Replication**: MegaFlux dynamically replicates hot MoE experts and pipelines replica-weight transfers and gradient reductions inside persistent kernels without changing router outputs. Across 147 configurations per direction on eight B200 GPUs, forward/backward geometric-mean speedups over fixed placement are 1.45x/1.28x; DeepSeek-V4-Pro prefill achieves 1.13–1.26x median end-to-end speedups. — [Paper](https://arxiv.org/abs/2610.00671) (Princeton University; NVIDIA · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2609-25433"></a>

- **Lightweight Ranking Heads: Accelerating Multi-Task Experimentation in Production Recommender Systems**: Light Heads adds shallow, stop-gradient task heads to continuously trained ranking models, resets them between training runs, and shares a central configuration across model fleets. The YouTube deployment reduces multi-task experimentation from weeks to days by avoiding backbone cold starts and speeding downstream co-training. The approach targets continuous-learning production systems. — [Paper](https://arxiv.org/abs/2609.25433) (Google LLC (YouTube) · OARS @ RecSys 2026). Reading priority: Read first.

<a id="paper-2610-00321"></a>

- **CAST: Cost-Aware Speculative Trees from One-Pass Block Drafters**: CAST reuses alternatives already scored by a one-pass block drafter, packs them into a speculative tree, and verifies them in one target pass without changing the target model, drafter weights, or decoding rule. It chooses tree width by balancing expected gains against measured verification cost, and the authors prove that greedy and sampled decoding preserve the target output distribution. Across five domains, three GPU generations, and two model families, its predicted width outperforms the standard chain in all eight settings by up to 43%, with the best width strongly dependent on the deployment. — [Paper](https://arxiv.org/abs/2610.00321) · [Code](https://github.com/js-lee-AI/CAST) (Korea University / Yonsei University Mirae Campus · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-00499"></a>

- **Denoising Surface: Modeling and Predicting Inference Cost for Diffusion LLM Serving**: Denoising Workload Surface (DWS) represents diffusion-LLM inference as a two-dimensional block-by-denoising-step probability surface, preserving workload information discarded by output length or total step count. A coarse-to-fine-trained, prompt-only predictor runs on a single CPU core and separates request behavior from deployment-specific costs, allowing transfer across hardware without retraining. The authors report cost-prediction error up to 2.50 times lower than scalar-based predictors and an end-to-end online-chatbot latency reduction by a factor of up to 1.92 with DWS-guided shortest-job-first scheduling. — [Paper](https://arxiv.org/abs/2610.00499) (Wuhan University / Shanghai Jiao Tong University / The Hong Kong University of Science and Technology / Damen Database Co., Ltd. / Central China Normal University · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-05559"></a>

- **Cut Binary Cross Entropy: Efficient Large-Vocabulary Loss and Gradient Kernels for Sequential Recommendation**: CutBCE computes exact full-vocabulary binary cross-entropy for multi-label sequential recommendation without keeping the complete logits or their gradients in accelerator memory. Its JAX/Pallas implementation combines tiled computation, custom gradients, distributed-memory optimizations and count-based training metrics. On an 8-chip TPU SASRec workload with 876k items, it reports 65.7% less peak memory and 225.9% higher training speed with comparable accuracy. — [Paper](https://arxiv.org/abs/2610.05559) (Google Cloud · arXiv 2026). Reading priority: Read first.

<a id="paper-2607-20873"></a>

- **LO-FAR: A Cost-Aware Local Filter for Sparse Feature Ranking in Industrial Ad Recommendation**: LO-FAR cheaply filters sparse ID-list features before expensive ranker retraining. Per-feature local estimates run on CPUs and preserve competitive CTR/CVR quality after subset retraining, while reducing sparse storage. Evaluation is limited to short ID-list features on one private dataset; marginal scoring can miss interaction-only signals. — [Paper](https://arxiv.org/abs/2607.20873) (Meta Platforms, Inc. · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2610-09424"></a>

- **Democratizing MoE inference on commodity GPUs with CoMoE**: CoMoE reduces expert-parallel communication on PCIe-connected consumer GPUs by using the host for token multicast and fine-grained aggregation. RTX 5090 experiments show higher MoE inference throughput while reducing dependence on expensive peer-to-peer interconnects. — [Paper](https://arxiv.org/abs/2610.09424) (Tsinghua University; Nanjing University; Alibaba Cloud Computing · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-09372"></a>

- **Expert Coupling in MoE Pretraining: Reducing All-to-All Overhead with Correlated Placement and Token Shuffling**: The work exploits correlated expert selections to colocate experts and shuffle token ownership toward future experts. A deduplicating dispatcher reduces all-to-all traffic without changing model routing or weights, improving MoE training step time on AMD GPU clusters. — [Paper](https://arxiv.org/abs/2610.09372) (Zyphra · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-07333"></a>

- **Memory-Efficient Expert Routing for Distributed MoE Training**: RelayMoE replaces top-k-expanded all-to-all dispatch buffers with ring execution that circulates experts or tokens and overlaps transfer with compute. Hop-wise backward recomputation lowers peak memory, enabling larger batches or longer sequences and faster full-model training. — [Paper](https://arxiv.org/abs/2610.07333) (William & Mary; Barcelona Supercomputing Center · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-05744"></a>

- **CIPHER-MoE: Balancing Efficiency and Routing Fidelity in Trillion-Scale MoE Training**: CIPHER-MoE uses affinity-aware expert-to-token filtering and explicit capacity control to reduce overloaded experts while preserving token-side top-k selection. Large-model experiments report reduced hot-expert workload and faster training with comparable task quality. — [Paper](https://arxiv.org/abs/2610.05744) (Tongji University; Cornell University; Harbin Institute of Technology, Shenzhen; AI Training Platform Team, Shenzhen Loop Area Institute · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-03415"></a>

- **RailWave: Adaptive Spatial and Temporal Scheduling for Expert-Parallel Communication**: RailWave shapes expert-parallel traffic in space and time using rail balancing, reusable permutation schedules and a calibrated path selector. Training-derived communication replays show lower dispatch/combine latency on H800 and H20 clusters. — [Paper](https://arxiv.org/abs/2610.03415) (Sun Yat-sen University; Southeast University; Monash University; National University of Singapore; Shenzhen University of Advanced Technology; Renmin University of China · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-03203"></a>

- **AFORE: Attention-FFN Disaggregation with Overlapped Reconfiguration of Experts**: AFORE reconfigures experts in attention–FFN-disaggregated serving using upcoming microbatch demand. Its scheduler overlaps expert migration with in-flight work and uses GPU-to-GPU transfers, improving output throughput and tail token latency on dynamic workloads. — [Paper](https://arxiv.org/abs/2610.03203) (The Hong Kong University of Science and Technology; University of Cambridge; Wuhan University · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-07516"></a>

- **NCCL M2N: A Layout- and Topology-Aware Collective for Distributed Tensor Resharding**: NCCL M2N derives tensor-resharding transfers from source/destination layouts and routes one copy across NVLink domains before local replication. It reduces redundant traffic and improves both isolated MoE-layer transfers and weight synchronization in a separate large RL training experiment. — [Paper](https://arxiv.org/abs/2610.07516) (NVIDIA Corporation · arXiv 2026). Reading priority: Read as needed.

<a id="paper-2610-05619"></a>

- **SCOUT: Supply-Aware Cold-Start Proactive Query Suggestion for Travel Search**: SCOUT trains proactive travel-query suggestions against supply-side feedback from a production reranker, using GRPO to internalize inventory compatibility instead of paying for best-of-N search at serving time. Offline, destination-disjoint Qwen3-8B experiments compare inventory match and diversity. The engineering lesson is to move expensive selection into training; online CTR and booking improvements are not established, and the reward measures fulfillability rather than user appeal. — [Paper](https://arxiv.org/abs/2610.05619) (Airbnb, Inc. · GRAIL @ CIKM (non-archival workshop) 2026). Reading priority: Unrated.

<a id="paper-2610-13806"></a>

- **FORTE: A Production Framework for Feature Evaluation and Deprecation in Industrial Recommender Systems**: FORTE screens feature-removal candidates with repeated perturbation measurements, grouped ablations, retraining, online guardrails, and downstream lineage tracing. In two Pinterest recommender systems, the largest search-model removal set failed online guardrails, while removing eight features from a separate ranking model reduced trainable parameters by 29.9% and raised serving throughput by 19.8–25.5%. It offers a production process for reclaiming ranking-system capacity, not a guarantee that low individual importance makes a feature safe to remove. — [Paper](https://arxiv.org/abs/2610.13806) (Pinterest · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-12815"></a>

- **Deploying RDMA for Distributed Inference and Training At Scale**: ByteExpress is a software communication layer for RDMA in ByteDance parameter-server-based inference and training. It combines buffer management, zero-copy transfers, connection multiplexing, flow control, and recovery above the transport layer. Production inference reports 35.7% lower mean and 43.7% lower P99 parameter-fetch latency, plus 10.69% lower total CPU use versus kernel TCP. It directly informs recommendation parameter-serving infrastructure; these are communication and system metrics, not ranking-quality gains. — [Paper](https://arxiv.org/abs/2610.12815) (Fudan University; ByteDance Inc.; University of Michigan · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-14394"></a>

- **Understanding and Mitigating Training Instability in Large-Scale Recommender Systems: A Cascade Perspective**: This study analyzes training divergence in an industrial short-video recommender as a coupled gradient–weight–loss cascade and groups interventions into gradient control, weight/activation stabilization, and loss shaping. Industrial experiments support combining these controls to stabilize continuously updated models under distribution shifts. The measurements do not establish the exact temporal cascade for every divergence event; the work offers a practical diagnostic framework for scaling rankers rather than a universal causal law. — [Paper](https://arxiv.org/abs/2610.14394) (Google · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-17901"></a>

- **FlashMask-3: Efficient and Expressive Mask-Aware Distributed Attention**: FlashMask-3 combines a Hopper-optimized structured-mask attention kernel with zero-communication mask localization, load balancing and communication pruning for context parallelism. In 118B-A14B MoE training at 128K context on 128 H100 GPUs, throughput improves 7.3–11.0% over Dual Chunk all-gather. The separate kernel and distributed-attention gains are not end-to-end gains. Long-sequence ranking may benefit from these systems ideas, subject to mask and hardware compatibility; CTR transfer is untested. — [Paper](https://arxiv.org/abs/2610.17901) (Baidu Inc. · NeurIPS 2026). Reading priority: Unrated.

<a id="paper-2610-14798"></a>

- **Accelerating MoE Training through Expert Placement and Replica Coordination**: PlaceMoE jointly plans expert replicas, physical placement, and source-aware token-to-copy dispatch, distinguishing deduplicated communication from token–expert compute load. It also overlaps replica-gradient synchronization with attention backpropagation. GPU/NPU-cluster tests show faster steady-state training than the evaluated systems on Qwen3-VL and a six-MoE-layer DeepSeek-V3 configuration. Initial profiling, calibration, and planning are excluded from headline step timings, and extra replicas consume memory. CTR engineering inference: co-optimize placement and dispatch for distributed expert rankers using topology-calibrated costs, then include planning amortization and replica memory in end-to-end comparisons. These are language/multimodal-model systems experiments, not CTR experiments. — [Paper](https://arxiv.org/abs/2610.14798) (Harbin Institute of Technology, Shenzhen; Hong Kong University of Science and Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-21676"></a>

- **ConStore: Search-Overlapped Prefetch and Co-Retrieval-Aware Content Storage for Disk-Based ANNS**: At large retrieval depth, loading the content behind vector-search results can cost as much as the search itself. ConStore overlaps bounded speculative content prefetch with disk-based ANNS, groups frequently co-retrieved documents, adapts the layout to workload changes, and batches page-aware reads. Across three multi-hop QA workloads with K from 10 to 1600, it reduces end-to-end retrieval latency by up to 48% on DiskANN and 25% on SPANN versus the best per-document-read baseline. Separate 100M- and billion-vector experiments test prefetch scalability. These are retrieval-system results, not measured CTR improvements. — [Paper](https://arxiv.org/abs/2610.21676) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-24481"></a>

- **DuoLM: Fast and Effective Personalized Recommendation with Language Models**: DuoLM separates an encoder that produces reusable compact item representations from a personalized LLM ranker, training both with recommendation supervision and teacher distillation. Virtual token IDs, shared history computation and CUDA Graph replay reduce serving overhead. Benchmarks retain quality comparable to the expert teacher; on one H100 the system scores about 26,400 candidates per second, roughly 60x the teacher throughput with vLLM and automatic prefix caching. The throughput comparison is specific to that hardware and serving setup. — [Paper](https://arxiv.org/abs/2610.24481) (University of California, Irvine; Google DeepMind; Oracle · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-23064"></a>

- **BaGuaLu-2: Taming Dynamic Memory Fluctuation for Efficient MoE Model Training over 10,000 GPUs**: BaGuaLu-2 addresses activation-memory fluctuations caused by MoE expert-load imbalance through per-batch dynamic provisioning and system optimizations. It trains a 1.04-trillion-parameter model on 12,288 GPUs at over 2 EFlops and 35% model FLOPs utilization. Reported average throughput is 1.14x Megatron-Kuai and 1.13x AdaPipe. The system offers a memory-management reference for large sparse-model training, with no recommendation-specific evaluation. — [Paper](https://arxiv.org/abs/2610.23064) · [Official venue](https://sc26.conference-program.com/presentation/?id=pap287&sess=sess211) (Tsinghua University; Qingcheng.AI; University of Science and Technology Beijing · SC 2026). Reading priority: Unrated.

<a id="paper-2610-28096"></a>

- **KPage: Cross-Block Page Compaction for Hardware-Efficient Sparse Attention**: KPage addresses wasted GPU tile capacity in partially occupied sparse-attention blocks. It packs 16-row KV pages across block boundaries during loading and selects query tile shapes, preserving the original sparse graph without materializing compacted tensors in high-bandwidth memory. Across eight layouts it reports 1.13–4.25 times forward and 1.02–2.71 times forward-plus-backward speedup over the strongest exact sparse baselines. These are attention-kernel results, not recommendation-system gains. — [Paper](https://arxiv.org/abs/2610.28096) (KlingAI Research; NVIDIA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-32057"></a>

- **HyScale: Scaling Long-Context Training for Learned Sparse Attention**: HyScale targets the selection bottleneck in learned sparse-attention training. FlashTopK computes exact top-k indices without materializing the score table, and selection replay reuses forward selections during recomputation. With other system optimizations, it speeds up million-token GLM-5.1 training by 2.07 times over Megatron-LM on 512 H20 GPUs; additional results measure individual attention layers on 32 H800 GPUs. The selection and recomputation design is relevant to long-sequence training engineering, with no CTR benchmark claimed. — [Paper](https://arxiv.org/abs/2610.32057) (University of Edinburgh; Tencent Hunyuan · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36339"></a>

- **INC-MoE: Overlapping In-Network Collectives and Expert Computation for Expert-Parallel Mixture-of-Experts Inference**: INC-MoE offloads expert-parallel dispatch and combine to switch-side multicast and reduction, overlapping these collectives with expert computation through a banded persistent-kernel pipeline. It integrates as a vLLM MoE-layer replacement. In an emulated four-node deployment using a dedicated accelerator as the network switch, OLMoE prefill reduces time to first token by up to 33% and raises throughput by up to 50% while matching outputs. — [Paper](https://arxiv.org/abs/2610.36339) (Huawei · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-35989"></a>

- **Layerwise Repacking: Variable-Length Hybrid-Attention Training without an Extra Redistribution Pass**: Layerwise Repacking adapts sequence-parallel groups to variable-length hybrid-attention training: wide groups serve full-attention layers, while node-local child groups serve sparse layers. Sample repacking shares existing Ulysses all-to-all exchanges, avoiding an extra redistribution pass. On the 22 relevant steps among the first 200 steps of a 1F3S model, repacking plus a parent-group solver reduces mean end-to-end time by 7.61% and increases MFU by 4.83 percentage points. — [Paper](https://arxiv.org/abs/2610.35989) (KlingAI Research · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36408"></a>

- **Cross-Day Compatibility of Daily Item Embeddings: An Empirical Study of Alignment, Scale Management, and CTR Adaptation**: This empirical study examines daily item-embedding drift in multi-day CTR training through 48 configurations, including 32 common-protocol CTR evaluations. Alignment, warm-start scale control and downstream encoders play complementary roles. Daily global rescaling achieves the highest observed GAUC gain of 4.0% relative to the corresponding Word2Vec baseline. Raw metric values and exact dataset sizes are withheld, and better retrieval or geometric compatibility does not necessarily imply better CTR. — [Paper](https://arxiv.org/abs/2610.36408) (LY Corporation · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36383"></a>

- **From Generation to Scoring: Scaling LLM-Based Semantic Labeling at LinkedIn**: LinkedIn replaces packed YES/NO label generation with single-candidate semantic scores from a prefill-only pass, and masks attention between candidates to score hundreds together with Multiple-Item Scoring. Candidate reordering changes at most 0.01% of decisions. Compared with the deployed stack, throughput rises 1.24x offline and 1.9x in serving under a one-second p99 target. The application is profile qualification labeling, not an online CTR gain. — [Paper](https://arxiv.org/abs/2610.36383) (LinkedIn · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-02618"></a>

- **USDB: Scaling Storage for Next-Generation Recommender Systems at ByteDance**: USDB addresses the mismatch between small streaming updates and repeated long-history reads in recommendation storage. CascadeLSM compaction, shared-file replicas, partial dumps and a hybrid columnar format reuse maintenance work across ingestion, serving and training; production records report 85.8% lower mean write latency and normalized accounting reports 42.1% lower infrastructure cost. — [Paper](https://arxiv.org/abs/2611.02618) (ByteDance; Nanyang Technological University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-05997"></a>

- **From Waste to Discovery: Recycling High-Scored Unexposed Candidates in Taobao Feed Recommendation**: URED reuses high-scored but unexposed items instead of injecting poorly understood cold candidates for discovery. A 30-day pool feeds a training-free recall pipeline with one O(1) lookup per request and under 1% added latency. In Taobao feed A/B tests, discovered categories rise 3.47% and completed video views rise 2.62%; the 0.36% total-view increase is not statistically significant. Shortening the pool to one day or removing score filtering removes the reliable discovery gain. The system illustrates how existing ranking signals can support exploration without another model, rather than demonstrating model-scaling gains. — [Paper](https://arxiv.org/abs/2611.05997) (Taobao & Tmall Group of Alibaba · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-11031"></a>

- **Hybrid Product Search Without the Copy: Lexical, Semantic and Filtered Retrieval Served Directly from a Data Lake**: This system serves lexical, vector and filtered product search directly from Iceberg/Parquet lakehouse data through Apache Pinot, adding BM25 statistics and rank fusion without copying the catalog into separate search databases. It matches the reported exact-retrieval quality on Amazon ESCI and evaluates a 277-million-product, brand-sorted lake on one 16-vCPU node. Its scaling value is reduced duplication and synchronization work alongside measured search latency and data freshness. The large-lake latency figures concern brand-scoped queries, not unrestricted search over every product. — [Paper](https://arxiv.org/abs/2611.11031) (StarTree Inc. · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-26096"></a>

- **From Sessions to Serving: Integrating LLM-Based Embeddings into Retrieval for Production Content Recommendation**: LSER adds pretrained-LLM session and history embeddings to an existing retrieval user tower alongside learned sequence encoders. A nearline path asynchronously refreshes user vectors to incorporate recent behavior. An ablation across the production multi-content catalog supports the incremental value of the LLM features, without numerical gains stated in the abstract. It provides an integration pattern for richer retrieval representations while keeping representation refresh outside the synchronous serving path. — [Paper](https://arxiv.org/abs/2611.26096) (Autodesk · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-23910"></a>

- **MLE Agents: Autonomous ML Engineering in Large-scale Recommendation Systems**: MLE agents propose, implement, train and evaluate changes to industrial search rankers, while engineers retain objective design and final review. Parallel experiments, an online-calibrated objective and context engineering address long feedback cycles and diminishing returns. One campaign completed 1,097 experiments and accepted 325; the best model improved search volume by 0.23% online. The earlier acceptance-rate comparison uses a different objective and search constraint. This is a practical approach to exploring scalable ranking architectures, not evidence that autonomous search universally outperforms engineers. — [Paper](https://arxiv.org/abs/2611.23910) (Meta · NeurIPS (Workshop) 2026). Reading priority: Unrated.

<a id="paper-2612-08713"></a>

- **QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction**: Existing training-free KV-cache eviction methods score atypicality in keys or values alone, failing across models with differing channel dominance. QUILL introduces a closed-form ridge leverage score coupling keys and values through query covariance to measure readout contribution, accelerated to linear complexity via random-feature approximation. Experiments show QUILL consistently outperforms eviction baselines under tight cache budgets across both prefill-heavy and decoding-heavy workloads. — [Paper](https://arxiv.org/abs/2612.08713) (AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-12029"></a>

- **Rearchitecting the KV Cache for On-CPU LLM Serving**: Prefix-cached Key-Value (KV) serving on CPUs suffers from low memory read bandwidth, redundant prefix reads in existing attention kernels, and runtime type-conversion overhead for quantized caches. TileKV shares single prefix reads across hit-request attention computations, stores KV in native INT8 for direct Intel AMX matrix multiplication, and schedules steps via predicted KV read latency. Implemented in vLLM, TileKV improves CPU serving goodput by up to 48.3x. — [Paper](https://arxiv.org/abs/2612.12029) (Affiliation: Yonsei University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-18060"></a>

- **Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision**: Static KV cache datatypes in serving engines force request preemptions during traffic bursts or degrade output quality under light load. Downshift dynamically adapts running requests' KV precision using an in-place nested INT8 format and a mixed-precision attention kernel under a single CUDA graph, paired with optional deferred verification. Implemented on vLLM, Downshift reduces latency SLO miss rates by 54% and 89% compared to static FP8 and BF16 KV across H100 and H200 GPUs. — [Paper](https://arxiv.org/abs/2612.18060) (Affiliation: Harvard University; Affiliation: University of Chicago; Affiliation: Snowflake AI Research * Equal contribution; Affiliation: University of California, San Diego · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-35527"></a>

- **StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache**: Query-aware KV cache retrieval from CPU memory dominates batched long-context decoding latency due to unaligned per-request corrections. StrideKV retrieves KV entries once every s steps on a fixed batch-wide schedule, reusing the GPU-resident working set across intervening steps to eliminate transfer and synchronization stalls. At s=2, StrideKV matches ShadowKV accuracy within 0.60 points while improving A100 decoding throughput by 34.4-66.0% across 60K-244K contexts. — [Paper](https://arxiv.org/abs/2612.35527) (Affiliation: Peking University; Affiliation: Code: https://github.com/iPPLab/StrideKV . · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-32638"></a>

- **Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse**: Encoding reusable text chunks in isolation for non-prefix KV cache reuse causes attention-routing mismatch when composed under arbitrary future contexts. SurroKV prepends a fixed, request-independent surrogate context during offline chunk KV construction and discards the surrogate before storage, incurring zero online memory or latency overhead. Across RULER, LongBench, and HELMET, SurroKV improves accuracy by 2.1%-12.7% under limited recomputation budgets. — [Paper](https://arxiv.org/abs/2612.32638) (ICLR 2027). Reading priority: Unrated.

<a id="paper-2612-40477"></a>

- **KVSteer: Configuration-Aware Mixed-Precision KV Cache Allocation for Sparse MoE Models**: In sparse Mixture-of-Experts (MoE) models, layer-wise Key-Value (KV) cache precision changes alter downstream expert selection, making static local sensitivity estimates suboptimal. KVSteer formulates cross-layer mixed-precision allocation as an adaptive end-to-end functional search accelerated by shared-prefix reuse and certified candidate elimination. Evaluated across six sparse MoE models, KVSteer reduces average KL divergence by 7.2% at 5 bits over top baselines while achieving a 3.31x forward-pass speedup. — [Paper](https://arxiv.org/abs/2612.40477) (Affiliation: Xidian University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-40254"></a>

- **Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding**: Low-bit quantized self-speculative decoding in Mixture-of-Experts (MoE) models suffers reduced acceptance lengths primarily driven by numerical expert output errors and cross-prompt expert shifts. This work introduces calibration-free VECD-MoE runtime low-rank error compensation, Dynamic Tiered Precision allocation, and a fused dual-output Triton verification kernel. Under lossless verification, the framework cuts draft-target KL divergence by 48%-50%, increases mean accepted length by 0.51-0.53, and accelerates verification by 1.84x. — [Paper](https://arxiv.org/abs/2612.40254) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-40458"></a>

- **Rivus: Out of HBM? Serving Infinite Remote CPU KV Cache at Local GPU Speed**: Rivus is a distributed Key-Value (KV) caching framework designed to overcome GPU High Bandwidth Memory (HBM) capacity bottlenecks by serving remote CPU memory caches. It eliminates Remote Direct Memory Access (RDMA) fragmentation from paged memory management, overlaps layer-wise remote transfers with prefill computation, and schedules cluster bandwidth within compute windows. Rivus sustains 95.4–99.7% of local-GPU speed while reducing Time-To-First-Token (TTFT) by up to 19.9x and boosting prefill-heavy throughput by up to 3.13x. — [Paper](https://arxiv.org/abs/2612.40458) (Affiliation: Tsinghua University Infinigence AI Zhongguancun Academy Shanghai Jiao Tong University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-39343"></a>

- **FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving**: Offloading Key-Value (KV) caches to Solid-State Drives (SSDs) exposes random-read latency during decoding, while cross-head-collapsed key distillation on frozen backbones degrades retrieval accuracy. FlashAdapter-KV introduces post-training head-preserving cross-layer INT4 latent key indexing, zero-backbone-update distillation, and an asynchronous SSD I/O engine. On frozen Qwen3-8B, it restores 32K multi-needle retrieval to 90.0–92.0% under 18–34 B/token/layer budgets and achieves a 4.58x decoding speedup at 128K context length. — [Paper](https://arxiv.org/abs/2612.39343) (Affiliation: Xiamen University, wangyongshun38@gmail.com; Affiliation: Rapidai · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-35756"></a>

- **DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving**: Offloading Key-Value (KV) caches to host DRAM bottlenecks dense attention on PCIe links, while conventional sparse attention degrades multi-turn accuracy. DemandKV unites learned sparse attention on frozen weights with demand-paged host-GPU caching, retaining a 68-byte per-head routing index in GPU High Bandwidth Memory (HBM) and fetching missed pages concurrently with compute. Across 27B–109B models, it matches full-KV accuracy while delivering 1.23x–3.39x higher goodput than SGLang-HiCache and up to 1.81x higher request capacity. — [Paper](https://arxiv.org/abs/2612.35756) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-41824"></a>

- **SourceKV: Efficient KV Retrieval for Long-Context LLM Inference via Head-Level Index Sharing**: Long-context KV retrieval faces high per-head selection overhead or coarse page-level approximation errors. SourceKV calibrates target-to-source head routes offline so that only selected source KV heads perform full-history token-level scoring at decode time, while target heads reuse routed token indices with their own KV pairs. At 128K context on an A800 GPU, SourceKV reduces decode latency by 17.7% compared to FreeKV while matching FullKV accuracy. — [Paper](https://arxiv.org/abs/2612.41824) (AAAI 2027). Reading priority: Unrated.
