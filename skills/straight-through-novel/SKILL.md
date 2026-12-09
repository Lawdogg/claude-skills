---
name: "straight-through-novel"
description: "Writes or finishes a mystery or legal thriller of about 40 chapters in one unbroken run using self-correcting agents, with no stops for approval and a weakness report at the end. Use on START TO FINISH, STRAIGHT THROUGH, WRITE THE BOOK, FINISH THE BOOK, FINISH GATEKEEPERS, RESUME RUN, REVISE THE BOOK, RUN STATUS, SHOW DECISIONS, or when he says finish the book, take it to the end, write it straight through, or start to finish."
---

# Straight-Through Novel

**Version:** 2026-11-13d. Added the weakness ledger, which runs with every run from its first step to its last, and the spoken triggers: START TO FINISH, the one-phrase book presets (FINISH GATEKEEPERS), the brief settings, and the after-run commands. Earlier the same day: Added FINISH THE BOOK for a book already begun in a project, the worker's check that makes each agent correct its own chapter before handing it on, an independent checker, the rule that no detailed revision starts until the last chapter exists, and The Gatekeepers as the first book to run. Earlier the same day: first build, at Fletcher's direction: a whole book drafted nonstop by agents, then revised as a whole, with no approvals between steps. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

## What this skill is for

Fletcher N. Smith, Jr. wants a complete rough draft of a mystery thriller or legal thriller, about forty chapters, written straight through without stopping, and then revised straight through. The other fiction skills work one gate, one scene, or one pass at a time and stop for his ruling at each. This skill runs the whole book in one unbroken run and saves every ruling for the end. It is his stated method: the first draft is written free of the detailed rules, and the rules are used afterward for the deep edits. Free of the detailed rules does not mean careless: every agent is a worker who checks and corrects its own chapter for logic and for pull before it hands the chapter on.

## Where it can run

A run needs three things: a tool for starting agents, file tools to write and read the run folder, and a way to deliver files. A task session has them. A plain chat inside a project usually does not. If the agent tool is missing, say so in one line and run the same phases in a single thread, one chapter after another, with the same files. If file tools are missing, do not start; say what is missing.

Run on the strongest model available, which Fletcher has set as Fable 5.2. Every agent uses the same model as the orchestrator, so the voice does not change from chapter to chapter.

## What this skill suspends, and what it never suspends

Suspended during a run: every stop for his ruling in novel-architecture, bell-checks, scene-ledger, pass-tracker, manuscript-finish, and the scene skills; the seven-day schedule; the rule that an audit flags and never rewrites. In a run the audit's fixes are applied at once, because the text being revised is the run's own draft.

Never suspended:

1. His canon. Whatever he supplies in the brief or in the project (the series bible, the character sheet, locked decisions) is fixed. The run never contradicts it and never rewrites it.
2. His files. A run never alters a file he supplied. It works on copies in the run folder, and the original stays as it was. Chapters that already exist are LOCKED unless his brief says otherwise: they are read as canon, the run writes around them, and the run reports what it would change in them. His brief may mark chapters OPEN, by name or all of them. An OPEN chapter may be rewritten in the run's copy during Phase Four, and a chapter he has called defective may be rewritten before drafting begins. Every change to an OPEN chapter is listed in the changes log beside the original wording's location.
3. The log. Every choice the run makes that he would normally rule on is written to the decisions log as a RUN DECISION. Nothing a run invents enters series canon, a series bible, or memory until he adopts it in his own words.
4. The house prose rules in revision. chandler-craft is canonical and the FSNDS rules are absolute from pass R3 onward. No em dashes at any stage.
5. Real people and real cases. No real private person appears. South Carolina procedure the run is unsure of is written plausibly and listed in the log under CHECK for his review.

## Commands

STRAIGHT THROUGH or WRITE THE BOOK: start a run from the brief and carry it through the revised draft.

ROUGH ONLY: the same, stopping after the rough draft is delivered.

