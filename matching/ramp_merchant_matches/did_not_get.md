>Good. One more assumption on non-functional requirements so I size things correctly: for the auto-matcher I'll target the match completing well within the authorization window — the relevant number is that card networks expect an auth decision in low single-digit seconds, but our matching doesn't have to block authorization. I'll come back to that distinction because it changes the latency budget a lot.

It's making one point: **matching and authorization are two separate jobs with two separate clocks.**

- **Authorization** = the yes/no on the swipe (do you have the limit / is the card valid). The card network demands this back in ~1–3 seconds. It's on the critical path — the customer is standing at the terminal.
- **Matching** = attaching the clean merchant record. This does *not* need to happen before the swipe is approved. Auth only needs "is this within the spend limit," not "what's the pretty merchant name."

So the line is saying: *don't put matching inside the tight auth deadline.* If you did, you'd have ~2 seconds total for everything. If you don't, matching can run afterward (async) with a much more relaxed budget — seconds or more — which lets you use a heavier, more accurate model (even an LLM in the repair flow).

That's the "changes the latency budget a lot" part: deciding matching is *off* the auth path is what frees you to be slow and accurate instead of fast and cheap.

>~~- **Implicit grouping:** transactions that share a merchant in our existing DB give us same-merchant clusters to learn embeddings from.~~ - **Existing mappings:** the DB already has transactions mapped to merchants. Merchant embeddings are built from the acceptor strings of those mapped transactions (doc, "Pulling Related Merchants"). This gives a representation of how each merchant actually appears in transaction data.

## Learning the embeddings (contrastive)

**Goal:** learn an embedding function that maps acceptor strings into a vector
space where strings belonging to the same merchant are close together, and
strings belonging to different merchants are far apart.

### Notation

Let:
- $x$ — a single card-acceptor string (e.g. `SAND*HIL 0012`).
- $f$ — the embedding model. It maps a string to a vector: $f(x) \in \mathbb{R}^d$,
  where $d$ is the embedding dimension.
- $M$ — a merchant.
- $S_M$ — the set of acceptor strings of all transactions currently mapped to
  merchant $M$ in our database.
- $\lvert S_M \rvert$ — the number of such strings (the cardinality of $S_M$).

### Merchant vector

A merchant is represented by the mean of the embeddings of its mapped strings:

$$
m_M \;=\; \frac{1}{\lvert S_M \rvert} \sum_{x \in S_M} f(x)
$$

where:
- $m_M \in \mathbb{R}^d$ — the merchant embedding,
- the sum runs over every string $x$ in the set $S_M$,
- dividing by $\lvert S_M \rvert$ averages them (the centroid of the merchant's
  strings).

### Similarity

We compare two vectors $u, v \in \mathbb{R}^d$ with cosine similarity:

$$
\operatorname{sim}(u, v) \;=\; \frac{u \cdot v}{\lVert u \rVert \; \lVert v \rVert}
$$

where:
- $u \cdot v = \sum_{k=1}^{d} u_k v_k$ — the dot product,
- $\lVert u \rVert = \sqrt{\sum_{k=1}^{d} u_k^2}$ — the Euclidean norm (length) of $u$,
- the result lies in $[-1, 1]$; $1$ means identical direction, $0$ orthogonal.

### Training signal

The existing database mappings supervise us for free. For a training example we pick:
- an **anchor** string $a$,
- a **positive** string $p$, mapped to the *same* merchant as $a$,
- **negative** strings $n_1, \dots, n_K$, each mapped to a *different* merchant.

We want $f$ to place $a$ near $p$ and far from every $n_j$.

### Loss 1 — Triplet loss

Using one positive and one negative, with distance $d(u,v) = 1 - \operatorname{sim}(u,v)$
and a margin hyperparameter $\alpha > 0$:

$$
\mathcal{L}_{\text{triplet}}
\;=\; \max\!\Big(0,\; d\big(f(a), f(p)\big) - d\big(f(a), f(n)\big) + \alpha \Big)
$$

Interpretation: the loss is zero once the positive is closer to the anchor than
the negative by at least the margin $\alpha$; otherwise it pushes them apart.

### Loss 2 — InfoNCE (preferred at scale)

With one positive $p$ and $K$ negatives $\{n_j\}_{j=1}^{K}$, and a temperature
hyperparameter $\tau > 0$ controlling sharpness:

$$
\mathcal{L}_{\text{InfoNCE}}
\;=\; -\log
\frac{\exp\!\big(\operatorname{sim}(f(a), f(p)) / \tau\big)}
{\exp\!\big(\operatorname{sim}(f(a), f(p)) / \tau\big)
+ \displaystyle\sum_{j=1}^{K} \exp\!\big(\operatorname{sim}(f(a), f(n_j)) / \tau\big)}
$$

Interpretation: this is a softmax classification loss where the correct "class"
is the positive. Minimizing it maximizes the anchor's similarity to $p$ relative
to all negatives. In practice the other examples in the same training batch serve
as the negatives ("in-batch negatives"), which makes it cheap to compute.

### Notes

- **Cold start:** a brand-new merchant $M$ has $S_M = \varnothing$, so $m_M$ is
  undefined — no reliable embedding. Backstop with a second retrieval path that
  fuzzy-matches the clean merchant name.
- **Practical:** initialize $f$ from a pretrained text-embedding model and
  fine-tune it contrastively on transaction data, rather than training from scratch.