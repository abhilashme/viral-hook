# viral-hook

A free [Claude Code](https://claude.com/claude-code) skill that scores and rewrites the **first 3 seconds** of any short-form video script (YouTube Shorts, TikTok, Reels) against a data-backed 5-type hook taxonomy.

> The algorithm decides in ~1.5 seconds. The hook must resolve by 3. This skill fixes the hook before any other work — and won't let a weak one ship.

This is the scorer from the [Ghostship Lab](https://www.youtube.com/@ghostshiplab) video on why million-view tech videos all open the same few ways.

## Install

**Option A — plugin (recommended):**

```bash
claude plugin marketplace add abhilashme/viral-hook
claude plugin install viral-hook@ghostship-lab
```

Or from inside Claude Code:

```
/plugin marketplace add abhilashme/viral-hook
/plugin install viral-hook@ghostship-lab
```

Restart Claude Code to load it.

**Option B — manual:**

```bash
git clone https://github.com/abhilashme/viral-hook
cp -r viral-hook/plugins/viral-hook/skills/viral-hook ~/.claude/skills/
```

## Use

Once installed, just ask Claude things like:

- "Score this hook against the rubric."
- "Make the opening of this script scroll-stopping."
- "Will this first line hold a viewer? Fix it if not."

It classifies your hook into one of 5 types, drafts an opening that resolves by second 3, scores it against a 6-point gate, and returns the winner plus two alternates to A/B test.

## The 5 hook types

| # | Type | Lead with |
|---|------|-----------|
| 1 | Product / Outcome Showcase | the finished result |
| 2 | Expert Explainer | authority → curiosity gap |
| 3 | Contrarian Open | a rejected belief |
| 4 | Specific Number | an oddly specific number |
| 5 | Imperative Command | a direct instruction |

See [`SKILL.md`](plugins/viral-hook/skills/viral-hook/SKILL.md) for the full taxonomy, scoring gate, and banned openers.

## License

MIT — see [LICENSE](LICENSE).
