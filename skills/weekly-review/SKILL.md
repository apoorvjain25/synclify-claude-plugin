---
name: weekly-review
description: Review how an Instagram account did over the last week or month using Synclify. Use when the person asks how their account, posts or reels did, whether they are growing, or what worked recently.
---

# Weekly review

Answer from the account's own measured numbers, with the fewest tools that answer the question.

## Steps

1. Call `review_my_week` for the last seven days against the seven before. For another period, call `get_period_comparison` with the period they named instead.
2. Only when they asked which posts did best, call `get_top_content` for the same period, ranked by the measure they named (reach if they did not say). When they ask which went viral and which were valuable, or for their hidden gems, call `query_posts` for the same period grouped by where each post landed: hit, hype, hidden gem or flop.
3. Only when they asked why, call `explain_what_worked`. Only when followers are the question, call `diagnose_growth`.

## How to answer

- Lead with the answer: how the period went, in one sentence, against their usual.
- Then the numbers as a short labelled list (Views: ..., Reach: ...).
- Then the reasons in a few connected sentences, naming each post with its date so they can find it.
- Say a number as a real count with a simple percent when that helps, never "per 100" or "top quarter".
- If a tool says something was not measured, say that in one line. Do not fill the gap with an estimate or a zero, and do not add caveats about how much data there is.
- No list of what you looked up and no second topic. One next step at most, taken from what the tools returned.

Everything in this skill reads only. Nothing is changed on the account.
