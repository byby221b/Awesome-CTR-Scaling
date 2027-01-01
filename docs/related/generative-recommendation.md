<!-- Generated from data/papers.json. Do not edit by hand; run python scripts/generate.py. -->

# Generative Recommendation

[← Catalog](../../README.md) · [All topics](../README.md) · [Search website](https://byby221b.github.io/Awesome-CTR-Scaling/?category=generative-recommendation)

Generative retrieval, recommendation and ranking beyond discriminative CTR.

209 papers · Updated 2027-01-01

<a id="paper-2605-12617"></a>

- **SID-MLP**: SID-MLP observes that predicting later tokens of a hierarchical semantic identifier often needs less computation than predicting its first token. It encodes global user context once and distills an autoregressive teacher into position-specific MLP heads, preserving prefix dependencies while removing repeated decoder attention; an encoder-replacement variant explores a further speed-accuracy trade-off. — [Paper](https://arxiv.org/abs/2605.12617) (UCSD / Snap · 2026). Reading priority: Read first.

<a id="paper-2605-23312"></a>

- **Towards Generalizable and Efficient Large-Scale Generative Recommenders**: This study shows that scaling a generative recommender produces task-dependent gains and must be coordinated with production constraints. It uses scaling-law fits to diagnose headroom, multi-token prediction to address cached-serving delays, efficient decoding heads for repeated training, and semantic item towers for new titles whose collaborative embeddings are still unreliable. — [Paper](https://arxiv.org/abs/2605.23312) (Netflix · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2605-23702"></a>

- **TubiFM**: TubiFM serializes cross-surface watches, searches, sessions, and context into a shared 'user story' that mixes language and event tokens. A single prompted model then ranks items, carousels, or search results, using complementary discovery signals across tasks; online tests improved search and carousel viewing while simplifying the ranking stack. — [Paper](https://arxiv.org/abs/2605.23702) (Tubi · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2605-25749"></a>

- **DeGRe**: DeGRe addresses biased reranking targets and sparse list-level rewards with offline lookahead supervision. An evaluator explores promising sequences through beam search and supplies step-wise value estimates to a lightweight generator, transferring planning into training so that online reranking can use a single efficient greedy-decoding pass. — [Paper](https://arxiv.org/abs/2605.25749) (Alibaba · KDD (ADS) 2026). Reading priority: Worth reading.

<a id="paper-2605-17779"></a>

- **VarLenRec**: VarLenRec finds that popular items can benefit from short identifiers, while tail items need longer codes to express discriminative content. It combines popularity-aware information allocation, hyperbolic residual quantization, and a differentiable length controller, assigning encoding capacity where it is most useful instead of imposing one fixed identifier length on every item. — [Paper](https://arxiv.org/abs/2605.17779) (2026). Reading priority: Worth reading.

<a id="paper-2602-13581"></a>

- **Climber-Pilot**: Climber-Pilot addresses both short-sighted retrieval and the need to obey explicit business instructions. Time-aware multi-item prediction teaches longer-horizon consumption patterns without adding inference steps, while condition-guided sparse attention incorporates constraints into generation, allowing efficient single-step retrieval to consider broader user intent and controllable recommendation requirements. — [Paper](https://arxiv.org/abs/2602.13581) (NetEase · KDD (ADS) 2026). Reading priority: Read first.

<a id="paper-2603-02730"></a>

- **APAO**: APAO targets the mismatch between teacher-forced token training and beam-search inference, where a useful item can disappear because an early prefix scores poorly. Prefix-level losses and adaptive emphasis on the weakest prefix train the model to preserve promising branches, aligning learning more closely with the pruning decisions made during retrieval. — [Paper](https://arxiv.org/abs/2603.02730) (Tsinghua · KDD 2026). Reading priority: Worth reading.

<a id="paper-2604-05314"></a>

- **Next-Scale Generative Reranking**: Next-Scale Generative Reranking builds a recommendation list progressively from coarse interests to finer choices using a tree-based generator. A matching multi-scale evaluator and neighbor loss provide guidance at each scale, addressing both local-versus-global planning and inconsistent training signals between generator and evaluator; the framework is deployed in Meituan food delivery. — [Paper](https://arxiv.org/abs/2604.05314) (Meituan · 2026). Reading priority: Worth reading.

<a id="paper-2604-05329"></a>

- **STAMP**: STAMP attributes costly and unstable semantic-ID learning to redundant input tokens and sparse output supervision. It prunes low-information tokens during the forward pass and adds auxiliary multi-step prediction, pairing compact inputs with denser learning signals; experiments report lower memory use and faster training while maintaining or improving recommendation performance. — [Paper](https://arxiv.org/abs/2604.05329) (Zhejiang / Alibaba · WSDM 2027). Reading priority: Read first.

<a id="paper-2604-14878"></a>

- **GenRec**: GenRec addresses pagination ambiguity, long semantic-ID inputs, and preference alignment within one decoder-only recommender. Page-wise next-token prediction supplies page-level supervision, a token merger compresses the input, and relevance-gated reinforcement learning aligns generation with user satisfaction, connecting training consistency, serving efficiency, and preference optimization in a deployed JD system. — [Paper](https://arxiv.org/abs/2604.14878) (JD · SIGIR 2026). Reading priority: Worth reading.

<a id="paper-2604-11440"></a>

- **R3-VAE**: R3-VAE improves semantic-ID learning by stabilizing quantization and making identifier quality easier to assess. A reference vector anchors item semantics, a dot-product rating mechanism reduces codebook collapse, and semantic-cohesion plus preference-discrimination metrics serve as regularizers, connecting representation quality to recommendation usefulness before expensive downstream evaluation. — [Paper](https://arxiv.org/abs/2604.11440) (2026). Reading priority: Worth reading.

<a id="paper-2606-06260"></a>

- **OneReason**: OneReason argues that useful recommendation reasoning requires both understanding item tokens and reorganizing behavior into coherent interests. It grounds item tokens in language semantics during pretraining, introduces a three-level cognition-enhanced chain-of-thought format, and applies specialize-then-unify reinforcement learning, addressing why merely adding a thinking mode may not improve recommendation. — [Paper](https://arxiv.org/abs/2606.06260) (Kuaishou · 2026). Reading priority: Read first.

<a id="paper-2606-08604"></a>

- **Gryphon**: Gryphon supplements semantic-ID generation with joint item-level scoring that reuses the encoder's user representation. Resolving generated identifiers to actual items and scoring them directly separates identifier collisions and avoids relying on poorly calibrated beam likelihoods; a production test simplified candidate generation without a statistically significant change in total listening time. — [Paper](https://arxiv.org/abs/2606.08604) (Yandex · CIKM (Short) 2026). Reading priority: Read first.

<a id="paper-2606-08480"></a>

- **AdaGRPO**: AdaGRPO treats reward-guided learning as selective rather than universally useful because production rankers can give unreliable rewards. Supervised negative log-likelihood remains the anchor, while a per-sample gate admits GRPO updates only when policy difficulty and reward discriminability support them, reducing harmful reinforcement-learning gradients from noisy feedback. — [Paper](https://arxiv.org/abs/2606.08480) (JD · 2026). Reading priority: Worth reading.

<a id="paper-2606-07317"></a>

- **GBLA**: GBLA introduces bidirectional linear attention for the history encoder in generative retrieval, where long sequences make softmax attention expensive. Local convolution, key gating, and gated normalization augment kernelized attention; interleaving GBLA with ordinary self-attention preserves retrieval quality in the reported experiments while substantially reducing long-history attention cost. — [Paper](https://arxiv.org/abs/2606.07317) (Yandex · SIGIR 2026). Reading priority: Worth reading.

<a id="paper-2606-06970"></a>

- **SSRLive**: SSRLive adapts recommendation to changing live-room content by generating both static and dynamic semantic identifiers. A discriminative module combines these identifiers with user features and user-streamer interactions for multi-task prediction, linking fresh content representations with explicit behavioral signals; production tests improved viewing, transactions, and engagement measures. — [Paper](https://arxiv.org/abs/2606.06970) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2512-24787"></a>

- **HiGR**: HiGR makes whole-slate planning easier by learning semantic IDs whose prefixes encode shared meaning. A hierarchical decoder plans coarse preference representations before finer generation, and listwise alignment considers ranking fidelity, user interest, and diversity, jointly addressing semantic organization, inference cost, and the gap between token prediction and overall slate quality. — [Paper](https://arxiv.org/abs/2512.24787) (Tencent · CIKM 2026). Reading priority: Worth reading.

<a id="paper-2606-14260"></a>

- **ChronoID**: ChronoID investigates where and how explicit time information should enter semantic-ID learning. It organizes the design space along three independent dimensions and introduces a time-explicit recommendation benchmark, challenging the assumption that the same item representation should remain appropriate across changing temporal contexts and making alternatives systematically comparable. — [Paper](https://arxiv.org/abs/2606.14260) (Meta MRS / U. Rochester / MBZUAI · 2026). Reading priority: Worth reading.

<a id="paper-2606-14142"></a>

- **PauseRec**: PauseRec examines why explicit reasoning can fail when unfamiliar semantic-ID tokens disrupt an LLM's language-based reasoning interface. Its lightweight implicit-reasoning approach avoids collecting reasoning traces and performing reasoning-alignment training, reducing sensitivity to rationale quality while improving recommendation effectiveness and efficiency over the explicit-chain-of-thought approaches tested. — [Paper](https://arxiv.org/abs/2606.14142) (2026). Reading priority: Worth reading.

<a id="paper-2606-17276"></a>

- **Memorization in LLM-Based Generative Recommendation: Observations, Implications, and Improved Training**: This study finds that much of the apparent advantage of LLM-based generative recommendation comes from memorizing one-step item transitions. Its IIRG training strategy adds multi-hop co-occurrence and semantic item relations, improving recommendations especially when the desired item cannot be recovered from a transition already seen during training. — [Paper](https://arxiv.org/abs/2606.17276) (KAIST / Snap · 2026). Reading priority: Read first.

<a id="paper-2606-20554"></a>

- **G2Rec**: G2Rec combines holistic graph-based co-engagement modeling with semantic tokenization to organize distributed user interests. It addresses graph methods that scale poorly or see only local structure, alongside tokenizers lacking explicit guidance, giving the recommendation model semantically grounded interest prototypes without requiring labeled ground-truth user interests. — [Paper](https://arxiv.org/abs/2606.20554) (Meta / UIUC · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2606-25147"></a>

- **TokenMinds**: TokenMinds adapts a pretrained-LLM encoder-decoder to produce dense user embeddings and discrete semantic-ID user tokens. A shared vocabulary combines long- and short-form video histories, reducing upstream training and serving compute by 50% and 31%, while textual search queries add explicit intent. Offline and live YouTube ranking experiments serving billions of users show that tokens work alone, complement dense embeddings and jointly outperform the previous non-LLM user model. — [Paper](https://arxiv.org/abs/2606.25147) (Google / YouTube · 2026). Reading priority: Read first.

<a id="paper-2606-25496"></a>

- **RaG (Recommendation as Generation)**: Recommendation as Generation moves beyond selecting from an existing video catalog to creating personalized videos on demand. Shared semantic IDs separately represent content and creative style, guide video-generation agents, and connect recommendation with creation; cross-domain rewards combine user-interest alignment, feedback, and video quality within an industrial advertising deployment. — [Paper](https://arxiv.org/abs/2606.25496) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2606-31984"></a>

- **GR2 Technical Report**: GR2 turns final-stage reranking into a reasoning-enabled generation task using semantic-ID mid-training, teacher reasoning traces, and reinforcement learning with verifiable rewards. Context compression and distillation address deployment cost, while conditional reward design counters shortcuts such as copying the incoming order, highlighting that reliable objectives are as important as a stronger model. — [Paper](https://arxiv.org/abs/2606.31984) (Meta · 2026). Reading priority: Read first.

<a id="paper-2606-31031"></a>

- **GenPage**: GenPage generates an entire structured, multi-row homepage from user and request context using a single Transformer. Pretraining on production pages and subsequent preference-oriented training replace separate construction stages, while deployment mechanisms handle freshness, cold start, and business rules; Netflix A/B tests improved engagement and reduced end-to-end latency. — [Paper](https://arxiv.org/abs/2606.31031) (Netflix · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2607-01170"></a>

- **Diffusion-GR2**: Diffusion-GR2 accelerates a reasoning reranker by converting autoregressive decoding into block-parallel diffusion. Conversion fine-tuning teaches valid permutations, on-policy distillation corrects the mismatch with the model's own trajectories, and reinforcement learning further aligns ranking; Amazon Beauty experiments recover near-autoregressive accuracy while increasing decoding throughput. — [Paper](https://arxiv.org/abs/2607.01170) (Meta · WSDM 2027). Reading priority: Worth reading.

<a id="paper-2606-31693"></a>

- **ShopX**: ShopX unifies shopping-intent understanding, execution planning, and semantic-ID operations inside one model. It can compose retrieval, listwise ranking, and product bundling through a serving framework with catalog grounding and state management, reducing information loss between an external shopping agent and separate item-selection tools on complex or ambiguous requests. — [Paper](https://arxiv.org/abs/2606.31693) (Alibaba · 2026). Reading priority: Read first.

<a id="paper-2607-03362"></a>

- **HGenPush**: HGenPush jointly generates video and author recommendations for push notifications through two branches sharing a user-understanding framework. It combines behavior from multiple scenarios, parallel multi-token prediction for efficiency, and feedback-based preference alignment, meeting interest in both content and creators; deployment on Kuaishou increased daily active users. — [Paper](https://arxiv.org/abs/2607.03362) (Kuaishou · KDD (ADS) 2026). Reading priority: Worth reading.

<a id="paper-2607-04068"></a>

- **UniSGR**: UniSGR joins semantic-ID generation with fine-grained multi-objective ranking through shared pretraining and scenario-specific alignment. Value-aware parallel token prediction and task-aware tokens connect generated candidates to downstream goals, while its STARK attention-and-cache strategy targets beam-search inefficiency, addressing both optimization consistency and serving cost within one framework. — [Paper](https://arxiv.org/abs/2607.04068) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2601-04674"></a>

- **PROMISE**: PROMISE addresses semantic drift, where an early identifier error sends generation into the wrong semantic branch. A lightweight process reward model evaluates intermediate steps and guides beam pruning, enabling extra inference computation to improve recommendation quality rather than relying only on a larger model or final-output scoring. — [Paper](https://arxiv.org/abs/2601.04674) (Kuaishou · RecSys (Industry) 2026). Reading priority: Read first.

<a id="paper-2607-02818"></a>

- **Long-Term Optimization for Large-Scale GR**: This work trains a two-tower retriever for session-level reward using autoregressive off-policy REINFORCE and multi-step importance-weight correction. A learned feedback simulator supports sequential offline evaluation and lookahead selection at inference; the reported longer-term gains are model-based and off-policy estimates on Yambda-5B, rather than demonstrated online user outcomes. — [Paper](https://arxiv.org/abs/2607.02818) (VK · KDD (Workshop) 2026). Reading priority: Worth reading.

<a id="paper-2607-08365"></a>

- **DaV-Gen**: DaV-Gen combines fast vector-based candidate drafting with generative verification inside a jointly trained model. Contrastive learning shapes the drafting space, while a fused likelihood-and-similarity score verifies candidates, seeking the efficiency of retrieval and the precision of generative scoring without the objective mismatches of separately optimized cascade stages. — [Paper](https://arxiv.org/abs/2607.08365) (IJCAI 2026). Reading priority: Worth reading.

<a id="paper-2607-12277"></a>

- **Not Only NTP**: NONTP supplements next-token prediction with supervision for future trajectories and cross-domain context. Temporal contrastive learning aligns states with multi-step futures, while trans-domain learning opens another gradient path to item prediction; both auxiliary objectives disappear at inference, expanding what training can teach without adding serving overhead. — [Paper](https://arxiv.org/abs/2607.12277) (Meituan · 2026). Reading priority: Worth reading.

<a id="paper-2607-12425"></a>

- **Where Reasoning Matters**: Where Reasoning Matters finds that semantic-ID positions differ in how much uncertainty they remove about the target item. Its Information-Gain Budget Allocation framework learns to give more latent refinement steps to informative positions and fewer to others, improving the allocation of a fixed reasoning budget compared with uniform per-token computation. — [Paper](https://arxiv.org/abs/2607.12425) (2026). Reading priority: Worth reading.

<a id="paper-2607-11392"></a>

- **CRID (Beyond Semantic IDs)**: CRID separates each document identifier into a semantic cluster and a business-value rank within that cluster. This produces collision-free identifiers that can be updated through local reranking, while an analysis of cluster size explains the balance between personalized preferences and statistical priors; large-scale Taobao experiments connect identifier design to retrieval and business outcomes. — [Paper](https://arxiv.org/abs/2607.11392) (Alibaba · EMNLP (Industry) 2026). Reading priority: Read first.

<a id="paper-2607-11326"></a>

- **Prompt Generation Technical Report**: Prompt Generation decouples recommendation feature processing from model architecture through shared declarative configurations. The same definitions assemble and compress heterogeneous features for training and serving, reducing feature inconsistency and scenario-specific engineering; its main contribution is a reusable production framework that accelerates experimentation, deployment, and online execution. — [Paper](https://arxiv.org/abs/2607.11326) (Alibaba · 2026). Reading priority: Read first.

<a id="paper-2607-15591"></a>

- **RecGPT-V3**: RecGPT-V3 combines persistent user memory, joint text-and-semantic-ID modeling, and latent intent reasoning. The Memory Hub avoids repeatedly analyzing full histories, semantic IDs connect language understanding directly to items, and compact latent tokens replace lengthy explicit rationales, addressing three distinct efficiency and information-loss bottlenecks in a deployed Taobao recommender. — [Paper](https://arxiv.org/abs/2607.15591) (Alibaba · 2026). Reading priority: Read first.

<a id="paper-2607-18796"></a>

- **TSGR**: TSGR incorporates commercial value into both item identifiers and candidate scoring for e-commerce search. Query-aware parallel codebooks encode query-conditioned value orderings, while a jointly trained ranking module uses the same model for retrieval and preranking, aligning semantic relevance, user preference, and business goals earlier in the recommendation pipeline. — [Paper](https://arxiv.org/abs/2607.18796) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2607-21028"></a>

- **BARGE**: BARGE addresses two structural weaknesses of semantic-ID recommendation: flattening identifiers loses item boundaries, and hierarchical decoding can drift away from the correct semantic path. Item-context-aware attention restores item structure, while hierarchical path reranking and dual-path decoding provide complementary controls on generation errors; offline and online evaluations show recommendation improvements. — [Paper](https://arxiv.org/abs/2607.21028) (Tencent · 2026). Reading priority: Worth reading.

<a id="paper-2607-21519"></a>

- **DLMRec**: DLMRec replaces left-to-right recommendation generation with discrete diffusion, allowing iterative correction and bidirectional context. A collaborative-aware stochastic tokenizer captures multi-hop relations, a curriculum aligns denoising with preference recovery, and stability-aware voting combines iterative predictions, making the diffusion process better suited to recommendation structure and consistent outputs. — [Paper](https://arxiv.org/abs/2607.21519) (Tencent · 2026). Reading priority: Worth reading.

<a id="paper-2602-05663"></a>

- **GLASS**: GLASS injects long-term interests at different stages of semantic-ID generation. SID-Tier guides the initial token using a compact interest representation, then generated coarse identifiers retrieve relevant historical behaviors to refine later tokens; neighbor augmentation and codebook resizing address sparse matches, linking broad preference guidance with more targeted historical evidence. — [Paper](https://arxiv.org/abs/2602.05663) (Kuaishou · RecSys 2026). Reading priority: Worth reading.

<a id="paper-2607-26500"></a>

- **Multi-Decoder OneRec**: Multi-Decoder OneRec preserves explicit retrieval quotas while sharing user representations across objectives. Isolated LoRA experts learn objective-specific policies, and coordinated constrained beam search reduces overlap between routes, combining controllability with complementary candidates; the paper also releases the Kwai26 benchmark and evaluates the framework under a fixed total retrieval budget. — [Paper](https://arxiv.org/abs/2607.26500) (Kuaishou · KDD (ADS) 2027). Reading priority: Read first.

<a id="paper-2607-26621"></a>

- **WhisperRec**: WhisperRec compresses teacher-generated reasoning into learnable latent tokens, using multi-view adaptive supervision, three-stage alignment and curriculum post-training to avoid generating lengthy rationales. Its revised abstract reports SID@64 gains of 17.44% and 9.33% over explicit-CoT Think and No-Think variants and over 10-fold online inference throughput on the reported recommendation evaluation. — [Paper](https://arxiv.org/abs/2607.26621) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2605-05803"></a>

- **UniVA**: UniVA aligns advertising value across semantic-ID construction, decoding, and serving because high generation probability alone need not mean high ad utility. Business-aware tokenization, value-fused token scores, and request-valid trie constraints help retain valuable eligible ads during limited-beam search, connecting relevance and commercial objectives throughout the generation pipeline. — [Paper](https://arxiv.org/abs/2605.05803) (Tencent · 2026). Reading priority: Read first.

<a id="paper-2607-26073"></a>

- **Gwhere**: Gwhere predicts the next point of interest by generating identifiers that jointly encode text, images, spatial structure, and collaborative behavior. Continued pretraining and supervised learning adapt the language model to mobility, while exposure-aware preference optimization aligns predictions with observed choices; deployment in Amap tests the framework under real-time industrial constraints. — [Paper](https://arxiv.org/abs/2607.26073) (Alibaba · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2608-06213"></a>

- **Gryphon-v2**: Gryphon-v2 encodes history once, generates semantic-ID candidates, and ranks their resolved items using shared encoder states. A training-only teacher supplies ranking supervision over both current-model rollouts and logged impressions, transferring fine-grained production preferences without another serving model; a Yandex Music test replaced an entire cascade and increased active users. — [Paper](https://arxiv.org/abs/2608.06213) (Yandex · 2026). Reading priority: Read first.

<a id="paper-2608-03150"></a>

- **UniGD**: UniGD jointly performs generative retrieval and query-ad relevance scoring to remove a separately served relevance model. Conflict-aware gradient coordination manages competing objectives, frozen multimodal codebooks anchor semantic representations, and type-aware modeling handles heterogeneous ad materials, improving both retrieval quality and serving efficiency in the reported industrial tests. — [Paper](https://arxiv.org/abs/2608.03150) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2607-27647"></a>

- **LoopMemGR**: LoopMemGR remembers what a system recommended and the feedback it received, rather than reconstructing preferences only from user behavior logs. Recency, frequency, and global views extract reusable experience from recommendation-feedback trajectories, which are compressed into a fixed token budget to condition future generation without continually expanding the input. — [Paper](https://arxiv.org/abs/2607.27647) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2607-24439"></a>

- **UniR²**: UniR² places user context, generated semantic-ID trajectories, and item features in one decoder-only sequence for recall and ranking. Task-specific attention visibility and ranking-side LoRA preserve different optimization needs while sharing the backbone, reducing duplicated context computation and information loss between independently modeled retrieval and ranking stages. — [Paper](https://arxiv.org/abs/2607.24439) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2607-27944"></a>

- **LGRID**: LGRID jointly encodes local-service attributes, then separates geographic and semantic factors into aligned slots before quantization. Generative and discriminative alignment make identifier positions interpretable and useful for retrieval, preserving cross-attribute relationships while reducing information mixing; the reported collision reduction is substantial but does not eliminate collisions. — [Paper](https://arxiv.org/abs/2607.27944) (Meituan · 2026). Reading priority: Worth reading.

<a id="paper-2607-27789"></a>

- **Feedback-Grounded Policy Discovery**: Feedback-Grounded Policy Discovery separates understanding user intent from choosing an effective recommendation policy. Candidate policies are tested and refined using their incremental outcome value over an intent-only baseline, then distilled with intent knowledge into two latent tokens, bringing feedback-validated guidance to a lightweight generator without an LLM on the serving path. — [Paper](https://arxiv.org/abs/2607.27789) (2026). Reading priority: Worth reading.

<a id="paper-2607-27682"></a>

- **Restoring Collaborative Signals in SID-based GR**: This framework restores collaborative information that compact semantic IDs can lose when content and interaction signals compete. Personalized natural language links collaborative patterns to their audiences and supplies hierarchical cues during generation, improving recommendation without changing the backbone or retraining the identifiers, rather than depending on longer explicit reasoning traces. — [Paper](https://arxiv.org/abs/2607.27682) (2026). Reading priority: Worth reading.

<a id="paper-2608-11980"></a>

- **HCGRec**: HCGRec helps reward-based training when wrong early semantic tokens make the target item unreachable and all sampled completions receive zero reward. It selectively supplies a minimal correct-prefix hint, supervises the hinted context, and applies GRPO to the sampled suffix, restoring informative comparisons while distinguishing provided information from actions the model actually chose. — [Paper](https://arxiv.org/abs/2608.11980) (CIKM 2026). Reading priority: Worth reading.

<a id="paper-2608-09634"></a>

- **IntHQ**: IntHQ addresses the dilution of task-specific signals, fixed task dependencies, and mismatched feature scales in multi-task generative recommendation. Separate context and task streams introduce identity early, learned cross-task interactions replace rigid funnels, and hierarchical queries gather information across layers, allowing each task to use shared information more selectively. — [Paper](https://arxiv.org/abs/2608.09634) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2607-28895"></a>

- **SnapLGR**: SnapLGR combines collaborative semantic-ID construction, vocabulary-grounding pretraining, and optimized beam-search serving for Snapchat video retrieval. Personalized PageRank-based co-engagement learning enriches item codes, continued pretraining teaches unfamiliar tokens to the LLM, and GPU-backed inference makes deployment practical, illustrating why model adaptation and systems design must be developed together. — [Paper](https://arxiv.org/abs/2607.28895) (Snap · 2026). Reading priority: Read first.

<a id="paper-2607-29010"></a>

- **EvoReason**: EvoReason replaces direct imitation of noisy reasoning traces with reusable reasoning primitives extracted from strong recommendation trajectories. These primitives structure teacher supervision, and on-policy distillation adapts the teaching process to the student's latent reasoning outcomes, creating a feedback loop intended to make reasoning transfer less redundant and better aligned. — [Paper](https://arxiv.org/abs/2607.29010) (2026). Reading priority: Worth reading.

<a id="paper-2608-02048"></a>

- **SmartGR**: SmartGR adapts knowledge distillation to the hierarchical codes and beam-search behavior of generative recommendation. Hierarchy-aware transfer accounts for uneven learning difficulty across identifier levels, while beam-aware ranking distillation teaches which prefixes should survive pruning, helping a smaller model retain both the teacher's representations and its candidate-selection preferences. — [Paper](https://arxiv.org/abs/2608.02048) (2026). Reading priority: Worth reading.

<a id="paper-2608-00750"></a>

- **HRPO**: HRPO converts final item feedback into token-specific learning signals for hierarchical semantic-ID decoding. It smooths prefix utilities over user clusters, decomposes them into residual credits, and applies clipped, regularized policy updates, addressing sparse credit assignment without broadcasting the same terminal reward indiscriminately to every token position. — [Paper](https://arxiv.org/abs/2608.00750) (KDD 2026). Reading priority: Worth reading.

<a id="paper-2607-25339"></a>

- **SPARC**: SPARC contextualizes behavior attributes before compressing them, avoiding both feature-expansion cost and premature information loss. It models each field's sequence dependencies, routes complementary representations into fixed-capacity slots, and compresses each historical item into one token, enriching the generator's input without increasing its sequence length. — [Paper](https://arxiv.org/abs/2607.25339) (Alibaba · 2026). Reading priority: Worth reading.

<a id="paper-2608-00816"></a>

- **Exp-RSFT**: Exp-RSFT fine-tunes a generative recommender by exponentially weighting logged interactions according to reward, without training a separate reward model. A temperature controls how strongly high-reward examples dominate, balancing limited data coverage against noisy feedback; the analysis and experiments emphasize that overly aggressive reward emphasis can undermine recommendation quality. — [Paper](https://arxiv.org/abs/2608.00816) (Pinterest · 2026). Reading priority: Worth reading.

<a id="paper-2608-17613"></a>

- **OGR (Once Generated, Ranked)**: OGR directly generates ordered recommendation slates using identifiers that fuse item semantics with local collaborative signals. Listwise preference planning and position-wise decoding capture global preferences and inter-item dependencies, while conservative reward-guided optimization aligns the resulting slate with user utility, combining generation and ranking instead of optimizing only a preselected candidate pool. — [Paper](https://arxiv.org/abs/2608.17613) (Kuaishou · 2026). Reading priority: Worth reading.

<a id="paper-2608-18952"></a>

- **rEDMRec**: rEDMRec stores a teacher LLM's reasoning in editable channels for long-term preference, short-term context, item perception, and counterfactual comparisons. A lightweight student retrieves this memory instead of repeating teacher reasoning, reducing online dependence on reasoning depth; ablations show that the usefulness of several channels varies with student capacity. — [Paper](https://arxiv.org/abs/2608.18952) (2026). Reading priority: Worth reading.

<a id="paper-2509-25522"></a>

- **Understanding SID-based GR from a Model-scaling View**: This scaling study finds that enlarging the modality encoder, quantizer, or recommender can quickly yield diminishing returns in semantic-ID-based systems. It identifies limited identifier capacity as a bottleneck and compares direct LLM recommenders, which scale better in the reported experiments, cautioning against assuming language-model scaling behavior transfers unchanged to compressed item codes. — [Paper](https://arxiv.org/abs/2509.25522) (Academic · KDD 2026). Reading priority: Read first.

<a id="paper-2601-17787"></a>

- **Beyond Uniform Token Training**: Beyond Uniform Token Training recognizes that semantic-ID tokens play different roles and occur at different frequencies. Prefix-aware weighting emphasizes ambiguity-reducing decisions, frequency weighting gives rarer tokens more attention, and a curriculum combines both with standard likelihood, aligning training effort with hierarchical structure while addressing popularity imbalance. — [Paper](https://arxiv.org/abs/2601.17787) (Academic · CIKM 2026). Reading priority: Worth reading.

<a id="paper-2608-21012"></a>

- **Single-Level Large Semantic Codebook**: This approach shortens item identifiers to one semantic token plus a collaborative disambiguation token, reducing autoregressive decoding work. Exposure-aware updates adjust the large codebook as traffic changes while penalizing disruptive identifier changes, balancing fresher representations with temporal stability; evaluation covers both recommendation quality and serving efficiency. — [Paper](https://arxiv.org/abs/2608.21012) (Kuaishou · 2026). Reading priority: Read first.

<a id="paper-2609-03313"></a>

- **SelfDR**: SelfDR transfers an LLM's own reasoning-enhanced recommendations into a same-backbone student that answers directly. A reward-trained reasoner supplies targeted rationales to the teacher, and dynamically weighted self-distillation teaches the student from its predictions, retaining useful reasoning effects without requiring external models or explicit reasoning generation at serving time. — [Paper](https://arxiv.org/abs/2609.03313) (CIKM 2026). Reading priority: Worth reading.

<a id="paper-2609-03369"></a>

- **HypRQ-VAE**: HypRQ-VAE learns discrete item identifiers in hyperbolic space, whose expanding geometry can represent hierarchical and long-tail catalog structure more naturally. Its residual-quantized autoencoder combines textual semantics with this geometry, aiming to preserve distinctive information about sparsely observed items; experiments show particular benefits for tail-item recommendation. — [Paper](https://arxiv.org/abs/2609.03369) (ICDM 2026). Reading priority: Worth reading.

<a id="paper-2609-03522"></a>

- **EPIC**: EPIC adds explicit competition between complete candidate items to semantic-ID diffusion decoding. It forms a personalized posterior from the current partial identifier and recent interactions, then projects that distribution onto unresolved token positions, preserving promising item hypotheses while leaving the pretrained backbone frozen and adding no extra decoder forward pass. — [Paper](https://arxiv.org/abs/2609.03522) (2026). Reading priority: Worth reading.

<a id="paper-2608-29652"></a>

- **ICEGR**: ICEGR carries query intent through item encoding, supervised training, and preference optimization for e-commerce search. Intent-aware identifiers capture query-product associations, synthetic queries support low-exposure products, and relevance-calibrated preference learning limits business-driven relevance loss, aligning the full retrieval pipeline with what the user is actually searching for. — [Paper](https://arxiv.org/abs/2608.29652) (Baidu · 2026). Reading priority: Worth reading.

<a id="paper-2609-36688"></a>

- **GRP v0.1 Technical Report**: GRP combines semantic-ID retrieval, candidate ranking, and reward reuse in one encoder-decoder framework. A frozen ranking module supplies reinforcement-learning rewards, with reference-anchored optimization protecting logged targets; progressive online experiments test retrieval and selected cascade replacements, showing deployment gains while explicitly retaining open questions about ranking quality and metric trade-offs. — [Paper](https://arxiv.org/abs/2609.36688) (Snap · arXiv 2026). Reading priority: Read first.

<a id="paper-2609-36670"></a>

- **FineSID: Scalable and Efficient Semantic Identifier Learning for Generative Recommendation**: FineSID targets sparse codebook learning caused by assigning each item to only one winning codeword during quantization. Soft, differentiable learning signals reach the full codebook while preserving semantic consistency, improving utilization and reducing collisions without relying on elaborate initialization or post-hoc fixes; experiments connect the better optimization to recommendation gains. — [Paper](https://arxiv.org/abs/2609.36670) (Tsinghua University / Huawei Noah’s Ark Lab / University of Science and Technology of China · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-34306"></a>

- **SPRINT: Single-Step Generative Recommendation via Average Probability Velocity**: SPRINT predicts probabilities for all semantic-ID positions in one bidirectional-Transformer pass instead of repeated decoding or refinement. Its average-probability-velocity formulation motivates this shortcut, while token-level and whole-identifier contrastive objectives restore coherence between independently predicted positions, addressing the risk that fast parallel predictions form an inconsistent item code. — [Paper](https://arxiv.org/abs/2609.34306) (University of Technology Sydney / New York University Abu Dhabi / University of California, San Diego · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-01533"></a>

- **Neither Black nor White: Balancing Semantic and Collaborative Signals with Graph-Informed Semantic IDs (GrIS)**: GrIS reframes semantic-ID construction for generative recommendation as hierarchical partitioning of a graph whose nodes encode semantic content and edges encode collaborative signals, with content-only quantization recovered as an empty-graph special case. It separates graph construction from recursive partitioning and studies RecDMoN, based on differentiable graph pooling, and RQ-GAE, which adds graph-aware representations and reconstruction to residual quantization. The abstract reports improvements over collaborative-filtering-aware state-of-the-art methods on real-world datasets, with Hit@10 gains of up to 52%. — [Paper](https://arxiv.org/abs/2610.01533) · [DOI](https://doi.org/10.1145/3799682.3840883) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (Huawei Ireland Research Centre · CIKM 2026). Reading priority: Worth reading.

<a id="paper-2609-38646"></a>

- **Exploring Forum Post Retrieval with Generative Modeling**: The paper explores generative retrieval for Facebook Forum by transferring training signals from Facebook Groups and hierarchical semantic IDs learned from Facebook Feed. A 3B instruction-tuned language model generates item IDs from user context, while ablations examine SID construction, history composition and length, and user-profile features. — [Paper](https://arxiv.org/abs/2609.38646) (Meta; William & Mary · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-39319"></a>

- **Residual Trajectory Distillation for Generative Retrieval**: ResTD transfers residual-quantization trajectories from a frozen semantic-ID indexer into generative retrieval training. Residual-derived soft targets teach decoder states distinctions hidden by hard SID labels and information about later quantization decisions, while keeping the retrieval index and inference procedure unchanged. Multilingual e-commerce experiments show consistent gains over strong baselines and controlled soft-target alternatives. — [Paper](https://arxiv.org/abs/2609.39319) (Beihang University; Meituan · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2609-18148"></a>

- **LIGE-GR: A Smooth Leap from Ranking to Generative Recommendation in the LLM Era**: LIGE-GR upgrades an existing itemwise recommender into a listwise generation-and-evaluation system while preserving compatibility with its models, value functions and serving infrastructure. It provides an incremental route to sequence-level optimization in mature industrial recommendation systems. In Instagram Reels and Facebook Video experiments, the authors report time-spent gains of 1.14% and 0.72%, respectively, with modest additional inference resources. — [Paper](https://arxiv.org/abs/2609.18148) (Meta Platforms, Inc. · arXiv 2026). Reading priority: Read first.

<a id="paper-2610-02600"></a>

- **When History Misleads: Asymmetric Margin Supervision for Instruction-Guided LLM Generative Recommendation**: AIMS converts the effect of deleting misleading user-history events into request-specific ranking-margin targets, then learns them while retaining complete histories as input. An asymmetric auxiliary loss updates only the competitor score, leaving inference unchanged. Tests across six LLM backbones and three datasets report improved Recall and NDCG. — [Paper](https://arxiv.org/abs/2610.02600) (Meta; Duke University · arXiv 2026). Reading priority: Worth reading.

<a id="paper-2610-06590"></a>

- **SPRIG: Semantic-ID-enhanced Paths for Knowledge Graph-based Generative Recommendation**: SPRIG combines content-derived semantic IDs with knowledge-graph path reasoning. It trains a generative recommender on paths that end in quantized item tokens, seeking parameter sharing while retaining relational context. Movie and music experiments report competitive recommendation performance with fewer parameters and lower compute than prior generative models. — [Paper](https://arxiv.org/abs/2610.06590) · [DOI](https://doi.org/10.1145/3799682.3839870) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (Johannes Kepler University Linz; Albatross AI; Criteo AI Lab; Linz Institute of Technology · CIKM (Short) 2026). Reading priority: Worth reading.

<a id="paper-2609-15598"></a>

- **Self-Evolving Memory for Generative Recommendation**: LION addresses conflicts between heterogeneous preference changes during continual adaptation of a shared generative recommender. Sparse key-value memory isolates activated behavior patterns, and consolidation loss reinforces underrepresented changes. Experiments evaluate per-period and user/item-group behavior on real-world datasets. The design is useful for sparse adaptation, but the reported Amazon setup uses at most ten history items and does not demonstrate ultra-long-history scaling. — [Paper](https://arxiv.org/abs/2609.15598) · [DOI](https://doi.org/10.1145/3799682.3840721) · [Official venue](https://cikm2026.diag.uniroma1.it/program/) (National University of Singapore; Meta AI · CIKM 2026). Reading priority: Worth reading.

<a id="paper-2601-19501"></a>

- **Masked Diffusion Generative Recommendation**: MDGR replaces fixed-order semantic-ID generation with bidirectional masked diffusion. Parallel codebooks, interest-aware masking and a warm-up-to-parallel decoder improve retrieval quality while exposing a measured speed-quality tradeoff. Industrial A/B tests support practical use; the efficiency comparison is against its own serial decoder. — [Paper](https://arxiv.org/abs/2601.19501) (Alibaba International Digital Commerce Group; Wuhan University · RecSys (Industry) 2026). Reading priority: Worth reading.

<a id="paper-2610-10124"></a>

- **Training with Missed Targets in Generative Recommendation: Separating Supervision from Probability Competition**: The paper separates three effects of adding missed targets to generative-reranker training: candidate weighting, added supervision and probability competition. Matched losses show that competition can hurt returned-item ranking, motivating generator-specific validation before enabling candidate completion. — [Paper](https://arxiv.org/abs/2610.10124) (Independent Researcher; Zhejiang University · arXiv 2026). Reading priority: Read first.

<a id="paper-2610-07402"></a>

- **Rethinking Semantic ID Construction for Generative Recommendation: SimHash with Parallel Decoding and Semantic Alignment**: FLASH pairs training-free SimHash semantic IDs with parallel decoding and explicit semantic alignment. It argues that decoding mismatch and discretization loss explain hashing’s weakness, and reports competitive recommendation and cold-start performance without training a tokenizer. — [Paper](https://arxiv.org/abs/2610.07402) (University of Illinois Chicago; Amazon · NeurIPS 2026). Reading priority: Worth reading.

<a id="paper-2605-28888"></a>

- **Generative Spatiotemporal Intent Sequence Recommendation via Implicit Reasoning in Amap**: GPlan generates spatiotemporally feasible sequences of service intents. It distills explicit reasoning into reserved latent tokens and uses counterfactual preference optimization to make plans respond to changes in time and location. The paper reports offline evaluation and an Amap homepage A/B test. It offers a concrete route for compressing planning into a smaller serving model; this is intent-sequence recommendation, not a general CTR scaling law. — [Paper](https://arxiv.org/abs/2605.28888) (AMAP, Alibaba Group · RecSys (Industry) 2026). Reading priority: Unrated.

<a id="paper-2610-08136"></a>

- **Adapting Generative Recommenders for Multi-Turn Interaction**: INTEGER adapts a generative recommender to multi-turn feedback using a learned recommendation-routing token, history re-anchoring, and behavioral replay with instruction rehearsal. Experiments on Amazon Beauty and Toys support retaining recommendation accuracy while adding dialogue. The conversational data are synthetic; real-user interaction and attribute-aware rejection feedback remain limitations. The transferable question is how to add interaction without overwriting a learned history-to-item mapping. — [Paper](https://arxiv.org/abs/2610.08136) (National Taiwan University; Johns Hopkins University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-12977"></a>

- **Beyond Semantic IDs: Finite-Beam Reachability and Continuous-Query Generation in Generative Recommendation**: CQG replaces discrete semantic-ID beam expansion with a generated continuous retrieval query, either in one pass or through autoregressive residual refinement. On MovieLens-1M, Beauty, and Sports, it separates finite-beam target reachability from the ability to score every indexed item. CQG-Single beats the TIGER-style baseline in all seven MovieLens runs with 55.3% as many trainable parameters; stronger continuous-query expressiveness does not guarantee higher top-K recall, and full-rank SASRec remains strongest on Sports. Production latency and index-update costs are unmeasured. — [Paper](https://arxiv.org/abs/2610.12977) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-15864"></a>

- **Personalized LLM Recommendation with Semantic IDs: Autoregressive Beam Search vs. Multi-Token Prediction**: In a multitask streaming-media recommender, this study compares autoregressive semantic-ID beam search with parallel multi-token prediction strengthened by an auxiliary ranking loss. With four-code IDs and Qwen3 backbones, beam search performs better on most ranking and content-QA metrics and costs about 1/2.6 as much to train at 8B scale; parallel prediction retains the inference-throughput advantage. The result motivates measuring quality, training cost, and serving throughput together, without assuming the same trade-off for much longer IDs or different task mixtures. — [Paper](https://arxiv.org/abs/2610.15864) (Netflix · NeurIPS (Workshop) 2026). Reading priority: Unrated.

<a id="paper-2610-17368"></a>

- **HASTE: Hierarchical and Attribute-aware Supervision for Generative Recommendation**: HASTE adds hierarchical and item-attribute supervision to semantic-ID generative recommendation, aiming to reduce training effort and improve representations of infrequent items. Hierarchical loss supervises each ID level, while attribute losses preserve fine-grained semantics. Fashion and Amazon experiments report gains across item-frequency groups; the approximately 2x convergence improvement measures training steps to a validation-loss threshold, not a demonstrated 2x end-to-end wall-clock speedup. — [Paper](https://arxiv.org/abs/2610.17368) (Glance · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-17771"></a>

- **Many Right Answers, One Training Example: Removing Responder Noise from GRPO for LLM Recommenders**: When a recommendation request has several valid human replies, rewarding each generated list against one sampled reply adds responder noise. ReMaRk instead scores the list against the union of titles across replies and samples requests uniformly. Across seven backbones and three datasets, it reaches the validation recall of 2000 per-reply RL steps in 25–53% of those steps. In longer runs it is never significantly behind Rank-GRPO, but only four of seven pairs reach that baseline's best result with fewer GPU-hours. The evidence concerns LLM recommendation training, not online CTR gains. — [Paper](https://arxiv.org/abs/2610.17771) (Nanyang Technological University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-22797"></a>

- **Reasoning Reranking with Semantic IDs as the Sole Item Representation**: ReRankID tests whether reasoning rerankers can rank candidate slates from semantic IDs alone. Post-training remedies the tendency to copy input order; the strongest tested 8B model, trained with a graded ranking reward, matches strong text-reading LLMs whose prompts are about 20x longer. It retains gains with long histories, but its item descriptions remain less accurate. Compact-ID ranking therefore needs separate checks of ranking quality and explanation faithfulness. — [Paper](https://arxiv.org/abs/2610.22797) (Google; University of Toronto · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-26831"></a>

- **AGR: Agentic Generative Retrieval with Tool-Augmented Search**: AGR interleaves semantic-ID generation with on-demand feature acquisition. The request and decoded prefix guide when to call a tool, which feature to fetch and where to use it; training trajectories use feature applicability and information gain. The abstract reports gains on an industrial dataset, three public benchmarks and an online A/B test, without numerical effect sizes. The work addresses feature-use cost and relevance in generative retrieval. — [Paper](https://arxiv.org/abs/2610.26831) (Fudan University; Kuaishou Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-26105"></a>

- **Don't Rewrite the SID Map: Topology Preservation for Generative Retrieval in Dynamic E-Commerce Search**: The study links semantic-ID remapping to retrieval degradation using 67 days of e-commerce logs. Large beams conceal much of the damage: at beam size 1, mapping updates reduce HitRate by 41.78–62.05%. Preserving old-item IDs, inserting new items and warm-starting the model improves old- and new-item HitRate by 10% and 109% across two update cycles. A three-week TmallAPP A/B test reports UCTCVR +0.29% and GMV +1.16%. These findings support stable identifier topology in the tested dynamic retrieval setting. — [Paper](https://arxiv.org/abs/2610.26105) (Alibaba; Nankai University; University of Science and Technology of China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-25805"></a>

- **OneChord: Distill What You Rank, Recommend in One Pass**: OneChord uses the same learned, catalog-normalized fusion of semantic-ID and item-matching scores for supervision, refinement distillation and serving. A parallel decoder learns from refined targets on shared hard candidates so that inference needs one pass. Across six Amazon datasets, average Recall@5 and NDCG@5 gains over the strongest baseline are 6.30% and 7.12%; full-test generation is 1.04–1.18x faster than the fastest baseline. These are offline recommendation results, with no reported production CTR test. — [Paper](https://arxiv.org/abs/2610.25805) (University of Chinese Academy of Sciences · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-25093"></a>

- **Structure-Aligned History Learning with Subspace-Structured Semantic IDs for Generative Recommendation**: SAHL aligns history reconstruction with a balanced token–subspace–item hierarchy learned by semantic residual quantization. Predictive entropy emphasizes uncertain transitions, and a curriculum shifts training toward next-item prediction. On four Amazon Review categories, NDCG@10 improves by 18.6–30.0% over RPG and 2.7–6.0% over MHL. The evidence concerns code utilization and history-dependent offline recommendation, without demonstrated industrial latency or CTR gains. — [Paper](https://arxiv.org/abs/2610.25093) (Chongqing University; China Telecom; Institute of Automation, Chinese Academy of Sciences; University of Science and Technology Beijing; Unisound AI; Tianjin University; Minzu University of China; The Hong Kong Polytechnic University; Shandong Computer Science Center · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-27898"></a>

- **SPAR: Stepwise Personalized Autoregressive Recommendation with Prefix-Balanced Semantic IDs**: SPAR addresses irreversible branch errors and popularity-heavy paths in semantic-ID generation. Its PATH decoder retrieves prefix-relevant evidence from compressed user memories, while RQ-PIB balances interaction loads among sibling branches. On Youku production data, relative HitRate improves by 2.66% over the strongest baseline. A seven-day A/B test covering 10% of traffic reports watch time per user +3.95% and play conversion +3.38%. — [Paper](https://arxiv.org/abs/2610.27898) (University of Electronic Science and Technology of China; University of Science and Technology of China; HUJING Digital Media & Entertainment Group; Southwest Jiaotong University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-27232"></a>

- **Neighborhood-Aware Unlearning for Generative Recommendation**: Neighborhood-Aware Unlearning addresses collateral damage when shared semantic-ID tokens couple forgotten interactions to neighboring items. It explicitly controls probability mass in those neighborhoods alongside interaction-level unlearning. Across three datasets and four tokenizers, it moves spam-induced exposure toward a retrained reference while retaining more than 95% of retrained utility, and recovers neighborhood utility lost by forget-and-repair unlearning without reducing global utility. — [Paper](https://arxiv.org/abs/2610.27232) (BIFOLD; TU Berlin; University of Amsterdam · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-28568"></a>

- **Evolving Semantic Indexes for Generative Retrieval**: This framework uses a locally served 31B language model to evolve semantic-index programs and a 1M proxy decoder to evaluate designs before training a 1B generator. On NQ320K, jointly evolving ID construction and collision handling raises Recall@1 from 55.8% to 59.3% and Recall@100 from 85.8% to 90.6%. Proxy gains transfer reliably for semantic indexes, but not for training objectives or the full pipeline. — [Paper](https://arxiv.org/abs/2610.28568) (Santa Clara University; Coupang · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-29298"></a>

- **Generative Recommenders Forget the Long Tail: Restoring Memorization in Retrieval and Ranking**: CAPE addresses long-tail memorization lost by semantic-ID generative recommenders. A training-free co-occurrence candidate pool expands beyond beam-search results, and memorization-calibrated reranking preserves the generator’s top item. Experiments with two backbones on product and music recommendation improve tail retrieval and ranking. This complements generative generalization without retraining the generator; the abstract gives no numerical effect sizes. — [Paper](https://arxiv.org/abs/2610.29298) (University of Science and Technology of China; Independent Researcher · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-32098"></a>

- **From Item Scores to Semantic Tokens: Test-Time Collaborative Adaptation for Generative Recommendation**: TCBSA adapts generative retrieval at test time using a frozen discriminative recommender. It projects item scores onto shared semantic-ID edges and applies confidence-gated potentials before beam pruning. Full-catalog experiments improve retrieval with a favorable latency trade-off compared with widening the beam. The method adds collaborative evidence without retraining the generator; the abstract gives no numerical effect sizes. — [Paper](https://arxiv.org/abs/2610.32098) (Shenzhen Technology University; McGill University; Shenzhen University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-34764"></a>

- **SLIDE: Search-to-List Item Distillation for Single-Rollout Generative Retrieval**: SLIDE addresses weak greedy list generation by distilling offline item-level beam search into a single online trajectory. Teacher candidates are ordered by beam score and their semantic IDs concatenated as list-wise targets. On FORGE and Taobao Search, this improves single-pass retrieval, and stronger offline teachers exceed the beam-search reference. It separates teacher scaling from online deployment without claiming measured production speedups. — [Paper](https://arxiv.org/abs/2610.34764) (Zhejiang University; Taobao & Tmall Group of Alibaba · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-34157"></a>

- **LoopGR: Parameter-Efficient Scaling for Generative Recommendation via Recurrent Depth**: LoopGR increases generative recommendation depth without proportionally increasing parameters. A shared generative decoder alternates with a lightweight context updater, while recurrent trajectory self-distillation aligns predictions and evolution directions between high- and low-budget runs. Experiments outperform strong baselines and reduce model size by up to 52% relative to a representative encoder-decoder. The result concerns parameter-efficient scaling, not a quantified production latency gain. — [Paper](https://arxiv.org/abs/2610.34157) (Sun Yat-sen University; Tencent · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-33435"></a>

- **PinGER: Token-Efficient Generative Retrieval with Semantic IDs**: PinGER retains semantic-ID outputs while serving one token per history item. An asymmetric mask preserves the training function, goal-conditioned generation and diversity controls steer retrieval, and wide-beam serving resolves valid IDs through a local index. Deployment in Pinterest Related Pins increases fresh-Pin saves by 3.60% and overall saves by 0.62%, reduces end-to-end surface latency by 0.7%, and removes the replaced nearest-neighbor search cost. — [Paper](https://arxiv.org/abs/2610.33435) (Pinterest · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-32980"></a>

- **Separating Thinking from Spelling for Efficient Generative Recommendation**: Deco separates history reasoning from semantic-ID decoding: each history item becomes one fused token, a heavy backbone produces one next-item concept, and a lightweight cached decoder performs beam search. On seven recommendation datasets it matches or improves the compared models while delivering 3.2–8.6 times their throughput under a 50 ms p95 budget in a production-style pipeline. The result supports larger candidate pools and backbones through cheaper decoding; it is not an online business-lift claim. — [Paper](https://arxiv.org/abs/2610.32980) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36958"></a>

- **PailitaoMMSearch2.0 Technical Report: Scaling Generative Retrieval to Unified End-to-End Multimodal Search**: PailitaoMMSearch directly generates product semantic IDs from images and free-form instructions. It scales data workflows, shopping intents and deployment scenarios through continual pretraining, mixed-budget supervised fine-tuning and intent-balanced reinforcement learning with serving-aligned rollouts. A controlled online A/B test on Taobao Pailitao reports statistically significant gains of 17.90% in item page views, 27.04% in transactions and 8.94% in gross merchandise value. — [Paper](https://arxiv.org/abs/2610.36958) (Taobao & Tmall Group of Alibaba · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36763"></a>

- **The Vocabulary Is Already Here: Adapting Pretrained Interpretable Features for Generative Recommendation**: API reuses interpretable features from pretrained sparse autoencoders as a semantic-ID vocabulary without training a new vocabulary. Its IDs retain feature indices and relative strengths; a semantic prediction adapter jointly predicts both to score items from user histories. Feature contributions explain candidate-score differences. Experiments report competitive recommendation across backbones and decoding schemes while preserving item distinctions under compact token budgets. — [Paper](https://arxiv.org/abs/2610.36763) (Central South University; The Hong Kong University of Science and Technology (Guangzhou); Hong Kong Polytechnic University; Queen Mary University of London; Microsoft · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-37286"></a>

- **LESSRec: Level-Specific History Modeling for Semantic ID-Based Recommendation**: LESSRec encodes semantic-ID history separately by quantization level and restricts historical token attention to the target level. A second cross-attention branch accesses chronological item-level semantics to complement the level-specific context. LESSRec+ uses separate level encoders at the same total parameter count to reduce encoder computation. Three datasets and three tokenizers support recommendation effectiveness and the computational benefits of LESSRec+. — [Paper](https://arxiv.org/abs/2610.37286) (Chongqing University; Griffith University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36973"></a>

- **KL-MOPD: Discrepancy-Aware Multi-Objective On-Policy Distillation for Generative Recommendation**: KL-MOPD distills single-objective teachers into a multi-objective generative recommender, weighting each teacher at each token by the initial student-teacher KL divergence. This prioritizes harder-to-distill objectives with one-time calibration and negligible training overhead. The paper proves improvement over vanilla multi-objective on-policy distillation under stated mild conditions and reports individual and joint objective gains on public benchmarks, a billion-scale industrial dataset and online advertising tests. — [Paper](https://arxiv.org/abs/2610.36973) (Zhejiang University; Alibaba Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-37584"></a>

- **REGER: Modeling inter-item Relations with Semantic IDs for Generative Recommendation**: REGER combines semantic-neighbor SID pretraining, global and SID-boundary local attention, and teacher-guided preference distillation. The v4 abstract explicitly describes renormalizing generator probabilities over legal next tokens before matching teacher conditional preferences along the ground-truth SID path, alongside cross-entropy. Real-world dataset experiments report gains over generative recommendation baselines while retaining efficient inference. This clarifies how distillation respects the identifier tree; it does not by itself establish a new numerical gain over earlier versions. — [Paper](https://arxiv.org/abs/2610.37584) (University of Electronic Science and Technology of China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2602-05945"></a>

- **AgenticTagger: Structured Item Representation for Recommendation with LLM Agents**: AgenticTagger addresses uncontrolled, high-cardinality item descriptors by building a hierarchical vocabulary and assigning its descriptors to items with LLMs. An architect model refines the vocabulary using annotator-agent feedback. Public and private evaluations report improvements across generative and term-based retrieval, ranking and critique-based recommendation. — [Paper](https://arxiv.org/abs/2602.05945) · [Proceedings](https://aclanthology.org/2026.findings-emnlp.2069/) (Google; Google DeepMind; University of California San Diego · Findings of EMNLP 2026). Reading priority: Unrated.

<a id="paper-2610-39984"></a>

- **R2QRec: Learning Recommendation Queries from Retrieval Feedback**: R2QRec trains a recommendation-query generator while keeping the retriever and item index fixed. Queries that retrieve observed items provide supervised targets; subsequent policy refinement uses item log-rank in fused results with a KL constraint. Experiments on three public datasets report leading overall performance among evaluated methods, suggesting a way to improve generated queries without rebuilding the retrieval system. — [Paper](https://arxiv.org/abs/2610.39984) (Kuaishou Technology; Hong Kong Baptist University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-39470"></a>

- **RoFiGR: Coarse Routing, Fine Refinement via Level-Adaptive Distillation in Multimodal Generative Recommendation**: RoFiGR targets early routing errors in multimodal semantic-ID recommendation. It aligns coarse code representations with collaborative item embeddings and uses a sequential teacher to supervise valid generation branches, combining fixed coarse-level weights with bounded adaptive adjustments. Results on Instruments, Arts, and Games improve all five reported ranking metrics over evaluated external baselines, with corrected five-seed tests supporting the main NDCG@10 gains. It offers a design for preserving collaborative preferences during coarse-to-fine generation. — [Paper](https://arxiv.org/abs/2610.39470) (Beijing University of Posts and Telecommunications; Kuaishou Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-36954"></a>

- **When Diffusion Recommenders Stop Sampling: Preserving Generative Diversity**: DARTS separates representation learning, diffusion modeling, and discrete ranking to preserve alternative next-item samples. It freezes the latent space before diffusion training and postpones ranking supervision until decoding, addressing collapse associated with jointly learning representations and the denoiser or applying discrete losses inside denoising trajectories. On three Amazon Reviews 2023 categories, it reports greater sampling diversity and stronger ranking metrics than evaluated baselines. Aggregating several samples further improves ranking at a fixed slate size, suggesting a recommendation-specific way to use additional inference compute. — [Paper](https://arxiv.org/abs/2610.36954) (Criteo AI Lab; Sorbonne Université; CNRS; ISIR · arXiv 2026). Reading priority: Unrated.

<a id="paper-2610-34700"></a>

- **DPE-Rec: Diversity-Preserving and Efficient Diffusion Language Model Recommendation for Bundle Construction**: DPE-Rec uses diffusion language models to complete partially observed item bundles. Semantic-fork-aware GRPO prioritizes decisions that determine different bundle compositions, while pseudo-trajectory distillation concentrates training on states reached by high-quality decoding so more tokens can be revealed per step. Experiments report improved bundle recommendation, and a fast variant averages 25.6 times faster inference than evaluated generative recommenders with little quality loss. The evidence concerns bundle construction, offering a way to trade denoising steps against recommendation diversity and quality rather than a validated CTR speedup. — [Paper](https://arxiv.org/abs/2610.34700) (Arizona State University; Stevens Institute of Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-01136"></a>

- **SIDRec: End-to-End Semantic ID Representation and Modeling for Recommendation**: SIDRec jointly learns content and collaborative semantic IDs with recommendation supervision. Self-updating representation fusion and an MMoE-inspired differentiable-quantization objective address semantic and training-objective mismatch; three public datasets show AUC and GAUC improvements, with up to 5.15% relative gains over the strongest baselines. — [Paper](https://arxiv.org/abs/2611.01136) (The Hong Kong Polytechnic University; University of Electronic Science and Technology of China; Southwest Jiaotong University; Kuaishou Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-01072"></a>

- **Where Beam Search Loses Top-Ranked Items:First-Step Coverage in Generative Recommendation**: A controlled TIGER study finds that exact top-10 paths lost by beam search are first pruned at the initial semantic-ID step in six tested settings. Reallocating capacity to that step reproduces Beam-100 output at a nominal budget of 151 rather than 301, while matched-output decoder latency improves by only 6.35–6.39%. — [Paper](https://arxiv.org/abs/2611.01072) (Ant Group; Independent Researcher · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-00323"></a>

- **Beyond Semantic IDs: Atomic Creator Tokens for Large-Scale Generative Recommendation**: Atomic Creator Token assigns each creator a unique, end-to-end-trained vocabulary token instead of a frozen quantized semantic ID. A controlled production-data comparison reports a 19.8-point Recall@15 gain and about 2.7× lower per-user latency; public-data gains require enough training examples per creator, and online metrics are reported as directionally positive. — [Paper](https://arxiv.org/abs/2611.00323) (Meta · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-02981"></a>

- **Utility-Aware Generative Recommendation: Utility-Enriched Semantic Codes and Utility-Guided Decoding**: UAGR incorporates post-exposure utility into semantic codes and beam scoring without increasing semantic-ID length or vocabulary size. Incremental utility updates and utility-guided decoding aim to retain valuable candidates early; the authors report full Kuaishou deployment and a 0.206% online watch-time increase. — [Paper](https://arxiv.org/abs/2611.02981) (Kuaishou Technology · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-05799"></a>

- **Item Representations Matter: Bridging Hard Semantic IDs and Soft Prototype Mixtures for Generative Retrieval**: CAP-Mix gives continuous generative retrieval shared item structure without a hard discrete bottleneck. Each item combines a soft mixture of shared prototypes with an item-specific vector; assignments, prototypes and vectors train jointly and remain soft at inference, with optional semantic-ID priors or content initialization. Matched comparisons examine sparse Amazon and Steam settings. Across six benchmarks the authors report average HR@5 and NDCG@5 gains of 6.9% and 13.6% over each metric's best evaluated baseline, with throughput depending on the discrete baseline. — [Paper](https://arxiv.org/abs/2611.05799) (Meta; Texas A&M University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-07866"></a>

- **Do Recommenders Need to Think in Words? Latent Reasoning for Efficient LLM-Based Recommendation**: LatentRec moves recommendation reasoning supervision into training to avoid generating extra reasoning tokens at inference. A 2.5M-parameter module iterates over the LLM hidden state, aligns hidden states with input embeddings and supervises each step against the first target semantic-ID token. The module is discarded at deployment. On three Amazon benchmarks, HR@10 improves by 4.0–5.0% relative to a CoT-distilled baseline, with 18.3x lower latency at batch size 1. The useful design is training-only intermediate supervision; the latency result does not establish industrial batched throughput. — [Paper](https://arxiv.org/abs/2611.07866) · [DOI](https://doi.org/10.1145/3799682.3840048) (Tencent · CIKM (Short) 2026). Reading priority: Unrated.

<a id="paper-2611-07425"></a>

- **BRIDGE: Bridging the Semantic Quantization Gap for Generative Recommendation**: BRIDGE addresses the semantic information lost when a generative recommender sees only discrete semantic IDs. It supplies frozen codebook centroids as reasoning anchors, distills neighborhood structure through a privileged EMA teacher and allocates more recurrent computation to difficult early ID levels. Across three Amazon benchmarks, average Recall@10 and NDCG@10 improve by 10.9% and 9.7% over the strongest baseline. A one-week, 5%-traffic e-commerce advertising A/B test reports a 0.65% eCPM gain. The method suggests preserving quantizer geometry and varying compute by ID depth; the abstract gives no matched-budget efficiency result. — [Paper](https://arxiv.org/abs/2611.07425) (Kuaishou Technology · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-06323"></a>

- **Generative Retrieval under Real-Time Supply Constraints in Local Commerce**: This retrieval pipeline constrains semantic-ID generation to a request-time snapshot of serviceable local merchants. Eligible IDs are compiled into a compressed sparse row prefix index, overlapped with model prefill and shared across beams while preserving original-model probabilities for legal expansions. A matched-beam daily-constraint case reduces filtered merchants from 170/299 to 29/299; remaining distance violations motivate request-specific constraints. A separate, different-host test with 30,000 entries adds 0.6 ms of service-side latency, excluding additional client costs. The implementation informs dynamic constrained retrieval, but validity is snapshot-relative and compute savings at matched retrieval quality are not established. — [Paper](https://arxiv.org/abs/2611.06323) (Rajax Network Technology (Taobao Shangou of Alibaba) · arXiv 2026). Reading priority: Unrated.

<a id="paper-2608-24034"></a>

- **TAGR: Temporally Adaptive Generative Recommendation for Industrial Live-Streaming Advertising**: TAGR adapts generative recommendation to rapidly changing live-stream ads at three levels: refreshed semantic-collaborative item IDs, multi-timescale user-intent modeling, and intermittent on-policy preference optimization interleaved with supervised training. A production deployment reports 8.5% higher live-room entry rate, 7.4% higher shopping-cart click rate and 16.1% higher revenue versus its production baseline. The method illustrates how token freshness and optimization cadence can be coordinated in industrial generative recommendation. — [Paper](https://arxiv.org/abs/2608.24034) (Kuaishou; Tsinghua University · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-07588"></a>

- **What Gets Hacked in a Collaborative Reward for LLM Recommenders: The Part That Does Not Depend on the User**: The study diagnoses exposure collapse when collaborative-filtering scores reward an LLM recommender during reinforcement learning. It separates an item’s average score across users from its user-specific residual, then centers or standardizes the reward per item. Controlled experiments on two datasets with two identifier schemes yield up to 9.8 times as many distinct top-ranked items as the uncorrected reward while retaining comparable ranking accuracy. The result offers a concrete reward-design check for generative recommendation, rather than a model-scaling law or an industrial deployment result. — [Paper](https://arxiv.org/abs/2611.07588) (University of California, San Diego; Google; University of Virginia; University of Melbourne; University of California, Davis · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-08790"></a>

- **SteerGR: Steering Generative Recommendation via Sparse Autoencoders for Controllable Game Discovery**: SteerGR makes generative game recommendations controllable through sparse-autoencoder features. It first grounds human-readable play concepts, then finds associated internal features and selects them by their measured steering effect. Amplifying or suppressing selected features changes recommendations without retraining the recommender. Experiments use two industrial generative models on a real game dataset and show movement toward or away from target concepts. This adds a concept-level control interface to a shared recommendation model; it does not establish a scaling law or an online business lift. — [Paper](https://arxiv.org/abs/2611.08790) (Sungkyunkwan University; Roblox · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-09006"></a>

- **Rethinking Latent Reasoning for Generative Recommendation: Beyond Teacher-Generated CoT and Recurrent Hidden-State Feedback**: PHiT reduces two costs of latent reasoning for recommendation: teacher-generated chain-of-thought supervision and recurrent hidden-state feedback. It derives semantic targets directly from cached sparse item encodings in observed histories, then supervises distinct thought-token states. All thought tokens enter a single causal prefill as ordinary input IDs. Supervised fine-tuning outperforms the compared baselines on four recommendation benchmarks, with training time comparable to the recommendation-only thought-token baseline. The useful design choice is to align intermediate supervision with available history while retaining a conventional inference interface. — [Paper](https://arxiv.org/abs/2611.09006) (Beihang University; Baidu · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-11549"></a>

- **Not All Branches Are Equal: Adaptive Semantic ID Construction for Generative Recommendation**: Adaptive Silhouette Tree constructs semantic IDs as hierarchical paths whose tokens depend on their prefixes. Instead of a fixed branching factor, top-down clustering selects each node’s branching count using the silhouette coefficient; constrained variants maintain minimum probability mass to strengthen long-tail supervision. The authors report improvements over strong baselines on five Amazon Review datasets. The transferable design insight is to adapt identifier capacity to local item structure before scaling a generative recommender, rather than assume fixed-codebook quantization matches every region of the catalog. — [Paper](https://arxiv.org/abs/2611.11549) · [Venue](https://recsys.acm.org/recsys26/session-1/) · [DOI](https://doi.org/10.1145/3773078.3831756) (Ben-Gurion University of the Negev · RecSys 2026). Reading priority: Unrated.

<a id="paper-2611-12180"></a>

- **TS-GEAR: Taobao Shangou GEnerative Ad Retrieval**: TS-GEAR addresses delivery-range validity and set-level value in generative ad retrieval. Geographic prefixes and semantic suffixes make reachability part of the identifier target; query-and-location-conditioned attention selects user-history signals, while group marginal policy optimization discourages redundant candidates through group rewards. The authors report deployment of a 0.1B model on over 150 million daily Taobao Shangou queries, with ad impressions and revenue increasing by 3.8% and 4.2%. It is a concrete industrial recipe for building location constraints and candidate-set value into generative retrieval. — [Paper](https://arxiv.org/abs/2611.12180) (Alibaba Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2608-10187"></a>

- **ConnectionMind: Leveraging Social Networks and Large Language Models for Personalized Recommendation at Meta**: ConnectionMind models users, items, friends, groups and creator pages as a heterogeneous graph, and uses an LLM policy to reason over paths from users to candidate items. Supervised learning on interaction trajectories initializes the policy before reinforcement-learning refinement. The authors report gains over representative baselines and a 0.43% video-watch-time improvement in a Meta production A/B test. Its relevance is integrating social-graph structure into reasoning-based recommendation at production scale, with staged policy training providing a concrete implementation path. — [Paper](https://arxiv.org/abs/2608.10187) · [Venue](https://cikm2026.diag.uniroma1.it/cikm-program/CIKM2026_program.html) · [DOI](https://doi.org/10.1145/3799682.3840157) (Meta Platforms, Inc.; Michigan State University · CIKM (Applied) 2026). Reading priority: Unrated.

<a id="paper-2609-14493"></a>

- **VARG: Value-Aware and Ranking-Aligned Generative Retrieval for Dynamic E-commerce Search**: VARG generates candidates directly for an existing final ranker in Tmall search. Semantic prefixes plus a value-ordered final token encode item addresses; staged supervised training and prefix-aware group-relative optimization align generation with relevance, personalization and business value. Daily item/model updates preserve existing addresses. The authors report a 14-day A/B test on 20% of traffic with 1.45% higher GMV, 0.22% higher per-user IPV and 0.31% higher PCTR. It illustrates how ranking-aligned generative retrieval can retain stable identifiers as the product catalog changes. — [Paper](https://arxiv.org/abs/2609.14493) (Taobao & Tmall Group of Alibaba; University of Science and Technology of China; Nankai University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-10285"></a>

- **FAIDER: Fairness-Aware Item-Level Decoding for Large Language Model Recommenders**: FAIDER controls semantic disparities in LLM recommendations by selecting complete item candidates without requiring model weights or full-vocabulary logits. An empirically calibrated threshold defines violations; decoding uses hard filtering or a feedback-adjusted soft penalty. Recommendation experiments find better measured fairness and ranking quality than the evaluated prompt-repair baselines. Its theoretical violation-rate guarantee requires uniform enforceability. This provides a controllable list-construction mechanism for generative recommenders, rather than evidence of a scaling law or lower serving cost. — [Paper](https://arxiv.org/abs/2611.10285) (University of Illinois Urbana-Champaign · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-16395"></a>

- **TriGen: A Generative Paradigm for Trigger-Induced Recommendation**: TriGen adapts generative recommendation to feeds opened immediately after a user clicks an item. It re-encodes recent history with calibrated trigger injection, uses a dynamic gate to balance persistent preferences and immediate intent, and applies position-specific guidance during semantic-ID decoding. Offline comparisons and online A/B tests across six country markets report gains, followed by production deployment. This provides a mechanism for conditioning a shared generative recommender on short-lived intent; it does not establish a model-size scaling law. — [Paper](https://arxiv.org/abs/2611.16395) (Alibaba International Digital Commerce Group; Nankai University; Independent Researcher · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-16159"></a>

- **From Tokens to Behaviors: Rethinking Generative Recommendation for User Trajectory Prediction**: TraGR predicts future user interactions at the behavior level: semantic-ID tokens are generated in parallel within an interaction, while recurrent states model transitions between behaviors. Probability-weighted feedback preserves information about alternative items, and trajectory learning uses collaborative transition signals and later credit assignment on model-generated sequences. Four public datasets show gains across prediction horizons. The architecture separates within-item decoding from between-behavior evolution, offering a design for efficient trajectory generation without an established online serving gain. — [Paper](https://arxiv.org/abs/2611.16159) (Tongji University; The Chinese University of Hong Kong; Kuaishou Technology; Fudan University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-15445"></a>

- **ReAlign: Reward-Guided Preference Alignment for Generative Re-Ranking**: ReAlign couples a candidate-aware autoregressive reranker with a listwise reward model. The reward separates position-wise exposure from item value across engagement objectives. Supervised training first learns from logged lists, then reward-guided post-training aligns both generation distributions and ranking preferences using standardized within-pool rewards. Offline comparisons report improvements over evaluated baselines. The contribution is connecting list generation to an explicit utility signal, which can inform generative ranking systems; online business gains are not established. — [Paper](https://arxiv.org/abs/2611.15445) (Intuit Credit Karma · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-15426"></a>

- **SimRec: Learning to Search, Ask, and Recommend from Simulated Interaction**: SimRec trains the complete search, clarification and recommendation policy of a tool-using agent with reinforcement learning. A task-conditioned simulator supplies feedback, and trajectory rewards include retrieval quality, valid tool use and the final hit; target injection is used only during training to address sparse successes. ESCI and Amazon C4 experiments improve a Qwen3-4B agent over its untrained counterpart and evaluated alternatives. This suggests a way to spend model capacity on useful interaction behavior, but simulated feedback and offline ranking gains are not live-user evidence. — [Paper](https://arxiv.org/abs/2611.15426) (Zhejiang University; Tsinghua University; Hikvision Research Institute · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-22838"></a>

- **Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation**: Across five datasets, RL post-training improves small-K hit rates but reduces recall when generative recommenders supply hundreds of candidates. Controlled experiments attribute this to negative-advantage penalties on plausible sampled alternatives under single-next-item supervision. Out-of-rollout anchoring preserves the supervised model’s ordering outside sampled candidates and restores recall while retaining top-list gains. For scalable recommendation pipelines, the lesson is to evaluate candidate coverage alongside top-rank accuracy; evidence is from the studied datasets and RL settings. — [Paper](https://arxiv.org/abs/2611.22838) (The Hong Kong University of Science and Technology; Trip.com Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-22410"></a>

- **More Than a Score: Reinforcement Learning with Verbalized Feedback for Generative Recommendation**: VerRec augments scalar-reward RL with personalized verbal feedback from a user simulator. Original and feedback-refined candidates are optimized together with group-relative policy optimization; the simulator is used only during training. Experiments with two generative recommendation backbones on three Amazon review datasets report improved accuracy and ranking quality. It suggests enriching training-time exploration without adding the simulator to the serving path, but does not establish industrial latency or CTR gains. — [Paper](https://arxiv.org/abs/2611.22410) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-19742"></a>

- **Exploration of Reinforcement Learning in Generative Recommendation Models**: GBPO diagnoses dead-gradient regions, oversized negative updates and weak confidence sensitivity in ratio-based RL objectives for generative recommendation. Stop-gradient normalization keeps both positive and negative logit updates bounded and makes updates vanish as the policy becomes confident in the appropriate direction. The evaluated settings show competitive recommendation quality with more stable training. Its relevance to scaling is a training-stability mechanism for recommendation post-training, not a demonstrated scaling law. — [Paper](https://arxiv.org/abs/2611.19742) (University of Science and Technology of China; Kuaishou; Unaffiliated · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-19320"></a>

- **Keep it Simple! A Multiple-Choice Task can Benefit Generative Recommendation**: This work adds a multiple-choice auxiliary task to semantic-ID generative recommendation so training explicitly learns relative rankings between positive and negative candidates. Task identifiers and candidate construction provide the additional supervision with little architectural adaptation. On four public benchmarks, the method improves TIGER’s NDCG@10 by 4.9–79%. It offers an objective-level route to improving generative retrieval, with gains limited to the evaluated model and datasets rather than industrial CTR evidence. — [Paper](https://arxiv.org/abs/2611.19320) (National Taiwan University; Coupang · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-23710"></a>

- **CONCORD-Rec: Catalog-Conditioned Modality Utility for Semantic-ID Diffusion Recommendation**: CONCORD-Rec uses counterfactual utility over feasible catalog partitions to supervise modality gates in a semantic-ID diffusion recommender. Bounded modality residuals augment a behavioral denoiser, with an explicit behavioral fallback when content is unreliable. The abstract reports ranking improvements under missing, degraded and conflicting modalities, plus quality-latency gains in a controlled decoding sweep. For scalable recommendation, the useful idea is to allocate multimodal information by its contribution to candidate discrimination rather than by token changes alone. — [Paper](https://arxiv.org/abs/2611.23710) (Tencent; University of Chinese Academy of Sciences; Beijing University of Posts and Telecommunications · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-21441"></a>

- **Learning to Reason with Predictive Gains for Generative Recommendation**: GainReason measures each reasoning sentence by the change it induces in the target semantic-ID log-likelihood. These predictive gains provide sentence-level policy rewards, with a custom causal-attention mechanism for efficient computation and an auxiliary task that improves reasoning-conditioned prediction. Experiments on three public benchmarks report gains over competitive generative-recommendation baselines. It suggests training recommendation reasoning with signals tied to item prediction, instead of relying only on final-output rewards. — [Paper](https://arxiv.org/abs/2611.21441) (Renmin University of China; University of International Business and Economics; Alibaba International Digital Commercial Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-25256"></a>

- **LQ-Rec: Late Quantization for Sequential Recommendation**: LQ-Rec keeps sequence encoding and scoring continuous and quantizes only the item side into semantic IDs, avoiding autoregressive code generation. Its error decomposition and pairwise ordering analysis connect quantization to ranking loss. Across four public benchmarks, longer IDs improve quality, and one model supports different compression budgets without retraining. The transferable idea is to decouple representation learning from storage precision when scaling recommendation retrieval. — [Paper](https://arxiv.org/abs/2611.25256) · [Conference](https://www3.cs.stonybrook.edu/~icdm2026/PosterwDemo/list.htm) (Toyota Motor North America; University of California San Diego · ICDM 2026). Reading priority: Unrated.

<a id="paper-2611-25738"></a>

- **CACO: Coverage-Aware Coordinated Optimization for Continuous Generative Retrieval**: CACO coordinates queries from frozen flow-matching or diffusion retrievers to cover complementary items under a fixed budget. In v3, the problem statement distinguishes overlap from uncoordinated sampling and relevance drift from diversity-only guidance. The method uses retrieval frequencies from reference queries as a relevance proxy and counterfactual single-query replacement to estimate marginal coverage. It reports recall improvements in all 30 offline backbone–dataset combinations, and up to 23.7% and 23.9% gains in Recall@100 and Recall@400 over the strongest baseline with 0.5–3.0% more inference latency on the evaluated public and industrial benchmarks. It motivates reducing redundant retrieval before increasing the query budget. — [Paper](https://arxiv.org/abs/2611.25738) (Hunan University; Huazhong Agricultural University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-36946"></a>

- **MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services**: MT-STAR builds semantic identifiers with both behavioral co-interest and geographic proximity, aligns context tokens through progressive training, and uses beam-guided preference optimization to incorporate request-specific accessibility. Relative to conventional dense retrieval, offline Order-Recall@30 increased by 35.79%; adding the geographic penalty reduced out-of-range top-30 candidates from 6.43% to 2.57%. The online control comparison showed a 0.26% relative UV_CTCVR lift. The reported deployment is Meituan hotels. — [Paper](https://arxiv.org/abs/2611.36946) (Meituan · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-37093"></a>

- **Bidirectional Across Items, Sequential Within IDs: Hierarchy-Preserving Masked Discrete Diffusion for Generative Recommendation**: HPD allows bidirectional interactions across item semantic IDs while preserving coarse-to-fine dependency within an item: each masked ID contains an observed prefix and masked suffix. A staged recipe first learns new token parameters, then updates the entire network. In the evaluated three domains, final checkpoints improved Hit Rate and NDCG over corresponding autoregressive models at all reported cutoffs; the 8B LLaDA version was best or tied-best across 18 metric–domain pairs. The factorization is promising for generative retrieval; no online or serving result is stated. — [Paper](https://arxiv.org/abs/2611.37093) (Meta; University of Illinois Urbana-Champaign · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-41409"></a>

- **LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation**: LAMP scores each candidate’s complete semantic ID under multiple learned intent slots in one forward pass, then pools the scores, preserving dependence among the codes within an item. Training-only language alignment helps the slots specialize. Across three Amazon domains and three seeds, NDCG@10 improved 25.0–29.9% over RPG. With the same Qwen3-0.6B backbone, single-request p95 latency was 4.7–11.9× faster than MiniOneRec-SFT-AR. The transferable idea is parallel whole-ID scoring; these are benchmark results, not production ranking gains. — [Paper](https://arxiv.org/abs/2611.41409) (The Hong Kong University of Science and Technology; Trip.com Group · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-40810"></a>

- **Omni-SID: Preserving Cross-Modal Retrieval Through Semantic Tokenization for Generative Recommendation**: Omni-SID learns discrete codes over frozen multimodal embeddings by combining reconstruction, preservation of query margins near retrieval boundaries, and coarse-prefix agreement gated by shared evidence. A deterministic pairwise margin condition characterizes when top-k order survives quantization. One code assignment supports several downstream retrieval and ranking consumers. Evaluation uses matched code budgets to separate tokenizer retention from upstream representation gains; production benefits are not established. — [Paper](https://arxiv.org/abs/2611.40810) (ByteDance; Tencent; University of Chinese Academy of Sciences; Beijing University of Posts and Telecommunications · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-40349"></a>

- **Does Positional Encoding Matter for Semantic ID-based Generative Recommendation?**: SimPos separates two structures flattened by semantic-ID generation: the chronological order of interactions and the residual-quantization hierarchy within each item. Separate attention biases model these axes without adding trainable parameters. Across four recommendation datasets with multiple backbones and residual tokenizers, Recall@5 improved by up to 24.88% relative to the tested positional encodings. This motivates preserving item-level code structure when adapting Transformer position schemes to recommendation. — [Paper](https://arxiv.org/abs/2611.40349) (University of Illinois Chicago; Amazon; Stanford University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-01219"></a>

- **Structure Diffusion Quantization: Learning Stable Coarse-to-Fine Semantic IDs for Generative Recommendation**: SDQ interprets quantization stages as graph diffusion at different time steps. Dirichlet energy characterizes the shared information at each level, while structural priors and forward–backward consistency guide coarse-to-fine semantic IDs. SDQ-KMeans and SDQ-VAE improve hierarchy, optimization stability and downstream recommendation relative to their respective residual-quantization counterparts. This addresses reproducibility and code structure in generative recommendation; the abstract does not quantify the gains. — [Paper](https://arxiv.org/abs/2612.01219) (East China Normal University; Ant Group · KDD 2027). Reading priority: Unrated.

<a id="paper-2612-01572"></a>

- **Semantic IDs Are Interfaces: Stability-Constrained Evolution for Continual Generative Recommendation**: SCOPE treats refreshed semantic IDs as migration candidates and selects only a budgeted subset, balancing recommendation utility with changes to the model’s token interface. It supports drift-based and teacher-rank-aligned utilities. On continual Amazon benchmarks, it improved H@10 and N@10 over full migration across evaluated dataset-period comparisons, with up to 82.7% less support-weighted code churn and 57.2% less test-sequence position perturbation. This offers explicit stability controls for evolving generative catalogs; these are benchmark results. — [Paper](https://arxiv.org/abs/2612.01572) (The University of British Columbia; The Hong Kong Polytechnic University; The Hong Kong University of Science and Technology; The University of Hong Kong · KDD 2027). Reading priority: Unrated.

<a id="paper-2612-01649"></a>

- **Aligning Where It Matters: Critical-Branch Preference Optimization for LLM-based Generative Recommendation**: CB-DPO applies preference supervision at the first semantic-ID position where a preferred and rejected item diverge, avoiding interference from suffix-token margins and gradients. Its theoretical guarantee concerns an increase in this critical-branch margin, not ranking metrics. Experiments on KuaiRec and KuaiRand-1K support the approach with both LLM-based and LLM-free generative recommenders. It suggests aligning training supervision with the early code decisions that determine item semantics. — [Paper](https://arxiv.org/abs/2612.01649) (Renmin University of China; Tencent · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-03251"></a>

- **Hierarchical Conditional Transition Memory for Generative Recommendation**: HCTM separates reusable semantic-token transitions from history-dependent preference inference. Encoder-side item-internal memory and decoder-side prefix-conditioned memory are retrieved and fused through contextual residual gates. Experiments on three recommendation benchmarks report stronger results and faster training convergence. This offers an explicit reuse mechanism for generative recommendation; the abstract gives no numerical speedup. — [Paper](https://arxiv.org/abs/2612.03251) (University of Science and Technology of China; Beijing University of Posts and Telecommunications; Shanxi University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-04884"></a>

- **Beyond Late Fusion: Reciprocal Critique and Revocable Decoding for Multimodal Generative Recommendation**: RECAP adds a 6.1M-parameter correction module to compatible frozen multimodal generative recommenders. Reciprocal critique locates a first divergence, abstains when no alternative is supported, or revokes and repairs a suffix; native rescoring keeps candidates within the original fixed beam. Across three backbones and three Amazon categories, relative NDCG@10 improves by 4.4–5.7% while retaining over 98.9% of native top-10 hits. It suggests targeted correction under fixed search budgets, without demonstrating online ranking gains. — [Paper](https://arxiv.org/abs/2612.04884) (Beijing University of Posts and Telecommunications; Kuaishou Technology · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-01761"></a>

- **BASIS: Bridging Hard and Soft Semantic IDs for Graph-based Recommendation**: Semantic Identifiers (SIDs) quantize item representations into discrete code sequences, while Knowledge Graphs (KGs) encode explicit relational item semantics via entity-relation triples. BASIS proposes a KG-guided hierarchical SID framework that first learns residual discrete codes from item content regularized by shared-entity consistency and graph-level alignment from observed KG structures. Next, BASIS converts selected hard codes into typed item-to-code graph edges initialized with frozen pretrained codebook vectors, while simultaneously adapting a parallel codebook copy via a differentiable SoftSID pathway to inject residual semantic item features under recommendation supervision. Experiments on MIND-F, Alibaba-iFashion-small, and KGRec-Sound demonstrate consistent accuracy gains across three knowledge-aware recommendation backbones under both sparse and dense KG coverage. — [Paper](https://arxiv.org/abs/2612.01761) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-41084"></a>

- **Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation**: Generative recommenders map catalog items to discrete Semantic Identifiers (SIDs) and retrieve candidate items by autoregressively predicting symbol sequences from user interaction histories. Jev-GR takes historical SIDs, item text descriptions, and the current SID prefix as inputs into a Qwen large language model (LLM) backbone with an OpenJev-initialized adapter, using a depth-specific projection to score catalog-valid next symbols from a shared prefix state. Supervised fine-tuning averages target loss strictly across prefix positions with competing continuations, and beam search ranks unseen items via cumulative path log probabilities. On Amazon Industrial and Scientific and Tools and Home Improvement 5-core benchmarks, Jev-GR achieves Recall@20 of 0.0893 and 0.0453 versus 0.0721 and 0.0349 for the strongest baselines, with ablations confirming Recall and Normalized Discounted Cumulative Gain (NDCG) drops under adapter freezing or full-length loss normalization. — [Paper](https://arxiv.org/abs/2611.41084) (Affiliation: College of Computer Science and Technology, Tianjin University, Tianjin 300354, China; Affiliation: College of Computer Software, Tianjin University, Tianjin 300354, China; Affiliation: Key Laboratory of Water Big Data Technology of Ministry of Water Resources, Nanjing 211100, China; Affiliation: The College of Computer Science and Software Engineering, Hohai University, Nanjing 211100, China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-40864"></a>

- **Codebook-Based Semantic IDs in Generative Recommendation: Enabling Interface, Emerging Bottleneck**: Codebook-based Semantic Identifiers (SIDs) quantize continuous item embeddings into short discrete code sequences, converting large-catalog recommendation retrieval into low-cardinality sequence generation. This perspective study examines the canonical two-stage pipeline—item tokenization via Residual Quantized Variational AutoEncoders (RQ-VAE) or K-means variants followed by autoregressive generator training—and identifies five structural bottlenecks: stage-wise objective mismatch, similarity-sharing versus item-identity tension under head-tail skew, static code degradation under catalog drift, large language model (LLM) alignment overhead, and production serving constraints. The authors argue that SID utility depends jointly on model capacity, catalog scale, and interaction density, outlining a roadmap around recommendation-native tokenization, adaptive item identity, explicit alignment protocols, and tokenization-serving co-design. — [Paper](https://arxiv.org/abs/2611.40864) (Affiliation: AXXX, AI Center , Moscow , Russian Federation; Affiliation: AXXX, HSE University , Moscow , Russian Federation · RecSys 2026). Reading priority: Unrated.

<a id="paper-2612-07775"></a>

- **BAD: Backtracking Autoregressive Decoding in Generative Recommendation**: Generative recommendation (GR) autoregressively predicts discrete item tokens, yet strictly forward decoding irreversibly traps generation when errors occur, with over 80% of samples straying at the first token. Backtracking Autoregressive Decoding (BAD) attaches a lightweight reweighted head to a frozen backbone and computes backtracking-aware forward probabilities via a closed-form Markov-chain stationary distribution. Across four datasets and three GR backbones, BAD outperforms baselines by 4.44% on average with marginal overhead. — [Paper](https://arxiv.org/abs/2612.07775) (Affiliation: Zhejiang University , Hangzhou , China; Affiliation: Alibaba Group , Hangzhou , China; Affiliation: Hangzhou City University , Hangzhou , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2602-21677"></a>

- **Trie-Aware Transformers for Generative Recommendation**: Generative recommendation (GR) tokenizes items hierarchically into a prefix tree (trie) for autoregressive next-item generation, yet standard Transformers flatten tokens into a linear stream and lose structural topology. TrieRec injects structural inductive biases via trie-aware absolute positional encodings capturing node depth, ancestors, and descendants, alongside topology-aware relative positional encodings in self-attention. Integrated into three GR backbones across four datasets, this hyperparameter-free method yields an average improvement of 8.83%. — [Paper](https://arxiv.org/abs/2602.21677) (NeurIPS 2026). Reading priority: Unrated.

<a id="paper-2612-11153"></a>

- **LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction**: Existing Customer Lifetime Value (LTV) predictors compress daily value trajectories into fixed-horizon scalar regressions, causing ordinal loss neglect, zero-inflated exposure bias, and timing-shift penalties under autoregressive modeling. LTV-GPT introduces order-preserving tokenization with ordinal boundary losses and in-bin continuous offsets, paired with distribution-aware reinforcement learning and block-aggregated supervision. Experiments on one public benchmark and two industrial datasets show accurate aggregate LTV calibration alongside superior user-level prediction balance. — [Paper](https://arxiv.org/abs/2612.11153) (Affiliation: MBZUAI , Abu Dhabi , United Arab Emirates; Affiliation: Taobao & Tmall Group of Alibaba , Hangzhou , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-09884"></a>

- **Lorentz Prefix Entailment Cones for Hyperbolic Generative Product Retrieval**: Euclidean quantization in Generative Retrieval (GR) yields discrete Semantic Identifier (SID) prefix trees without geometric parent-child constraints for hierarchical beam decoding. LoreGR constructs SIDs via a Lorentz residual quantizer under hyperbolic distance, parameterizes prefix nodes as transitive hyperbolic entailment cones on radial bands, and aligns decoder hidden states with Lorentz tangent-space geodesic paths to calibrate next-token logits across public and industrial datasets. — [Paper](https://arxiv.org/abs/2612.09884) (AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-08742"></a>

- **PAT: Popularity-Aware Tokenization for Generative Recommendation**: Autoregressive generative recommendation suffers from severe popularity bias because frequency-agnostic quantization maps popular items onto a narrow subset of semantic tokens. Popularity-Aware Tokenization (PAT) maximizes popularity-weighted token entropy during upstream tokenizer training via an exponential-moving-average differentiable surrogate regularizer, balancing token popularity allocation without modifying downstream architectures or adding inference latency. — [Paper](https://arxiv.org/abs/2612.08742) (Affiliation: Zhejiang University , Hangzhou , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-36031"></a>

- **Beyond Post-hoc Rationales: Improving Reasoning SFT for LLM-based Recommendation**: In Semantic ID (SID) generative recommendation, Supervised Fine-Tuning (SFT) with target-exposed Chain-of-Thought (CoT) rationales suffers from inference mismatch and diluted target supervision. Reasoning-enhanced SFT (R2-SFT) synthesizes target-blind rationales from user history, filters them via warm-up recommender SID perplexity, and applies a target-aware SID loss. On RecIF-Bench, R2-SFT outperforms non-reasoning SFT and improves Pass@32 by 69% on average over OpenOneRec-SFT. — [Paper](https://arxiv.org/abs/2611.36031) (Affiliation: University of Science and Technology of China , Hefei , China; Affiliation: Kuaishou Technology , Beijing , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2607-24402"></a>

- **CogRec: Structure-Cognitive Fast-and-Slow Reasoning for Generative Recommendation**: Existing generative recommenders predict Semantic ID (SID) sequences via memorization while underusing hierarchical identifier topology for intermediate reasoning. CogRec introduces structure-cognitive fast-and-slow reasoning by augmenting vertical SID hierarchies with intra-layer semantic graphs and executing layer-wise Match, LateralJump, and Explore routing operations. Multi-stage supervised experiments on Amazon Reviews 2014 show SID Routing improves Hit@10 and NDCG@10 on Beauty and Sports while degrading both metrics on Toys. — [Paper](https://arxiv.org/abs/2607.24402) (Affiliation: \[; Affiliation: School of Cyber Security, University of Chinese Academy of Sciences , Beijing , China; Affiliation: School of Artificial Intelligence, Beijing Normal University , Beijing , China; Affiliation: Institute of Information Engineering, Chinese Academy of Sciences , Beijing , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2606-01670"></a>

- **Time-aware Diffusion based on Preference Disentanglement for Generative Recommendation**: Diffusion-based generative recommenders over Semantic IDs (SIDs) typically apply uniform noise schedules across interacted items, ignoring non-stationary temporal user preferences. Time-aware Diffusion based on Preference Disentanglement (TDPM) separates user histories into stable long-term profiles and event-driven short-term trends over discrete SID tokens. Long-term preferences govern a global noise schedule while short-term intents regulate local schedules, outperforming state-of-the-art generative recommendation baselines across three public datasets. — [Paper](https://arxiv.org/abs/2606.01670) (Affiliation: Central South University , Changsha , China; Affiliation: National Super Computing Center , Tianjin , China; Affiliation: Renmin University of China , Beijing , China; Affiliation: Hong Kong Polytechnic University , Hong Kong , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-12974"></a>

- **GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search**: Discrete Semantic ID decoding in generative e-commerce search suffers from quantization semantic loss and multi-step autoregressive latency. GRAM-RR unifies retrieval and ranking by generating continuous latent intent embeddings, distilling reward-aligned Chain-of-Thought reasoning during training while bypassing explicit reasoning and ID decoding via Fast-Thinking Inference online. Offline evaluations and live search advertising A/B tests confirm significant retrieval, ranking, and revenue gains. — [Paper](https://arxiv.org/abs/2612.12974) (Affiliation: JD.COM , Beijing , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2611-22788"></a>

- **IntentGR: Enhancing Intent for End-to-End Personalized Generative Retrieval in Search**: End-to-end personalized generative search retrieval often treats queries as passive features, causing generated Semantic IDs to drift toward high-frequency item patterns. IntentGR injects query-level behavioral evidence (QBR) and integrates it across tokenization, training distribution, and decoding via Query-Semantic Alignment, Long-Tail Query Enrichment, and Query-conditioned Attention Modulation. IntentGR improves Recall@10 by 8.11% on AOL4PS and 11.96% on a large-scale industrial e-commerce dataset. — [Paper](https://arxiv.org/abs/2611.22788) (Affiliation: Zhejiang University , Hangzhou , China; Affiliation: Alibaba International Digital Commercial Group , Hangzhou , China; Affili · WSDM 2027). Reading priority: Unrated.

<a id="paper-2608-12845"></a>

- **FSGR: Mitigating Token Frequency Bias for Fair SID-Based Generative Recommendation**: Semantic ID (SID)-based generative recommendation suffers from token frequency bias, systematically over-predicting high-frequency tokens due to imbalanced codebooks and item popularity skew. Fair SID-based Generative Recommendation (FSGR) introduces Balanced Semantic Quantization during codebook construction to improve utilization and applies two-stage Hierarchical Frequency Calibration fine-tuning during training. Experiments on three public datasets across two backbone models show improved token-level and item-group exposure fairness. — [Paper](https://arxiv.org/abs/2608.12845) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-17611"></a>

- **Factorizing Sequences for Generative Recommendation**: Content-derived static Semantic IDs assign shared prefixes to substitutable items and fail to capture asymmetric sequential transitions in generative recommendation. PAIR factorizes sequential modeling by learning PairCode tokenizers that assign identical first tokens to co-used items while re-ranking decoded candidates using transition directionality, allowing older history items to be compressed to their first token. Across three datasets, PAIR improves NDCG@10 by 5.0% to 15.1% over the strongest baseline, with the largest gains on rare items. — [Paper](https://arxiv.org/abs/2612.17611) (Affiliation: University of California, San Diego; Affiliation: University of Minnesota, Twin Cities · arXiv 2026). Reading priority: Unrated.

<a id="paper-2611-41578"></a>

- **From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation**: LLM-based generative POI recommenders often overlook category-driven mobility intents and user-POI collaborative semantics. AlignGPR introduces Dual Category-Collaborative Tokenization via residual quantization to preserve category prefixes and fine-grained collaborative discrimination in Semantic IDs, coupled with Progressive Multi-level LLM Alignment. Using supervised fine-tuning on a 1.5B LLM across three real-world datasets, AlignGPR improves MRR by up to 15.99% over the strongest baseline. — [Paper](https://arxiv.org/abs/2611.41578) (Affiliation: University of Electronic Science and Technology of China , Chengdu , China · KDD 2027). Reading priority: Unrated.

<a id="paper-2612-17464"></a>

- **MaLaCo: Masked Latent Completion for Efficient Generative Recommendation**: Masked-diffusion Semantic-ID recommenders suffer high latency by repeatedly running every beam hypothesis through the full history backbone, alongside severe ID collisions. MaLaCo decouples retrieval into a single bidirectional history-completion pass and a lightweight trie-constrained autoregressive head, paired with a collision-aware balanced residual quantization pipeline that cuts excess collisions from 18.12%-31.04% to under 0.0122%. On an A100 at beam width 50, MaLaCo achieves 24.9x amortized generation speedup (0.526 ms/query) and 2.4x lower single-request latency while improving Recall@k (k&gt;=10) over LLaDA-Rec. — [Paper](https://arxiv.org/abs/2612.17464) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2605-17267"></a>

- **RAGR: Review-Augmented Generative Recommendation**: Generative sequential recommenders typically model item-only chronological Semantic IDs, omitting explicit evaluative rationales contained in user reviews. RAGR (Review-Augmented Generative Recommendation) chronologically interleaves item and review Semantic IDs into a unified autoregressive sequence and applies a DPO-based Item-Centric Task Generation Alignment strategy to prioritize item tokens at prediction steps. Experiments across three real-world datasets demonstrate consistent, statistically significant accuracy gains over strong generative recommendation backbones. — [Paper](https://arxiv.org/abs/2605.17267) (Affiliation: Dalian University of Technology , Dalian , China; Affiliation: City University of Hong Kong , Hong Kong , China · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-21865"></a>

- **Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation**: Autoregressive generative recommendation using shared Semantic IDs often sacrifices item-specific transition memorization while struggling to generalize across unseen item transitions. TMGRec condenses user histories via textual soft tokens into global semantic interests, conditions local decoding on recent Semantic IDs, and integrates a plug-and-play collaborative retrieval-augmented memory bank. Across four datasets and 26 baselines, TMGRec achieves a 26.4% relative improvement in NDCG@10 over the strongest baseline. — [Paper](https://arxiv.org/abs/2612.21865) (Affiliation: South China University of Technology , Guangzhou , Guangdong , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-21451"></a>

- **Latent Readouts for LLM-Based Recommendation**: LLM-based recommenders typically construct user latent states via costly hidden-state feedback or preliminary generation passes. ReadRec appends learned readout tokens to the interaction history prompt, aggregating historical evidence via causal attention and training jointly under next-title prediction. Adding only 6,144 parameters to a 1.5B decoder, ReadRec improves accuracy across three domains, cuts online pipeline parameters by 50.2%, and achieves 2.65x–2.68x higher online throughput on an A800 GPU. — [Paper](https://arxiv.org/abs/2612.21451) (Affiliation: School of Computer Science and Technology , University of Chinese Academy of Sciences , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-20909"></a>

- **TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation**: Standard vector quantization for Semantic ID construction optimizes pointwise reconstruction, discarding pairwise inter-item relational topology essential for generative recommendation. TopoSID builds collaborative interaction and attribute graphs to compute a parameter-free multi-order topological similarity score theoretically equivalent to GCN propagation, supervising pairwise Semantic ID alignment without graph training bottlenecks. Deployed in online advertising A/B tests, TopoSID delivers +1.77% revenue, +2.90% ROI, and +4.64% GMV with zero extra inference latency. — [Paper](https://arxiv.org/abs/2612.20909) (AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-19841"></a>

- **Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation**: Reinforcement learning alignment in end-to-end generative recommendation suffers from sparse rewards, low signal-to-noise ratios, and high training overhead. Lim-PO proves theoretically that for non-reasoning generative recommenders, trajectory-probability-weighted supervised fine-tuning exactly reproduces policy optimization algorithms including GRPO at substantially lower computational cost. Empirical evaluations confirm significant improvements in both recommendation accuracy and post-training efficiency. — [Paper](https://arxiv.org/abs/2612.19841) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2606-15331"></a>

- **HoloRec: Holistic Encoding and Interleaved Reasoning for Generative Recommendation**: Existing generative recommenders rely on flat semantic representations and external chain-of-thought (CoT) annotations disconnected from generation objectives. HoloRec constructs a hierarchical semantic encoding matrix via multi-granularity nested residual quantization with holistic reconstruction loss, supporting both fast supervised alignment and an interleaved reasoning mode that generates endogenous CoT steps on the fly. Experiments on public datasets show consistent improvements over baselines, especially in sparse scenarios, with modest inference overhead in thinking mode. — [Paper](https://arxiv.org/abs/2606.15331) (Affiliation: Institute of Information Engineering, Chinese Academy of Sciences; Affiliation: University of Chinese Academy of Sciences , Beijing , China; Affiliation: School of Artificial Intelligence, Beijing Normal University , Beijing , China; Affiliation: Institute of Information Engineering, Chinese Academy of Sciences , Beijing , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-14249"></a>

- **Auditing Title-Style Exposure Shifts in LLM Recommenders with Item Title Generation**: Large Language Model recommenders that generate item titles as identifiers risk biasing exposure toward specific linguistic styles. This study introduces an empirical audit grouping titles via part-of-speech patterns, syntactic structures, and learned style embeddings to quantify output divergence against user-history and item-pool distributions. Experiments across three Amazon domains reveal persistent title-style exposure shifts peaking at rank 1 that cannot be explained by ground-truth targets or item popularity. — [Paper](https://arxiv.org/abs/2612.14249) (AAAI 2027). Reading priority: Unrated.

<a id="paper-2612-25623"></a>

- **Generative Contextual Ranking: Request-Level Global Optimization of Recommendation Slates**: Pointwise user-item scoring ignores inter-item dependencies in ordered recommendation slates, causing topical redundancy. Generative Contextual Ranking (GCR) performs autoregressive, request-level slate construction conditioned on user history and previously placed items, paired with serving optimizations that boost decoding throughput by approximately 10x. Evaluations on a large-scale short-form video platform and public benchmarks confirm both offline quality improvements and statistically significant online gains. — [Paper](https://arxiv.org/abs/2612.25623) (Affiliation: Meta AI, Menlo Park, USA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2609-29983"></a>

- **From Interests to Semantic IDs: Retrieval-Grounded Credit Assignment for Generative Recommendation**: Reasoning-enhanced Semantic ID (SID) generative recommenders trained with exact-match SID rewards suffer from sparse signals and coarse credit assignment across reasoning traces. This paper introduces retrieval-grounded query attribution, structuring traces into history summaries, verifiable interest hypotheses executed by a frozen retriever, and final SIDs to assign span-level top-K retrieval rewards. Experiments across three Amazon Reviews datasets demonstrate consistent improvements in SID recommendation accuracy. — [Paper](https://arxiv.org/abs/2609.29983) (Affiliation: Emory University , Atlanta , GA , USA; Affiliation: Microsoft , Redmond , WA , USA; Affiliation: Cornell University , Ithaca , NY , USA · WSDM 2027). Reading priority: Unrated.

<a id="paper-2609-29973"></a>

- **Learning Better Reasoning for Generative Recommendation with Semantic IDs**: Uninformative reasoning traces before Semantic ID (SID) generation can mislead preference transitions and degrade generative recommendation. Evo-Rec proposes a three-stage framework that first aligns SIDs with textual and behavioral contexts, next performs supervised fine-tuning on sampled traces that improve ground-truth item prediction, and finally optimizes the reasoning policy via reinforcement learning with catalog-constrained generation and ranking-aware feedback. Across three Amazon Review benchmarks, Evo-Rec consistently outperforms discriminative, generative, and reasoning-enhanced baselines. — [Paper](https://arxiv.org/abs/2609.29973) (Affiliation: Emory University , Atlanta , GA , USA; Affiliation: Microsoft , Redmond , WA , USA; Affiliation: Cornell University , Ithaca , NY , USA · WSDM 2027). Reading priority: Unrated.

<a id="paper-2612-28748"></a>

- **Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric Perspective**: Generative recommendation (GR) using Semantic IDs (SIDs) faces gradient conflicts between cross-user recurring memory transitions and novel generalization transitions. MemOPSD trains a memory-specialized teacher on recurring interactions and selectively applies on-policy self-distillation along student-generated SID trajectories exclusively to memory instances. Experiments across three benchmarks and four GR backbones show consistent gains in both overall and memory recommendation metrics. — [Paper](https://arxiv.org/abs/2612.28748) (Affiliation: Hefei University of Technology; Affiliation: National University of Singapore; Affiliation: Singapore Management University · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-27628"></a>

- **Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations**: Scaling LLM-native Semantic ID (SID) generative retrieval to large-scale In-Feed Recommendations faces collapsed beam diversity from inference-time reasoning, temporal bias toward old items, and continuous cold-start items. This work moves reasoning data exclusively to foundation training, conditions SID decoding on a recency token, and adopts rolling-window masked sequence incremental updates to handle dynamic item corpora. — [Paper](https://arxiv.org/abs/2612.27628) (Affiliation: Meta , Menlo Park, CA , US · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-27569"></a>

- **Distinct Semantic IDs for Generative Retrieval via Collision Separation with Stage-Aware Quantized Residuals**: Residual-quantized autoencoders (RQ-VAEs) frequently assign identical Semantic IDs (SIDs) to distinct items, causing collisions that degrade generative retrieval accuracy. This paper introduces Direct SID Collision Separation (DSCS) to separate colliding item encodings alongside Stage-Aware Quantized Residuals (SAQR), where each codebook updates via gradients from its stage residual. Across five public datasets, DSCS+SAQR improves strict retrieval Recall@10 by an average of 20% over standard RQ-VAE. — [Paper](https://arxiv.org/abs/2612.27569) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-30455"></a>

- **Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval**: Existing codebook metrics in generative retrieval (GR) only assess global code uniformity without measuring item-level separability of Semantic IDs (SIDs). Using query-centered behavioral triplets, this paper defines prefix-based Overlap and Pairwise Overlap Ranking (POR), and optimizes codebooks directly via Differentiable Soft Overlap Loss (DSOL). Experiments on ESCI-us e-commerce and industrial video search datasets show consistent gains in Hit Rate and POR over standard SID baselines. — [Paper](https://arxiv.org/abs/2612.30455) (Affiliation: South China University of Technology; Affiliation: Tencent; Affiliation: The University of Hong Kong · EMNLP 2026). Reading priority: Unrated.

<a id="paper-2612-29876"></a>

- **Say What You Want, Skip What You Don't: Steering Generative Recommenders via Decoupled Reading and Descendant Look-Ahead**: Fine-tuning generative recommenders on natural-language requests with negations degrades held-out negation polarity accuracy from 67.6% to 40.0%. ReqSteer freezes the Semantic ID (SID) recommender, parses mixed constraints via a textual-entailment Compositional Request Reader, and guides beam search over the catalog trie using Cumulative Descendant Look-Ahead and Co-Visitation History Support. Across MIND, Beauty, and ML-25M, ReqSteer achieves top positive satisfaction among frozen controllers and transfers across five backbones without retraining. — [Paper](https://arxiv.org/abs/2612.29876) (Affiliation: City University of Hong Kong , Hong Kong , China; Affiliation: Shenzhen Technology University , Shenzhen , China; Affiliation: The Hong Kong Polytechnic University , Hong Kong , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-29693"></a>

- **Generative Recommendation Is Not Language Processing: Decoupling Item Sequences from Discrete Tokens in Generative Retrieval**: Flattening $N$-item histories into $N \\times L$ discrete Semantic ID (SID) tokens incurs quantization loss and $O(N^2L^2)$ attention cost in generative retrieval (GR). Establishing an equivalence between GR and sequential embedding-based retrieval, CRISP decouples continuous history modeling from discrete SID decoding via span-isolated attention, a hierarchical history pointer, and an SID output head. CRISP delivers +33.8% Recall@32 with over 4x inference speedup on RecIF-Bench and +9.6% HR@10 over OneRec on Amazon. — [Paper](https://arxiv.org/abs/2612.29693) (Affiliation: Meta Recommendation System; Affiliation: Stony Brook University; Affiliation: Meta FB · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-29601"></a>

- **Internalizing Dense Recommendation Knowledge for Generative Recommendation via Progressive Transfer**: Existing generative recommendation (GR) methods underutilize dense recommendation (DR) knowledge when training the generative backbone itself. DEGET introduces a progressive Dense-to-Generative Transfer framework: it first trains an encoder and semantic projector via full-catalog dense matching to quantize Semantic IDs (SIDs), freezes them to ground decoder SID generation, and finally performs joint encoder-decoder adaptation. Experiments on real-world datasets show consistent gains over strong baselines and existing SID tokenizers. — [Paper](https://arxiv.org/abs/2612.29601) (Affiliation: University of Electronic Science and Technology of China, Chengdu, China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-35385"></a>

- **Exploiting Complementary Item Information for Generative Recommendation**: Relying on a single Semantic ID (SID) space restricts diverse item relationship modeling and loses fine-grained details through quantization. CVGR2 jointly models multiple independent SID views via interleaved temporal-view interaction with dense representation refinement, trained using a Learn-Before-Fuse strategy to prevent shortcut signal dominance. Across ten public datasets, CVGR2 improves mean Recall@10 by 23.06% over the strongest baseline. — [Paper](https://arxiv.org/abs/2612.35385) (Affiliation: Central South University , Changsha , China; Affiliation: Independent Researcher , Singapore · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-35210"></a>

- **From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation**: Broadcasting uniform session-level rewards to every Semantic ID (SID) token misaligns credit assignment in generative recommendation for long-term engagement. Session-to-Token Policy Optimization (S2T-PO) traces the pathwise contribution of each SID token to the estimated long-term page value during post-training. S2T-PO improves Total Reward by 2.38%-3.94% on KuaiSim and increases online Advertiser Value by 2.56% and 9.36% across two advertising scenarios. — [Paper](https://arxiv.org/abs/2612.35210) (Affiliation: City University of Hong Kong , Hong Kong , China; Affiliation: Kuaishou Technology , Beijing , China · KDD 2027). Reading priority: Unrated.

<a id="paper-2612-34367"></a>

- **DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation**: Sequence-level reinforcement learning broadcasts a single outcome advantage across hierarchical Semantic IDs (SIDs), causing conflicting prefix and suffix credit signals. Dual-Granularity Hierarchical Credit Assignment (DG-HCA) grounds policy optimization in Constrained Beam Search retrieval feedback, combining trajectory-level ranking credit with SID-level relative credit and target-path recovery. Experiments on three Amazon datasets show that DG-HCA achieves the highest NDCG@10 across all benchmarks. — [Paper](https://arxiv.org/abs/2612.34367) (Affiliation: Harbin Institute of Technology, Shenzhen, China · ICLR 2027). Reading priority: Unrated.

<a id="paper-2612-34227"></a>

- **Preference Optimization for LLM-Native Music Recommendation**: Next-item generative recommendation over discrete Semantic IDs faces extreme reward sparsity during reinforcement post-training. Evaluating DPO, GRPO, and SDPO on a 3B backbone reveals that sparse rewards collapse group advantages in on-policy rollouts, whereas offline DPO consistently improves over the SFT anchor at 7-16x lower training compute cost. Tests on a large-scale industrial music platform confirm DPO as a robust default under alternate codebooks. — [Paper](https://arxiv.org/abs/2612.34227) (Affiliation: Meta Platforms, Menlo Park, CA, USA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-31790"></a>

- **Diffusion Generative Retrieval of Ordered Slates**: Existing generative retrieval decoders generate items separately along semantic ID levels, limiting joint slate optimization and decoding efficiency. Diffusion Generative Retrieval of Ordered Slates (DiffROS) denoises a full-slate canvas by predicting all position slots in parallel at each semantic identifier level conditioned on lower levels. On 100-item slates with duplicate handling, DiffROS with three repair rounds recovers more target items than no-repeat autoregressive decoding using 12 forward passes versus 300. — [Paper](https://arxiv.org/abs/2612.31790) (Affiliation: Meta · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-30575"></a>

- **GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering**: Fixed-catalog recommenders struggle to capture evolving or unrepresented user preferences that require extrapolating beyond observed interaction histories. Generative Recommendation via Continuous-Space Collaborative Filtering (GReCF) models continuous preference-field completion by representing users with adaptive multi-interest themes and injecting them into a diffusion model through residual preference attention with masked-interest training. Across three datasets including the million-interaction CIGR benchmark, GReCF delivers strong ranking, personalization, coverage, and cold-start extrapolation. — [Paper](https://arxiv.org/abs/2612.30575) (Affiliation: Beijing Zhongguancun Academy; Affiliation: Tianjin University; Affiliation: Tsinghua University 25b903046@stu.hit.edu.cn s-lizw25@bza.edu.cn · arXiv 2026). Reading priority: Unrated.

<a id="paper-2604-26427"></a>

- **CARD: Non-Uniform Quantization of Visual Semantic Unit for Generative Recommendation**: Two-stage generative recommendation often suffers from weak cross-modal fusion supervision during Semantic ID (SID) construction and codeword imbalance caused by skewed item embedding distributions. CARD unifies textual, visual, and collaborative signals into a structured visual semantic unit before encoding and introduces Non-Uniform Residual Quantized Variational AutoEncoder (NU-RQ-VAE) with a learnable invertible transformation to balance latent distributions. Experiments across multiple recommendation datasets show that CARD improves codebook utilization, quantization accuracy, and overall recommendation performance. — [Paper](https://arxiv.org/abs/2604.26427) (Affiliation: University of Electronic Science and Technology of China , Chengdu , Sichuan , China; Affiliation: Southwestern University of Finance and Economics , Chengdu , Sichuan , China · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2612-37739"></a>

- **Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation**: Standard generative sequential recommenders initialize generation from random noise and entangle long-term tastes with short-term interests inside a single trajectory. Personalized Multi-Flow matching (PMFlow) constructs a personalized prior directly from user history to shorten transport trajectories, then separates preference dynamics into a Global Preference Flow and an Instant Interest Flow fused at inference. Experiments across four benchmark datasets demonstrate consistent gains over discriminative, diffusion-based, and flow-based baselines. — [Paper](https://arxiv.org/abs/2612.37739) (Affiliation: Texas A&M University , College Station, Texas , USA · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-36146"></a>

- **Scale-aware Identifiers for Generative Recommendation**: Standard residual quantization (RQ) in generative recommendation directly subtracts selected codewords without accounting for projection magnitudes, producing non-orthogonal residuals and severe Semantic ID (SID) collisions. Scale-aware Identifiers for Generative Recommendation (SIGER) applies Scale-aware Residual Quantization (SRQ) to subtract scaled projections for minimum-norm orthogonal residuals and discretizes continuous magnitudes into quantile tokens. SIGER slashes SID collision rates from 5.26% to 0.04% and lifts Recall@5 by up to 9.6%. — [Paper](https://arxiv.org/abs/2612.36146) (Affiliation: University at Buffalo; Affiliation: Amazon · arXiv 2026). Reading priority: Unrated.

<a id="paper-2609-02062"></a>

- **SPAR: Spatial Perception-Augmented Generative POI Recommendation at Industrial Scale**: Generative Point-of-Interest (POI) recommenders treat geography merely as textual metadata during Semantic ID (SID) tokenization, frequently recommending unreachable locations. Spatial Perception-Augmented Generative POI Recommendation (SPAR) fuses sinusoidal coordinate encodings with semantic embeddings via RQ-KMeans to build Spatially-Intrinsic SIDs, paired with multi-granular geospatial continual pre-training and task-vector anchored fine-tuning. Industrial online A/B testing shows SPAR delivers a 1.70% relative CTR lift and 2.46% GMV gain. — [Paper](https://arxiv.org/abs/2609.02062) (Affiliation: AMAP, Alibaba Group , Beijing , China; Affiliation: The Chinese University of Hong Kong, Shenzhen , Shenzhen , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2601-20199"></a>

- **MERGE: Next-Generation Item Indexing Paradigm for Large-Scale Streaming Recommendation**: Vector Quantization (VQ) item indexing degrades under skewed and non-stationary item distributions in industrial streaming recommenders, causing imbalanced cluster occupancy and poor separation. MERGE introduces an adaptive streaming indexing paradigm that builds clusters from scratch, dynamically monitors occupancy, and constructs hierarchical discrete indices via fine-to-coarse merging. Offline evaluations and industrial online A/B tests confirm substantial improvements in assignment accuracy, cluster uniformity, and core business metrics. — [Paper](https://arxiv.org/abs/2601.20199) (Affiliation: ByteDance , Singapore , Singapore; Affiliation: ByteDance , Shanghai , China · CIKM 2026). Reading priority: Unrated.

<a id="paper-2510-21242"></a>

- **Bi-Level Optimization for Generative Recommendation: Bridging Tokenization and Generation**: Decoupling item tokenizer training from autoregressive recommender optimization misaligns discrete identifiers with downstream ranking objectives. Bi-Level Optimization for Generative Recommendation (BLOGER) unifies both stages: the lower level optimizes the recommender over tokenized sequences while the upper level updates the tokenizer via meta-learning and gradient surgery using joint tokenization and recommendation losses. BLOGER consistently outperforms two-stage generative baselines across real-world datasets without significant computational overhead. — [Paper](https://arxiv.org/abs/2510.21242) (Affiliation: University of Science and Technology of China , Hefei , China; Affiliation: Beihang University , Beijing , China; Affiliation: National University of Singapore , Singapore , Singapore; Affiliation: Upwork , Seattle , United States · SIGIR 2026). Reading priority: Unrated.

<a id="paper-2507-06121"></a>

- **Brownian Bridge Diffusion for Sequential Recommendation**: Diffusion-based sequential recommenders reconstruct target item representations from pure Gaussian noise, introducing redundant noise-reconstruction overhead that dilutes user preference modeling. Brownian Bridge Diffusion Recommendation (BBDRec) replaces the item-to-noise formulation with a Brownian bridge stochastic process that directly constructs a structured diffusion trajectory between user historical representations and target items. Evaluations across multiple public benchmarks demonstrate consistent accuracy gains over sequential and diffusion baselines. — [Paper](https://arxiv.org/abs/2507.06121) (Affiliation: University of Science and Technology of China , Hefei , China; Affiliation: National University of Singapore , Singapore , Singapore; Affiliation: ByteDance China , Shanghai , China · arXiv 2025). Reading priority: Unrated.

<a id="paper-2612-41137"></a>

- **Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation**: Residual quantization for Semantic IDs (SIDs) in generative recommendation often assigns redundant tokens to correlated attributes while isolating codebooks across positions. This paper proposes LARS-NTB, which decouples token selection from ordering by representing item embeddings via Lasso-estimated sparse linear combinations over a single shared codebook, followed by Near-Tie Branch Balancing (NTB) token reordering. Across three benchmarks, LARS-NTB improves autoregressive NDCG@10 by 5.08% to 7.91% and leads parallel recommendation. — [Paper](https://arxiv.org/abs/2612.41137) (Affiliation: East China Normal University , Shanghai , China; Affiliation: Anhui Normal University , Wuhu , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-40566"></a>

- **Generalizable Generative Recommendation with Relationship-Aware Code Indices**: Standard training and decoding in generative recommendation with Semantic Identifiers (SIDs) overlook embedding proximity among discrete codes within learned codebooks. GenGR introduces geometry-guided reindexing so index differences reflect local embedding proximity, enabling distance-weighted neighborhood supervision and uncertainty-aware adaptive neighborhood decoding before beam expansion. Evaluations across three public benchmarks confirm consistent ranking improvements over baselines, including superior generalization on unseen transitions between training items. — [Paper](https://arxiv.org/abs/2612.40566) (Affiliation: Leiden University , Leiden , The Netherlands; Affiliation: National University of Singapore , Singapore · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-36042"></a>

- **Large Decision Model and JEV as Recommender System: A Diagnostic Perspective**: Large Decision Models (LDMs) map input contexts and queries directly to probability distributions over allowed choices, serving as natural zero-shot recommendation rankers. Evaluating three LDMs across sequential, conversational, and generative recommendation tasks shows that they outperform baselines on all three dialogue datasets with fast probability-readout inference. However, diagnostic perturbations expose clear vulnerabilities, including reliance on memorized item titles, first-position bias in listwise ranking, and incomplete compliance with stated user dislikes. — [Paper](https://arxiv.org/abs/2612.36042) (Affiliation: UC San Diego; Affiliation: Adobe Research; Affiliation: University of Virginia; Affiliation: University of Toronto · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-42339"></a>

- **DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation**: Existing generative recommendation evaluations fit Semantic ID (SID) tokenizers on full multi-year catalogs, leaking future item distributions and hiding codebook drift. DriftSID-Bench introduces a strictly causal 12-window benchmark showing that scale-aware orthogonal projection (SRQ-VAE) reduces inter-level residual coupling by 1.9x–6.7x, while parallel Multi-Token Prediction with listwise ranking loss (MTP-Rank) cuts GPU P99 decode latency by 1.3x–2.3x over Trie Beam Search. — [Paper](https://arxiv.org/abs/2612.42339) (Affiliation: https://rishabhmisra.github.io/datasets/driftsid-bench/ · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-44000"></a>

- **Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation**: In generative recommendation beam search, merely blocking empty branches leaves surviving prefixes inflated by unavailable items' probabilities. BADGER groups items desired by similar users into a shared codebook, predicts the first two Semantic ID digits via a secondary head, and retrieves the final digit from an availability-filtered table. Across 100k+ item catalogs, BADGER improves Recall@10 by 17%–33% under 90% item unavailability while reducing decoder positions from 41–101 to 21. — [Paper](https://arxiv.org/abs/2612.44000) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2605-10207"></a>

- **LASAR: Latent Adaptive Semantic Aligned Reasoning for Generative Recommendation**: Explicit token-by-token Chain-of-Thought reasoning incurs prohibitive latency for Semantic ID (SID) generative recommenders. LASAR introduces an SFT-then-RL latent reasoning framework that grounds SID semantics via two-stage SFT, aligns continuous latent steps with CoT segments to prevent representation drift, and employs a Policy Head to adaptively allocate reasoning depth per user. Across four datasets, LASAR outperforms baselines while running over 20x faster than explicit CoT generation. — [Paper](https://arxiv.org/abs/2605.10207) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-46318"></a>

- **ColdCast: Building and Operating a Generative Audience Index for Cold-Start Commerce Videos**: Cold-start commerce videos lack interaction feedback for initial audience matching. ColdCast uses a language model to generate behavioral audience codes from video transcripts, product metadata, and early signals, then inverts these predictions hourly into a retrieval index for zero-LLM online serving. Across 7,235 cold-start videos, immediate indexing lifts clicked-audience matching from 0.51% with a two-tower baseline to 0.78%, while a 20-day experiment increases seven-day video sales share by 2.40%. — [Paper](https://arxiv.org/abs/2612.46318) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-48404"></a>

- **From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency**: Adapting pretrained LLMs to industrial generative retrieval faces challenges in domain grounding, long user profile compression, and high-throughput decoding. KAD introduces WideTuning to expand FFN channels, compresses global user profiles into soft tokens weighted via InterGate intermediate-layer residual fusion, and deploys GRBeam stateless suffix replay to cut wide-beam decoding memory. Deployed on Kuaishou serving over 400M daily users, KAD increases e-commerce advertising revenue by 2.23% in online A/B tests. — [Paper](https://arxiv.org/abs/2612.48404) (Affiliation: Kuaishou Technology , Beijing , China · arXiv 2026). Reading priority: Unrated.

<a id="paper-2612-48268"></a>

- **Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation**: Autoregressive and multi-step diffusion generative recommenders suffer from high inference latency due to repeated serial backbone evaluations. SwiftDiff proposes a one-pass diffusion framework featuring Joint User-Conditioned Mixture Prediction (JUMP) to model joint Semantic ID distributions across parallel branches, accelerated by FlashJUMP fused GPU operators and History-Aware Tilting (HAT). On six Amazon benchmarks, SwiftDiff improves accuracy while accelerating three diffusion backbones by 23–140x without accuracy loss. — [Paper](https://arxiv.org/abs/2612.48268) (Affiliation: Tencent, China; Affiliation: Nanjing University, China; Affiliation: The Hong Kong Polytechnic University, Hong Kong · arXiv 2026). Reading priority: Unrated.

<a id="paper-2601-08764"></a>

- **FusID: Modality-Fused Semantic IDs for Generative Music Recommendation**: Tokenizing item modalities independently in generative recommendation causes cross-modal redundancy and misses inter-modal interactions. FusID jointly encodes multimodal representations, aligns co-occurring item embeddings while suppressing feature redundancy, and applies product quantization to convert fused continuous embeddings into discrete Semantic IDs. On a multimodal playlist continuation benchmark, FusID achieves zero ID conflicts, improves codebook utilization, and outperforms baselines on MRR and Recall@k. — [Paper](https://arxiv.org/abs/2601.08764) (arXiv 2026). Reading priority: Unrated.

<a id="paper-2504-06636"></a>

- **BBQRec: Behavior-Bind Quantization for Multi-Modal Sequential Recommendation**: Existing multimodal generative recommenders fail to decouple behavioral preferences from modality noise during tokenization and discard codebook representations during autoregressive generation. BBQRec isolates behavior-aligned features via residual quantization over a shared behavior-bind codebook, and reuses Stage-I codebook representations through per-head similarity-enhanced self-attention during generation. Experiments on four real-world sequential recommendation datasets confirm consistent accuracy gains without reintroducing dense item-ID tables. — [Paper](https://arxiv.org/abs/2504.06636) (Affiliation: Kuaishou Technology , Beijing , China · arXiv 2025). Reading priority: Unrated.
