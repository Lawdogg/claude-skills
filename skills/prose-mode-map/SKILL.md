---
name: "prose-mode-map"
description: "Maps a passage of fiction beat by beat by who is delivering it: the character directly, the narrator relaying the character, or the narrator alone (the NORTAV method). Use on MODE MAP, MODE CHECK, LOCK-IN CHECK, MODE DRILL, NORTAV, narrative distance, or 'whose head are we in.'"
---

# Prose Mode Map

**Version:** 2026-12-15. First installed. Built from the file "Nortav Prompts" on Fletcher's thumb drive. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

A reading instrument for finished or drafted prose. It answers one question about every beat on the page: who is giving this to the reader? It produces a map and a short list of flags. It writes no prose and changes none.

This file states the method in plain working terms. It does not reproduce the book or the analyzed passage. Where an exact definition matters, check the paper book.

## Precedence

- [[chandler-craft]] is canonical on the fiction track and the FSNDS prose rules are absolute. This skill never tells him how a sentence should read. It tells him what kind of sentence it is.
- The chandler-craft Part Twelve scrub is a finite list applied as written. Nothing here adds to that list. Mode flags are reported in their own table, never as scrub flags.
- Viewpoint is chosen under [[novel-architecture]] Part A, Gate 5, and rotated under Part F3. This skill checks the page against the viewpoint he chose. It never chooses one.
- [[swain-scene-engine]] Part One governs the order of stimulus and response. Where a beat link here and a unit rule there disagree, the unit rule governs.
- [[scene-ledger]] method tags name this skill as "NORTAV (prose-mode-map)". The map itself is a separate document. Beat codes are never typed into a manuscript, working copy or clean.
- [[page-at-a-time]] tracks what the reader knows and expects. This skill tracks who is speaking to the reader. They are run separately.

## The three prose types

1. **Direct character experience (DCE).** The reader gets the focal character's perceptions and acts with no narrator felt between them. A thought arrives as the character's own, not as a report of it.
2. **Narrated character experience (NCE).** A narrator the reader can detect relays the focal character's perceptions and acts as the story happens, phrased with the character's own intelligence and temper. The reader stays close to the character while the narrator keeps the power to summarize, supply a fact, or move to another person.
3. **Narration.** The narrator steps outside any character's perceptions and gives the reader information directly: a description of two people from outside, a fact neither would stop to think.

House reading, not the source's: close third person is usually narrated experience with stretches of narration, and first person is usually direct experience or near it.

## The mode card

Fill one for the book, or for each viewpoint character if they differ, before mapping anything. The fields are the ones the source's worked analysis uses.

    NARRATIVE MODE: DCE-based / NCE-based / narration-based
    NARRATOR: first person / limited / omniscient
    NARRATIVE INTRUSION: yes or no (can the reader detect a narrator?)
    FOCAL CHARACTER(S):
    PROSE AND BEAT TYPES EXPECTED:
    TENSE:
    ADDITIONAL CONSTRAINTS: (for example, VP VIII; no head-hopping inside a section)
    PATTERN: the same mode throughout, or a stated rotation
    STATUS: canon tag per novel-architecture

Take the entries from his governing document. Where it is silent, the card is PROPOSAL until he rules.

## Beat codes

A beat is one unit of what the focal character perceives or does, or one unit of narration. The source's worked analysis uses these codes, numbered in reading order.

| Code | Beat | What it is |
| --- | --- | --- |
| No | Narrated observation | What the focal character sees, hears, smells, touches, or tastes, relayed by the narrator |
| Nt | Narrated thought | What he thinks, relayed by the narrator |
| Na | Narrated action | What he does, relayed by the narrator |
| Nm | Mixed NCE | Observation and thought blended in one beat |
| Nc | Consolidated NCE | Several unspecified perceptions or acts rolled up into one higher-level statement ("they stood taking it in") |
| N | Narration | The narrator alone |

A **compound** beat runs several of one kind together (a paragraph of observations).

The letters of the method's name stand for six beat kinds. The reading adopted here is Narration, Observation, Reaction, Thought, Action, Vocalization, which matches the codes in the worked analysis. Reaction and Vocalization beats do not appear in the pages on hand, so their codes (Nr, Nv) are CHECK. So are the codes for direct experience; the house placeholder is a D prefix (Do, Dt, Da, Dv), marked CHECK.

## Reading rules

From the worked analysis.

