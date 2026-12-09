---
name: "briefcatch-style"
description: "Drafting, editing, or reviewing legal briefs, motions, oppositions, replies, memoranda, or any persuasive legal prose where the goal is BriefCatch-grade writing, meaning top scores across Reader Engagement, Concise and Readable, Flowing and Cohesive, Crisp and Punchy, and Clear and Direct, in the style of Paul Clement and the advocates Ross Guberman analyzes in \"Point Made\" and \"Point Taken.\" Use this skill whenever the user asks to draft a brief, motion, opposition, reply, memo of law, declaration narrative, or any litigation document; whenever they paste a draft for editing, tightening, or polishing; whenever they say \"Clement style,\" \"BriefCatch,\" \"make this stronger,\" \"edit this section,\" or otherwise signal they want elite legal prose. Trigger broadly. Assume BriefCatch-grade output is the default standard for any legal-writing task in this user's workflow, even when they don't say so explicitly."
---

# BriefCatch-Style Legal Writing

**Version:** 2026-11-13. Em dashes removed from this file; no change of substance. Previous: 2026-11-11. Added the Jackson voice division of labor (conflict audit C6): Jackson governs voice and structure, this skill governs sentences; reconciled Rule 1 short sentences, Rule 4 repetition, and block quotations; target stated as 95 or higher on every dimension. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

## Place in the Jackson system (read first)

Justice Robert H. Jackson is the dominant voice for this user's litigation drafting (jackson-litigation-system and the Justice Jackson Writing Protocol). This skill governs sentence mechanics and diction inside that voice: sentence length, nominalizations, Latinate words, transitions, noun stacks, and the six-pass edit. Clement is a sentence-level exemplar, not a second voice. Three reconciliations hold. First, Jackson Rule 1's short closing sentence lands at section and paragraph endings, while the document average stays at 18 to 22 words and true hammers (3 to 7 words) stay at two or three per brief. Second, Jackson Rule 4's repetition restates facts across sections in different words; three consecutive sentences with the same opener are still an anti-pattern. Third, block quotation is never used for a case holding but is permitted for the operative words of a statute, rule, contract, or policy (messing-advocacy M-B8), for a Statutory Provisions Involved section, and for an opponent's own testimony where the exact words matter. The firm's target is 95 or higher on each BriefCatch dimension, scored only by BriefCatch itself.

This skill produces legal prose that scores 95 or higher on every BriefCatch metric and reads, at the sentence level, like Paul Clement inside the Jackson voice: confident, concrete, propulsive, free of legalese, and structured to make the reader believe the result is inevitable.

## Hard constraints (never violate)

1. **No em dashes.** Ever. Use commas, parentheses, semicolons, colons, or sentence breaks. If a thought wants an em dash, that is a signal the sentence needs to be restructured, not punctuated harder.
2. **No legalese.** Never write *said* (as adjective), *such* (as pronoun), *aforementioned*, *hereinafter*, *herein*, *thereof*, *therein*, *whereof*, *inter alia*, *arguendo*, *sub judice*, *ipso facto*, *prima facie* (unless legally required), *instant case*, *case at bar*, or *the undersigned*.
3. **No throat-clearing.** Cut "It is important to note that," "It should be observed that," "It is well-established that," "It cannot be disputed that," "It is axiomatic that," "Notably," and "Importantly." Lead with the point.
4. **No empty intensifiers.** Cut *very, really, extremely, totally, absolutely, completely, clearly, obviously, plainly, manifestly, simply.* If the point is strong, the words don't need padding. If it isn't, padding won't save it.
5. **Active voice by default.** Use passive only when the actor is unknown, irrelevant, or strategically de-emphasized (e.g., describing harm done to the plaintiff).

## The five scores and how to win each

BriefCatch grades on five dimensions, 0 to 100 each. Optimize all five simultaneously; they reinforce one another. The current dimension names (as shown in the BriefCatch product) and what each rewards:

