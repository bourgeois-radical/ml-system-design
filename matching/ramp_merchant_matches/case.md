# [How Ramp Fixes Merchant Matches with AI](https://engineering.ramp.com/post/fixing-merchant-classifications-with-ai)

## Problem space
**Business:** Ramp is a SaaS that provides companies with cards and software to help employees manage spending. It is an expense-tracking platform for businesses. The platform might lose customers due to incorrectly matching a junk transaction string (with its MCC — Merchant Category Code) to the wrong merchant; when this happens, we also get a mismatch of category. When a hotel becomes an entertainment merchant, we are in trouble, because the company allocated a budget for accommodation and not entertainment. We might lose customers because we create a lot of overhead for them — customer churn is the worst-case scenario.
Also creates support overhead: "you must contact your finance team, who may escalate to Ramp support to get this fixed"

---

**Tech side:** Ramp has a lookup database that already maps transactions to merchants, but it is not perfect. The mapping is many-to-one: many transaction acceptor strings map to a single merchant. For example, `HIL*HOTEL NYC`, `HILTON*HOT`, and `HIL*HOTEL BOS` are all different acceptor strings that should resolve to one merchant, Hilton Hotels. The strings vary because of different locations, payment processors, terminals, and truncation, but they all point to the same clean merchant record, which carries the fields name, website, category, and logo.
The problem of fixing merchant classifications scales proportionally with the number of Ramp card transactions. A manual approach to handling these requests simply is not sustainable as they grow.

---

## Solution space

**Overview**: Ramp solved this problem using an AI agent consisting of a large language model (LLM) backed by embeddings and rapid online analytical processing (OLAP) queries, multimodal retrieval augmented generation (RAG), and a set of carefully constructed guardrails.

Ramp has been monitoring agent's performance on incorrect merchant reports for several months. **It acts properly on nearly all of them.** Instead of waiting for hours for manual human intervention, the customers are unblocked by the agent in less than 10 seconds. Furthermore, this agent unlocks the potential to more easily 100X the transactions without worrying about 100Xing the customer support staff.

---

# Mock Interview: "Match transactions to merchants"

**Format:** 45 min. Interviewer lines in **bold**. Your spoken lines in plain text. Margin notes in *italics* explain *why* you're saying it — read those, don't say them.

---

## [0:00–0:02] The opening

**Interviewer:** "Let's design a system that matches card transactions to merchants. Go ahead."

You:

"Before I design anything, let me anchor on the business problem, because it'll drive every tradeoff later.

The product is a corporate card and spend-management platform. When an employee swipes, we receive a transaction, and we want to attach it to a clean *merchant* — a record with a real name, website, category, and logo. The reason this matters commercially: companies set spend policies per category. If we map a hotel to an 'entertainment' merchant instead of 'lodging,' a legitimate charge gets flagged out-of-policy, the employee gets blocked, finance gets pulled in, and we generate support load. At scale that's churn. So the cost of a *wrong* match is much higher than the cost of being slightly slow.

That asymmetry — precision matters more than raw speed — is the lens I'll use throughout. Does that framing match what you have in mind?"

> *Why this works:* you did your point (0) — business case first — and you closed with a one-line confirmation rather than an open question. You've also planted the precision-over-latency seed you'll harvest later. The interviewer now just has to nod.

**Interviewer:** "Yes, that's the problem. Go on."

---

## [0:02–0:06] Requirements & scoping — assumptions, not questions

You:

"I'll state my assumptions and you can correct me rather than me interrogating you.

On **scale**, I'll assume something like 10 million transactions/day — roughly 100 transactions/second average, and I'll plan for ~5–10× burst, so call it 1,000 TPS peak. I'll assume we already have a merchant database on the order of 10 million merchants. Tell me if I'm off by an order of magnitude, because that changes my indexing choices.

On the **input contract**: each transaction gives me a card-acceptor string — a messy, truncated string like `PTI*BRYANTPARKWV` — plus an MCC category code and some location data. Critically, this string is *not* a clean name; it's processor junk, it's truncated to legacy character limits, and the same merchant emits many different strings across locations and processors. So this is fundamentally a **many-to-one entity-resolution problem**: many dirty strings collapse onto one merchant.

On **the two surfaces** I think we're actually building — and tell me which one you want me to focus on:

1. The **automatic matcher** that runs on every incoming transaction. High volume, must be cheap and fast.
2. The **repair flow**, where a user reports a bad match and supplies a corrected name/website/category, and we decide how to fix it. Lower volume, higher stakes per call, latency budget is generous.

