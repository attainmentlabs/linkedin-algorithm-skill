# LinkedIn Technical Architecture Reference

> Extracted from linkedin-algorithm-research-v2.md
> For the production feed pipeline, 360Brew, LiGR, and Feed SR details

---

## 1. Technical Architecture: How LinkedIn's Feed Actually Works {#1-technical-architecture}

LinkedIn's feed pipeline is a multi-stage system documented across four peer-reviewed papers published between February 2024 and February 2026. This section describes the actual production architecture, not marketing summaries.

### The Pipeline (from papers)

**Stage 1 - Retrieval**: From hundreds of millions of candidate posts, the system retrieves ~2,000 candidates per member request using an LLM-based dual encoder (see Section 3).
- Latency: <50ms
- Throughput: tens of thousands of queries per second
- **Source**: arXiv 2510.14223 [PEER-REVIEWED]

**Stage 2 - Ranking**: The ~2,000 candidates are scored and ranked using a sequential transformer model (Feed SR, see Section 4) or the newer LiGR system (Section 5).
- Processes the member's last 1,000 interactions as a sequence
- Predicts both passive (dwell time) and active (like, comment, share) engagement
- **Source**: arXiv 2602.12354 [PEER-REVIEWED]

**Stage 3 - Re-ranking/Diversity**: Top-10 items undergo set-wise re-ranking for diversity.
- Uses attention-based diversity rather than rule-based spacing
- **Source**: arXiv 2502.03417 [PEER-REVIEWED]

**Stage 4 - Serving**: Content is delivered with trust classifiers, language matching, user blocking, and deduplication filters applied.

### Key Insight

The feed is NOT a simple "show to small audience, then expand" system as commonly described. It is a two-stage neural retrieval + ranking pipeline operating on your entire interaction history. The "show to 5-10% first" description is a simplification of the retrieval stage narrowing hundreds of millions of candidates to ~2,000.

---

---

## 2. 360Brew: The Foundation Model {#2-360brew-the-foundation-model}

### What Is Confirmed

**Paper**: "360Brew: A Decoder-only Foundation Model for Personalized Ranking and Recommendation"
- **arXiv ID**: 2501.16450
- **Status**: WITHDRAWN by arXiv administrators (licensing issues). Four versions submitted between Jan 27 - Aug 23, 2025, all withdrawn.
- **Authors**: Hamed Firooz + 22 co-authors from LinkedIn's FAIT (Foundation AI Technologies) team
- **Confidence**: PEER-REVIEWED (content verified through multiple arXiv versions before withdrawal)

**Architecture**:
- 150 billion parameter decoder-only model
- Built on Mixtral 8x22 pre-trained Mixture of Experts architecture
- Trained on LinkedIn raw entity data and interaction data across 5+ surfaces
- **Source**: arXiv 2501.16450 abstract and body [PEER-REVIEWED]

**Capabilities**:
- Solves 30+ predictive tasks across feed, jobs, PYMK (People You May Know), and other ranking surfaces
- Achieves performance comparable to or exceeding current production systems on offline metrics WITHOUT task-specific fine-tuning
- Uses natural language interfaces for task definitions, eliminating feature engineering
- Can generalize to new recommendation surfaces in zero-shot manner
- **Source**: arXiv 2501.16450 [PEER-REVIEWED]

### What Is NOT Confirmed