FINISH THE BOOK: take a book already begun in a project, read what exists, plan the rest, draft every remaining chapter in order to the end, and then run Phase Four on the whole book. Add ROUGH ONLY to stop when the last chapter is drafted.

REVISE THE BOOK: run Phase Four on a rough draft that a run produced earlier. If he has edited that draft himself, his edited chapters are canon and are not rewritten; the run reports what it would have changed in them.

RESUME RUN: read the run state and continue from the last completed unit. Never restart from the top.

RUN STATUS: report the phase, the chapter or pass, the word count, and what remains. Do not pause the run to answer; answer and keep going.

START TO FINISH [title]: the one trigger that fits any book. If the project or the attachments hold a manuscript for that title, it runs FINISH THE BOOK. If they hold none, it runs WRITE THE BOOK. Say which it chose in one line and proceed.

FINISH [title], for a book with a preset (see Book presets): loads that book's stored brief and runs FINISH THE BOOK. FINISH GATEKEEPERS is the first.

Plain speech also starts a run. Treat any of these as the matching command when a book is named or plainly meant: "finish the book," "take it from where it stops to the end," "write it straight through," "start to finish," "don't stop until it's done," "finish the draft, then revise." Where the words could mean one chapter or the whole book, the whole book is meant only if he says so; otherwise ask once.

## Brief settings he can speak

These ride in the same message as the command, in any order, in his own words. Each one settles a point the run would otherwise decide for him.

- The file: "The current manuscript is [file name]."
- What may be rewritten: OPEN [chapters] or OPEN ALL; LOCK [chapters] or LOCK ALL. "The Prologue is defective" means OPEN, rewritten first.
- Length: "[n] chapters," "about [n] words a chapter."
- Viewpoint and register: "first person," "close third," "[chapters or places] in the M register."
- A ruling made in advance: "[the question] is [his answer]. Do not decide it for me." The run treats it as canon.
- Authority: "[document] outranks the manuscript."
- Where to stop: ROUGH ONLY, or "stop after the rough draft."
- Emphasis for the revision run: "lean on [skill or quality]," for example "lean on procedure" or "every chapter ends on a threat." An emphasis adds weight in Phase Four; it removes no pass.

## Commands after a run

SHOW DECISIONS: print the decisions log, numbered, most consequential first.

OVERRULE [number]: [his ruling]. Record the ruling as canon for this book. Several may be given in one message. A following REVISE THE BOOK applies them.

ADOPT [number]: the run's decision becomes series canon. This is the only way a run's invention enters a series bible, a character sheet, or memory.

SAVE PRESET [title]: store this book's settings (the file, what is open, the length, the viewpoint, his rulings, the authority order) as a preset, proposed as an update to this skill for him to save.

WEAKNESS REPORT, SHOW WEAKNESSES, ACCEPT W-[number], and CURE W-[number] belong to the weakness-ledger skill and work during and after a run.

## Book presets

A preset is a stored brief for one named book, so that a single phrase starts the whole run. A preset holds settings only. The book's canon stays in its project documents and his recorded decisions. Anything he says in the same message overrides the preset for that run.

FINISH GATEKEEPERS loads the settings under "The first book: The Gatekeepers" below. For any other book in the Jack Spears series, FINISH [title] with no preset uses the same settings, except that no chapter is OPEN unless he says so.

## The no-stop rule

Once a run starts, do not ask a question, offer a choice, wait for approval, or end a turn to report progress. Decide, log the decision, and continue. The task list carries progress. Stop only for one of these:

- The brief has no protagonist and no premise at all. Ask once, at the start, in one message.
- A tool failure makes it impossible to write or read the run folder.
- On FINISH THE BOOK, more than one file could be the current manuscript and the brief does not say which. Ask once, at the start. A run built on a superseded draft is wasted.
- The run would have to contradict his canon to go on. Log it, take the reading that leaves canon intact, and continue; stop only if no such reading exists.

