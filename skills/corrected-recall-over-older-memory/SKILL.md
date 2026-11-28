---
name: corrected-recall-over-older-memory
description: >-
  Reconstruct a prior decision when the user says they forgot an earlier discussion, and a later correction contradicts an older memory of the same phrase. Use when "we discussed", "I forgot", or "不是，是…" points at a market, venue, product, or procedure, and search_memories returns both an early mix-up and a later correction. Do not use for a first-time fee or eligibility lookup, or when no memory and no wiki page exist.
tags:
  - research
  - memory
metadata:
  cometline:
    origin: self-improvement
---

# Corrected recall over older memory

The user is asking you to restore a conclusion, not to research the topic from scratch. A semantically similar older memory is often the mistake they already corrected.

## 1. Search memory before the web

1. `search_memories` with the user's phrase and the venue or product names. Raise the limit enough to see both the early thread and later facts.
2. `grep` `@runtime/wiki` for the same terms. A wiki hit on a generic concept (定期定額, recurring) is not the prior decision. Ignore it unless the page names the same venue and market.
3. `recall_task_outcome` only if the prior work was a completed task. Promo and scheduled-job hits are noise; do not follow them.

## 2. Prefer the later correction

1. Sort candidate memories by what the user corrected, not by similarity. An older memory that says "they corrected a mix-up that they were asking about X rather than Y" is a warning that X was the wrong reading once. It is not the current topic.
2. If a later memory says they decided against X, or they now say "不是 X，是 Y", drop X. Do not answer X and then hedge.
3. Keep durable constraints from unrelated memories: which account buys which market, funding threshold, cash that must not fund the plan. Do not import a decision about one market into the other.

## 3. Answer the corrected topic, then label what is new

1. State the restored split in one or two sentences before any table: venue, market, and what is not automatic.
2. Fetch official pages only for the corrected market. A marketing shell, empty fee table, or blog is not a schedule. If the official page does not name the ticker, say the plan must be confirmed in the app. Do not cite a comment-thread "yes" as eligibility.
3. Separate three clocks the user already treats as different: bank wire frequency, cash sitting at the broker, and the broker's recurring-buy feature. Recurring buy spends cash already at the broker. It does not debit the domestic bank.
4. Do not write a new memory that restates the rejected market as the plan. If you save anything, save the correction and the market they just named.