These have very different constraints, so I don't want to design one and accidentally answer for the other."

**Interviewer:** "Assume 10M transactions a day is fine. Let's focus mostly on the automatic matcher, but I'll want you to touch the repair flow later."

> *Tricky point:* notice you offered the interviewer a fork (point 3: give options, pick the likely one) instead of asking "which one should I do?" You let *them* prune. That's the "less the interviewer talks" principle — you give them cheap binary decisions, not open-ended labor.

You:

~~"Good. One more assumption on **non-functional requirements** so I size things correctly: for the auto-matcher I'll target the match completing well within the authorization window — the relevant number is that card networks expect an auth decision in low single-digit seconds, but our *matching* doesn't have to block authorization. I'll come back to that distinction because it changes the latency budget a lot.~~

"Quick assumption about timing, and there are really two ways to design this.
**Option A** is asynchronous: the merchant match does not need to finish while the swipe is being authorized. We approve or decline the charge first — that only needs the spend limit and a fraud check, not the clean merchant — and then we run the match right after, off the critical path. That gives the matcher a relaxed budget, seconds instead of milliseconds, which lets me use a heavier, more accurate model.

**Option B** is synchronous: matching has to finish inside the authorization window, so I'd be targeting well within the ~1–3 second deadline. That's more constrained and forces a lighter, cheaper model.

I'll go with Option A, async, because the merchant match isn't actually an input to the approve/decline decision, so there's no reason to pay for it on the hot path. The one caveat is category-based policy rules — if a company wants to block an out-of-category charge at swipe time, I'd use a cheap provisional category during auth and reconcile with the accurate match afterward. I'll come back to this, because moving matching off the auth path is the main lever on my whole latency budget."

For **success metrics**, the business metric is *out-of-policy false flags* and *support tickets*, and the ML proxy is *match precision*. I'll assume we'd rather abstain than mismatch — i.e. leaving a transaction 'unmatched / low-confidence' is cheaper than confidently wrong. Sound right?"

**Interviewer:** "Yes. Abstaining is acceptable."

> *This is a huge unlock they just handed you.* "Abstaining is allowed" means you can build a confidence threshold and route low-confidence cases to a fallback. Bank that.

---

## [0:06–0:11] High-level architecture — get something on the board

> *Whiteboard now. Point (3): be fluent in the tool. Draw boxes, talk while you draw.*

You:

"Let me sketch a baseline first, deliberately simple, then I'll improve it. I'm a fan of getting an end-to-end skeleton on the board and then attacking its weakest link.

```
Transaction ──> [Normalizer] ──> [Candidate Generation] ──> [Scorer/Ranker] ──> decision
   (acceptor                          (retrieval: get ~50         (pick best merchant
    + MCC +                            plausible merchants)        OR abstain)
    location)                              │
                                           ▼
                                   [Merchant DB + Vector Index]
```

The shape I'm reaching for is the classic **two-stage retrieve-then-rank** pattern, same as search or recommendation:

- **Stage 1, candidate generation:** cheaply narrow 10M merchants down to ~50 plausible ones. Recall-oriented — I'd rather over-include here.
- **Stage 2, scoring:** spend more compute ranking those 50 precisely, and decide top-1 vs abstain. Precision-oriented.

The reason to split is cost: I cannot run an expensive model against 10M merchants per transaction, but I *can* run it against 50. This is the single most important architectural decision and everything else hangs off it. Let me justify each stage."

> *Why two-stage is the money move:* almost every large-scale matching/recsys/search problem decomposes this way, and naming it explicitly signals seniority. Don't skip straight to "I'll embed everything and do nearest neighbor" — that conflates the stages and you'll trip on cost later.

---

## [0:11–0:20] Data considerations

> *Point (4): labels, features, representation, imbalance. Spend your ~8–9 min here. This is where mid-level candidates get thin and senior candidates shine.*

You:

"**Labels.** This is the part I'm most excited about, because we get labels almost for free. Three sources, in increasing noisiness:

- **Strong positive labels:** the user repair reports. When a user corrects a match, that's a gold (transaction → correct merchant) pair. Low volume, very high quality.
- **Weak positive labels:** *the absence of a follow-up correction*. If a transaction was auto-matched and nobody complained, it's *probably* right — like how people only leave a Yelp review when something's wrong. Noisy but enormous volume.

~~- **Implicit grouping:** transactions that share a merchant in our existing DB give us same-merchant clusters to learn embeddings from.~~ - **Existing mappings:** every past transaction is already assigned to a merchant. To build a merchant's embedding, we embed the acceptor strings of its past transactions and pool them into one vector. That vector captures how the merchant *actually shows up* in transaction data (its real, messy strings), not its clean official name — which is exactly what we need, since incoming
transactions are also messy strings.

