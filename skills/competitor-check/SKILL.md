---
name: competitor-check
description: Compare an Instagram account with the accounts it tracks in Synclify. Use when the person asks how they stack up against competitors, what a competitor is doing, or what to do differently.
---

# Competitor check

## Steps

1. For one named account, call `compare_to_competitor`. For all the accounts they track, call `get_competitors`.
2. Only when they asked how those accounts make their posts (formats, lengths, hooks), call `get_competitor_patterns`; for their individual posts, `get_competitor_content`.
3. Only when they asked what to do about it, call `plan_against_competitors`.

## How to answer

- Lead with the answer: where they stand, in one sentence, naming the accounts and the period.
- Then the numbers as a short table or labelled list, a short sentence first when several accounts are compared.
- Instagram does not share another account's reach or saves, so comparisons rest on public numbers such as likes, comments, views and how often they post. Say that once, only when it changes the answer.
- When they asked what to do, give the moves as a short list, each tied to something a tool returned.

If they track nobody yet, say so in one line and offer to start tracking an account they name. That is done with `manage_competitors`, which asks for a yes before it starts.
