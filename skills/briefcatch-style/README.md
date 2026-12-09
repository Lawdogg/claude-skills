# briefcatch-style

A Claude Code skill for drafting and editing legal briefs that score in the high 90s on every BriefCatch metric (Flow, Punchiness, Plain English, Reading Happiness, Sentence Length), in the style of Paul Clement.

## Installation

Drop the entire `briefcatch-style/` folder into your Claude Code skills directory:

**Project-scoped (recommended for case-specific work):**
```
.claude/skills/briefcatch-style/
```

**User-scoped (available across all your work):**
```
~/.claude/skills/briefcatch-style/
```

The folder must contain:
- `SKILL.md` (the main instructions; always loaded when the skill triggers)
- `references/scoring-rubric.md` (loaded on demand)
- `references/diction-rules.md` (loaded on demand)
- `references/clement-moves.md` (loaded on demand)
- `references/self-edit-checklist.md` (loaded on demand)

## How it triggers

The skill activates whenever you ask Claude Code to draft, edit, tighten, or polish any legal-writing task: briefs, motions, oppositions, replies, memos of law, declarations, etc. It triggers broadly. You don't need to say "BriefCatch" or "Clement" for it to engage. Asking Claude to "edit this section" or "draft a Daubert opposition" will pull the skill in.

## Hard rules baked in

- No em dashes, ever
- No legalese (*said witness, such evidence, hereinafter, inter alia, sub judice, the undersigned,* etc.)
- No throat-clearing (*it is well-established that, notably, importantly*)
- No empty intensifiers (*very, really, clearly, obviously, plainly*)
- Active voice for the bad actor
- Headings argue, not label
- Topic sentences answer the judge's next question
- Weave quotes; block-quote only when legally necessary
- End sections with a sentence that lands

## Workflow

When drafting from scratch, Claude will frame the case (relief, hook, audience), open with a Flashpoint or vivid-fact hook, and run an eight-pass self-edit before delivering.

When editing an existing draft, Claude will run mechanical substitutions first (em dashes, banned words, wordy phrases), then verb hygiene, then sentence rhythm, then structure, then voice, then a read-aloud check.

Every delivery includes:
1. The prose itself (no preamble)
2. **Style notes** flagging deliberate departures, missing facts, or citation gaps
3. **What changed and why** (when editing)

## Iterating on this skill

If a pattern recurs that the skill isn't catching, edit the relevant reference file:
- Word-level catches → `references/diction-rules.md`
- Structural patterns → `references/clement-moves.md`
- Pre-delivery checks → `references/self-edit-checklist.md`
- Score-specific tuning → `references/scoring-rubric.md`

The SKILL.md itself should stay tight (it's always in context); push detail down into the references.

## Verification

Run a draft through actual BriefCatch after delivery to confirm scores. If a particular metric is consistently underperforming, update `references/scoring-rubric.md` with what's tripping it.
