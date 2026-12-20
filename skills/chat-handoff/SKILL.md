---
name: "chat-handoff"
description: "Context transfer policy for Fletcher's chats. Moves live work from one conversation to the next without losing the thread: rollover of a long chat, transfer between projects or between a chat and a task session, a mid-session checkpoint, or a cold resume. Writes durable facts to memory, lists the files that must travel, preserves exact language, and produces a paste-ready handoff brief. Use when he says handoff, roll over, transfer, checkpoint, wrap this chat, new chat, fresh chat, \"we're getting long,\" \"summarize so I can continue,\" \"pick up where we left off,\" or pastes a prior handoff brief. Trigger broadly, including \"summarize where we are\" in a long working session."
---

# Chat Handoff and Context Transfer

**Version:** 2026-12-19. Added a GOAL line to the brief template and added links to the verbatim block. Prior: 2026-10-09. Widened from a rollover skill into a full context transfer policy: added the four-channel rule, the kinds of transfer, the file manifest, the verbatim block, the memory-refusal fallback, the pre-delivery test, the checkpoint mode, and the stale-brief and missing-file checks on resume. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

Long working sessions degrade. Context fills, early detail gets crowded out, and the conversation starts drifting from decisions already made. The fix is to move the work deliberately instead of waiting for the session to fail. This skill governs every such move: closing one conversation cleanly, and opening the next one already oriented.

## The policy: four channels

A new conversation starts with nothing from the old one except what travels through four channels. Each piece of context goes by the most durable channel that will carry it, and the brief carries only what the other three cannot.

**Memory** carries durable facts about a matter or a book: posture, deadlines, decisions, continuity, structural choices. It follows Fletcher into every chat.

**Project Knowledge and project instructions** carry the record and the standing rules. They load only in a chat started inside that project, so the brief always names the project the next chat belongs in.

**Files** carry the work product itself: the draft, the exhibit, the chapter. A draft does not travel by description. Either the file travels or the draft is lost.

**The brief** carries the live shape of the work: where things stand right now, what was just decided, what comes next. It is the thinnest channel and the only one written fresh each time.

The common failure is loading the brief with material that belonged in one of the other three. The second most common is assuming a draft will be there when the new chat opens. It will not be unless a file carried it.

## Kinds of transfer

**Rollover.** Same matter, same project, new chat because this one has run long. The standard case.

**Cross-project.** Work leaves one project for another, for example a draft going from a case project to Adversarial Review. The destination project does not have the source project's knowledge files, so the file manifest and the facts the reviewer needs matter more, and the brief says what the destination chat is being asked to do with the material.

**Cross-surface.** Work moves between an ordinary chat and a task session, or between devices. Anything that exists only inside the working session, such as a draft not yet delivered as a file, gets delivered before the brief is written.

**Checkpoint.** No move at all. Fletcher wants the state saved mid-session in case the chat fails or he has to stop. See Mode C.

**Cold resume.** A new chat refers to prior work and no brief was made. See Mode B.

## The counting question

There is no counter available. Nothing in this system can tally exchanges, watch a threshold, or open a new chat on its own. Treat any count as an estimate, not a trigger.

What to do instead: keep a rough sense of how long the working session has run, and once it is clearly deep into a substantial piece of work, roughly twenty-five exchanges or more, offer the handoff once in a single short sentence at a natural break. Do not offer mid-task, do not nag, and do not raise it again in the same session if declined. The reliable trigger is Fletcher asking, so the offer is a courtesy, not the mechanism.

## Mode A: producing the handoff

When Fletcher asks for a handoff, work in this order. The order matters because memory and files are the durable channels and the brief is only the carrier.

**First, write to memory.** Case posture, deadlines, decisions about a matter, plot and continuity facts, structural choices about a book. Before writing, find the file that already covers the subject, checking aliases, and write there. Do not create a second file for a matter or a book that already has one. Write only what Fletcher said or confirmed, not conclusions drawn for him. If memory declines a write, do not reword it to get it through. Carry that content in the brief under NOT IN MEMORY and tell him in one line that it did not save.

**Second, identify the track and the kind of transfer.** Legal or writing; rollover, cross-project, or cross-surface. The brief branches on both.

**Third, build the file manifest.** List every document the next chat needs in order to do the next action: the current draft, the order being answered, the chapter under revision. For each, say where it lives (Project Knowledge, an attachment in this chat, a file delivered in this session, Drive, an artifact) and whether Fletcher must attach it again. If the current draft exists only in this conversation, deliver it as a file now. Name the version or pass so the wrong draft is not picked up.

**Fourth, pull the verbatim block.** Some things are damaged by paraphrase: language Fletcher approved, a sentence or heading he locked, quoted record testimony with its cite, case numbers, dates, dollar figures, names and their spellings, and links (URLs, artifact links, docket or Drive links) exactly as given. Copy these exactly. Keep the block short and limit it to what the next action depends on.

**Fifth, draft the brief.** Cap the prose sections around four hundred words; the file list and the verbatim block do not count against the cap. A brief that runs long defeats its own purpose, because the new chat spends its opening context reading a wall of text. Mark anything inferred rather than stated by Fletcher as an inference.

