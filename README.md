# ml-system-design
don't be like Jimmy


## General principles

0) Start with the business case.

1) Make assumptions and then clarify whether they were correct. Do not ask "what does a banner/database contain?" Instead say: "I think the database/banner should consist of ..., did I forget anything?"

2) The less the interviewer talks, the better.

3) If you are not sure, give the options and make an assumption about which is best.

4) Build a simple baseline first, mention room for improvement, and improve iteratively (same for live coding interviews).

5) A/B testing is important.


## MLEpath: 3 main points of failure

A) Insufficient understanding of the question.

B) Confusing your interviewer.

C) POOR TIME MANAGEMENT.

ML System Design is like getting to the moon: a 0.5-degree mismatch and you miss it. But build a perfect rocket and you get an uplift.


## MLEpath: 6-stage strategy

1) Limit the number of clarifying questions you ask.

2) Instead of asking "how many users does Facebook have?", assume it: "Let's assume Facebook has 3B users."
   Instead of thinking "XGBoost", think "a classification model".
   DO NOT DIVE DEEP INTO RABBIT HOLES.

3) Be familiar with the whiteboarding software (draw.io, excalidraw).
   Spend up to ~11 minutes here.

4) Data considerations (~8–9 minutes):
   - What are your labels?
   - What are your features?
   - How to represent the data (feature engineering, normalization)?
   - Is your data imbalanced?

   (~20 minutes passed)

5) Make the most of your remaining time:
   - modeling
   - metrics
   - training
   - overfitting
   - bias
   - variance

   Normally almost any problem can be solved with either classification or regression.
   At this point you're already in decent shape — but if you want to become a staff engineer...

6) Discuss tradeoffs between solutions and make a strong recommendation for one of them.

7) Ask questions about the company.


## What companies actually ask

Most companies focus on a few recurring types:

1) Standard cases — just study the ~800 known cases.
2) Harmful content detection (e.g. nudes in blog posts, a firearm in an Amazon listing).
3) Design a recommendation system.
4) Smaller company: expect role-specific questions.
5) Agentic system design.


## Closing

Don't try to learn how to swim from the internet.
Do at least 2 mock interviews.

## Functional vs non-functional requirements

**Functional requirements** = *what* the system must do. The concrete inputs,
outputs, and operations. If you removed one, the system would fail its purpose.

**Non-functional requirements** = *how well* it must do it. The qualities of the
system rather than its features. If you removed one, the system would still
technically "work" but be unusable in practice — an app that is unbearably slow
or unreliable might as well not exist (Kleppmann).

State both explicitly in an interview. Functional requirements pin down the
input/output contract; non-functional requirements drive every later tradeoff
(index choice, sync vs async, model size).

### Concrete example: transaction → merchant matcher

**Functional requirements** (what it does):
- Input: a transaction with a card-acceptor string, MCC, location.
- Output: the ID of the matching merchant, or "low-confidence / abstain".
- Must map many messy acceptor strings to one clean merchant (many-to-one).
- Must let a user report an incorrect match and correct it.
- Must be able to create / update / reassign / reject on a correction request.

**Non-functional requirements** (how well it does it):

- **Performance** — define and measure it before you promise it.
  - Throughput: ~10M transactions/day ≈ 100 TPS average, ~1,000 TPS peak.
  - Latency: measure the *tail* (p99), not the mean. Auth decision in low
    single-digit seconds; matching can run async with a looser budget.
  - Distinguish per-component *latency* from end-to-end *response time*
    (response time includes queueing delay, which explodes near full load).

- **Reliable** — keeps working correctly even when things go wrong.
  A dependency (vector index, LLM) being slow or down must not block auth;
  degrade gracefully (provisional match, retry, abstain) rather than fail.

- **Scalable** — has efficient ways to add capacity as load grows.
  Ramp wants to 100x transactions without 100x-ing support staff. The design
  must scale on transaction volume *and* merchant-DB size (10M+ merchants).

- **Maintainable** — easy to operate and evolve over time.
  Retrain/refresh embeddings, add new merchants, adjust the abstain threshold,
  monitor via the eval ladder — all without a rewrite.

Rule of thumb: functional requirements decide *whether* you solved the problem;
non-functional requirements decide *whether anyone can actually use it*.