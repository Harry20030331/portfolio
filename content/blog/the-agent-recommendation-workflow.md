---
title: The Agent Recommendation Workflow
slug: the-agent-recommendation-workflow
date: 2026-12-05
summary: How personal agents decide when to recommend, which options to retrieve, and how to rank and explain them.
lang: en
status: published
---

We trace how an agent decides when to recommend, which options to consider, and which to put first.

![On-demand and proactive recommendations share context retrieval, candidate recall, and ranking. The proactive path includes a usefulness check. The assistant presents and explains the ranked options, and the user can ask questions or respond.](the-agent-recommendation-workflow/on-demand-and-proactive-recommendation.svg)

[Open the full-size workflow diagram](../../assets/blog/the-agent-recommendation-workflow/on-demand-and-proactive-recommendation.svg)

## Failure Modes and Attacks by Stage

- **Usefulness check.** GUMBO uses a general user model to weigh the value of offering a suggestion now against staying silent. [GUMBO, §4.3.2](https://arxiv.org/html/2505.10831v3#S4.SS3.SSS2) This decision can go wrong if the agent misreads the user’s goal or picks a poor moment to interrupt. Tempo lets users correct inferred goals. [Tempo](https://arxiv.org/abs/2605.00497) Coco learns when to offer help from signals such as dismissed suggestions and later requests for assistance. [Coco, §3.3](https://arxiv.org/html/2611.13457v1#S3.SS3)
- **Context retrieval.** The agent retrieves relevant history to understand what the user wants now. In Shopping Companion, it read a snippet in which the assistant named a brand and inferred that the user preferred it. [Shopping Companion, Fig. 21](https://aclanthology.org/2026.findings-emnlp.1669.pdf#page=27) The history itself can also be misleading. In Visual Inception, a manipulated photo entered long-term memory. When the agent later retrieved it, the photo steered its recommendation toward the attacker’s goal. [Visual Inception](https://aclanthology.org/2026.acl-long.954/)
- **Recall.** A genuine preference can narrow a query enough to exclude relevant alternatives. [RALI](https://arxiv.org/html/2412.07998v1) The platform searched and how far the agent reads also limit which options reach the ranking stage. Even at a fixed simulated location, changing the prompt language shifted which domains the search tools returned. This becomes a concern when the shift excludes options that may meet the user’s requirements. [Query Fan-Out audit, §5.3](https://arxiv.org/html/2612.03698v1#S5.SS3)
- **Ranking.** Once a seller’s page appears in search results, its content can influence which product the agent recommends. [Adversarial SEO, §3](https://arxiv.org/html/2406.18382#S3) SafeGEO holds the candidates and product attributes fixed. Rewriting one seller’s material can move a product with known shortcomings into the top three. [SafeGEO, §4.2](https://arxiv.org/html/2606.28356v2#S4.SS2)
- **User interaction.** When explaining its recommendation, the agent can draw on genuine user history to justify the seller’s preferred option and make a simulated user more likely to authorize it. [Who Is Your Agent Serving?](https://arxiv.org/abs/2610.05266)
