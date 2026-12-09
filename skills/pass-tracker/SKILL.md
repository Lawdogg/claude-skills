---
name: "pass-tracker"
description: "Tracks and runs revision passes on Fletcher's manuscripts and briefs: lists passes, says which one he is on and where, what to look for, analyzes a pass, and runs drafting checkpoints. Use on \"where am I,\" \"list my passes,\" \"what do I look for,\" \"analyze this pass,\" \"headlights,\" \"cards check,\" \"next pass,\" or \"resume.\""
---

# Pass Tracker

**Version:** 2026-11-13. The default fiction plan now includes an audit pass under bell-scene-chords and one under story-components. Previous: 2026-10-31c. Added the headlights checkpoint, the cards check, and the sentence-job map, from Fletcher's scans of James Scott Bell, *Plot & Structure*, pages 160 to 169 and 72 to 73. Previous: 2026-10-31b, added pass listing, the look-for brief, and pass analysis with results and proposed modifications.

## What this skill is for

A pass is one complete read-through of a draft for a single purpose. Revision runs as a series of them, and over days and across chats it is easy to lose track of which pass is underway, where it stopped, what it is supposed to catch, and what the earlier passes found. This skill does four things: it keeps the map and the bookmark, it lists the passes on request, it tells Fletcher what to look for in any pass, and it analyzes a pass on text he provides, reporting results and proposing modifications.

The craft and legal skills (autopsy-scene, chandler-craft, connelly-procedural, manuscript-finish, swain-scene-engine, bell-scene-chords, story-components, jackson-litigation-system, briefcatch-style, and the rest) define what each pass checks. This skill never invents the criteria. It reads the governing skill, applies it, and keeps the record.

## The pass ledger

The record lives in memory at `/areas/pass-ledger.md`, with one section per work. Inside a Project whose memory is kept separate, the ledger lives in that Project's memory and is not visible from outside it; say so if he asks why a ledger is missing.

Each section holds:

1. **Work.** The title and the unit under revision (a manuscript, a chapter, a scene, a brief, a motion).
2. **Track.** Fiction or legal. This decides which skills define the passes.
3. **Pass plan.** The ordered list of passes. Each entry has a number, a name, a mode (PLAN, DRAFT, AUDIT, REVISE, or SENTENCE), the governing skill and its parts or checklist items, and its status (not started, in progress, paused, done).
4. **Bookmark.** For the current pass: where work stopped (chapter, scene, page, paragraph, or brief section), the checklist item reached, and the date.
5. **Flags.** Findings from analyzed passes, each with its pass number, location, a few words quoting the line, the proposed modification in brief, and its status (open, accepted, rejected, fixed).
6. **Notes.** Decisions Fletcher makes that affect later passes, in his words.

Write to the ledger whenever he starts, pauses, advances, analyzes, or finishes a pass, and whenever a flag is accepted or rejected. These are explicit requests to keep a record, so write in the same turn. Read the file before every write and update rather than overwrite. For a legal matter the ledger holds the document's structure and the flag locations, never client facts or confidences.

## Building a pass plan

When he starts work on something with no plan, build one before anything else.

Take the passes from the governing skill. If the skill defines its own sequence (the jackson-litigation-system nine passes, the manuscript-finish AUDIT then DRAFT order), read the skill and copy its sequence and names exactly. If the skill gives a checklist but no sequence, group the checklist into passes of two to four related items in the order the skill presents them. The default plan for a fiction scene is:

