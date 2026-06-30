---
name: viral-hook
description: Score and rewrite the first 3 seconds of any short-form video script (TikTok, Reels, YouTube Shorts) against a data-backed hook taxonomy. Use when the user has a script, idea, or topic and wants a scroll-stopping opening, or asks to "make this hook better", "fix the opening", or "will this go viral".
---

# Viral Hook

Make the first 3 seconds of a short-form video impossible to scroll past — then prove it against a rubric before shipping.

## Why The First 3 Seconds Are Everything

From OpusClip's analysis of 34,635 clips (Jan–Mar 2026):

- The algorithm makes its first ranking decision in **~1.5 seconds**.
- The hook must fully resolve by **3 seconds**.
- **90% of underperforming videos fail in the first 3 seconds.**
- 2026 ranking rewards three things in order: **hook strength → retention-to-end → reposts**. Watch time drives ~74% of FYP placement.
- The main message should land within the first 3 seconds (true of 63% of top performers).

If the hook is weak, nothing downstream matters. This skill fixes the hook before any other work.

## The 5 Hook Types (ranked by avg views)

Use these as the only allowed templates. Pick the one that fits the content; never ship a hook that matches none of them.

| # | Type | Mechanism | When to use | Example |
|---|------|-----------|-------------|---------|
| 1 | **Product / Outcome Showcase** | Show the finished result, transformation, or before/after in the first 2s | You have a visible result or payoff | "This Claude setup made 30 videos while I slept." |
| 2 | **Expert Explainer** | Authority signal → curiosity gap → payoff promise, all by second 3 | You have credibility + a non-obvious insight | "I've built migration pipelines for 12 years. Here's what nobody tells you about cutover day." |
| 3 | **Contrarian Open** | Reject a widely-held belief in sentence one | You can actually back the claim | "Everyone says you need a face to grow on TikTok. Wrong." |
| 4 | **Specific Number** | Lead with an oddly specific (non-round) number | You have real data/quantity | "I tested 3,247 hooks. Only 4 cracked 1M views." |
| 5 | **Imperative Command** | Direct the viewer to act before they decide ("Stop scrolling") | High-stakes info ONLY; highest variance | "Stop — before you post another video, watch this." |

Type 1 is the strongest performer (~6,037 avg views, ~2× the weakest). Default to it when a visible outcome exists.

## Workflow

### Step 1 — Identify the asset
Get the script, idea, or topic. If only a topic is given, ask for the one concrete result/claim/number the video delivers — you cannot write a Product or Number hook without it.

### Step 2 — Classify
State which of the 5 types best fits the content and why. If two fit, draft both and compare in Step 4.

### Step 3 — Draft the hook
Write the opening line(s) so the payoff resolves **by second 3**. Hard constraints:
- Lead with the strongest concrete element (result, number, or contradiction) — not setup, not "In this video".
- Spoken length ≤ ~12 words / ~3 seconds at natural pace.
- One claim only.
- Specificity over adjectives — "30 videos overnight" beats "tons of content fast".

### Step 4 — Score against the gate
Pass requires ALL of:

- [ ] Matches exactly one of the 5 hook types (named).
- [ ] Main payoff/claim lands by second 3 (≤ ~12 spoken words).
- [ ] Leads with a concrete result, number, or contradiction — not context.
- [ ] Carries exactly one claim.
- [ ] No banned openers (see below).
- [ ] Reads like something a person would actually say out loud.

If any box fails, rewrite and re-score. Loop until all pass. Do not present a hook that fails the gate.

### Step 5 — Deliver
Return:
- The winning hook (the literal opening words/on-screen text).
- Its hook type.
- The scorecard (6 checkboxes, all checked).
- 2 alternates of different types for A/B testing.
- The matching on-screen text for the first frame (faceless video: the first frame must reinforce the hook visually within 1.5s).

## Banned Openers (auto-fail — rewrite)

- "In this video / today I'm going to show you…"
- "Hey guys / what's up…"
- Slow context or backstory before the claim.
- "Have you ever…" wind-ups.
- Generic hype: "game-changer", "revolutionary", "you won't believe", "this changed my life".
- Any hook where the payoff arrives after second 3.

## Notes For Faceless Video (Model A)

- The verbal hook and the **first visible frame** must both fire by 1.5s. Show the outcome on screen while saying it.
- For Product/Outcome hooks, the first frame is the result itself (the finished thing, the dashboard, the count) — not a title card.
- Caption the hook on screen; many viewers watch muted.

## Related Skills

- `content-engine` — full script + platform adaptation after the hook is locked.
- `viral-spotter` — pull real outlier videos to reverse-engineer which hook type the algorithm is rewarding this week.
- `brand-voice` — keep the hook in the author's real voice.
- `crosspost` — adapt the locked hook across TikTok / Shorts / Reels.
