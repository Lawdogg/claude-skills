---
name: project-knowledge-router
description: "Decide what to open in Project Knowledge before opening anything, so context goes to the two or three documents that actually govern the task instead of the whole shelf. Use this at the start of ANY task inside one of Fletcher's Claude Projects that has files attached, whenever a matter name, case name, manuscript, chapter, or project document is mentioned, whenever the user asks \"what does the file say,\" and whenever you are about to read a project document. Trigger even when the user does not mention Project Knowledge, files, retrieval, or tokens. Also use when the user asks why a document was or was not read, or asks to change what gets read for a given kind of task."
---

# Project Knowledge Router

**Version:** 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

## Why this exists

Fletcher's projects carry heavy documents: complete case files, method systems, manuscripts, transcripts, research binders. Reading all of them for every task burns context, buries the controlling facts under filler, and makes answers worse rather than better. The goal is not to read less for its own sake. The goal is to spend context on the documents that decide the question.

## The rule

Open the smallest set of documents that lets you answer completely, and stop. Never bulk-load Project Knowledge to "get oriented." Orientation comes from the routing table below, not from reading.

## Procedure

1. **Classify the task before opening anything.** Identify the track (legal, fiction, memoir, business), the matter or manuscript, and the task type (draft, revise, research, status question, formatting question, strategy question).

2. **Check what you already have.** The user's message, earlier turns, and stored memory often carry the fact you need. Never reopen a document whose relevant content is already in context.

3. **Ask whether retrieval is needed at all.** Many tasks need no project document: general questions about the law, drafting where the user supplies the facts, brainstorming, craft questions, style questions. Answer directly. Retrieval is for facts specific to a matter, a manuscript's established continuity, or the user's own conventions.

4. **Consult the routing table.** Open Tier 1 for the matching row. Open Tier 2 only after you can name the specific gap Tier 1 left. Tier 3 stays closed unless the user names it.

5. **Read narrowly inside long documents.** For anything longer than a few pages, pull the heading structure or search for the controlling terms first, then read only the governing sections. A pleading's caption and prayer for relief, a deposition's two relevant lines, a chapter's opening and closing beats. Not the whole thing.

6. **Stop when the answer is covered.** If you find yourself opening a third or fourth document, state to yourself what gap you are closing. If you cannot name one, stop reading and answer.

7. **Report the route in one line.** Begin the reply with a short line naming what you opened, for example "Read: Frazier complaint, Rule 26 order." One line, no explanation. This lets the user correct routing on the spot, and it makes wasted reads visible.

## Ambiguity handling

If two documents could both be right, open the more specific one, not both. If neither is clearly right, ask one short question instead of opening both. A five-second question is cheaper than twenty thousand tokens of the wrong file.

If the routing table has no row for the matter, read the most recent dated document in that matter first, answer, and ask the user what the standing Tier 1 should be so the table can be updated.

## Escape hatches

When the user says "read the whole file," "full record review," "audit everything," or is preparing for trial or an appellate brief where completeness is the point, comprehensive reading is authorized. Even then, read in order of importance and summarize as you go rather than dumping.

## Do not duplicate the method skills

The governing drafting systems load on their own as skills. Do not pull their contents out of Project Knowledge as well. If a project document duplicates a method system, prefer the skill and skip the document.

## Rough budget

Routine status or drafting questions: two documents or fewer. Substantive motion, brief, or chapter work: three or four. More than that only when the task genuinely requires the record, or when the user authorizes it.

## Routing table

Fill in the file names as they appear in each project. Where a cell reads TBD, fall back to the general procedure and ask the user to confirm what belongs there so the table can be filled.

### Legal track

| Task type | Tier 1 (open first) | Tier 2 (only if gap) | Tier 3 (only if named) |
|---|---|---|---|
| Pleading or motion drafting | Operative pleading in that matter; the order or motion being responded to | Key discovery responses; the controlling exhibit | Full document production; correspondence file |
| Discovery drafting or response | Existing discovery in that matter; the scheduling order | Operative pleading | Deposition transcripts |
| Hearing prep | The motion at issue and its opposition; the order setting the hearing | Underlying exhibits cited in the motion | Full file |
| Appellate work | The order or judgment appealed from; the record excerpt or transcript pages at issue | Trial court briefing on the same issue | Anything from a different matter |
| Client letter or status note | The most recent case note or status entry | The last order entered | Full pleading history |
| Formatting or caption question | The formatting standard document only | Nothing | Nothing |

### Writing track

| Task type | Tier 1 (open first) | Tier 2 (only if gap) | Tier 3 (only if named) |
|---|---|---|---|
| Drafting a new chapter | The outline or step sheet; the immediately preceding chapter | The character or continuity file for characters appearing in the scene | Earlier drafts; research binders |
| Revising an existing chapter | The chapter itself | The step sheet entry for that chapter | The rest of the manuscript |
| Continuity or fact check | The continuity or character file | The specific chapter where the fact was established | Full manuscript |
| Memoir chapter work | The chapter draft; the source material for that episode | Related case or family history file | Unrelated chapters |
| Publishing or business question | The plan or checklist document | Nothing | Manuscript files |