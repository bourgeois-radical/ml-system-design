>Good. One more assumption on non-functional requirements so I size things correctly: for the auto-matcher I'll target the match completing well within the authorization window — the relevant number is that card networks expect an auth decision in low single-digit seconds, but our matching doesn't have to block authorization. I'll come back to that distinction because it changes the latency budget a lot.

It's making one point: **matching and authorization are two separate jobs with two separate clocks.**

- **Authorization** = the yes/no on the swipe (do you have the limit / is the card valid). The card network demands this back in ~1–3 seconds. It's on the critical path — the customer is standing at the terminal.
- **Matching** = attaching the clean merchant record. This does *not* need to happen before the swipe is approved. Auth only needs "is this within the spend limit," not "what's the pretty merchant name."

So the line is saying: *don't put matching inside the tight auth deadline.* If you did, you'd have ~2 seconds total for everything. If you don't, matching can run afterward (async) with a much more relaxed budget — seconds or more — which lets you use a heavier, more accurate model (even an LLM in the repair flow).

That's the "changes the latency budget a lot" part: deciding matching is *off* the auth path is what frees you to be slow and accurate instead of fast and cheap.