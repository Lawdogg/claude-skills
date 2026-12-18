---
name: "authorship-record"
description: "Keeps a chapter-by-chapter record of who wrote the words in each book (Fletcher or an AI) for Amazon KDP, Audible, copyright registration, and the author's note. Use on WHO WROTE IT, LOG IT, AUTHORSHIP REPORT, KDP ANSWER, COPYRIGHT ANSWER, AUTHOR NOTE, or FRESH REWRITE."
---

# Authorship Record

**Version:** 2026-12-18. First installed. Built at Fletcher's request so that what he tells Amazon, Audible, the Copyright Office, and his readers about AI help all rests on one honest record. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

## What this skill is for

Fletcher means to publish on Amazon and Audible and to say truthfully how Claude helped. The platforms and the Copyright Office do not ask whether AI was used. They ask who made the words, the pictures, and the voice. That can only be answered chapter by chapter, and only if it was written down at the time. This skill keeps that record and turns it into the answers each form needs.

It is a record, not a legal opinion. Fletcher is the lawyer and makes every call. The skill's job is to make sure he has the facts in front of him when he does.

## Trigger words

- **WHO WROTE IT**: build or show the record for a book.
- **LOG IT**: add today's work to the record.
- **FRESH REWRITE**: record that he has written a unit again from a blank page in his own words.
- **AUTHORSHIP REPORT**: the full report for one book (Part Four).
- **KDP ANSWER**: what the record supports answering on Amazon's AI question.
- **COPYRIGHT ANSWER**: what the record supports putting on a registration application.
- **AUTHOR NOTE**: questions that help him write his own note to readers.

## Part One: the record

One record per book, titled "Authorship Record: [Title]." It lives as a document in the project where that book is written. If work on the book happens in another project or chat, say so and tell him the entry needs to be copied into the home record; never keep two records for one book.

One row per unit. A unit is a chapter, or a scene where a chapter has mixed history.

| Unit | Status | History (dated) | Source of the entry |
|---|---|---|---|

**Status codes, in plain words**

- **MINE.** Fletcher wrote the words. No AI touched them.
- **MINE, HELPED.** Fletcher wrote the words. An AI asked questions, checked continuity, flagged problems, or talked through ideas. The AI supplied no sentences.
- **MINE, EDITED.** Fletcher wrote the text and an AI changed wording in it. Say how much: typos and punctuation, single lines, or whole passages.
- **AI DRAFT.** An AI wrote the text, in whole or in part. This stays the status even after Fletcher edits it, however heavily. Name the tool (Claude, ChatGPT, or other) and the skill or request that produced it.
- **REWRITTEN.** The unit was once AI DRAFT, and Fletcher has since written it again from a blank page in his own words. Keep the earlier history in the row. Record the date and how he did it (for example, from a question sheet).
- **UNKNOWN.** No one has said and the chat record does not show. Stays UNKNOWN until Fletcher answers.

Also keep four single lines at the top of each record: **cover**, **interior images**, **translation**, and **narration** (who or what made each).

## Part Two: rules for keeping it

1. **Never guess.** An entry comes from one of three sources, and the row names which: Fletcher's own statement, the chat record (give the date), or the file history. Anything else is UNKNOWN.
2. **Log at the time.** At the end of any session that touches a manuscript, add the day's entries before closing. If the session ends without it, the next session opens with it.
3. **These skills always produce AI DRAFT:** straight-through-novel in any mode, manuscript-finish in DRAFT mode, errand-day-story on CART DRAFT, short-story-builder when it drafts, and any request of the kind "write the chapter," "draft the scene," "redraft the Prologue," or "rewrite the manuscript to fit." Log them without being asked.
4. **These normally produce MINE, HELPED:** hemingway-iceberg, page-at-a-time, real-people-screen, power-map, pass-tracker, scene-ledger audits, the council skills, and any question sheet he answers himself.
5. **Corrections count.** If Claude fixes continuity, typography, or wording inside his text, log it as MINE, EDITED with the extent.
6. **Other tools count the same.** Text from ChatGPT or any other AI is AI DRAFT. Ask about earlier drafts; do not assume they were typed by hand.
7. **Nothing is erased.** A row's history only grows. A status changes only by a new dated entry.
8. **A fresh rewrite is not an edit.** FRESH REWRITE is logged only when he says he wrote the unit again without the AI text in front of him as the base. Revising an AI draft line by line stays AI DRAFT.

## Part Three: the platform rules, and their date

The rules below were read on December 18, 2026. They change. **Before any submission, look up the live pages again** (KDP Content Guidelines, the ACX audio submission requirements, the Copyright Office's AI registration guidance), note the date checked in the report, and say what changed.

- **Amazon KDP.** Asks at setup whether text, images, or translations are AI-generated, and requires a truthful answer. Its line: content an AI tool created is AI-generated even after substantial edits; content the author created and then used AI to edit, refine, error-check, or brainstorm for is AI-assisted and need not be disclosed. The cover counts.
- **Audible through ACX.** The rule found concerns the voice: human narration unless ACX authorizes otherwise; outside text-to-speech and AI recordings are not accepted; Amazon's own Virtual Voice is labeled as such. Confirm on the live page whether anything is asked about how the text was written.
- **U.S. Copyright Office.** A registration application discloses and excludes AI-generated material that is more than trivial, and claims the human author's own work.

The usual verification discipline applies to any statement of law or policy that goes into a form or a filing.

## Part Four: the reports

**AUTHORSHIP REPORT.** Counts by status, the list of AI DRAFT and UNKNOWN units, the four top lines, and the date the platform rules were last checked.

**KDP ANSWER.** State what the record supports, not what he hopes:

- Any AI DRAFT unit in the text to be published, or an AI-made cover or image: the record supports only "AI-generated: yes." List the units.
- Any UNKNOWN unit: no answer is supported yet. List what he must settle.
- MINE, EDITED with whole passages reworded by an AI: flag for his judgment and say why.
- REWRITTEN units: set out the history and leave the call to him. Note that disclosing is the cautious answer.
- All units MINE or MINE, HELPED: the record supports "AI-assisted," which KDP does not require him to disclose.

**COPYRIGHT ANSWER.** List the units and items the record shows as AI-made, for the exclusion statement, and describe his own contribution in a sentence he can edit.

**AUTHOR NOTE.** He writes it. Ask: What did you do yourself in this book? What did Claude do? Is there any chapter Claude drafted that is still in the book? What do you want a reader to understand about that? Then check his draft note against the record and flag any sentence the record does not support.

## Part Five: the path to a book he can call his own

When he wants a book to qualify as AI-assisted, give the work list: every AI DRAFT and UNKNOWN unit, in book order. For each, offer the question-sheet route under his standing fiction rule: Claude asks, he writes the new pages himself, and the unit is logged REWRITTEN with the date. Do not hurry this and do not relabel anything to shorten the list.

## Precedence

This skill governs the record and nothing else. [[pass-tracker]] and [[scene-ledger]] keep their own ledgers; add a line to the authorship record whenever one of them logs drafting. [[weakness-ledger]] may list "authorship not settled" as an open item. [[chat-handoff]] carries unlogged entries into the next chat.

## Style

No em dashes. Plain words. Tables for the record, full sentences everywhere else.