So I don't need a labeling budget; I need a pipeline that harvests these signals. I'd be explicit that the weak label is biased — silence can also mean the user never noticed — so I wouldn't treat it as ground truth, only as a training signal and a monitoring metric.

**Features / representation.** The core representation is a **text embedding of the acceptor string** (that junk merchant text), because exact string matching fails — `PTI*BRYANTPARKWV` won't equal `BRYANT PARK 234323`. I embed transactions from their acceptor strings, and I embed *merchants* from the acceptor strings of transactions already mapped to them. That's a subtle but important point: the merchant's embedding is the centroid of 'how this merchant shows up in the wild,' not its clean name.

Alongside the embedding I'd use:

- **MCC** as a categorical feature — useful but unreliable, because a hotel legitimately spans lodging/food/entertainment MCCs, so I treat it as a weak prior, not a hard filter.
- **Location**, also weak, because online transactions lie — an Amtrak Boston→NYC trip can show a card-acceptor location of D.C.
- **Amount distribution** per merchant as a sanity feature.

**Imbalance.** Yes, heavily. Merchant frequency is extremely long-tailed — a handful of merchants (Amazon, Uber) cover a huge share of volume, and millions of merchants appear rarely. Two consequences: (1) accuracy is a vanity metric here — always-guess-Amazon would score deceptively well, so I'll care about per-merchant and tail performance; (2) **cold-start** — brand-new merchants have no transaction history, so their embedding is weak or absent. That's exactly where I'd lean on the clean name the user provides and a name-based fuzzy match instead of the embedding."

> *Tricky point flagged:* the imbalance answer is where you separate yourself. Saying "the data is imbalanced so I'll use F1" is shallow. Saying "frequency is long-tailed, so accuracy is a vanity metric, tail merchants are the hard part, and cold-start merchants break the embedding so I need a second name-based retrieval path" — that's the senior answer, and it sets up your dual-retrieval design.

---

## [0:20–0:34] Modeling, the latency beat, and the LLM repair flow

> *~14 min. Modeling, metrics, serving, tradeoffs. This is the meat.*

### Candidate generation — the dual-retrieval tradeoff

You:

"For Stage 1 I deliberately use **two retrieval strategies in parallel and union the results:**

1. **Vector / embedding similarity** — ANN search over the merchant index. Catches semantic/typo variation.
2. **Name-based fuzzy match** — against the clean merchant name, using the user-supplied or normalized name.

Why both? Because the embedding is built from acceptor strings, and the acceptor string can be *uselessly* vague — `SERVICE FEE` for a government agency carries no signal, so embedding similarity returns garbage. But if the user told us the name, fuzzy matching on the name rescues it. Conversely, fuzzy name match fails on rebrands and weird truncations where the embedding wins. Neither net catches everything; the union does. The cost is more candidates to score in Stage 2, which I accept because Stage 2 is bounded to ~50 items."

**Interviewer:** "How big is K? How do you pick it?"

You:

"It's a recall-vs-cost knob. I'd start with K≈50 as a baseline and tune it empirically: sweep K, measure Stage-1 *recall@K* — the fraction of cases where the true merchant is anywhere in the candidate set — and stop where the curve flattens. There's no point raising K past where recall plateaus, because I only pay more Stage-2 compute for no gain. If recall@50 is already 99%+, I might *lower* K to save cost. I'd revisit K separately for head vs tail merchants, since tail likely needs a larger net."

> *That's point (3) again — you didn't pull "50" from the air, you gave the *method* to pick it and a stopping rule.*

### The ANN index tradeoff

**Interviewer:** "What vector index?"

You:

"This is a recall/latency/memory tradeoff. Exact nearest-neighbor over 10M vectors per transaction is too slow, so I use approximate NN. The two realistic families:

- **HNSW** — graph-based, excellent recall at low latency, but high memory and slower to build/update.
- **IVF (+PQ)** — partition-based, much smaller memory footprint with product quantization, but you trade some recall.

Given precision is my priority and 10M vectors is moderate, I'd default to **HNSW** for its recall-at-low-latency, and only move to IVF-PQ if memory cost becomes the binding constraint. I'd state the assumption that the merchant index updates are not real-time-critical — new merchants can be added with a short delay — which makes HNSW's slower updates tolerable."

> *You don't need to have memorized these. But naming two index families and giving the axis they trade on (recall vs memory) is what 'be familiar with the tooling' looks like at the design level. Don't rabbit-hole into PQ codebook math — that's a trap.*