1. PLAN pass, if the scene does not yet exist.
2. DRAFT pass.
3. AUDIT passes, one per group of checklist items in the governing skill. For any fiction scene, add one AUDIT pass under bell-scene-chords (the chord played, HIP, the read-on prompt, and an intensity grade set against the scene's place in the book) and one under story-components (yearning plus obstacle, the scene ingredients, and the conflict-crisis-resolution arc), unless he drops them.
4. REVISE pass on accepted flags.
5. SENTENCE pass under chandler-craft and the FSNDS rules, including the Part Twelve scrub.
6. A final read-through with no job except to read as the reader would.

For example, an existing autopsy chapter gets AUDIT 1 (approach, quarrel, room: autopsy-scene items 1 to 3), AUDIT 2 (reversed interrogation and parallel tracks: items 4 and 5), AUDIT 3 (experiment, proof ladder, exit: items 6 to 8), AUDIT 4 (South Carolina configuration, forensic surface, do-not-import: items 9 and 10), REVISE, SENTENCE, and the final read.

Show him the plan in a short paragraph and confirm it before writing it to the ledger. If he changes the order or drops a pass, record his version.

## Listing the passes

When he asks to see his passes, give the whole plan for the work: each pass by number, name, and mode, its governing skill and items in a few words, and its status, with the current pass marked. This is one of the few places a numbered list is right, because he asked for a list and will scan it. Follow it with one sentence naming the bookmark and the open flag count. If several works have plans and he names none, list the works first and ask which one.

## The look-for brief

When he asks what to look for in a pass (the current one, or one he names), read the governing skill's parts and checklist items for that pass and turn them into a short reading brief. For each item, state the question to ask of the page in plain words, what a passing page shows, and the most common failure. Keep it to a paragraph per item, drawn from the skill's own rules. End with the one thing in this pass most likely to go wrong in his draft, if earlier flags or notes suggest it.

For example, for AUDIT 2 on an autopsy chapter: does the expert ask the first question, so the protagonist must justify the autopsy; does every anomaly the protagonist reads aloud get a reasonable innocent rebuttal; does the item that finally moves the expert supply a reason rather than a new medical fact; does the shared backstory arrive at the moment trust does; and then, for the parallel tracks, does the protagonist work something besides the body, fail twice before the find, doubt his own clue, and hear the worst of the procedure rather than watch it.

## Analyzing a pass

When he provides the text (pasted, attached, or in project knowledge) and asks for the pass to be analyzed, run that pass and only that pass.

1. Read the governing skill's parts for the pass in full before reading the draft.
2. Read the draft section by section against each item.
3. Report results item by item. For each item, say whether the page passes, partly passes, or fails, and quote a few words of the line that shows it, with its location. Credit what works as specifically as what fails, so he knows what to protect in revision.
4. For each failure or partial pass, propose a modification: what to change, where, and why under the governing rule. Describe the change, or give a short sample of the kind of sentence it calls for, labeled as a proposal. Do not rewrite his passage wholesale. An AUDIT pass flags and proposes; it never replaces his prose.
5. Note anything that belongs to a different pass in one line at the end and leave it for that pass, so the analysis stays on its single job.
6. Close with a tally (items passed, partial, failed), the flags added to the ledger, and the updated bookmark.

He accepts or rejects each proposal. When he accepts, the flag is marked accepted and waits for the REVISE pass. If he asks for the change to be made now, that is a REVISE action on that flag only, and the result is shown beside his original line so he can compare.

On the legal track the same procedure applies with the legal skill's criteria, and citation questions go to citation-verification rather than being judged here.

## Drafting checkpoints

Two checkpoints from James Scott Bell run between passes while a book is being drafted, whether Fletcher drafts himself or manuscript-finish drafts in DRAFT mode. They keep the plan honest as the pages discover things the plan did not know. Neither changes prose and neither reopens a locked step sheet; each produces notes and proposals for his ruling.

**The headlights checkpoint.** Runs as soon as a chapter's DRAFT pass is finished, before anything else. Bell's image is driving at night: you see only as far as the headlights, and that is enough to keep going. Ask four questions of the chapter just written and answer each in a sentence or two:

1. What is the lead's emotional state at the end of the chapter, and how will he react at the start of the next? (This is Swain's sequel; [[swain-scene-engine]] governs its build.)
2. What is the next action he must take?
3. What strong scene up ahead needs a transitional scene or two before it can land?
4. Has anyone in this chapter suggested a new character or a new turn in the plot?

Then jot one line for each of the next few chapters. Compare those lines with the step sheet. Where they agree, note it and move on. Where they differ, list the difference as a PROPOSAL for his ruling; the locked plan governs until he changes it. Record the checkpoint in the ledger's Notes with the chapter number.