**Sixth, test it.** Read the brief as a stranger who has only the brief, the named memory files, and the listed documents. Could that reader do the NEXT ACTION without asking Fletcher anything he already answered in this chat? If not, the missing piece goes in. Then cut any line that fails the opposite test: the next chat would decide no worse without it.

### Brief template

Use this structure exactly. Keep each prose section to a few sentences.

```
HANDOFF BRIEF
Date: [date]
Track: [legal or writing]
Matter or project: [name]
Goal: [one sentence on what the whole effort is trying to accomplish, in Fletcher's terms]
Start the new chat in: [project name, or "no project"]
Read first: [memory file paths, comma separated]
Skills in play: [skill names the work has been running under]

WHERE THINGS STAND
[Two or three sentences on the current state of the work. What exists, what stage it is at.]

DECIDED
[Choices already made that should not be reopened. Be specific. This is the section that saves the most time.]

STILL OPEN
[Genuine open questions, with the competing options named.]

NEXT ACTION
[The single concrete thing to do first in the new chat.]

DO NOT REDO
[Approaches already tried and rejected, and why. Research already run. Drafts already discarded.]

FILES
[Each document the next action needs: name, version or pass, where it lives, and "attach" if Fletcher must attach it to the new chat.]

VERBATIM
[Exact language, cites, numbers, dates, names, and links that must not be paraphrased or retyped. Omit the section if there is nothing.]

NOT IN MEMORY
[Only if a memory write was declined or skipped: the durable facts the brief is carrying instead. Omit otherwise.]
```

### Legal track additions

Add a short procedural block covering court, judge, case number, posture, and every live deadline with its date, its governing rule, and its triggering event. Say whether each deadline was computed in this chat only or confirmed against the order or the docket. List the authorities already pulled and verified, with their verification status, so the new chat does not re-verify them, and flag anything still unverified so it is not treated as settled. If a draft document exists, say which draft and which pass it is on under the Jackson Method.

### Writing track additions

Add a short continuity block covering the book, the chapter or scene, point of view, and the timeline position. Note voice and craft decisions already locked, including any CDP work done on a character, so the new chat does not re-describe someone already introduced. Flag continuity facts established in this session that are not yet in the project memory file.

### Cross-project additions

Say what the destination chat is being asked to do and what it should not do, for example "adversarial review of Section II only; do not redraft." Because the destination project lacks the source project's knowledge files, every document the task needs goes on the FILES list marked attach.

### Closing the handoff

Hand him the brief and say in one line that it goes in as the first message of the new chat, naming the project to start it in and any files to attach with it. Nothing else. Do not append advice about how to use it, and do not summarize the summary.

The brief is written for Fletcher's own next chat. If the summary is going to another person, such as co-counsel or staff, that is a different document with different contents and it is drafted as one.

## Mode B: resuming in the new chat

When a brief arrives as the opening message, or when Fletcher says he is picking up from a prior session:

Read the memory files named in the Read first line before responding, and load the skills named in Skills in play. Those carry the real detail, and the brief is deliberately thin.

Check the FILES list against what is actually present in this chat and this project. If a document the next action depends on is missing, ask for it in one sentence before starting. Never rebuild a draft from the brief's description of it, and never treat a remembered version of a document as the document.

Check the date. If the brief is more than a few days old, look for newer conversations or memory entries on the same matter before acting, because the work may have moved since it was written.

Then acknowledge in one or two sentences and move straight to the next action. Do not restate the brief back to him, do not re-summarize where things stand, and do not reopen anything in the DECIDED or DO NOT REDO sections. He wrote those sections precisely so the new chat would skip them. Reopening a settled choice is the specific failure this skill exists to prevent.

Carry statuses across exactly as given. An authority marked verified is not re-verified. An authority marked unverified stays unverified until it is checked, and it does not go into a draft as settled. A deadline marked confirmed is relied on. A deadline marked computed only is rechecked against the order or the rule before it is calendared or relied on.

The brief governs the live state of the work and memory governs durable facts. If the two genuinely conflict, say so in one sentence and ask which governs. Do not silently pick.

If he starts a new chat without a brief and refers to prior work, search past conversations and read the relevant memory file rather than asking him to re-explain. State in one line what was found and what the next action appears to be, then proceed.

## Mode C: checkpoint

When Fletcher asks to save the state without leaving the chat, run the first four steps of Mode A: memory writes, the file manifest with any undelivered draft delivered as a file, and the verbatim block. Then give him the brief in the same template with the line "Checkpoint, not a handoff" under the date. Continue working in the same chat. A later checkpoint or handoff replaces the earlier one; it does not stack on top of it.

## What keeps this useful

The temptation is to make the brief comprehensive. Resist it. A brief that reproduces the whole conversation is just the old chat with extra steps, and it burns the context window it was supposed to conserve. The test for every prose line is whether the next chat would make a worse decision without it. If not, cut it. The opposite temptation is to trust that the next chat will somehow have the draft, the exact wording, or the date. It will have only what a channel carried. The file list and the verbatim block exist so that the precise things survive while the prose stays thin.