### Scoring & the abstain decision

You:

"Stage 2 ranks the ~50 candidates. Baseline: a gradient-boosted classifier — features are embedding similarity, name-match score, MCC agreement, location agreement, amount fit. Output a calibrated score per candidate.

The key product behavior is the **abstain threshold** the interviewer green-lit earlier: if top-1's calibrated confidence is below τ, or top-1 and top-2 are too close, I don't auto-assign — I mark it low-confidence and fall back (keep prior best guess, or queue for the repair flow). Because a wrong confident match costs a support ticket and a right match saves cents, I tune τ to be conservative. I'd pick τ on a precision-recall curve targeting a precision floor — say 'auto-assign only where we're ≥99% precise,' and let recall be whatever that costs."

> *This is the precision-over-latency seed paying off, and it directly serves the 'abstaining is acceptable' gift from scoping. Closed loop.*

### The latency vs response-time beat — your specific request

**Interviewer:** "You keep saying it has to be fast. Quantify it. What's your latency budget?"

You:

"I want to separate two things that get conflated: **per-component latency** versus **end-to-end response time**, because the auth path and the matching path have different clocks.

**End-to-end response time** is the wall-clock from transaction arrival to a stored match. It's the *sum along the critical path* plus any queueing — not just the model's compute. So response time = network in + normalize + candidate gen + scoring + write, plus any time spent waiting in a queue under load. **Latency** I use for a single component's service time. The classic trap is to add up component latencies and call it response time — that ignores **queueing delay**, which explodes near high utilization. By queueing theory, as utilization approaches 100%, waiting time blows up super-linearly, so I provision for peak (my 1,000 TPS), not average, and I watch the **tail** — p99, not the mean — because a few slow auth decisions are what actually time out and hurt users.

Now the key reframing: **does matching even need to be on the synchronous auth path?** The card network wants an *authorization* decision in low single-digit seconds, but that decision is approve/decline against the spend limit — it does *not* require the clean merchant. So I'd make matching **asynchronous / near-real-time**: authorize immediately using a cheap provisional category, then run full matching off the hot path and reconcile within seconds. That decouples my latency budget. The expensive matcher gets a much more generous response-time budget (seconds, even tens of seconds for repair), while authorization stays fast. If the interviewer insists matching *is* synchronous, then I'd cut Stage 2 to a lighter model and cache hot merchants — but I'd argue async is the right design."

> *This is the beat you asked for. The senior insight is not 'I'll make it fast' — it's 'I'll question whether this work belongs on the latency-critical path at all,' plus distinguishing service latency from end-to-end response time and naming queueing delay + tail (p99) as the things that actually bite. Drawing the async split on the board here lands hard.*

### The repair flow + LLM (the part they said they'd revisit)

**Interviewer:** "Now the repair flow. A user reports a bad match. What changes?"

You:

"Volume drops, stakes per call rise, and the latency budget relaxes to single-digit seconds — a human is waiting, but not a card network. That budget is what lets me put an **LLM** in the loop here, which I would *not* do on the 1,000-TPS hot path for cost reasons.

The user hands us a corrected name, website, category. The LLM's job is to map that report to one of a **closed set of actions**:

- **Reassign** — correct merchant already exists → move the transaction.
- **Update** — correct merchant exists but its record is stale, e.g. a rebrand (Listening.io → Listening.com) → fix the record.
- **Create** — no suitable merchant exists → make one.
- **Reject** — the report is unusable.

