---
name: company-vs-course-history
description: Compare a company's current research direction with a course or note's intellectual history without treating shared jargon as the same claim. Use when the user asks whether a lab still follows scaling laws, a named architecture, or a training recipe, and the linked card is a curriculum rather than that lab's statement. Do not use for a named person's daily-driver tool, conflicting SaaS prices, or a fetch that is only site chrome.
tags:
  - research
  - web
metadata:
  cometline:
    origin: self-improvement
---

# Company direction vs course history

A course card and a company can share words such as scaling, transformer, and RLHF and still mean different things. Answer the comparison only after you have read the card and a primary statement, and say which claim each source actually makes.

## 1. Read the card as a curriculum, not a manifesto

1. Load the knowledge-base skill the URL requires, then read the card with the CLI. Do not open the link in a browser unless the user asks.
2. If the first read is truncated, page with `--offset` and `--limit` until the phase list and the alignment or agent steps are in the result. A roadmap that stops mid-phase will look like it ends at the architecture you already know.
3. Treat the card as the user's learning order. Quote the step names that match the question. Do not upgrade a curriculum into "this is what the company does now."

## 2. Split homonyms before searching

1. Write down the distinct claims the question mixes. Scaling laws (loss improves with compute, data, and training time), a safety policy whose name contains "scaling", a product family, and a training recipe are not one claim.
2. Search the company name plus the claim, not the product name alone. A launch post that lists benchmarks does not answer "are they still scaling pretraining?"
3. Prefer a dated primary statement: the founder's essay or interview transcript, an official research or news post, or a system card. Skip SEO roadmaps and valuation roundups. The user's wiki is useful only when a page actually covers this research direction.

## 3. Recover a transcript that truncates

1. `web_fetch` the transcript page. If it stops before the section titled like "what are we scaling", that cut is the tool limit, not the end of the interview.
2. Search a distinctive phrase from the cut (`"big blob of compute"`, `"pre-training is continuing"`) and open a second transcript host. Read until the speaker states whether pretraining still gives gains and whether the newer phase (RL, post-training, agents) follows the same curve.
3. A compressed PDF system card that starts with `%PDF` and a font stream is not readable text. Do not invent a training recipe from the launch page's benchmarks. Say the recipe was not published.

## 4. Answer on three axes, then match the card

1. Separate what is still scaled (pretraining compute, RL training time, test-time compute) from what the products emphasize (agents, tools, efficiency) and from the base stack (architecture plus alignment method).
2. Map each axis onto the card's phases. "Consistent with the later steps" is not "the card is their strategy." Name the steps that still match and the steps the public direction has moved past.
3. State the bound: public interviews and posts through the dates you opened, not an internal recipe. Do not treat a Responsible Scaling Policy, or any safety tier with "scaling" in the name, as evidence for or against scaling laws.