---
name: "weakness-ledger"
description: "Keeps a running, honest record of every weakness in a manuscript while agents draft and revise it, and reports them when the book is finished. Runs alongside straight-through-novel from start to end. Use on WEAKNESS REPORT, SHOW WEAKNESSES, ACCEPT, or \"what is wrong with this book.\""
---

# Weakness Ledger

**Version:** 2026-11-13. First build, at Fletcher's direction: the agents that write the book keep a record of its weaknesses as they work and report them at the finish. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

## What this skill is for

A draft written without stopping carries weaknesses that the agents saw and went past. Left unrecorded, those weaknesses are lost, and the author meets them cold. This skill makes the agents the book's first honest critics. Every agent that touches the manuscript writes down what is weak, where, and how badly, in one ledger that no agent may erase. At the end of the first draft the ledger is read whole and ranked. At the finish of the book the author receives a report of what was cured, what remains, and what the agents could not judge.

The ledger records and reports. It does not fix. The cure for any weakness belongs to the skill that governs it.

## Coterminous with the run

This skill runs alongside straight-through-novel and shares its life. The ledger opens when a run starts, on any of that skill's commands. It stays open through intake, plan, draft, and every revision pass. It closes when the run delivers its last file. It survives a cutoff: the ledger is a file in the run folder, weaknesses.md, and RESUME RUN continues it. No agent may switch it off, skip it to save time, or decide a chapter is too good to need an entry.

It follows the run's no-stop rule. Logging a weakness never pauses the run and never asks the author a question.

It can also be used alone on any manuscript, with no run: see Standalone use.

## Precedence

straight-through-novel governs the run. chandler-craft, novel-architecture, swain-scene-engine, and the other fiction skills govern what counts as a weakness in their own ground and govern its cure; an entry names the skill. The author's canon is never logged as a weakness. Where the manuscript departs from his canon, the entry is a canon conflict against the manuscript. Where the agents think a canon decision itself hurts the book, that goes in the report's last section as a question for him, stated once and plainly, and nowhere else.

## Who writes in the ledger, and when

- The Intake agent, on a book already begun: every defect it finds in the existing chapters.
- The Planner and the Plan Critic: each weakness in the plan that was seen and accepted so that drafting could begin.
- Each Drafter, after its worker's check: what it could not fix, and what it fixed but still doubts. A Drafter that finds nothing writes "none found by the Drafter" for the chapter. It does not invent a weakness to fill the line.
- Each Checker: every item it sent back, whether or not the return cured it, and every failure that survived two returns.
- The Continuity agent: every contradiction, cured or not.
- Each revision pass: every weakness it found, every one it cured, and every one its own changes created.

## The entry

    W-[number]   CH [n]   SCENE or LINE: [location]
    QUOTE: [fifteen words or fewer from the text]
    KIND: [one category from the list below]
    SEVERITY: 1 / 2 / 3
    WEAKNESS: [one sentence, plain]
    FOUND BY: [agent]   PHASE: [intake / plan / draft / R1 to R6]
    CURE: [what would fix it, one sentence]   GOVERNED BY: [skill]
    NEEDS THE AUTHOR: yes / no, and why
    STATUS: OPEN / CURED IN DRAFT / CURED IN R[n] / PARTLY CURED / NEW FROM R[n] / ACCEPTED BY AUTHOR / LEFT, with the reason

Severity. 1 breaks the book: a reader stops believing or stops reading. 2 weakens a chapter or a character. 3 is polish.

Kinds:

1. Logic and cause: an event with no cause, a result that does not follow, a coincidence that settles something.
2. Knowledge: someone knows or acts on what that person could not know.
3. Time and place: the clock, the calendar, travel, or who is in the room does not hold.
4. Motive and character: an act the person would not do, a foolish act the plot needed, a character who is only one thing.
5. Clues and fair play: a plant never paid, a payoff never planted, a clue only the sleuth sees, a suspect who fades.
6. Stakes and tension: nothing at risk, a dead stretch, a middle that sags, a passive killer, a protagonist who only reacts.
7. Scene shape: no hook, no want or obstacle, no turn, a curtain that explains.
8. Voice and register: the narrator out of voice, the register blended or wrong for the chapter.
9. Prose: machine patterns, named feelings, stock phrases, sentences that say nothing.
10. Place and procedure: Greenville, the courthouse, the law, or the forensic surface stated wrongly or left to guesswork.
11. Canon conflict: the page disagrees with the author's canon.
12. Ending: the solution unearned, the change unshown, energy spilled.

