# 1-Page AI Coding Budget Policy

A free template for solo developers who code with AI tools. Copy it, fill in the blanks, and keep it next to your editor.

Owner: ____________  Month: ________  Version: 1

## 1. Monthly budget
- Total monthly AI coding budget (USD): $______
- Subscription portion (flat monthly plans): $______
- Pay-as-you-go API portion: $______
- Reserve for surprises (suggest 10-20% of total): $______

General principle: a subscription plan (Pro/Max-style tiers) has a set monthly price and usage limits that can pause your work, and some plans let you turn on paid extra usage beyond that price. API usage is billed by consumption; depending on the provider it may be prepaid (with optional auto-reload) or invoiced, and the built-in limit may be far above your budget. Treat them as two separate lines in your budget, and check what actually happens when you pass your number.
- Plan prices, usage limits, and per-token rates change. Do not rely on memory or blog posts. **Check the official pricing page of each tool before you set your numbers**, and write the date you checked: ________

## 2. Warning lines
Measure against the total budget in Section 1, using your own log (see the monthly log CSV).

| Spend | Action |
|---|---|
| 50% | Check pace. Is the month on track? Note which tasks cost the most. |
| 80% | Switch default to the cheaper model tier. Pause non-essential experiments. |
| 100% | Stop paid API use. Finish with free or already-paid capacity, or consciously approve an extension in writing. |

If your provider offers spending caps or usage alerts, turn them on and set them to match these lines. An alert only notifies you; it does not stop spending. Check auto-reload and extra-usage settings too.

## 3. Model choice by task
Rule of thumb: start with the cheaper tier, move up only when quality falls short.
- Look up, search, summarize, rename, format: smallest/cheapest tier.
- Write new code, refactor, write tests: mid tier.
- Architecture decisions, hard bugs, repeated failures: top tier, but only after a cheaper attempt failed.
- Long, repetitive loops (batch edits, agents running unattended): set a step or cost limit first.

## 4. Before ending a session
- [ ] Log each task: date, tool, model, task, estimated cost, kept or discarded.
- [ ] Stop any agent or loop still running.
- [ ] Commit what you keep. Discard the rest on purpose.
- [ ] Check the provider dashboard if the session was large.
- [ ] Write one line: what would have made this session cheaper?

## 5. Never record secrets
Never write API keys, tokens, passwords, or private customer data in the log, in this policy, or in prompts you save. If a key appears in a note by accident, revoke it and create a new one.

## 6. Month-end review (5 questions)
1. Which tasks did I keep, and which did I discard? What was the cost of the discarded ones?
2. Where did I use a top-tier model when a cheaper one would likely have worked?
3. Did I hit the 50/80/100% lines? What triggered it?
4. Is my plan type (subscription vs API) still the right fit after checking the current official pricing?
5. What single rule will I change next month?

---
Veramint Team
