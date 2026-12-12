---
name: plan-content-week
description: Plan a week of Instagram posts with Synclify and put the ones the person approves on their calendar. Use when they ask for a content plan, post ideas for the week, or what to post next.
---

# Plan a week of content

## Steps

1. Call `plan_week` with what they asked for. It already reads their calendar, content pillars, best times and latest strategy, their findings, the questions their audience keeps asking and what the accounts they track post, and returns a dated plan: what to post, on which day, with the hook, caption and ask for each, what each post is based on, and one day kept free for something timely.
2. Only when they want ideas to choose from first, call `generate_content_ideas` and let them pick.
3. Show the plan as one short list by day, Monday to Sunday: for each post its title, what it is, how to make it, then its "Based on" line exactly as the plan gives it. Show the day kept free as free, not as a post. Then one line naming the post you would start with and why.
4. Ask which posts they want to keep. For each one they keep, call `create_content_draft` to save it, then `schedule_content` to give it a date and time. `schedule_content` answers with what it will do first and acts only when called again with `confirmed: true`, so make that second call only after they say yes.

## Rules

- Ask before saving or scheduling. Reading tools need no permission; the tools marked as changing do.
- Publishing happens from Synclify at the scheduled time. If they want to post right now, tell them to do it in the Synclify app.
- Keep to the topics and times the tools returned. A count they asked for is that count.
- No list of what you looked up and no caveats about how much history the account has.
