# LinkedIn Ranking Signals Reference

> Extracted from linkedin-algorithm-research-v2.md
> Confidence tags: CONFIRMED, PEER-REVIEWED, LARGE-SCALE DATA, PRACTITIONER ESTIMATE, UNVERIFIED

## Table of Contents
- [Engagement Signal Hierarchy](#7-engagement-signal-hierarchy)
- [Content Format Performance](#11-content-format-performance)
- [Posting Frequency and Timing](#12-posting-frequency-and-timing)
- [Hashtag Impact](#13-hashtag-impact)
- [Carousel/Document Best Practices](#31-carousel-best-practices)
- [Video Specifications](#32-video-specs)
- [Methodology Notes: Rules vs Best Practices vs Don't Claim](#methodology-notes)

---

## 7. Engagement Signal Hierarchy {#7-engagement-signal-hierarchy}

### What the Papers Confirm

**PEER-REVIEWED**: LinkedIn's ranking model (Feed SR) predicts two categories:
- **Long Dwell**: "dwelling on a post longer than a specified threshold of time, depending on the post-type"
- **Contribution**: "a like, comment, or share on a post"

**PEER-REVIEWED**: The retrieval system's positive engagement label is "Professional Interaction" (PI): "long dwell, react, comment, repost."

**PEER-REVIEWED**: Bucketed dwell-time popularity is the single most impactful late-fusion feature (+2.5% absolute Long Dwell AUC lift).

### The "Saves = 5x Likes" Claim

**Source**: AuthoredUp analysis of 3+ million posts
**Claim**: "1 save gives your post 5x more reach than 1 like" and "1 save boosts twice as much as a meaningful comment"
**Confidence**: LARGE-SCALE DATA (AuthoredUp, 3M+ posts)

**Cross-reference**: Van der Blom's Algorithm InSights 2025 (1.8M posts) states "saved posts now carry more weight than likes or shares."
**Cross-reference**: LinkedIn added saves/sends to post analytics in late 2025, "signaling what the platform values."
**Cross-reference**: Gyanda Sachdeva's 2025 article does NOT mention saves as a ranking signal.
**Cross-reference**: The engineering papers do NOT specifically mention "saves" as a distinct signal. The retrieval system's PI label includes "long dwell, react, comment, repost" but not "save."

**VERDICT**: The 5x multiplier is derived from AuthoredUp's observational analysis of 3M+ posts. It is NOT confirmed by LinkedIn or the engineering papers. The mechanism may be indirect: saving a post likely triggers long dwell (you read it thoroughly before saving), which IS a confirmed ranking signal. The 5x figure should be treated as a PRACTITIONER ESTIMATE, not a confirmed weight.

### The Comment Weight Hierarchy

**LARGE-SCALE DATA** (AuthoredUp): Comments count "twice as much as likes" for early distribution.
**CONFIRMED** (Dan Roth, LinkedIn Editor-in-Chief): LinkedIn rewards posts that get "meaningful comments" -- not empty responses like "great!" or "so true!" but genuine content responses.
**CONFIRMED** (Gyanda Sachdeva): "Automating comments by using a third party program is against our community policies."

**PRACTITIONER ESTIMATE**: Comments >15-25 words carry more algorithmic weight than short comments.

**From the papers**: The ranking model predicts "Contribution" (like, comment, or share) as a single label. The papers do not differentiate between comment lengths. However, the model processes the CONTENT of comments through its transformer, so semantically rich comments would create different signals than empty ones.

### Actual Signal Hierarchy (Cross-Referenced)

Based on cross-referencing all sources:

| Signal | Confidence Level | Evidence |
|--------|-----------------|----------|
| Long dwell time | CONFIRMED (papers + engineering blog) | Explicit prediction target in Feed SR; +2.5% AUC from dwell popularity features |
| Meaningful comments | CONFIRMED (Dan Roth, Gyanda Sachdeva) | Official LinkedIn statements |
| Saves | LARGE-SCALE DATA (AuthoredUp 3M+ posts) | Observational correlation; not confirmed in papers |
| Reactions (likes) | CONFIRMED (papers) | Part of "Professional Interaction" label |
| Reposts/shares | CONFIRMED (papers) | Part of "Professional Interaction" label |
| Reply depth (threaded comments) | PRACTITIONER ESTIMATE | Widely cited but not in papers |
| Comment word count | PRACTITIONER ESTIMATE | No paper evidence; inferred from "meaningful comments" guidance |

---

---

## 11. Content Format Performance {#11-content-format-performance}

### AuthoredUp Data (621K+ posts, personal profiles)

**Confidence**: LARGE-SCALE DATA

| Format | Reach Multiplier | Median Reach YoY Change |
|--------|-----------------|------------------------|
| Polls | 1.64x (+24% from 2023-24) | -6.7% |
| Documents/Carousels | 1.45x | -25% |
| Images | 1.18x | -27.4% |
| Video | 1.10x | -27.6% |
| Text | 0.88x | -28.4% |

### SocialInsider Data (1.3M business posts, 16,645 pages, 2025)

**Confidence**: LARGE-SCALE DATA

| Format | Engagement Rate | YoY Change |
|--------|----------------|-----------|
| Native Document | 7.00% | +14% |
| Multi-image | 6.45% | -2.3% |
| Video | 6.00% | +7% |
| Image | 5.30% | +9% |
| Text | 4.50% | +12% |
| Poll | 4.20% | -4.5% |
| Link | 3.25% | -1.5% |

### Buffer Data (1M+ posts via Buffer platform)

**Confidence**: LARGE-SCALE DATA

- PDF Carousels: nearly 6x more engagement than text-only posts
- Carousels: 21.77% engagement rate (Buffer State of Social 2026)
- Video: 7.35%
- Images: 6.52%
- Link posts: 3.81%
- Text posts: 3.18%

**Note**: Buffer's carousel engagement rate (21.77%) is dramatically higher than SocialInsider's (7.00%). This likely reflects different engagement rate formulas. Buffer calculates engagement by reach; SocialInsider by impressions. Always note the denominator.

### Video Performance Decline (SocialInsider, 2025-2026)

| Follower Size | 2025 Avg Views | 2026 Avg Views | YoY Change |
|----------------|----------------|----------------|-----------|
| 1-5K | 190 | 155 | -18.4% |
| 5-10K | 400 | 245 | -38.75% |
| 10-50K | 1,000 | 585 | -41.5% |
| 50-100K | 765 | 360 | -52.9% |
| 100K-1M | 2,430 | 1,380 | -43.2% |

Average 36% YoY decline across all page sizes. "LinkedIn just isn't a video-first platform. There's no real discovery engine." (SocialInsider expert commentary)

### Cross-Reference Summary

All three large-scale datasets agree:
- Documents/carousels are the top-performing format
- Link posts are the worst-performing format
- Video performs moderately but is declining significantly
- Text-only posts underperform most visual formats

---

---

## 12. Posting Frequency and Timing {#12-posting-frequency-and-timing}

### LinkedIn Official Guidance

**CONFIRMED** (Gyanda Sachdeva, LinkedIn VP of Product, 2025):
"Members posting twice weekly see up to 5x more profile views on average."
Recommended: 2-5 posts per week.
"Quality matters more than quantity; posting multiple times daily won't boost reach since users see the most relevant content."

### Buffer Data (4.8M posts analyzed)

**Confidence**: LARGE-SCALE DATA

**Best times by day (2026 data)**:
- Monday: 10 PM, 5 PM, 9 PM
- Tuesday: 4 PM, 5 PM, 10 PM
- Wednesday: 4 PM, 3 PM, 5 PM (highest engagement day)
- Thursday: 5 PM, 7 PM, 9 PM
- Friday: 3 PM, 4 PM, 5 PM
- Saturday: 9 AM, 6 PM, 10 PM
- Sunday: 10 PM, 9 PM, 6 AM

**Key shift from 2025 to 2026**: In 2025, peak engagement was "almost entirely confined to working hours." In 2026, evening slots (3-8 PM) now capture the strongest numbers, a significant behavioral change.

**Posting frequency impact** (Buffer, 4.8M channel-week observations):
- 2-5 posts/week: ~1,182 more impressions per post; 0.23% engagement lift vs once-weekly
- 6-10 posts/week: +5,001 impressions per post
- 11+ posts/week: ~17,000 more impressions per post; 3x more engagements; +1.4 percentage point engagement rate lift

### ContentIn Data (Q2-Q3 2025)

**Confidence**: PRACTITIONER ESTIMATE (sample size not specified)

- Consistent posters: ~5,000 followers gained on average over 6 months
- Inconsistent posters: 783 followers gained
- 6.4x follower growth advantage for consistent posting

### Van der Blom Estimate

**Confidence**: LARGE-SCALE DATA (part of 1.8M post analysis)

- Avoid posting more than once in 24 hours
- Recommended: 3-5 times per week

---

---

## 13. Hashtag Impact {#13-hashtag-impact}

### LinkedIn Official Position

**CONFIRMED** (Gyanda Sachdeva, LinkedIn VP of Product, 2025):
"Hashtags do not impact distribution so no need to include them."
They remain useful for tracking and searchability only.

**CONFIRMED** (Laura Lorenzetti, LinkedIn Sr. Director/Executive Editor):
"A nice to have, not a need to have. Don't use too many, and it's ok if you don't use them."

### AuthoredUp/Van der Blom Data

**Confidence**: LARGE-SCALE DATA

- Hashtags have had "no impact" on reach over "past eight months"
- 3-5 hashtags: "slightly reduce visibility"
- 6+ hashtags: "seriously sabotage reach"
- Maximum recommended: 3

### Verdict

This is one of the clearest findings in the research. **LinkedIn's own VP of Product says hashtags don't impact distribution.** Practitioner data confirms no reach benefit and potential negative effects from overuse. Hashtags serve only as categorical labels for search/discoverability, not as algorithmic amplifiers.

---

---

## 31. Carousel/Document Best Practices (Specific) {#31-carousel-best-practices}

### Optimal Slide Count (Data-Backed)

Multiple datasets provide slide count guidance, though with some variation:

| Source | Optimal Range | Peak Engagement | Completion Rate |
|--------|--------------|-----------------|-----------------|
| PostNitro (2025 analysis) | 5-7 slides | Highest completion (65-75%) | Best for mobile |
| PostNitro (depth content) | 8-12 slides | Good balance (45-55% completion) | Lower but deeper engagement |
| Dataslayer (Feb 2026) | 8-15 slides | Document posts get 3x higher engagement | Not specified |
| NealSchaffer (2026 guide) | 6-12 slides | Sweet spot for LinkedIn | Engagement drops after slide 10 |

**Cross-reference consensus**: 8-12 slides is the most frequently cited optimal range. Under 5 slides feels insubstantial; over 15 slides causes "swipe fatigue" where users abandon before reaching the CTA.

**Sources**:
- [PostNitro - LinkedIn Carousel Engagement Stats 2025](https://postnitro.ai/blog/post/linkedin-carousel-engagement-stats-2025)
- [Dataslayer - LinkedIn Algorithm 2026: Document Posts Get 3x Higher Engagement](https://www.dataslayer.ai/blog/linkedin-algorithm-february-2026-whats-working-now)

**Confidence**: LARGE-SCALE DATA (multiple analyses); the exact "sweet spot" varies by 2-3 slides across sources

### Design Specs That Affect Performance

**Dimensions**:
- Square: 1080 x 1080 px (works well on desktop and mobile)
- Portrait (recommended): 1080 x 1350 px (4:5 ratio). Occupies more vertical space in the mobile feed, directly correlated with higher engagement rates.
- LinkedIn allows up to 4320 x 4320 px maximum.

**File specifications**:
- Format: PDF (preferred, stays crisp), PPT, PPTX, DOC, DOCX also accepted
- Maximum file size: 100 MB (LinkedIn limit)
- Recommended file size: under 10 MB (faster loading on mobile; under 3 MB ideal)
- Maximum slides: 300 (LinkedIn limit), but never approach this
- Color mode: RGB, 72 DPI
- Safe zone: keep key content within central 880 x 880 px area; leave 80 px padding on all sides; avoid logos/CTAs within 60 px of edges

**Text specifications**:
- Minimum text size: 28px (mobile readability)
- High contrast required (dark text on light backgrounds or vice versa)
- Slide 1 = hook (must stop the scroll without being clickbait)
- Final slide = CTA (drive action: comment, save, follow, visit)

**Sources**:
- [WaveGen - LinkedIn Carousel Size 2026](https://wavegen.ai/linkedin-carousel-size)
- [Postiv - LinkedIn Carousel Dimensions 2026](https://postiv.ai/blog/linkedin-carousel-size)
- [TryMyPost - LinkedIn PDF Carousel Specs](https://www.trymypost.com/blog/linkedin-pdf-carousel-specs)

**Confidence**: CONFIRMED (LinkedIn technical upload limits); PRACTITIONER ESTIMATE (design best practices and safe zones)

### Do PDF Carousels Still Outperform in 2026?

**Yes.** Every large-scale dataset from 2025-2026 confirms document/carousel posts as the top-performing organic format:

| Source | Carousel Engagement Rate | Next Best Format | Multiple Over Text |
|--------|-------------------------|------------------|-------------------|
| Buffer (1M+ posts, 2026) | 21.77% | Video 7.35% | 596% higher than text |
| SocialInsider (1.3M posts, 2026) | 7.00% (documents) | Multi-image 6.45% | 56% higher than text |
| AuthoredUp (621K+ posts) | 1.45x reach multiplier | Polls 1.64x | 65% higher than text |
| Dataslayer (Feb 2026) | 3x higher engagement | Not specified | 3x over baseline |

**Note**: AuthoredUp's data shows polls with a higher reach multiplier (1.64x) than documents (1.45x), but polls are declining (-6.7% YoY) while documents maintain stronger engagement quality metrics. SocialInsider's 2026 data shows multi-image carousels (6.60%) slightly outperforming document carousels (6.10%), suggesting the newer multi-image carousel format may be gaining ground on PDF documents.

**Confidence**: LARGE-SCALE DATA (consistent across all four major datasets)

### Swipe-Through Rate as an Engagement Signal

The swipe-through motion on carousels naturally increases dwell time, which is LinkedIn's confirmed primary ranking signal. Each swipe represents continued attention, and the system measures how long users engage with content.

**PRACTITIONER ESTIMATE**: While LinkedIn has not confirmed "swipe-through rate" as a named metric, the mechanism aligns with confirmed signals:
- Each slide swipe extends dwell time (CONFIRMED ranking signal)
- Carousel completion correlates with higher engagement actions (saves, comments) that are confirmed signals
- The retrieval system updates engagement percentiles within 30 minutes, so a carousel generating sustained swipes would see rapid ranking improvement

No LinkedIn paper or engineering blog mentions swipe-through rate explicitly. The closest confirmed mechanism is dwell time, which carousels naturally maximize.

**Confidence**: PRACTITIONER ESTIMATE (logical inference from confirmed dwell time mechanics; no direct confirmation)

---

---

## 32. Video Specifications That Affect Algorithm {#32-video-specs}

### Optimal Video Length (With Data)

| Length | Use Case | Engagement Data |
|--------|----------|----------------|
| Under 30 seconds | Paid campaigns | Sweet spot for ad performance (LinkedIn Marketing Solutions) |
| Under 60 seconds | Organic short-form | Highest engagement rates; best for the new vertical video feed |
| 1-2 minutes | Educational content | Good retention for instructional content; retention drops significantly after 2 minutes |
| 3-10 minutes | Deep-dive content | Lower completion rates but deeper engagement per viewer |

**LARGE-SCALE DATA** (OpusClip analysis): Retention drops significantly after the 2-minute mark for most content types. Videos under 60 seconds in 4:5 format get the most comments.

**CONFIRMED** (LinkedIn): Native video uploads can be up to 10 minutes (15 minutes from mobile in some regions). LinkedIn's short-form video feed specifically promotes content under 60 seconds.

**Sources**:
- [OpusClip - The Ideal LinkedIn Video Length & Format for Retention](https://www.opus.pro/blog/ideal-linkedin-video-length-format-for-retention)
- [SocialRails - LinkedIn Video Format 2026](https://socialrails.com/blog/linkedin-video-format-specs-guide)

**Confidence**: LARGE-SCALE DATA (retention data); CONFIRMED (LinkedIn upload limits and short-form feed specs)

### Captions Impact on Completion Rate

**LARGE-SCALE DATA** (Multiple industry studies):
- 85% of LinkedIn videos are initially watched without sound
- Adding captions increases view time by up to 40% (some sources cite 32% increase in watch time and 29% increase in engagement)
- Captions should be large enough to read on mobile, positioned in the lower third, styled with high contrast

**Caption delivery options**:
1. Burn subtitles directly into the video (most reliable)
2. Upload an .SRT file alongside the video
3. Use LinkedIn's auto-caption feature (less reliable for technical terminology)

**Confidence**: LARGE-SCALE DATA (85% silent viewing is widely cited across multiple studies; the 32-40% view time increase varies by source)

### Vertical vs Horizontal Performance Data

**CONFIRMED** (LinkedIn internal data, cited via LinkedFusion): Vertical videos receive 84% higher engagement rates than landscape videos.

**PRACTITIONER ESTIMATE** (Multiple sources): Over 80% of LinkedIn video views occur on mobile devices. Vertical (9:16) and portrait (4:5) formats maximize mobile screen real estate.

| Aspect Ratio | Best For | Mobile Experience |
|-------------|----------|-------------------|
| 9:16 (vertical) | Short-form feed, Reels-style | Full-screen immersive; highest engagement |
| 4:5 (portrait) | Feed posts | Takes up more space than square; strong mobile performance |
| 1:1 (square) | Universal | Good on both mobile and desktop |
| 16:9 (landscape) | Webinars, presentations | Poor mobile experience; lowest engagement |

**Sources**:
- [LinkedFusion - LinkedIn New Features and Updates 2026](https://www.linkedfusion.io/blogs/linkedin-new-features-and-updates/)
- [Pixazo - What is the Best LinkedIn Video Size?](https://www.pixazo.ai/blog/linkedin-video-size)

**Confidence**: LARGE-SCALE DATA (LinkedIn's own cited 84% figure via LinkedFusion); CONFIRMED (mobile usage data)

### Native Video vs YouTube Links

**LARGE-SCALE DATA** (Multiple sources):
- Native videos get approximately 5x more engagement than external video links
- Native uploads receive ~38% higher engagement than identical content shared via YouTube links
- Native videos autoplay in the feed; YouTube links show as static thumbnails requiring a click

**The mechanism is behavioral and architectural**: A YouTube link sends users off LinkedIn, terminating dwell time and reducing all on-platform engagement signals. Native video keeps users on-platform, generating dwell time data that feeds directly into the ranking model.

**Recommended strategy**: Upload a short clip (30-60 seconds) as native video with the key insight. Mention the full video's availability on YouTube in the post text or first comment.

**Sources**:
- [GrowLeads - LinkedIn Algorithm 2026: Text vs Video Strategy Exposed](https://growleads.io/blog/linkedin-algorithm-2026-text-vs-video-reach/)
- [JeffBullas - Is it better to post a video directly to LinkedIn or share a YouTube link?](https://www.jeffbullas.com/thread/is-it-better-to-post-a-video-directly-to-linkedin-or-share-a-youtube-link/)

**Confidence**: LARGE-SCALE DATA (5x figure widely cited); PRACTITIONER ESTIMATE (38% figure from a single analysis)

### Short-Form Video Feed (New in 2026)

LinkedIn launched a TikTok-style immersive short-form video feed accessible via a "Video" tab in the mobile app navigation:

**CONFIRMED** (LinkedIn product release):
- Full-screen, vertical, scrollable video feed
- Interest-based discovery algorithm (not limited to connections), similar to TikTok's FYP
- Videos surfaced in "Videos For You" recommendations on other users' profiles
- 36% year-over-year growth in total video viewership (LinkedIn data)
- 27% of consumers say short-form video is the most engaging LinkedIn in-feed content type

**Key difference from the main feed**: The short-form video feed uses recommendation-based discovery rather than connection-based distribution. This means video content has a pathway to reach users who don't follow you, a mechanism previously limited on LinkedIn.

**Optimal specs for the video feed**:
- Format: 9:16 vertical
- Length: under 60 seconds
- Captions: burned in (required for silent viewing)
- Content: professional/educational (LinkedIn's context still applies)

**Sources**:
- [Loomly - How to Use the New LinkedIn Video Feed](https://www.loomly.com/blog/linkedin-video)
- [Kapwing - LinkedIn Vertical Video Guide](https://www.kapwing.com/resources/linkedin-shorts-video-guide-limit-aspect-ratio-and-how-to-download/)
- [Inc - The TikToking of LinkedIn Begins](https://www.inc.com/kit-eaton/the-tiktoking-of-linkedin-begins-short-form-vertical-videos-hit-work-social-media-platform.html)

**Confidence**: CONFIRMED (LinkedIn product feature); LARGE-SCALE DATA (36% viewership growth from LinkedIn data)

---

---

## Methodology Notes for Skill Development

### What to treat as rules

1. LinkedIn officially says: knowledge/expertise content is prioritized (CONFIRMED)
2. Dwell time is a first-class ranking signal (CONFIRMED in papers)
3. Hashtags don't affect distribution (CONFIRMED by VP of Product)
4. Engagement pods are actively detected and penalized (CONFIRMED)
5. Comments should be meaningful, not performative (CONFIRMED by Editor-in-Chief)
6. The system is semantically aware through LLM processing (CONFIRMED in papers)
7. Documents/carousels outperform all formats across all datasets
8. Link posts underperform all native formats across all datasets
9. Replying to comments boosts engagement +30% (LARGE-SCALE DATA)
10. Posting 2-5x/week is the recommended frequency (CONFIRMED)

### What to present as best practices (not guaranteed rules)

1. Early engagement within 60-90 minutes is important (PRACTITIONER CONSENSUS)
2. Saves likely carry more weight than likes (LARGE-SCALE DATA, not confirmed)
3. AI-generated content may underperform (behavioral, not confirmed penalty)
4. Profile-content alignment matters (inferred from papers, not confirmed as ranking signal)
5. Consistent topical posting builds algorithmic expertise recognition over time (inferred)

### What to explicitly NOT claim

1. Specific engagement signal weights (no one knows the actual weights)
2. A specific "link penalty" percentage
3. That LinkedIn detects AI-generated text
4. That SSI affects feed reach
5. That editing posts kills reach
6. Specific dwell time thresholds in seconds
7. That 360Brew is currently in production (it may be, but it's unconfirmed)

---

---