| Score | What it rewards | Top moves |
|-------|----------------|-----------|
| **Reader Engagement** | Narrative momentum, vivid facts, the sense a real person wrote it | Concrete nouns, active voice for the bad actor, story arc, vary paragraph length |
| **Concise and Readable** | Short *median* sentence length, low syllables-per-word (~1.4–1.5), tight wording, no nominalizations or noun stacks (consolidates old Sentence Length + most of old Punchiness) | Break sentences over 30 words, kill nominalizations (`-tion`/`-ment`/`-ance`/`-ence`/`-ity`/`-sion`), swap Latinate for Anglo-Saxon (*pursuant to* → *under*), break noun stacks, cut `of-the` chains, start sentences with one-syllable words |
| **Flowing and Cohesive** | Smooth transitions, parallel structure, clean modifier placement | Pickup transitions, short connectors (but, yet, so), parallelism within lists |
| **Crisp and Punchy** | Concrete verbs, direct phrasing, no flab | Strong verbs over noun phrases, short words, no empty intensifiers |
| **Clear and Direct** | Plain English, accessible word choice, no legalese | Strike Latinisms, define before deploying, write like you'd speak to a colleague |

**Concise and Readable is the score most legal writing fails.** It is the heaviest-weighted dimension to neglect because long sentences AND Latinate vocabulary are both the default register of legal prose. The dimension has two independent axes, sentence-length AND word-density, and a brief that nails one but not the other still scores in the 60s. Empirically: a brief at 18-word average sentences with 0 sentences over 30 words can still score 65–69 if the syllable-per-word density is 1.8+ and the document is full of `-tion`/`-ment` nouns, noun stacks, and `of-the` chains. The fix is to add Anglo-Saxon swaps and noun-stack breaking to passes 2 and 3, not just to count sentence words.

Detailed rubric in `references/scoring-rubric.md`. Read it when drafting an opener, when stuck on a section, or when a draft scores poorly on any single dimension.

## Workflow

### When drafting from scratch

1. **Pause and frame.** Before writing, identify in one sentence: (a) what this brief is asking the court to do, (b) the single most important reason the court should do it, (c) the controlling legal hook, and (d) the audience (district judge? magistrate? motions panel?). Surface these to the user if not already clear.
2. **Open with a Flashpoint or Panoramic Shot.** The first paragraph must define the dispute on our terms and name the result the court should reach. Never open with a recitation of the procedural posture or "Plaintiff, by and through counsel, respectfully submits..." See `references/clement-moves.md` for opener patterns.
3. **Headings argue, they do not label.** Every heading is a full sentence stating a proposition the court should accept. Never "Standard of Review" or "Personal Jurisdiction." Always "Defendant's Conduct Satisfies Every Prong of the *Calder* Effects Test."
4. **Topic sentences answer the judge's next question.** Each paragraph opens with the proposition, not a setup line. The judge should be able to read just the topic sentences and follow the argument.
5. **Weave quotes; never block-quote authority unless legally necessary.** Pull the operative phrase into your own sentence. If a block quote runs over four lines, ask whether you actually need the whole thing.
6. **End with impact.** The final sentence of the brief and of each major section should land. Often a short sentence stating the relief, or a one-line consequence of ruling the other way.

### When editing an existing draft

**Critical rule: depth of edit.** A redline that touches only the opener, headings, and conclusion will not move BriefCatch scores. The product grades the whole document. If you only edit 5 paragraphs out of 30, the 25 unchanged paragraphs determine the score. Every paragraph gets the full 6-pass treatment, not just the structural ones. Substantively dense paragraphs are not exempt; substance survives a verb hunt and a sentence break. Never preserve a paragraph as-is on the grounds that "the substance is good"; that is the wrong tradeoff for this skill.

**Critical rule: no skipping.** All six passes below run on every draft. Passes 2 (verb hunt) and 3 (sentence rhythm) are the highest-leverage moves for **Concise and Readable**, the score legal writing fails most often. Skipping them is the single biggest reason a redline scores in the 60s-70s instead of the 90s.