Same two-stage skeleton: I RAG in the ~K related merchants (using both retrieval strategies) so the LLM chooses among real options instead of hallucinating. I also build context from receipts (multimodal — OCR'd line items, addresses) and transaction memos, because the bare name/website/category is often insufficient to decide create-vs-reassign.

**Guardrails**, because the LLM is acting on production records:

- Constrain it to the closed action set; reject free-form output.
- If it picks 'reassign,' the target *must* be in the supplied candidate list — otherwise it's moving money-relevant data to an unvetted merchant.
- Gate high-impact actions (editing a major merchant like Amazon) behind stricter checks than low-impact ones.
- Post-process to catch hallucinations; on an invalid response, tell the model its error and retry until valid.
- A second LLM rewrites rejection reasons into plain language so the user knows *why*."

> *Tricky tradeoff to name out loud:* LLM-on-the-hot-path = no (cost/latency); LLM-in-the-repair-flow = yes (budget allows, stakes justify the reasoning). Showing you'd use the *same retrieval backbone* for both surfaces is the elegant move — one candidate-generation system, two consumers.

---

## [0:34–0:42] Metrics, evaluation ladder, A/B testing

> *Point (5) metrics + your flagged 'A/B testing is important.'*

You:

"Let me separate **offline**, **online**, and **the eval ladder**, because LLM-in-the-loop makes naive offline eval hard.

**Offline:** Stage-1 recall@K; Stage-2 precision at my abstain threshold; per-merchant and tail metrics, not global accuracy, because of the long tail.

**The evaluation ladder** — this is how I'd actually roll it out, trading signal strength against scalability:

1. **Manual review** of a few dozen cases/day. Strongest signal, doesn't scale, but it's the right *first* eval — it tells me if the approach can work at all and lets me iterate on prompts/context fast.
2. **Repeat-request rate** — if a transaction gets a *second* correction, the first fix was likely wrong. Free, scalable, weak-ish.
3. **Rejection rate** — assuming good-faith users, a spike in rejections is a red flag. Free, scalable.
4. **LLM-as-judge** — once I need >100 evals/day with a strong signal: a separate model judges whether the action improved the match, or whether a rejection was reasonable. Scales *and* gives strong signal, but costs cycles to build and must itself be validated against the manual set.

I'd explicitly note the weak metrics (2,3) should be *corroborated* by the judge (4) — I don't trust a proxy I haven't cross-checked.

**Online / A/B testing.** Before any rollout I run in **shadow mode**: the new matcher *says* what it would do without acting, and I feed that into the judge — so I can evaluate on real customer transactions with zero risk. Then a real **A/B test**: control = current matcher, treatment = new one, randomized by company (not by transaction — transactions from one company are correlated, and policy effects are company-level, so company-level randomization avoids leakage). Primary metric is the *business* one — out-of-policy false flags and support tickets — with match precision as the guardrail metric. I'd run until powered, watch for novelty effects, and ship on a clear win with no guardrail regression."

> *Two senior tells here: (a) randomize by company not transaction — interviewers love a correct randomization-unit answer because most candidates default to per-event and leak; (b) shadow mode as a zero-risk pre-A/B stage. Both are cheap to say and high-signal.*

---

## [0:42–0:45] Tradeoffs summary & recommendation

> *Point (6): make a strong recommendation, not a shrug.*

You:

"To close with the headline tradeoffs and where I'd commit:

- **Two-stage retrieve-then-rank over single-stage** — committed. It's the only way to reconcile 10M merchants with a per-transaction budget.
- **Dual retrieval (embedding ∪ name)** over embedding-only — committed, because the acceptor string is sometimes signal-free and cold-start merchants have no embedding.
- **Async matching off the auth path** over synchronous — recommended strongly; it decouples a fast auth decision from expensive matching and is the main lever on response time.
- **Abstain over force-a-match** — committed, given a wrong match costs far more than a deferral.
- **LLM in the repair flow but not the hot path** — committed on cost/latency grounds.
- **Eval ladder + shadow mode + company-level A/B** — committed.

If I had one more hour, I'd spend it on the cold-start / tail-merchant path, because that's where both my retrieval and my labels are weakest, and it's where the long tail of customer-specific churn actually lives."

**Interviewer:** "Good. We're at time."

---

## How to use this

A few things worth internalizing rather than memorizing:

The spine is always the same regardless of problem: **business case → assumptions-as-statements → two-stage skeleton → data (labels/features/imbalance) → modeling → the one hard tradeoff they'll push on → metrics/eval → A/B → strong recommendation.** If you lose the thread, return to that spine.

Your three failure modes map cleanly onto specific moments: **(A) insufficient understanding** is prevented by the [0:02–0:06] assumptions block — if you skip it you design the wrong system; **(B) confusing the interviewer** is prevented by drawing the skeleton early so every later detail has a box to hang on; **(C) poor time management** is the silent killer — the reason I time-boxed data to ~8 min and resisted the index rabbit hole is that candidates routinely burn 15 minutes on embeddings and never reach evaluation, which is where the senior signal lives.

The "0.5-degree-off-and-you-miss-the-moon" point shows up most at the *scoping* stage — get the problem framing wrong and every later answer is locally correct but globally useless. That's why the opening 6 minutes carry more weight than they feel like they should.

On rabbit holes specifically: the index-family question and the PQ-codebook temptation are the classic ones in *this* problem. Name the tradeoff axis, give your default, say "I'd only go deeper if it's the binding constraint," and move. The interviewer is testing whether you *know you're at a fork*, not whether you can derive HNSW from scratch.