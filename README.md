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