1. Read the whole passage before coding any of it. The mode is often not settled until several paragraphs in, and early codes are revised once it is.
2. **Lock-in.** The point where a thought or perception is first attached to a named person. Before lock-in, a beat may be the character's or the narrator's and the reader cannot tell which.
3. Unlocked beats are a cost: the reader works to place them. In an opening the cost can be spent on purpose, as one more question the reader wants answered. Anywhere else it is a flag.
4. **The figure test.** The more worked a comparison is, the more it reads as thought and the less as plain observation. A long observation with one figure at its end still reads as observation; a short one built on a figure reads as mixed.
5. Broken syntax, trailing-off, and hesitation mark a beat as the character's, since a narrator has no reason to hesitate.
6. A question put to nobody reads as the character's thought. Narrators in genre fiction rarely question the reader.
7. **The narrator's hand.** A label the character would not stop to think (his own job title, his own full name, his own eye color) is incidental narrator information, and it shows the narrator even inside a character beat.
8. **Group focal character.** Two or more people perceiving at once ("they looked out over it"). It delays lock-in, and it is usually a consolidated beat.
9. **Links.** One beat leads to the next, or triggers it. A beat that starts a chain is an initiating beat, and the first response to it shows whose scene it is.

## The map

A separate document. For each beat, in order:

    [code and number]  first words of the beat (under fifteen words)
    SOURCE: character / narrator / unclear
    LINK: leads to [n] / triggered by [n] / initiating
    NOTE: only where a reading rule decided the code

Then three summaries: the count of beats by code; the lock-in point (paragraph and beat number); and the longest run of any one code.

## Commands

- **MODE MAP.** Fill or confirm the mode card, then map the passage he gives. No flags unless he asks.
- **MODE CHECK.** Map, then compare with the mode card and report the flags below, each with location, a quoted phrase under fifteen words, the rule, and one line on the problem. Flag and propose. Never rewrite.
- **LOCK-IN CHECK.** For an opening or a section start: where is the reader first sure whose perceptions these are, how many beats came before, and was the delay chosen?
- **MODE DRILL.** He names one moment. Write nothing for the manuscript. Give him the exercise: render the moment three ways, once as direct experience, once as narrated experience, once as narration, then say which the scene needs. On request, a rotation drill: one short scene that uses all three, each for a stated reason.

## Flags (house rules)

The source describes; it does not audit. These flags are house rules built on its vocabulary.

1. **Mode breach.** A beat type the mode card does not allow: narration that holds what the focal character could not know in a restricted viewpoint, or a second character's thought inside one character's section. Gate 5 governs the ruling.
2. **Late lock-in.** Outside the book's opening, more than three beats before the reader knows whose perceptions these are.
3. **Consolidation in a played scene.** A run of Nc or N beats inside a scene the step sheet marks as a big scene or that [[bell-scene-chords]] grades 8 or above. The reader is being told about a moment he should be in. At scene scale this is the narrated-big-scene flag in novel-architecture Part A.
4. **The narrator's hand in a direct book.** Incidental narrator information in a first-person or close book.
5. **Orphan response.** A reaction, thought, or act with no initiating beat before it. Swain's unit check governs.
6. **One-note run.** Eight or more beats of one code in a row, noted and not condemned. A paragraph of observation may be exactly right.

## Beat techniques named in the source (CHECK)

The saved chat also names these, with definitions supplied by a chatbot and not by the book. They are listed so the words are recognized. Each is CHECK until read in the book.

- Observation beat; act-of-observing action beat (the character leans in, turns, narrows his eyes, then perceives)
- Incidental information
- Beat substitution (an unexpected sense does the work of the expected one)
- Implied beat (the response is shown and the stimulus left for the reader to supply)
- Focused beat
- Natural response sequence

## Limits of the source

The file is a saved chat, not the book. It holds one worked analysis that he pasted in (a mystery novel's opening paragraphs, coded beat by beat, evidently from the method's own teaching materials) and a chatbot's answers to his follow-up questions. The beat codes, the mode card fields, and the reading rules above come from the worked analysis and are reliable as far as they go. The chatbot's material is not: it gave two different expansions of the method's name, and it defined narrated character experience as recollection after the fact, which contradicts the worked analysis, where narrated experience is the story as it happens. That definition is not adopted. The method is A. J. Abbiati's, published as *The NORTAV Method for Writers*; title and details are CHECK until the book is in hand. The analyzed novel passage is not stored here.