A run can still be cut off from outside, by a usage limit or a session ending. This skill cannot prevent that. It is why the state file is written after every chapter and every pass, and why RESUME RUN exists. Say this plainly if he asks whether a run is guaranteed to finish in one sitting.

## The run folder

Create one folder per run and keep everything in it:

- brief.md: his brief, verbatim, and every canon document read.
- bible.md: cast with ages and dominant traits, places with addresses, the calendar, who knows what, the killer's side.
- stepsheet.md: one entry per chapter in the novel-architecture Part D house format, including REGISTER, COST, WIRES, MUST NOT REVEAL, and the OFFSTAGE track.
- wires.md: every plant with its payoff chapter.
- timeline.md: the time scheme, event by event, with the source of each time.
- state.md: the run state (phase, last completed unit, word count) and the running story state.
- decisions.md: every RUN DECISION, every CHECK item, and every open question for him.
- chapters/: one file per chapter, rough, and a second set once revised.
- changes.md: what each revision pass changed and why.
- weaknesses.md: the weakness ledger, kept under the weakness-ledger skill from the first step of the run to the last.

## Phase One: the brief

Read the brief and every canon document in the project. The brief may be one paragraph. Take from it whatever it gives: protagonist, setting, the crime, the killer and motive, the period, the point of view, the length. For anything it does not give, decide and log. Defaults: forty chapters, give or take four; 2,000 to 2,300 words a chapter, for a book of 80,000 to 90,000 words, the length of a Chandler or Grafton novel; first person or close third as the series already uses; fair play, with the killer onstage in the first quarter.

## Intake for a book already begun (FINISH THE BOOK only)

This phase replaces Phase One and comes before the plan. One Intake agent does it in a single pass, with no prose written.

1. Inventory. List every file in the project and name the current manuscript, the series bible, the character sheet, any step sheet or outline, and his recorded decisions.
2. Order of authority, where sources disagree: his brief; his recorded decisions, latest first; the series bible and character sheet; a locked step sheet or outline; the manuscript itself. A disagreement is settled by this order, logged, and never settled silently.
3. Read the manuscript whole. Reverse a step sheet out of it, one entry to a chapter, and build the bible, the timeline, the wire ledger, and the who-knows-what record from what is on the page.
4. Defect list. Record every logical gap, contradiction, dropped wire, unexplained act, and stretch with no pull in the existing chapters. Nothing is fixed yet. LOCKED chapters keep their defects on the list for his ruling; OPEN chapters are repaired in Phase Four.
5. Find where the book stops, and state what the existing chapters have already promised the reader: every wire planted and unpaid, every open question, every suspect still live.
6. Plan the rest under Phase Two, to a total of about forty chapters. The plan must pay every promise in item 5 or log why one is dropped. Where the existing chapters force a choice he has not made, the run decides and logs it.

Then Phase Three drafts from the first unwritten chapter to the last. A chapter he has called defective and marked OPEN is rewritten first, before any later chapter, so that nothing downstream is built on it.

## Phase Two: the plan

One Planner agent builds the plan in a single pass, using novel-architecture as its instrument with the stops removed:

1. The LOCK sentence and the Meredith chain in "as a result of" links.
2. The killer's side: the crime checklist, the chronology, and the offstage track.
3. The cast with roles, a secret for each principal, and the three deaths hanging over the lead.
4. The step sheet, one entry per chapter, with the six key scenes placed, the false solution, the second body near the middle, and a C or M register tag on every chapter with no more than three in a row of one register.
5. The wire ledger and the time scheme.

A second agent, the Plan Critic, reads the plan cold and attacks it once: the four fatal weaknesses, a passive killer, a suspect who fades, a clue only the sleuth holds, a coincidence that resolves anything. The Planner repairs the plan once. Then drafting begins. The plan is not polished further.

## Phase Three: the rough draft

Chapters are drafted in order, one agent per chapter, never in parallel. A later chapter depends on what an earlier one put on the page, and parallel drafting breeds contradictions that cost more to repair than the time saved.

