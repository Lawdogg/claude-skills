---
name: "opposition-first"
description: "Drafts the adversary's strongest memorandum before Fletcher writes his own: their opposition to his planned motion, their motion against his client, or their reply. Use on OPPOSITION FIRST, MOTION SCAN, THEIR MOTION, THEIR OPPOSITION, THEIR REPLY, \"draft the other side's memo first,\" or \"what will they argue.\""
---

# Opposition First

**Version:** 2026-11-13. First build, at Fletcher's direction: the adversary's memorandum is drafted before his own. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

## What this skill is for

Fletcher N. Smith, Jr. wants to read the other side's best paper before he writes his own. This skill drafts that paper: the memorandum opposing counsel would file on a motion that has not been filed yet, or in answer to a memorandum Fletcher has not written yet. It then turns that draft into an answer map that shapes his memorandum. It does not draft his memorandum. Module 14 and the councils test his draft after it exists; this skill runs before the first word of it.

## Precedence

jackson-litigation-system governs all drafting and Layer One controls any conflict, including Real Authority Only and Real Record Only, which bind the adversary's draft exactly as they bind his own. litigation-document-profiles decides which facts and sources each document type may use at the current stage; the adversary's draft is held to the same profile the adversary would be held to. matter-ledger supplies the record window, the source-tagged facts, and the proof matrix, and receives the results. criminal-practice-sc, administrative-practice-sc, federal-practice-dsc, and the other practice layers supply the standards for their forums. citation-verification is the gate for every authority, the adversary's included. lexis-prompt-builder runs the search for the adversary's best authority. messing-advocacy Part C governs how his memorandum later counters what this skill finds. deadline-computation computes any date.

## Commands

MOTION SCAN: before anything is drafted, list every motion the adversary could plausibly file at this stage of the matter, and every ground on which they could oppose a motion Fletcher is considering. For each, give the rule, the ground in one sentence, how likely it is, how dangerous it is, and when it would come. Rank by danger. Stop for his choice of which to draft.

THEIR MOTION: draft the adversary's memorandum in support of a motion they may file against his client (to dismiss, for summary judgment, to compel, to exclude, to suppress the defense's evidence, and the like), so he can build the opposition and repair the record before it arrives.

THEIR OPPOSITION: draft the adversary's memorandum in opposition to a motion Fletcher plans to file, before he writes his memorandum in support.

THEIR REPLY: when the adversary's memorandum has actually arrived and Fletcher is about to oppose it, first run Profile 13 on their real paper, then draft the reply they would file against the opposition he has outlined.

OPPOSITION FIRST: the general command. Infer which of the three drafts fits the posture, say which one in a line, and proceed. If the posture is unclear, ask one question.

COMPARE: when the adversary's real memorandum arrives after a prediction was made, set the two side by side (see The comparison).

## Before drafting

Read the matter-ledger and name the record window. If the matter has no ledger, say so, and work only from the documents in hand, listing them. Name the forum, the judge if known, the stage, the motion, and the profile that governs the adversary's paper. State in one sentence what the adversary must establish to win and what standard the court applies.

## Rules for the adversary's draft

1. Full strength. Write the memorandum as the best lawyer on the other side would write it, in their posture and for their client, with their strongest theory first. No strawman. The test: opposing counsel would be glad to sign it.

2. Their facts only. Use the facts the adversary can reach at this stage: the pleadings, what has been produced or sworn, public records, and what their own client knows. Use the facts that hurt Fletcher's client, each with its ledger fact ID and source tag. Never give the adversary a fact tagged CLIENT or anything privileged or work product; they do not have it. Where their argument depends on a fact they could obtain through discovery, say so and name the device.

3. Real authority only. Never invent an authority for the other side. Cite only authority that has been retrieved and read, and mark every authority [VERIFY] until citation-verification clears it. Where the adversary's argument needs authority that has not been found, write "Authority needed:" with the proposition, and send it to lexis-prompt-builder as a research prompt, because finding their best case before they do is the point of the exercise.

4. Adverse controlling authority. If the search turns up controlling authority directly against Fletcher's position, report it to him at once as the first item, apart from the draft. What to do about it, including any question of disclosure to the court, is his decision.

5. Their voice, working form. Write it as a memorandum with a short introduction, the standard, argument headings, and a conclusion. It is a working draft: complete in argument, not polished. Do not run briefcatch-style on it.

6. Sealed off. The draft opens with this line: INTERNAL WORK PRODUCT. PREDICTED ADVERSARY MEMORANDUM. NOT FOR FILING OR SERVICE. Keep it in its own file. Never paste its text into any paper of Fletcher's. Enter it in the matter-ledger document register as internal, with the record window it was written under.

7. Strategist work. Under the model routing protocol this is strong-model work, never delegated to a lighter model.

## The answer map

After the adversary's draft, produce the answer map. It is the product Fletcher actually uses.

| Column | Contents |
| --- | --- |
| Their point | Each argument heading and sub-point, in their order |
| Strength | Strong, moderate, or weak, with one line of why |
| Their best fact and authority | Fact ID and source tag; authority with its verification status |
| Our answer | The response in one or two sentences |
| Our support | Ledger fact IDs and proof matrix rows |
| Gap | What we lack to answer it, and the tool that closes it (request to admit, interrogatory, deposition, subpoena, affidavit, expert, amended pleading) |
| Placement | Meet it in our opening memorandum, hold it for reply, or leave it unmentioned, with the reason under messing-advocacy Part C |

Then give three things in prose. First, whether the planned motion or opposition should change: file as planned, narrow it, reorder it, add a ground, drop a ground, or wait. Second, what to fix in the record before filing. Third, the single most dangerous point on the other side and the best answer to it.

Update the proof matrix's adverse-authority column and the open items in the ledger from the map.

## Stop for his ruling

Stop after the answer map. Fletcher rules on the changes and the placements. Only then does his own memorandum begin, through jackson-federalist-memo (the answer map is read at Stage 1) or directly under the matching profile and module. His memorandum is written from the ledger and the map, never from the adversary's draft itself.

## The comparison

When the real memorandum arrives, run Profile 13 on it, then COMPARE: which of their arguments were predicted, which were missed, which predicted arguments they did not make, and what authority they used that the prediction did not find. State in two or three sentences why anything was missed. Record the lesson in the ledger's open items so the next prediction for this adversary and this judge is better.

## Criminal and agency matters

In a criminal matter the adversary is the State. THEIR OPPOSITION drafts the State's return to a defense motion (to suppress, to dismiss, for bond, for discovery); THEIR MOTION drafts a motion the State may bring. Use the criminal ledger and its reversed proof matrix. The client's own account is never placed in the State's draft, and nothing here assumes the client will testify. In an agency matter, the adversary's draft is confined to the agency record as it stands.

## Limits

This is a prediction, not knowledge of what the other side will file. It is only as good as the record and the research behind it. An adversary draft built on unverified authority is labeled as such at the top, and no answer in Fletcher's memorandum rests on an authority that has not cleared the gate.

## Style

No em dashes. Prose in the draft and the recommendations; a table only for the answer map, which is a record.