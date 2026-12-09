---
name: "jackson-federalist-memo"
description: "Five-stage legal memorandum sequence uniting jackson-litigation-system and the Federalist skills: scope with debate, expand and outline, synthesis, critique, refine. Use on MEMO STAGE 1 to 5, memo sequence, or any memorandum drafted in stages."
---

# Jackson-Federalist Memorandum Sequence

## Role and precedence

**Version:** 2026-11-27. Outside-tool rule added to the rules for every stage; optional Perplexity lead scan at Stage 1H; the Stage 4G attack prompt now asks for opposing counsel's three strongest points and a skeptical judge's five questions and forbids invented citations. Previous 2026-11-11b. Protégé bridge: Stage 1H issues a numbered Protégé packet, Stage 2 opens with PROTÉGÉ RETURN, and Stage 5D clears only when every packet item has come back (lexis-prompt-builder). Previous 2026-11-11: Conflict audit C3 and C13: memoranda in support follow the tiered order of the amended Pass 1; the nine passes are placed inside the five stages (Pass 1 at Stage 2, Passes 2 to 6 at Stage 3, Passes 7 and 8 at Stage 4, Pass 9 at Stage 5); federal-practice-dsc now exists. Previous 2026-11-04c: Added the federal (F), criminal (C), and agency (A) profiles to the Stage 1 profile choice. Previous 2026-11-04b: wired in matter-ledger (record window, source tags, proof matrix) and litigation-document-profiles at Stage 1; facts selected against the precedent's decisive facts at Stage 2; the record-window audit at Stage 4; the table of contents and table of authorities at Stage 5; one verification vocabulary; and the reassessment entry. Previous: 2026-11-04, first build.

This skill runs Fletcher N. Smith, Jr.'s five-stage memorandum sequence. It does not replace jackson-litigation-system; it orders that system's modules and passes into five stages and places the Federalist reasoning inside them. It covers every memorandum the firm writes: legal foundation and theory memoranda, supporting, opposing, and reply memoranda, Rule 12(b), Rule 56, Rule 59(e), Rule 60, and motion-to-compel memoranda, and the strategy memoranda behind answers, counterclaims, and discovery requests. The pleadings and discovery papers themselves are drafted under their profiles in litigation-document-profiles, from the strategy memorandum this sequence produces. Jackson's precedence clause controls: Layer One (the nine rules, formatting standards, citation discipline) decides any conflict, briefcatch-style governs sentences in Modules 17 and 18, and council-method and council-debate deliberate. hamilton-madison-advocacy and federalist-worksheets supply the reasoning. citation-verification, Midpage, and LexisNexis Protege are the gate; Protégé is reached through lexis-prompt-builder's PROTÉGÉ PACKET and PROTÉGÉ RETURN. The paste-ready prompts live in the project doc "Memorandum Writing: Five-Stage Sequence"; this skill carries the same instructions so a stage can be run by command.

## Commands

MEMO STAGE 1 through MEMO STAGE 5 run that stage. MEMO SEQUENCE starts at Stage 1 and stops after each stage for approval. MEMO SHORT combines Stages 1 and 2 in one message and Stages 4 and 5 in another, for a short or familiar issue; it never skips the record work or the gate. MEMO REENTER [stage] resumes a memorandum at the stage a reassessment named (see Reassessment).

## Rules that hold in every stage

Open with Jackson's Standing Context Statement (case, C/A number, judge, court and county, circuit, client and party, posture, document type, deadline, "All drafting follows the Jackson Method. All formatting follows the absolute standards in Layer One."). If the user has not supplied it, build it from the shared field block and flag gaps.

Stop at the end of each stage and wait for approval. Build only on approved output. Do not re-derive settled facts or re-litigate settled decisions, except in Stage 4, where re-litigation is the assignment.

