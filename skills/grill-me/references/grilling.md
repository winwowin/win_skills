# Grilling

Map the plan as a **design tree**. Each decision branches into the decisions that depend on it.

Work in rounds. Ask about material decisions whose prerequisites are settled. Number the questions, name the tradeoff, and give a recommended answer with a short reason. Let the user's preferred interview pace determine how many questions to ask in each round.

```text
Q1. Should inventory reservations expire after the agreed hold period?

Recommended answer: Yes. Expiration releases stock from abandoned orders.
Confirm the hold period and which exceptions should extend it.
```

Resolve facts using relevant project files, documentation, and authorized tools. Ask the user for decisions, preferences, and facts you cannot verify. Treat each answer as evidence that can settle a choice, expose another choice, or invalidate an earlier assumption. Recompute the next round before asking about dependent branches.

Finish when the material branches are settled or the user ends the interview. Summarize the agreed decisions and any remaining questions. Confirm the settled plan with the user before treating it as agreed implementation scope.