Each Drafter receives: the bible; its own step sheet entry and the entries on either side; the running story state; the last 1,500 words of the chapter before; the wires it must plant or pay. It writes the chapter free of the detailed craft audits, which wait for Phase Four. It holds to the floor: the canon, the step sheet entry, the register tag, the viewpoint, no em dashes, and an ending that makes the next chapter happen.

The worker's check. Before handing a chapter on, the Drafter reads its own chapter once as a stranger would and corrects what fails, in the chapter, at once:

1. Cause. The chapter happens because of something in an earlier chapter, and it causes the next. Name both.
2. Knowledge. No one knows, says, or acts on a fact that person could not have.
3. Time and place. Clock, day, travel, and who is in the room all agree with the timeline and the bible.
4. Motive. Every act has a reason a reader would accept from that person. Nobody does a foolish thing only because the plot needs it.
5. Want and obstacle. The viewpoint character wants something in this chapter, and someone or something stands in the way.
6. Hook. Trouble is on the page in the first paragraph.
7. Turn. The chapter ends somewhere it could not have begun.
8. Pull. The last lines leave a question, a threat, or a decision that makes the reader turn the page. No chapter ends on a summary or an explanation.
9. Wires. Every plant and payoff assigned to the chapter is on the page.
10. Sense. No sentence that says nothing, no event with no consequence, no stretch a reader would skip.

The Drafter fixes every failure and reports, with the chapter, which items it had to correct. It returns the chapter and a state update: facts now established, who learned what, wires planted and paid, injuries and objects, time elapsed, names introduced.

After each chapter a Continuity agent checks the state update against the bible and the timeline for hard contradictions only: a name, a date, a dead character speaking, a fact someone could not know. A hard contradiction gets one targeted redraft. Anything else is logged for revision. 

The independent check. Before the state file is written, a separate Checker agent, which did not write the chapter, reads it cold against the same ten items and against the chapter before it. If it finds a failure it sends the chapter back to the Drafter with the item named, and the Drafter corrects it. A chapter may go back twice. A failure that survives two returns is logged for Phase Four and the run moves on, so that no chapter can stall the book. Every agent then writes its entries in the weakness ledger for the chapter, the state file is written, and the next chapter starts.

The ten items are the whole of the checking during the draft. There is no register polish, no description protocol, no scrub, and no second-guessing of the plan until the last chapter exists. If a chapter departs from the step sheet in a way that works, the step sheet is updated to match and the change is logged.

When the last chapter is done, assemble the rough draft as one Word file, labeled ROUGH DRAFT and labeled as an AI draft for his revision, and deliver it with the decisions log and the Interim Weakness Report. Unless the command was ROUGH ONLY, go straight on to Phase Four without waiting.

## Phase Four: revision of the whole book

No part of Phase Four begins until the last chapter of the draft exists and the full draft has been assembled. The book is finished first and revised second.

Phase Four is where every relevant fiction skill is brought to bear, on every chapter and every scene, so that each one is worth reading for itself and the book has no gap in its logic. Revision is not chapter by chapter with a ruling after each. Each pass runs over the entire manuscript, applies its own fixes, logs them, and hands the whole book to the next pass. Passes R3 through R5 may run as parallel agents, one per act, each holding the bible; a Continuity agent reconciles the acts after each of those passes.

R1. Structure diagnosis. Reverse a step sheet out of the draft and lay it against the plan. Test the causal chain, every wire, fair play, the time scheme, the killer's logic in each offstage block, the middle (deaths, opposition, adhesive, stakes), and the eliminations. Chart the intensity of every chapter. Produce one ranked fix list. The list must take up every OPEN weakness of severity 1 and 2 in the weakness ledger, and either schedule its cure or mark it LEFT with a reason.

R2. Structural rewrite. Apply the fix list: add, cut, merge, or move chapters, and rewrite every affected chapter whole. Update the step sheet, the wires, and the timeline. This is the pass where the book changes shape, and it finishes before any sentence is polished.