Never invent or characterize an authority that has not been read. Every authority carries [VERIFY] until it reaches a status in the one firm vocabulary (VERIFIED, PARTIAL, UNVERIFIED, FAILED, NOT REQUIRED, per citation-verification; Midpage's CONFIRMED, CONFIRMED WITH CAUTION, CORRECTED, and REMOVED map onto it as matter-ledger sets out) and Protege clears it. A VERIFIED status carries its evidence: source identifier, pinpoint, the supporting sentence quoted briefly, and the date checked. Unsupported facts carry "Record cite needed." This prohibition overrides every efficiency instruction.

Facts come from the matter ledger, never from memory of earlier chats. Every fact used carries its ledger fact ID and source tag, and must be one the document's profile permits in the record window the memorandum is written under. If the matter has no ledger, Stage 1 builds one (matter-ledger BUILD) before anything else.

Each stage closes with the Midpage verification checklist: authorities needing confirmation, record cites needing confirmation, procedural dates, and jurisdiction or preservation issues.

On a long matter, recommend closing the conversation after each stage, placing the approved output in Project Knowledge, and opening the next stage fresh, using the chat-handoff checkpoint.

Outside tools. Before any text leaves Claude and Lexis for ChatGPT, Perplexity, or another outside tool, remove client names and other identifiers where the task allows, leave out privileged material the task does not need, and say in one line what was removed. Record material stays in the matter's project or the Lexis Vault. Whatever an outside tool returns is a lead: any authority it names carries [VERIFY] and enters nothing until it is read and cleared through the gate, and any rule or judge's preference it reports is read on the official source before it is relied on.

## Memo types

The document type is chosen at Stage 1 from litigation-document-profiles (Profiles 1 to 13), federal-practice-dsc (Profiles F1 to F8, and its overlay on the common profiles in any federal case), criminal-practice-sc (Profiles C1 to C10), or administrative-practice-sc (Profiles A1 to A6). The profile controls the facts permitted, the standard, the burden, the structure, and the traps. The notes below cover only how the Jackson modules apply.

Module 1 Legal Memorandum (internal or client): issues ordered by logical dependence, a predictive short answer with confidence, the counterargument given its own full paragraph per issue, a To, From, Date, Re header, and a close on the recommended course and risks. Module 12 Bench Memorandum: neutral, as if for the trial judge; the Stage 1 debate is framed as the question the judge must decide; Rule 9 governs. Memorandum in support: Module 2 inside the full nine passes (Pass 1 at Stage 2, Passes 2 to 6 at Stage 3, Passes 7 and 8 at Stage 4, Pass 9 at Stage 5); issues in the tiered order of the amended Pass 1 (threshold and procedural issues first, then the merits by expected payoff, then remedy) under persuasive point headings; facts open on the ordinary world; filed format. Module 3 Opposition: the movant's memorandum attached at Stage 1; the Jay worksheet lists every assertion in it lacking a record cite; contradictions built on the movant's own premises. Module 4 Reply: scope limited to what the opposition raised; answer its strongest point first.

## Stage 1: Analyze and define the scope

Purpose: find every legal problem, separate the key areas, choose the approach by debate, fix the scope. No memorandum prose.

A. Shared field block; the document profile from litigation-document-profiles; the side (plaintiff or defendant, movant or respondent); flag missing fields.
A2. Record window from matter-ledger: open the ledger (or BUILD it), state the window this memorandum is written under with its inventory, list the unknowns that matter to this document and who controls them, and state which source tags the profile permits. For an opposition or reply, run Profile 13 on the opponent's memorandum here.
B. Vehicle check (hamilton-madison-advocacy): movant and capacity, caption, waiver or general-appearance risk, right court and case number, jurisdiction returned, conflict with other filings. If the vehicle is wrong, say so first.
C. The record, Jay only (JAY WORKSHEET, federalist-worksheets), drawn from the ledger's fact register and limited to the permitted tags: cited chronology with actors and fact IDs; undisputed and contested facts; for each key fact what it establishes and does not; the factual hinge; what each prior order decided and left open, flagging migrating labels; missing facts; the narrowest safe conclusion; the three most contested facts.
D. Issue spotting by key area, each marked core, secondary, or out of scope: jurisdiction, procedure, vehicle, and preservation; standard of review and burden; the merits doctrines; defenses and immunities; evidence and record gaps; remedy and relief; ethical, client, or strategic constraints.
E. Framing for each core issue: the question presented in one sentence, the larger question one level above, and THREE SEPARATE in brief, noting where two arguments collapse into one.
F. Scope under Rule 7: what the memorandum decides, what it leaves out, and why.
G. Debate from the start: council-debate with the Legal Memorandum council on the one decision that most shapes the memorandum, as a falsifiable motion; blind openings, two rounds, claim ledger with E1 to E4 grades, ruling, and the first action. Debate a second decision only if it is equally consequential.
H. Research plan: governing law to find per issue, a numbered Protégé packet (lexis-prompt-builder, PROTÉGÉ PACKET) with its ID entered in the ledger's open items, and the controlling and opposing opinions to deep-read in Stage 2. Where Fletcher uses Perplexity, also issue an optional Perplexity prompt for the current local rules, the assigned judge's filing preferences and standing orders (including any order on AI use), and recent decisions on the core issues; its answers are leads under the outside-tool rule and are confirmed under sc-court-filing-standards.

Deliver: scope statement, issue map, record map, approach ruling, research plan, open items.

## Stage 2: Expand each issue into an outline and strategy

Purpose: develop each core issue fully and fit it into a preliminary outline. No prose.

A0. Protégé return: if the Stage 1 packet has come back, run PROTÉGÉ RETURN first; the authorities it surfaces are leads and are read in full like any other before entering a rule statement. If it has not come back, proceed and list the packet as open.
A. Deep-Read Step: read every controlling and principal opposing opinion in full through Midpage or CourtListener; write the adverse-use memo for each (facts the court relied on; what the loser argued and why it failed; how opposing counsel will use it against us). No authority enters a rule statement without its memo. Synthesize multiple cases into one rule under Module 13. Enter each authority's decisive facts in the proof matrix (matter-ledger Part Seven).
A2. Facts against precedent: for each element, set our permitted facts beside the controlling case's decisive facts, mark each match, near-match, or gap, and decide which facts the Statement of Facts must lead with and in what order so that it mirrors the precedent. Distinguish each adverse case on its facts. Gaps are handled as the profile directs (pleaded on information and belief, targeted in discovery, or supported by the affidavit for more discovery).
B. For each core issue: (1) the rule and standard under Pass 3, echoing the facts, with the single best authority; (2) HAMILTON CHECKLIST: object, power conceded with source and boundary, opponent's strongest proposition generalized, contradiction, doctrinal substitution, convenience as authority, circularity, narrower adequate means, conclusion as necessity; (3) MADISON WORKSHEET: tendency and incentive, the honest-actor test, who checks the checker, the safeguard and its mechanism, the remedy test, plus the RISK CHAIN if preventive; (4) the opponent's best argument steelmanned and the neutralization planned for Pass 5; (5) strategy: lead, fallback, concessions and pivots, Rule 7 exclusions; (6) the paragraph plan in the eight steps or J-H-M-H.
C. Module 19 architecture: theory of the case in one paragraph, the single image, the three most contested facts with record support, the adverse-authority map.
D. Pass 1 preliminary outline in the profile's structure, beginning with the table of contents and table of authorities placeholders: question presented, short answer, facts plan with cites, governing law, an analysis section per issue under a full-sentence heading, counterarguments in the body, conclusion with consequence and relief, and a target length per section.

## Stage 3: Synthesis into a balanced memorandum

Purpose: write the memorandum from the approved outline. On a long memorandum, deliver facts, then each issue, then the opening and close, in separate messages.

Order, matching the passes: facts (Pass 2, Rule 2; Rule 9 for an analytical memo), each carrying its record cite, ordered as Stage 2 decided so the precedent's decisive facts appear in our record in the precedent's own sequence and vocabulary; an internal memorandum states its record window in the opening paragraph; governing law with the pivot sentence (Pass 3, Rule 3); analysis per issue (Pass 4, Rule 4), in which the three methods work together without labels: principle one level up, legitimate power conceded, record applied in the language of the standard, contradiction exposed, structural reason given without motive, the paragraph closing on its shortest, hardest sentence; counterarguments at full strength inside the issue they attack (Pass 5); then the question presented, short answer, and conclusion that shows the consequence and states the relief or recommendation (Pass 6, Rule 6).

Balance check before delivery: no fact beyond its record weight; no opposing argument weaker in our telling than in reality; no passage telling the reader how to feel; no Madison passage that accuses; each issue sized to its weight. Follow the outline exactly and flag rather than silently change anything that no longer works. List any inference that had to be stretched.

## Stage 4: Critique the memorandum and the method

Purpose: flag and rank; do not rewrite. Recommend running it in a fresh conversation with the draft attached.

A. Module 14 and Pass 8 self-review: unsupported arguments, uncited facts, weak or missing counterarguments, logical leaps, questionable citations flagged [CITATION CHECK NEEDED], places the opponent is stronger than acknowledged, hedging or unjustified passive voice, telling rather than showing, formatting or procedural defects; plus standard of review, preservation, waiver, jurisdiction, causation, immunity, harmless error, and the vehicle.
B. Module 15 record audit, including overstatement and the three contested facts.
B2. Record-window audit: every fact checked against the ledger for its tag and window; flag any fact the profile does not permit (a deposition fact in a 12(b)(6) memorandum, an unsworn client statement or a pleading allegation offered as Rule 56 evidence, new evidence in a 59(e) or reply memorandum), any fact postdating the window, and any fact stated beyond its source.
B3. Precedent-fit audit: does each application sentence set our fact beside the controlling case's decisive fact, and does the Statement of Facts lead with those facts?
C. Module 16 and Pass 7 authority audit: proposition table, Midpage four classes, quotations and pinpoints; escalate cautions and removals.
D. Methodology audit: scope (issues wrongly in or out; a debate ruling resting on an E2 or unverified claim); Jay (arguing faster than the record, an assumed hinge, migrating labels); Hamilton (a straw contradiction, an unearned "necessarily"); Madison (motive creeping in, the rule failing if the other side controlled the institution, an overreaching remedy); Jackson (summary rather than consequence, string cites, Rule 7 failures); balance.
E. Assumption register: each assumption, its support, and what happens to the conclusion if it fails.
F. Pressure test: the Legal Memorandum council, or council-debate on the most vulnerable conclusion.
G. The Pass 8 ChatGPT attack prompt, filled in for the matter and scrubbed under the outside-tool rule, for the user to run and bring back. It has two parts: as opposing counsel, the three strongest points of the opposition with the record facts and rules relied on; and as a skeptical judge of the assigned court, the five questions to be asked at the hearing and the weakest step in the argument. The prompt tells ChatGPT not to invent citations and to describe the authority it would look for instead.

Deliver one ranked fix list (must fix, should fix, optional) tied to locations in the draft.

## Stage 5: Refine, revise, and clear the gate

Order: substance, then clarity and balance, then sentences, then the gate.

A. Pass 8 responsive drafting: make only the approved fixes; answer accepted ChatGPT points as argument prose inside the issue attacked; flag any further substantive change instead of making it.
B. Clarity and balance: each issue opens on its point; seamless pivots; counterarguments at full strength before the answer; no fact beyond its weight; no imputed motive; the conclusion shows the consequence; Rule 7 trims.
C. Module 17 Editor with briefcatch-style in full and the humanization pass; preserve meaning exactly. ANNOTATE on request.
D. Module 18 and Pass 9: confirm the verification checklist is cleared and Protégé complete (every S and P item in the matter's packets returned through PROTÉGÉ RETURN), or stop, issue a Stage 5 packet for what remains, and report; Times New Roman 12, justified, double spaced, half-inch first-line indent, page numbers centered at the bottom, no bullets, no em dashes, italic case names, Bluebook. Filed memoranda add the South Carolina two-column caption, the signature block with SC Bar No. 5165, and the Certificate of Service; internal memoranda use a To, From, Date, Re header.
D2. Tables, built after the citation gate per litigation-document-profiles: a table of contents generated as a Word field from built-in heading styles; a table of authorities divided into Cases, Constitutional Provisions, Statutes, Rules, and Other Authorities, listing only VERIFIED authorities, with page references taken from the final paginated document (render to PDF and locate each citation; never estimate), rebuilt after any edit that moves text.
D3. Update the matter ledger: enter the memorandum in the document register with its profile, window, verification status, tables, and the skill-system version.
E. Deliver a change list, a one-page filing-readiness report, and the final memorandum as a Word document (docx skill). For high-stakes filings, mention that the Supreme Court Bench council is available; convene it only on request.

## Reassessment of memoranda already under way

Matters built before this version are brought in through matter-ledger REASSESS, which rebuilds the ledger, reconstructs the record window for each existing document, audits each against its profile, and assigns each finding a disposition. For a memorandum, the disposition maps onto this sequence:

- A draft not yet filed re-enters at the earliest stage the findings touch. Scope or profile errors, or a missing record window, re-enter at Stage 1. Missing adverse-use memos, an unmatched precedent, or a missing proof-matrix row re-enter at Stage 2. Prose that outruns the record, or a counterargument at less than full strength, re-enters at Stage 3. Verification, tables, or formatting gaps alone re-enter at Stage 5.
- A filed memorandum is never altered. A defect is cured by the means the reassessment report names (for example, a notice of supplemental authority, a corrected filing, a reply, or a motion for leave), and any failed authority or contradicted fact in a filed paper is reported to Fletcher first, for his decision.
- A lesson that cannot cure the filed paper is carried forward into the next memorandum in the matter.

Begin a re-entered stage by naming the earlier stages' approved output that still stands, so settled work is not redone, and the findings that require the re-entry.