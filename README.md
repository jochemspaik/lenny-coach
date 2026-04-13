# Lenny Coach

A Claude Code skill that turns Claude into a startup coach built on 305 episodes of [Lenny's Podcast](https://www.lennyspodcast.com/) — the best product, growth, and company-building minds in tech.

Ask it anything about positioning, pricing, sales, growth, AI products, or company building, and get advice backed by direct quotes and frameworks from April Dunford, Shreyas Doshi, Brian Chesky, Elena Verna, Jen Abel, Madhavan Ramanujam, and 300+ others.

## What's inside

- **`SKILL.md`** — the skill definition Claude Code loads
- **`references/`** — 8 distilled reference files (positioning, pricing, B2B sales & GTM, product strategy, growth, AI product, company building, full episodes index)
- **`transcripts/`** — 305 full verbatim podcast transcripts, one `.txt` file per guest

## Install (Claude Code)

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/jochemspaik/lenny-coach.git ~/.claude/skills/lenny-coach
```

Then in Claude Code, restart your session or just ask a startup question — Claude will auto-activate the skill.

**One-liner to paste into Claude Code** to install + configure the skill:

> Clone https://github.com/jochemspaik/lenny-coach into `~/.claude/skills/lenny-coach`, then open `SKILL.md`, find the "User context" section, and fill it in with my company's specifics (what we do, business model, target customers, stage, positioning challenge, founders) — interview me only for the gaps you can't figure out from what you already know about me.

## Use

Once installed, trigger it with natural questions:

- "How do we position against our competitors?"
- "What pricing strategy should we use for enterprise?"
- "What would April Dunford say about our GTM?"
- "Coach me on our expansion strategy"
- "Lenny, help me think through this hiring decision"

The coach will ask sharp clarifying questions before advising, then pull quotes and frameworks from specific guests. It's designed to make you think harder, not to validate what you already believe.

## Customize for your company

Before first use, open `SKILL.md` and fill in the **User context** section with your company's specifics. The more specific, the better the advice. The one-liner above will have Claude interview you to fill it in.

## Credit

All podcast content © [Lenny Rachitsky](https://www.lennyspodcast.com/). This repo exists for personal use and learning. Subscribe to [Lenny's Newsletter](https://www.lennysnewsletter.com/) — it's the best product newsletter on the internet.

The skill structure (reference files + trigger patterns + coaching style) is an original synthesis, released as MIT.

## License

MIT for the skill structure and reference synthesis. Podcast transcripts remain © their original author.