- Whether 360Brew is currently deployed in production (the paper describes research, not production deployment)
- What percentage of feed traffic uses 360Brew vs the LiGR/Feed SR systems
- The "four alignment pillars" mentioned in some press coverage (NOT found in any primary source)
- The specific deployment timeline
- Any claims about 360Brew "auditing profiles" or performing "semantic cross-referencing" (these are PRACTITIONER ESTIMATES extrapolated from the paper's capabilities, not confirmed behavior)

### The Truth About 360Brew

360Brew is a research initiative demonstrating that a single large language model can replace LinkedIn's fragmented recommendation infrastructure. The actual production feed as of March 2026 is served by the systems described in Sections 3-5 (LLM dual encoder for retrieval, Feed SR / LiGR for ranking). Whether 360Brew has been partially or fully deployed alongside or replacing these systems is unknown from public sources.

---

---

## 3. Feed Retrieval: LLM-Powered Dual Encoder {#3-feed-retrieval-llm-powered-dual-encoder}

**Paper**: "Large Scale Retrieval for the LinkedIn Feed using Causal Language Models"
- **arXiv ID**: 2510.14223
- **Published**: October 2025
- **Confidence**: PEER-REVIEWED

### Architecture

- **Base model**: Meta's LLaMA-3
- **Parameter count**: 3B (production) and 1B variants tested
- **Approach**: Fine-tuned as dual encoder generating embeddings for both members and posts
- **Embedding dimensions**: 3072 default, reduced to 512-2048 via Matryoshka learning
- **Training data**: 5 million member-item pairs from LinkedIn Feed engagement

### How It Works

1. **Member prompt construction**: Profile info (name, headline, industry, skills, location, job history) + chronologically ordered history of posts the member previously engaged with
2. **Post prompt construction**: Post type, content format, author info (name, headline, company, industry), engagement counts converted to percentile buckets, article metadata, post text
3. **LLM inference**: LLaMA-3 processes both prompts, generating dense embeddings via mean pooling across all tokens
4. **Retrieval**: Cosine similarity between member and post embeddings, retrieving top-2000 candidates

### Critical Technical Detail: Feature Quantization

Raw numerical features (view counts, like counts) performed poorly. Converting them to percentile buckets improved recall@10 by 15% and increased correlation between popularity and embedding similarity by 30x.

**This means**: The system doesn't see "this post has 500 likes." It sees "this post is in the 85th percentile for engagement." This prevents popularity bias while still incorporating social proof.

### Training Label

The binary engagement label is "Professional Interaction" (PI): long dwell, react, comment, or repost. Note: "long dwell" is explicitly listed as a positive engagement signal alongside active actions.

### Key Finding: Positive-Only History

Including only positive engagement history (posts the user liked/commented/etc.) significantly outperformed using full history (which includes posts shown but not engaged with). Recall@10 improved from baseline to 0.4238 with InfoNCE loss.

### Online A/B Test Results

- Revenue: +0.8% (p-value 0.03)
- Daily Unique Professional Interactors: +0.2% (p-value 0.005)
- For lower-liquidity members (fewer connections): Revenue +3.29% (p-value 0.03), Daily Unique PI +1.17% (p < 0.0001)
- "Majority of platform-wide impact came from infrequent members and members with fewer connections"

### Infrastructure

- 48 H100 GPUs for embedding generation
- 24 H100 GPUs for retrieval index
- New item embeddings generated within 1 minute of creation
- Existing item embeddings refreshed within 30 minutes
- Member embeddings refreshed within 30 minutes

### What This Means for Creators

- Your post is converted to a text prompt including your profile info, the post text, and its engagement percentile. The LLM generates an embedding that captures semantic meaning.
- The system connects "small modular reactors" to electrical engineering through world knowledge, not keyword matching. Niche expertise is genuinely recognized.
- New posts get embeddings within 1 minute. Engagement data updates within 30 minutes.
- The system explicitly favors your network first (existing connections), then expands to suggested content for less-connected members.

---

---

## 4. Feed Ranking: Sequential Recommender (Feed SR) {#4-feed-ranking-sequential-recommender}

**Paper**: "An Industrial-Scale Sequential Recommender for LinkedIn Feed Ranking"
- **arXiv ID**: 2602.12354
- **Published**: February 2026
- **Confidence**: PEER-REVIEWED

### Architecture

- Decoder-only transformer with Pre-LayerNorm and Rotary Positional Embeddings (RoPE)
- Processes the 1,000 most recent impressions per member as a sequence
- Interleaves post representations with action representations (what the user did with each post)
- Uses ~20% of the features the previous production model required
- Replaced a DCNv2-based (Deep & Cross Network) ranker

### Dual Prediction Tasks

Feed SR simultaneously predicts two categories via Multi-gate Mixture-of-Experts (MMoE):

1. **Passive tasks**: Long dwell (dwelling on a post longer than a content-type-specific threshold)
2. **Active tasks**: Contribution (like, comment, or share)

Tasks are grouped into active vs passive for gate routing. This confirms that LinkedIn's ranking system explicitly treats passive consumption (reading/dwelling) as a first-class engagement signal alongside active engagement.

### Late Fusion Features (What Actually Matters for Ranking)

**Sequence features** (processed through the transformer):
- Actor/root-actor ID embeddings
- Content embeddings (50-dimensional post embedding)
- Categorical features: actor type, verb type, object type, device OS, connection status
- Lightweight numeric: actor popularity, viewer-actor dwell-time affinity, network size

**Context features** (injected after transformer, for final scoring):
- Viewer-actor affinity across 7-365 day time horizons
- Candidate popularity counts
- Bucketed dwell-time popularity (+2.5% absolute Long Dwell AUC lift, the single most impactful feature)
- Post age
- Viewer network strength

### Key Metrics

- Online A/B test: +2.10% increase in time spent
- DAU time spent: +2.38%
- WAU time spent: +1.84%
- "Feed SR shows the biggest metric gains among the most active member segments"
- 80x speedup on transformer forward pass through shared context batching
- Custom CUDA kernel (SRMIS): 2x speedup over standard Flash Attention

### Member Profile Embeddings

The system uses "member profile embeddings" that are "an LLM-based dense representation generated by aggregating member profile information with a Qwen3 0.6B parameter fine-tuned model." This delivered +2% AUC gains for members with <10 historical actions.

**This confirms**: LinkedIn does use a small language model to create a semantic representation of your profile, and this representation influences what content you see. However, this is on the viewer side (what you see in your feed), not necessarily on the creator side (how your content is distributed).

---

---

## 5. LiGR: The Latest Ranking Framework {#5-ligr-the-latest-ranking-framework}

**Paper**: "From Features to Transformers: Redefining Ranking for Scalable Impact"
- **arXiv ID**: 2502.03417
- **Published**: February 2025
- **Confidence**: PEER-REVIEWED

### Architecture

- 16 transformer layers with pre-norm and gating mechanisms
- Up to 5.4B sparse ID embedding parameters + 10M dense parameters
- Sequence length: up to 1,024 historical feed interactions per member (6-month window)
- Training data: 110 million sequences (Jan-Aug 2024)

### The 7-Feature Revolution

LiGR outperforms the previous system (which used 100+ manually engineered features) using only 7 core features:
1. Actor IDs (post author)
2. Post IDs
3. Post type (video/photo)
4. Post age
5. Activity IDs of shared content
6. Post content embeddings
7. Semantic IDs

This is a massive simplification. The transformer learns interaction patterns that previously required hand-crafted history transforms.

### Set-wise Attention (Diversity)

- Top-10 posts undergo set-wise re-ranking where items attend to other items in the same session
- Naturally enforces diversity without explicit rules
- Replaced rule-based diversity constraints (e.g., "minimum 2-item gap between same-actor posts")
- Online A/B test: +0.27% DAU, +0.28% feed time spent

### Scaling Laws Confirmed

"For every order of magnitude increase in training FLOPS, the evaluation Long Dwell AUC improves by approximately 0.015."

This means LinkedIn can predictably improve feed quality by investing more compute. The system will continue getting better.

### Semantic IDs (Content Compression)

Uses RQ-VAE (Residual-Quantized VAE) with 3 hierarchical codebooks to compress post representations from 5.4B to 1.3B parameters. Performance improved +0.4% Long Dwell AUC despite 75% parameter reduction.

---

---