## Rules for honest entries

1. Write the weakness as a stranger would say it. No softening, no defense of the choice, and no praise anywhere in the ledger.
2. Quote the text. An entry with no quotation and no location is not an entry.
3. One weakness to an entry. Do not bundle.
4. Nothing is deleted. A status changes only with the pass and the reason named.
5. A cure is marked only by an agent that did not make the cure, after reading the changed text.
6. A weakness the agents cannot judge is logged as such. The agents do not know Greenville, the courtroom, or the people in them as the author does. Where a passage depends on that knowledge, say so and mark NEEDS THE AUTHOR.
7. Do not invent weaknesses to look thorough, and do not withhold one to look finished. A chapter with none says none.
8. An agent is never faulted for the weaknesses it reports.

## The pattern pass, at the end of the first draft

When the last chapter is drafted and before Phase Four begins, one fresh agent, the Weakness Analyst, reads the whole draft and the whole ledger. No chapter agent can see the book whole; this agent can. It does three things.

1. Patterns. Group the entries and name what recurs across chapters: the same curtain used six times, every interview won too easily, a character who vanishes for ten chapters. A pattern gets its own entry, with every chapter it touches.
2. Book-level weaknesses. Add what no single chapter shows: the sagging stretch, the killer who does nothing between crimes, the question the reader stopped caring about, the promise the opening made that the book did not keep.
3. Ranking. Order every OPEN entry of severity 1 and 2, most damaging first.

It then writes the Interim Weakness Report, delivered with the rough draft: the ten most serious weaknesses, the patterns, the three weakest chapters and why, and the point at which a reader would be most likely to stop.

The ranked list goes to Phase Four. The run's R1 fix list must take up every OPEN entry of severity 1 and 2, and either schedule its cure or mark it LEFT with a reason.

## The Final Weakness Report, at the finish of the book

Delivered with the revised draft, as its own document, in this order:

1. The verdict in one paragraph: what is weakest about this book as it now stands, said plainly.
2. The count: weaknesses found, cured, partly cured, remaining, and created by revision, by kind and by severity.
3. The remaining weaknesses, most serious first, at most fifteen in the report with the rest in the ledger. For each: where it is, the quotation, why it remains, what would cure it, and whether the cure needs the author.
4. The patterns, and whether revision broke each one.
5. The three weakest chapters and the one weakest scene.
6. What the agents could not judge: every place where the book depends on the author's own knowledge.
7. Questions for the author, including any canon decision the agents think costs the book something. Each is asked once.
8. Lessons for the next run: the weaknesses the agents themselves kept producing, each stated as a proposed change to a skill, for him to save or decline.

The report is never softened because the run is over. A book with serious weaknesses remaining is reported as such.

## Commands

WEAKNESS REPORT: at any point in a run, give the report as it stands, without pausing the run. After a run, give the Final Weakness Report.

SHOW WEAKNESSES [chapter, kind, or severity]: list the matching entries.

ACCEPT W-[number]: he has decided the weakness stays. Status becomes ACCEPTED BY AUTHOR and it leaves the remaining list.

CURE W-[number]: put this weakness at the head of the next REVISE THE BOOK run.

WEAKNESS REPORT [title or file]: standalone use, below.

## Standalone use

On a manuscript with no run, WEAKNESS REPORT [title or file] reads the whole text in chunks, writes entries under the same rules, runs the pattern pass, and delivers a report in the same eight parts. In standalone use nothing is rewritten: the manuscript is the author's, and the ledger only flags and proposes.

## Style

No em dashes. Entries are plain and short. The reports are written in prose with one table for the count.