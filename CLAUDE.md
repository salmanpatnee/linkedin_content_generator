# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A **Claude Code skill framework** for AI-assisted content generation and humanization. There is no build system or compiled code — the engine is structured prompt instructions, reference documentation, and one Python scoring utility.

## Running the Humanity Scorer

The only executable in this repo is a Python 3 script:

```bash
# Demo mode — compares built-in human vs AI sample content
python3 .claude/skills/content-humanizer/scripts/humanizer_scorer.py

# Analyze a specific text file
python3 .claude/skills/content-humanizer/scripts/humanizer_scorer.py output/drafts/your-file.md

# Machine-readable output
python3 .claude/skills/content-humanizer/scripts/humanizer_scorer.py output/drafts/your-file.md --json
```

Scores 0–100 across six signals: AI vocabulary, sentence variance, passive voice, hedging phrases, em-dash frequency, paragraph variety.

## Architecture

```
.claude/
  commands/
    linkedin-post.md        # /linkedin-post <topic> — generates 3 post variations
  skills/
    content-humanizer/
      SKILL.md              # Main skill — three-mode content humanization pipeline
      references/
        ai-tells-checklist.md   # Comprehensive AI pattern detection reference
        voice-techniques.md     # Brand voice injection techniques by voice type
      scripts/
        humanizer_scorer.py     # Standalone Python scoring tool
    brands-voice/
      SKILL.md              # Placeholder — brand voice context goes here
output/
  drafts/                   # All generated content lands here
```

### The Content Humanizer Skill (three modes, run in sequence)

**Mode 1 — Detect:** Audit content for AI patterns. Seven categories: overused vocabulary, hedging chains, em-dash overuse, uniform paragraph structure (SEEB pattern), vague authority claims, false certainty, conclusion restatement. Each flagged 🔴/🟡/🟢 by severity.

**Mode 2 — Humanize:** Strip AI patterns, vary sentence rhythm, replace vague claims with specific ones. Key rule: never just delete an AI phrase — always replace with something better.

**Mode 3 — Voice Injection:** Apply brand personality after generic patterns are removed. Reads from `marketing-context.md` if present; otherwise asks for one voice example before proceeding.

### Context Files

The skill looks for two optional files that aren't in the repo yet:
- `/docs/brand-voice.md` — voice guidelines consumed by `/linkedin-post`
- `marketing-context.md` — voice blueprint consumed by the content-humanizer skill

If these don't exist, the skill will ask for a voice example before injecting personality.

## Content Output

All generated drafts go to `output/drafts/`. Filename convention used so far: `linkedin-post-<topic-slug>.md`.

IMPORTANT: Never use em dashes (-) anywhere. Use regular dashes (-) instead.
Talk only in business terms. Never use technical jargon.

IMPORTANT: every time you write some content Make sure to use the humanizer skill in /skills/content-humanizer and the /skills/brand-voice