R3. Scene pass. Hold every chapter to the four-beat shape, scene and sequel order, a hook in the first paragraph, a peak above 5, and a curtain line that is image or fact. Rewrite the scenes that fail.

R4. Specialty pass. Run the Chandler Description Protocol on every first appearance. Run connelly-procedural on procedure scenes, autopsy-scene on any morgue or report scene, power-and-submission on any scene of official or armed power, mask-engine on any false identity, and greenville-as-character on place.

R5. Sentence pass. Set each chapter in its declared register under chandler-craft. Render emotion as physical fact. Run the Part Twelve scrub on every chapter. Clear the format rules.

R6. Reader pass and close. Read the whole book along at chapter stops as page-at-a-time directs, with the pin ledger. Fix dead stretches and dropped pins. Run the truncation test on the ending. Make a last continuity sweep against the bible.

Then assemble the revised draft as one Word file, labeled REVISED DRAFT and as an AI draft, and deliver it with: the changes log, the step sheet as built, the wire ledger, the decisions log, and the Final Weakness Report.

## The weakness ledger runs with every run

Every run opens the weakness-ledger skill at its first step and keeps it open until its last file is delivered. Each agent in the run writes its entries as that skill directs: the Intake agent, the Planner and the Plan Critic, every Drafter after its worker's check, every Checker, the Continuity agent, and every revision pass. When the last chapter is drafted, and before Phase Four begins, the Weakness Analyst runs the pattern pass and the Interim Weakness Report goes out with the rough draft. The Final Weakness Report goes out with the revised draft. No agent may skip the ledger to save time. Logging never pauses the run.

## The first book: The Gatekeepers

The Gatekeepers, Book One of the Jack Spears series, is the first book this skill is run on, by FINISH THE BOOK. Its one-phrase trigger is FINISH GATEKEEPERS; START TO FINISH GATEKEEPERS means the same. The canon is in the project and in his recorded decisions, not in this file. Settings for that run, each of which his brief may change:

- The manuscript is the version he has chosen to stay with (recorded as Version Three). If the project holds more than one candidate and the brief does not name the file, ask once.
- Read the Greenville Series Bible, the Jack Spears Jr. Character Sheet, and his recorded Prologue and plot decisions before anything else. They outrank the manuscript.
- The Prologue is treated as OPEN and is rewritten first, because he has judged it defective and has said that a defective Prologue makes what follows defective.
- Any question he has left unsettled that the Prologue or the plot depends on is decided by the run, logged as a RUN DECISION with the alternatives it rejected, and held open for his ruling. A run decision never becomes series canon until he adopts it.
- All other existing chapters are LOCKED unless the brief opens them.
- Run greenville-as-character on every Greenville scene in Phase Four, and connelly-procedural, power-and-submission, and mask-engine wherever the scene calls for them.

After this first run, report what in this skill worked and what did not, so the skill can be corrected before it is used on a second book.

## The decisions log

The log is how he gets his rulings back. It has four parts, each a short list:

1. RUN DECISIONS: what the run chose where he would normally rule (a name, a motive, a cover story, a cut chapter), with the chapter and a one-line reason.
2. CHECK: South Carolina law, procedure, and local fact he should confirm.
3. DEPARTURES: where the finished book differs from the plan or from a skill's rule, and why.
4. OPEN QUESTIONS: what the run could not settle well and thinks he should.

After the run he may overrule any item. A REVISE THE BOOK run then treats his rulings as canon.

## What a run is and is not

A run produces a complete, readable, structurally sound draft for him to rewrite in his own hand. It is not his finished novel and is never described as one. Skills grade what they can test; they cannot supply his knowledge of Greenville, of courtrooms, or of the people in them. The draft's worth is that the whole book exists at once, so his revision works on a complete thing instead of a first chapter.

## Style

No em dashes. Progress notes during a run are one line. The closing report is short: what was delivered, the word and chapter count, and the five items in the decisions log he should look at first.