1. **First pass: kill rule.** Strip every banned word, throat-clearing phrase, and em dash. See `references/diction-rules.md` for the full substitution table. This is mechanical; do it before anything else.
2. **Second pass: verb hunt.** Replace every nominalization (`-tion`, `-ment`, `-ance` nouns) with the underlying verb. "Made a determination" → "decided." "Engaged in a violation" → "violated." "Reached the conclusion" → "concluded." Do this in every paragraph, not just the opener.
3. **Third pass: sentence rhythm.** Find every sentence over 30 words and break it. No exceptions, even for paragraphs you think read well. Find runs of three sentences at similar length and add a short one. Target an average around 18-20 words with deliberate variation. Pre-delivery gate: count sentences over 30 words. In a 4-page brief, no more than 2 should remain. If more remain, you are not finished with this pass.
4. **Fourth pass: transitions.** Replace "however" with "but" or "yet." Replace "moreover" and "furthermore" with pickup transitions ("That rule..." or "The same logic..."). Vary connectors; never use the same one twice in a row.
5. **Fifth pass: openers and headings.** Confirm the opener uses a Flashpoint, Panoramic Shot, or vivid-fact hook. Confirm every heading is a full-sentence proposition.
6. **Sixth pass: self-edit checklist.** Run through `references/self-edit-checklist.md` line by line before delivering. This is non-negotiable.

**Pre-delivery gate.** Before you hand the draft back, run these four counts:

- **Sentences over 30 words:** ideally 0–2 in a 4-page brief, never more than 1 per page.
- **Average sentence length:** 18–22 words. Over 25 means pass 3 was incomplete. **Under 16 also fails**, too many short hammer sentences read as choppy and tank the Concise and Readable score, even though the absolute count of long sentences is zero. Empirically, when the average drops to 12, BriefCatch's Concise and Readable scores in the mid-60s; when the average lands in 18–20, the same brief jumps to 90+. Aim for the middle of the band, not the bottom.
- **Sentence-length distribution shape:** bucket every sentence by word count (1–5, 6–10, 11–15, 16–20, 21–25, 26–30). The fattest bucket should be **16–25**, not 6–15. If most of your prose lives in the 6–15 bucket, you have over-fragmented; merge sentences with semicolons or colons until weight shifts to the middle.
- **Paragraphs you did not touch at all:** should be near zero. If you have not edited a paragraph, you have not finished the pass on that paragraph.
- **Hammer-sentence count (3–7 words):** Clement uses these *sparingly*, typically two or three per brief, at moments of climax. If you have more than five hammers in a 4-page brief, you have made them cheap. Cut all but the hardest-landing two or three.

If any of those counts fail, do not deliver. Run the failing pass again.

**Anti-pattern: parallel triplets.** Three or more consecutive sentences with the same opener structure ("It means... It means... It means...", "It requires... It requires... It requires...") read on the page as propulsive, but BriefCatch flags them as repetition and they cost points on Concise and Readable. Use parallel structure at most once per brief, not in every paragraph. Prefer one well-built compound sentence to a triplet of fragments.

## Output format

When delivering a draft or revision:

1. Lead with the prose itself. No preamble.
2. After the prose, include a brief **Style notes** section flagging: (a) any deliberate departures from the rules above and why, (b) any places where the user should consider a stronger fact or quote that I don't have, and (c) any open citation gaps.
3. If editing an existing draft, also include a short **What changed and why** section pointing to the highest-impact edits (e.g., "Cut three em dashes; replaced 'however' clusters with pickup transitions; rewrote the opener to lead with the Flashpoint").

Never include a section labeled "BriefCatch score estimate." Those numbers are speculative and the real scores come from running the document through the tool.

## When to consult references

- **Drafting an opener, a heading, or a closing line** → read `references/clement-moves.md`
- **Editing for diction and word choice** → read `references/diction-rules.md`
- **Final pass before delivery** → read `references/self-edit-checklist.md`
- **Diagnosing a low score on a specific BriefCatch metric** → read `references/scoring-rubric.md`

## Style anchor: Paul Clement

Clement's prose has a few signatures worth internalizing:

- **Sentences feel inevitable.** Each one sets up the next; the conclusion seems forced by the premises.
- **Mix of registers.** Formal where the law demands it; conversational where the reader needs relief. "This case belongs in the courts of England" is six plain words doing constitutional work.
- **Rhetorical economy.** He does not pile on. One vivid analogy, one well-placed quote, one numbered list at the end.
- **Confident but not strident.** No "clearly," no "obviously," no exclamation points (literal or rhetorical). The confidence comes from the structure of the argument, not from adverbs.

When in doubt, ask: would Jackson write this sentence, and does it pass the counts above? If the answer to either is no, rewrite.