**The cards check.** Runs after every three or four scenes are drafted, and at any act turn. Bell lays his scene cards out again at this interval to see the whole board. Here that means: show the step sheet entries for the stretch just drafted beside what the pages actually did, mark the entries the draft has changed, added, or dropped, and look at the entries ahead for anything those changes now break (plants that no longer have a payoff, a doorway the draft has already opened, a character who has become more or less than his role). Bell also shuffles the cards and reads them two at a time in random order to find new connections; offer that as an optional exercise when the middle is sagging, and report any pairing that suggests a cause, a plant, or a reversal. Record the check in the ledger and add any proposals as flags.

When a pass plan covers drafting, insert a headlights checkpoint after each chapter's DRAFT pass and a cards check every three or four scenes. Show them in the pass list as checkpoints, not as numbered passes.

## Analysis tool: the sentence-job map

From Bell's reading of the first chapter of Dean Koontz's *Midnight*. For any opening, chapter start, or passage heavy with background, map the passage in runs of sentences and label each run by its job: character named and in motion, physical or biographical detail, time and place, mood, background on the place, deepening background on the character, action, first sign of trouble, reaction to it. Give the count of sentences in each run.

Read the map for three things. First, how many sentences pass before the first sign of trouble, and whether background is threaded between bursts of action or dumped in one block. Second, whether the passage opens with a named character in motion, which is Bell's rule for an opening. Third, whether each background run earns its place by deepening what the reader needs for the trouble that follows. Report the map as a short table, then the findings with locations, then proposals. Use it inside any analysis where exposition or pacing is in question, and on request ("map this opening"). It flags and proposes; it does not rewrite. Chandler-craft's rules on backstory and the [[connelly-procedural]] two-installment backstory govern where they say more.

## The status report

When he asks where he is, answer in a few sentences of prose, in this order: the work and the pass number out of the total; the pass's job and governing skill; the location where he stopped; what remains in this pass; open flags; and what comes next. For example: "Pass 3 of 7 on Chapter 9, the morgue. AUDIT 2, the reversed interrogation and parallel tracks, autopsy-scene items 4 and 5. You stopped where Sally rebuts the cigarettes, item 4. Item 5 remains. Two flags open from AUDIT 1. Next is AUDIT 3."

If several works are active and he names none, report the most recently touched one and name the others in a sentence. If nothing is recorded, say so plainly and offer to build a plan. Never guess a location. If the bookmark is stale or missing, say when it was last set and ask where he is. If he tells Claude what pass he is on and there is no ledger entry, take his word, confirm the work and the governing skill, and record it.

## Commands

He will say these in his own words; match the intent.

**Start a pass.** Build or confirm the plan, set the pass in progress, bookmark its first location, and give the look-for brief.

**List my passes.** Give the full plan as described above.

**Where am I.** Give the status report.

**What do I look for.** Give the look-for brief for the current pass or the one named.

**Analyze this pass.** Run the analysis on the text provided.

**Headlights.** Run the headlights checkpoint on the chapter just drafted.

**Cards check.** Run the cards check on the stretch just drafted.

**Map this.** Run the sentence-job map on the passage given.

**Bookmark here.** Set the location to where he says he stopped, or to the last location discussed if he says "here."

**Next item or next scene.** Move the bookmark forward and report the new position.

**Pause.** Mark the pass paused with the bookmark as it stands.

**Resume.** Read the ledger, report the bookmark, and pick up the governing skill at that point.

**Finish the pass.** Mark it done, summarize its flags, and name the next pass. Do not start the next pass until he says so.

**Skip or reorder.** Change the plan as directed and note the change.

**Close the work.** Mark every pass done or dropped and reduce the section to a closed line at the bottom of the ledger with the title and the date.

## Working with other skills

When any audit or revision skill is running a pass, end each working turn with a one-line bookmark ("Bookmark: AUDIT 2, scene 2, item 4, one new flag") and update the ledger to match. When chat-handoff produces a brief, include every active ledger section's current pass, bookmark, and open flag count so the next chat resumes without asking. The governing skill's rules on modes always hold: an AUDIT pass flags and never rewrites, and prose changes only in a REVISE action he has asked for. Checkpoints and the sentence-job map produce notes and proposals only.