# AI Product Case Studies

Written PM artifacts on AI product design — architecture decisions, build vs. buy trade-offs, metric design for AI features, and lessons from shipping LLM products.

Built by [Hani Aladham](https://github.com/haniadham2) — AI Product Manager

> This repo contains no code. It contains the thinking that makes AI products work.

---

## What's Here

| Case Study | Core Question |
|---|---|
| [01 – LLM-as-Ranker vs. Rule-Based Ranking](case-studies/01-llm-ranker-vs-rules.md) | When does an LLM ranker beat a keyword/rule system? When does it not? |
| [02 – Cold Start in AI Personalization](case-studies/02-cold-start-personalization.md) | How do you personalize before you have user history? |
| [03 – Build vs. Buy: LLM Infrastructure](case-studies/03-build-vs-buy-llm-infra.md) | When do you call OpenAI directly vs. use an abstraction layer? |
| [04 – Metric Design for AI Features](case-studies/04-metric-design-ai.md) | How do you measure whether an AI feature is actually working? |
| [05 – Prompt Engineering as Product Decisions](case-studies/05-prompt-engineering-product.md) | Why prompt changes are product decisions, not just engineering tasks |
| [06 – When Not to Use AI](case-studies/06-when-not-ai.md) | The cases where deterministic systems beat LLMs |

---

## Case Study 01: LLM-as-Ranker vs. Rule-Based Ranking

**The question:** Should a recommendation system use a rules engine or an LLM to rank results?

### The Problem with Rules

Rule-based ranking is brittle:

```
IF genre = "jazz" AND time = "evening" THEN score += 2
IF venue_size < 200 AND user_pref = "intimate" THEN score += 3
```

This breaks the moment a user says *"something chill, not too loud"* — there's no rule for "chill" and no field for "loud."

### Why LLM Ranking Works for This

LLMs handle natural language signals natively:

| User Input | Rule System | LLM Ranker |
|---|---|---|
| "Something chill" | No match | Interprets as low-energy, intimate venue |
| "Not too crowded" | No field | Maps to small/mid-size venue preference |
| "Like last time but different" | No memory | Uses session context to diversify |
| "Good for a first date" | No context field | Infers occasion, tone, venue type |

### When Rules Still Win

LLMs are not always the right ranker:

| Scenario | Better Approach | Why |
|---|---|---|
| Hard constraints (price < $20) | Rules / filter | LLMs can "round" constraints; rules are exact |
| High-volume, low-latency (< 100ms) | ML ranker | LLM inference is too slow at scale |
| Fully structured catalog data | Collaborative filtering | When user behavior data exists, ML > LLM |
| Safety-critical ranking (medical, legal) | Rules + human review | LLMs introduce unacceptable hallucination risk |

### Decision Framework

```
Do users express preferences in natural language?
├── YES → LLM ranker (handles nuance, cold start)
│         └── Do you have 10K+ daily sessions?
│             ├── NO  → LLM-only is fine
│             └── YES → Hybrid: ML retrieval + LLM reranking
└── NO  → Rules or ML ranker
          └── Do you have user behavior history?
              ├── YES → Collaborative filtering (matrix factorization)
              └── NO  → Rule-based with popularity fallback
```

**Applied:** ERB uses LLM-as-ranker because users express preferences conversationally and the system has zero behavioral history at launch (cold start). [Full decision log →](https://github.com/haniadham2/ai-event-recommendation-agent/blob/main/docs/product_decisions.md)

---

## Case Study 02: Cold Start in AI Personalization

**The question:** How do you personalize recommendations before you have any user data?

### The Cold Start Problem

Collaborative filtering requires behavioral history:
- User A liked X, Y, Z → recommend W
- User B is similar to A → recommend W to B

But at launch, you have zero users. Zero history. Zero signal.

### Four Cold Start Strategies

| Strategy | Mechanism | When to Use |
|---|---|---|
| **Popularity fallback** | Surface most-clicked/rated items | Always — it's the floor |
| **Explicit preference elicitation** | Ask the user directly | When you can add 1–2 onboarding questions without friction |
| **LLM-as-ranker** | Personalize from current conversation | When preferences are expressed conversationally |
| **Transfer learning** | Use signals from adjacent domain | When you have data in a related system |

### Applied: ERB Cold Start Approach

ERB has no user history at launch. Strategy:

1. **Explicit elicitation:** First message asks "What kind of music are you into?"
2. **LLM-as-ranker:** Personalizes from conversation context (no history needed)
3. **Popularity fallback:** When no preference stated → surface known San Diego venues

This sidesteps cold start entirely for v1. V2 would persist preferences across sessions to build behavioral history.

**Key insight:** LLMs solve cold start by treating the current conversation as the feature vector. You don't need history if you can extract signals from text in real time.

---

## Case Study 03: Build vs. Buy — LLM Infrastructure

**The question:** When do you call OpenAI directly? When do you add an abstraction layer?

### The Trade-off

| Approach | Pros | Cons |
|---|---|---|
| Direct OpenAI API | Simpler, fewer dependencies | Vendor lock-in, hard to swap models |
| LiteLLM abstraction | Model-agnostic, one interface for all providers | One extra dependency, slight overhead |
| Self-hosted (vLLM, Ollama) | No API costs, full control | Infra burden, GPU required |
| LLM Gateway (Portkey, Helicone) | Caching, logging, rate limiting | Additional service, cost |

### Decision Framework

```
Is this a prototype or throwaway project?
├── YES → Direct API call (simplest)
└── NO  → Will you ever need to swap models?
          ├── YES → LiteLLM or equivalent abstraction
          └── NO  → Direct API is fine
                    └── Do you need caching/logging/rate limits?
                        ├── YES → Add LLM Gateway
                        └── NO  → Direct API
```

### Applied: ERB Uses LiteLLM

ERB uses LiteLLM because:
- The LLM market moves fast — GPT-4o pricing/availability will change
- One line change to swap OpenAI for Groq (Llama 3.3) or AWS Bedrock (Claude)
- Setup cost: ~1 hour. Flexibility value: high

```python
# With LiteLLM — swap provider in one place
response = litellm.completion(
    model="gpt-4o",        # change to "groq/llama-3.3-70b" or "bedrock/claude-3-5-sonnet" with zero other changes
    messages=messages
)
```

**Rule:** Use an abstraction layer any time vendor lock-in risk is higher than the cost of one extra dependency.

---

## Case Study 04: Metric Design for AI Features

**The question:** How do you know if your AI feature is actually working?

### The Metric Trap

The easiest metrics to measure are the least useful:
- **Token count** — measures output length, not quality
- **Response time** — measures speed, not value
- **User rating (thumbs up/down)** — noisy, low response rate, gameable

The metrics that matter are harder to measure:
- Did the user get what they came for?
- Did they come back?
- Did AI do better than the alternative (search, human, status quo)?

### Metric Stack for AI Features

| Layer | Metric Type | Examples |
|---|---|---|
| **AI quality** | Output quality | Relevance score, hallucination rate, safety pass rate |
| **User behavior** | Engagement | CTR on recommendations, session depth, return rate |
| **Product impact** | Business | Time-to-value, task completion rate, support deflection |
| **Counter-metrics** | Harm prevention | Error rate, user complaints, harmful output rate |

### Applied: ERB Metric Design

| Metric | Target | Why This Number |
|---|---|---|
| Relevance score | > 4.0 / 5 | Below 4.0, users notice quality issues |
| Hallucination rate | < 5% | 1 bad recommendation in 20 is the trust threshold |
| Time to first recommendation | < 30s | WhatsApp UX expectation |
| Session return rate | > 40% | Signals habit formation, not one-time curiosity |
| Messages per session | > 4 | Conversation depth signals engagement, not bounce |

**Key design principle:** Always include at least one counter-metric. If you only optimize for relevance score, you might increase it by being more generic (fewer specific claims = fewer wrong claims). Counter-metric: diversity score.

---

## Case Study 05: Prompt Engineering as Product Decisions

**The question:** Why are prompt changes product decisions, not just engineering tasks?

### The Product Dimensions of a Prompt

A system prompt encodes:

| Dimension | Engineering View | Product View |
|---|---|---|
| Persona ("You are ERB...") | String | Brand voice, user expectation |
| Constraints ("One question at a time") | Rule | UX decision about conversation flow |
| Ranking signals ("Prioritize free events...") | Logic | Feature prioritization |
| Failure behavior ("If unsure, say so") | Error handling | Trust and transparency strategy |
| Format instructions ("Use bullet points") | Output spec | Mobile UX decision |

Changing any of these is a product decision with user-visible consequences.

### Prompt Versioning = Product Versioning

ERB went through 3 prompt versions:

| Version | Core Change | User Impact |
|---|---|---|
| V1 | Generic "helpful assistant" | 72% genre match rate — too generic |
| V2 | Added structured output format | More readable but robotic tone — engagement dropped |
| V3 | Explicit ranking logic + persona + honest uncertainty | 94% genre match, natural conversational tone |

**V2 lesson:** Format improvements can hurt if they come at the cost of naturalness. Users prefer a useful answer that reads like a person over a structured answer that reads like a template.

Full prompt engineering log: [docs/PROMPT_ENGINEERING.md](https://github.com/haniadham2/ai-event-recommendation-agent/blob/main/docs/PROMPT_ENGINEERING.md)

---

## Case Study 06: When Not to Use AI

**The question:** What are the cases where a deterministic system is better than an LLM?

### The Default Bias Toward AI

There's a tendency to reach for LLMs because they're capable. But capability doesn't mean fit.

### When Deterministic Beats LLM

| Scenario | Why Not LLM | Better Approach |
|---|---|---|
| Exact price filtering ($0–$20) | LLMs approximate; rules are exact | SQL filter before LLM call |
| Date/time parsing | LLMs make timezone errors | dateutil or dedicated parser |
| Structured data extraction (JSON) | LLMs drift on format | Regex or schema validation layer |
| Hard safety rules ("never recommend X") | LLMs can be prompted around rules | Hard-coded filter post-LLM |
| High-frequency, low-variance decisions | LLMs add latency for no gain | Rule engine or lookup table |

### The Hybrid Pattern

The right architecture for most AI products is hybrid:

```
User Input
    │
    ▼
[Rules/Filters] ──► pre-filter hard constraints (price, date, location)
    │
    ▼
[LLM Ranker] ──► rank and personalize filtered candidates
    │
    ▼
[Rules/Validators] ──► post-process: format, safety check, hard removes
    │
    ▼
User Output
```

**Applied in ERB:** Hard constraints (date, budget) would be pre-filtered in V2 before LLM ranking. V1 passes all constraints to the LLM — acceptable at small scale, but imprecise.

---

## How to Use This Repo

Each case study follows the same structure:

1. **The question** — what product decision is being analyzed
2. **The problem** — why this is hard / what the naive approach gets wrong
3. **The framework** — a decision tree or rubric for making the call
4. **Applied** — how this played out in a real project
5. **When to revisit** — what changes would make a different answer correct

---

## Related Projects

- [ERB – AI Event Recommendation Agent](https://github.com/haniadham2/ai-event-recommendation-agent) — the system many of these decisions came from
- [LLM Evaluation Framework](https://github.com/haniadham2/llm-evaluation-framework) — how to measure whether the decisions worked

---

📫 [LinkedIn](https://www.linkedin.com/in/hani-adham-28963118/) · [GitHub](https://github.com/haniadham2)
