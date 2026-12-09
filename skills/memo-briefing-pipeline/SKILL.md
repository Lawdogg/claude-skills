---
name: "memo-briefing-pipeline"
description: "After the first full draft of any legal memorandum or letter citing authority, briefs every cited case (programmed text, then IRAC), sets each beside our facts, builds the contradiction ledger, inference chains, argument families, and oral argument."
---

# Memo Briefing Pipeline

**Version:** 2026-11-10d. Added criminal matters. Previous: 2026-11-10c. Phase 8 now runs trial-advocacy-inferences, checked against the book itself. Previous: 2026-11-10b. Deployed messing-advocacy in Phases 5, 6, 7, 9, and 10 and added the Messing audit before the gate. Previous: 2026-11-10, first build. Combines Fletcher's programmed text (case briefs, case summaries, judicial variables), the element-to-fact method of Starting Off Right in Torts, and the inference method of Moore, Bergman, and Binder, Trial Advocacy: Inferences, Arguments and Techniques. Bump this line when the substance changes.

## When this runs

Run this pipeline once the first complete draft of a legal memorandum, brief, or letter that cites authority exists. Under jackson-federalist-memo it runs after Stage 3 (synthesis) and before Stage 4 (critique), so the critique works from briefed cases rather than from the draft's own characterizations. Fletcher can also start it by command: RUN THE PIPELINE, BRIEF THE CASES, or any phase name below (for example, CONTRADICTIONS or ORAL ARGUMENT).

The pipeline does not draft the memorandum and does not restate other skills. It calls them in order:

- programmed-case-brief briefs each opinion (Phase 2).
- judicial-variables-strategy supplies the four variables and the model judges (Phase 3 and Phase 10).
- precedent-use-synthesis classifies treatment and writes case summaries and the synthesis outline (Phase 5).
- matter-ledger supplies the record window, source-tagged facts, chronology, and proof matrix (Phases 5, 7, 8).
- litigation-document-profiles fixes the memorandum's structure, including the procedural statement, the statutory provisions section, and questions presented with answers.
- sc-court-filing-standards fixes format, page limits, PDF creation, and the judge's preferences.
- messing-advocacy supplies the advocacy rules: distinguishing and diminishing (Phase 5), the order and methods of textual, legislative-history, policy, and historical arguments (Phase 6), countering the adversary (Phase 7), the Messing audit (Phase 9), and oral argument (Phase 10). Cite its rules by number (for example, Messing M-C3).
- citation-verification is the gate (Phase 1 and Phase 9).
- jackson-litigation-system Layer One controls any conflict; briefcatch-style governs sentences.

Write in Fletcher's conventions: no em dashes, full paragraphs where prose is called for, caveats brief.

## Criminal matters

The pipeline runs the same way on a criminal memorandum (suppression, Brady, speedy trial, bond, dismissal, sentencing, post-trial, appeal, or PCR), with these substitutions. criminal-practice-sc replaces litigation-document-profiles for structure (Profiles C1 to C10) and supplies the criminal ledger in place of the civil record windows. The procedural statement tracks the criminal stages (arrest, bond, preliminary hearing, indictment, discovery, motions, plea or trial, sentence). The statement of facts draws only on tagged sources (WARRANT, STATE-DISC, PRELIM, transcripts) and never on the client's unsworn account in a way that commits him to testify. The Statutory Provisions section sets out the charging statute, its penalty and any enhancement, and the constitutional provisions in play; the Tort Claims Act table stays dormant unless a civil claim is being preserved. The standard of review is retrieved for each issue, never stated from recall. Phase 8 runs the Criminal cases section of trial-advocacy-inferences. Format, length, and filing rules for any appeal come from sc-court-filing-standards; no formatting skill yet covers General Sessions motions, so follow the rules of criminal procedure and the circuit's administrative orders. Every date runs through deadline-computation's criminal regime.

## The rule that governs every phase

No authority is briefed, summarized, juxtaposed, or argued unless its text was retrieved and read in this session through CourtListener, Midpage, a Lexis print, or an upload. A case known only from recall, from the draft, or from another lawyer's brief is a lead, not an authority. If it cannot be retrieved, it is marked FAILED under citation-verification, left unbriefed, and listed for Fletcher or Loretta to pull in Lexis. Never write a holding, quotation, pin cite, judge, date, or subsequent history that was not read in the retrieved text. Never call an unlocated case fake; say it was not located and where the search ran.

## Phase 1. Inventory and retrieval

1. Extract every authority from the draft (CourtListener extract_citations on the draft text), including id. and short cites resolved to their full cite, statutes, rules, and regulations.
2. Retrieve each one. Cases: CourtListener or Midpage, then read the opinion and confirm the operative caption, court, judge, date, and reporter cites (programmed-case-brief Step 0). Statutes and regulations: Midpage searchLaws, then analyzeLaw for verified text and the history line.
3. Produce the inventory table: authority as cited | retrieved from | status (retrieved, not located, wrong opinion) | where it appears in the draft | what the draft uses it for.

Anything not retrieved stops here for that authority.

## Phase 2. Programmed text brief of every case

For each retrieved case, run programmed-case-brief Steps 0 through 3: the marginal annotation, the header block (Action, Proceedings Below, Judgment, Decision, Questions Presented, Facts), the two-column Rules of Law | Rules Applied to the Facts table with boxed holdings and rejected contentions, the summary paragraph, and the reasoning chain where holdings stack. The programmed brief comes first because it captures the court's actual logic; every later phase reads from it.

## Phase 3. How the court decided

For each case, state in one short paragraph which of the four variables moved the court, using judicial-variables-strategy:

- **Rules of law**: the court applied a rule it treated as clear.
- **Precedent**: the court followed, extended, distinguished, or limited an earlier case.
- **Situation-sense**: the court weighed what makes sense in this kind of situation and the consequences for the parties and others.
- **Reason**: the court went to the reason underlying the law, or to justice.

Then name the model judge the opinion most resembles (Echo, precedent first; Ivy, rules first; Carle, situation-sense first; Davidson, reason first), the opinion's style (formal or grand), and how any concurrence or dissent ranked the variables differently. Close with what this means for our judge: which variable to lead with when citing this case, and which variable the other side will use against it.

## Phase 4. IRAC brief of every case

After the programmed brief, write a short IRAC brief of the same case, drawn only from the programmed brief:

- **Issue**: the question the court answered, in yes or no form.
- **Rule**: the rule as the court stated it, with pin cite.
- **Application**: the decisive facts and how the rule was applied to them, with pin cites.
- **Conclusion**: the answer and the disposition.

The IRAC brief is the version that goes into a memorandum's argument; the programmed brief is the working file that proves it.

## Phase 5. Juxtaposition with our facts

For each case, build the juxtaposition table:

| Element or point | Decisive fact in the case (pin cite) | Our fact (record cite and source tag) | Same, stronger, weaker, or different | Use: follow, extend, distinguish, limit |
|---|---|---|---|---|

Then the element-to-fact map from Starting Off Right in Torts: state the governing rule as a list of elements; under each element, quote the facts from our record that satisfy it; for each contested element, list "argument for" and "argument against" with their facts. Where several parties are involved, set out every party combination (A v. B, A v. C, B v. A, and so on) with the claims and defenses each combination carries, then decide whether the memorandum is organized by claim or by party.

Fill the Use column with Messing Part C. Controlling authority against us must be distinguished; persuasive authority against us may instead be diminished (M-C2). Explain the adverse case fairly, then give one or two sharp reasons it does not apply, never a pile of small differences (M-C3). Run the Part C distinguishing checklist on each adverse case and record which ground carries it.

When more than one case speaks to the same point, run precedent-use-synthesis for treatment classification, the four-paragraph case summaries, and the synthesis outline, so the memorandum answers from the line of cases rather than from one case alone.

## Phase 6. Statutory provisions, history, and argument families

1. **Statutory provisions.** Set out verbatim, from the analyzeLaw text, every statute, rule, and regulation the argument turns on. Where it adds persuasive force (a statute whose words carry the argument), it goes at the front of the memorandum under "Statutory Provisions Involved" (litigation-document-profiles); otherwise it goes in an appendix.
2. **History.** Record each provision's history line (enacting act and every amendment) from the retrieved text, and what changed in each amendment where the versions are available. Use only legislative history the retrieved materials actually show; South Carolina has little published legislative history beyond acts, titles, and amendments, so say so when nothing more exists rather than inventing intent.
3. **Argument families for our client.** Follow Messing Part E. Read the operative words extremely slowly, testing each one (M-E1); prove ordinary meaning with several kinds of evidence (M-E3); know the canons from both sides (M-E2); order the argument plain meaning, then canons, then legislative history and policy, following South Carolina's verified construction framework where it differs (M-E7); use legislative history only as confirmation after the text, and scale the research to the stakes (M-E8, M-E9, M-E15); argue policy briefly, without the word, aimed at the case's biggest weakness, using the common policy grounds and the four ways to answer a policy argument (M-E16 to M-E22); present history in CRAC form tied to the elements, conceding and framing bad history rather than hiding it (M-E26, M-E27). For each issue, state the strongest available argument in each family and mark any family with nothing to offer:
   - Textual: the words, their ordinary and legal meaning, and the structure of the act.
   - Historical: the history line, amendments, and the law before the statute.
   - Precedential: the line of cases from Phase 5.
   - Policy and consequences: the situation-sense and reason arguments from Phase 3.
4. **South Carolina Tort Claims Act.** When any defendant is a governmental entity or an employee acting within the scope of official duty, the Statutory Provisions section includes the Act sections in play. Verified in Midpage on November 10, 2026 (re-pull before filing):

| Section | Verified content |
|---|---|
| S.C. Code Ann. § 15-78-20(f) | Provisions establishing limitations on and exemptions to liability "must be liberally construed in favor of limiting the liability of the State." |
| § 15-78-40 | Governmental entities are liable for their torts in the same manner and to the same extent as a private individual, subject to the chapter. |
| § 15-78-50(b) | No liability for an employee's tort where the employee, if a private person, would not be liable. |
| § 15-78-60 | Exceptions to the waiver, including (1) legislative, judicial, or quasi-judicial action; (4) adoption or enforcement of law; (5) discretion or judgment; (6) the method of providing police or fire protection; (13) regulatory inspection; (15) signs, signals, and road conditions; (25) supervision, custody, or control of students, patients, prisoners, inmates, or clients, "except when the responsibility or duty is exercised in a grossly negligent manner." |
| § 15-78-70(a), (b) | The Act is the exclusive remedy for an employee's tort; the employee is not immune "if it is proved that the employee's conduct was not within the scope of his official duties or that it constituted actual fraud, actual malice, intent to harm, or a crime involving moral turpitude." |
| § 15-78-110 | Two years from when the loss was or should have been discovered; three years if a claim was first filed under the chapter; except as provided in § 15-3-40. |
| § 15-78-120(a)(1), (a)(2), (b) | $300,000 per person and $600,000 per occurrence, subject to the (a)(3) and (a)(4) exceptions; no punitive or exemplary damages or prejudgment interest. |
| § 15-78-200 | The Act is the exclusive and sole remedy for torts by an employee acting within the scope of official duty. |

Sections 15-78-30 (definitions), 15-78-80 (claims), and 15-78-100 (actions) are pulled and read for each matter before they are quoted. sc-civil-torts runs the Tort Claims Act intake; this table is for the memorandum.

## Phase 7. Contradiction ledger

Two ledgers, every entry with both source cites:

**A. Opposing counsel's positions.** The position in this paper against: their earlier papers in this case, their pleadings, their discovery responses, their positions in other motions, the controlling authority they cite (does it say what they say, read in Phase 2), and the record. Mark each: direct contradiction, shifting position, concession, or overstatement of authority.

**B. The opposing party's facts and procedure.** Testimony against testimony (deposition against deposition, deposition against affidavit), testimony against documents, discovery responses against deposition, pleadings against evidence, and procedural positions against the docket (a waiver, a missed deadline, a position taken and abandoned).

Rebut every point that matters, affirmative case first and rebuttal second, because an unanswered point will be called a concession (M-C1); and remember that successive denials amount to concession, so each answer is built on a positive case (M-K1). For each entry: what was said first (cite), what was said later (cite), why it matters to an element, and how to use it (impeachment at deposition or trial, a request to admit, a reply point, or an oral argument point). Contradictions in our own client's record go in a third short list so they are dealt with before the other side finds them.

## Phase 8. Generalizations, inferences, and arguments (Moore, Bergman, and Binder)

Run trial-advocacy-inferences at the depth the memorandum needs:

1. **Factual propositions** for each element, concrete and dated; mark the crucial ones; an Evidence List for each (motive, before, after, during).
2. **Undisputed evidence**: the argument outline (evidence, generalization phrased with "sometimes," intermediate generalizations of three links or fewer, especially whens, conclusion), spinning off separate arguments rather than jamming.
3. **Except whens**: the adversary's response to each generalization, with our counter (concede and outweigh, except when to the except when, or dispute it), and drop any doubtful especially when.
4. **Disputed evidence**: the seven-factor Credibility Checklist for our version and, in the negative, for the attacks on our witnesses, drawing prior inconsistencies from the Phase 7 ledger.
5. **Normative elements**: the four questions (fair or reasonable; consequences; less restrictive alternatives; custom and practice).
6. **Story inconsistencies**: the three types (common experience, established facts, internal), each argued in two parts, with our own story checked the same way.
7. **Silent arguments** to anticipate, and the final coherence check.

Then:
- **Factual theory**: one paragraph stating our story of what happened, built only from the chains that survived their "except when" test.
- **Argument blocks**: for each element, a short argument in the order evidence, generalization, especially-when facts, answer to the except-when, conclusion. These blocks feed the memorandum's argument, the trial-prep closing, and the oral argument. At summary judgment they show that a reasonable factfinder could draw our inference.

State every generalization in plain words so a judge can test it. A generalization that only works if stated vaguely is a weak one; flag it.

## Phase 9. Messing audit and verification gate

Before the gate, audit the revised draft against messing-advocacy and report findings by rule number without rewriting: Part A (statement of facts and procedural history), Part F (selection and ordering of arguments, point headings, and questions presented, including M-F24 and M-F25), Part G (introduction or preliminary statement), Part H (the motion type's rules), Part J (sentence craft, mapped to briefcatch-style), the never-do list (L-1 to L-17), and the court overlay for the forum. Fletcher approves the fixes; then run the gate.

Run citation-verification on the revised draft, the case briefs, and the oral argument. The memorandum is not called final, and no oral argument outline is delivered as ready, while the gate is blocked. The verification log goes in the file with the briefs.

## Phase 10. Oral argument

For each finished memorandum, prepare the oral argument under jackson-litigation-system Rule 8 and Module 20, with these parts:

1. **Opening**: who we represent, the relief, and the one-sentence reason, in the first thirty seconds.
2. **Roadmap**: two or three points, strongest first.
3. **Each point**: the rule (with the verified authority), our facts set beside the controlling case's decisive facts from Phase 5, and the argument block from Phase 8.
4. **The four judges' questions** from judicial-variables-strategy, answered for this case: Echo's "Can you cite a case that supports that rule?", Ivy's "State the rule precisely; is it supported by other rules of law?", Carle's "If we decide for you, what happens to the parties and to others?", and Davidson's "Is there a good reason to decide for you?"
5. **Hard questions**: the ten hardest questions from the bench, each with a short answer and the record or authority behind it.
6. **Concessions**: what we concede, what we never concede, and the fallback position.
7. **Opponent's contradictions**: the two or three Phase 7 entries worth raising aloud.
8. **Rebuttal points** and the **closing ask**.

Apply Messing Part K: the brief supplies the opinion and the argument supplies the desire, so the oral argument aims to make the court want to rule our way and argues at most one compact point of law (M-K3); divide the question our way into as few parts as possible (M-K2); and state the conclusion outright when the tribunal will not supply it (M-K5).

In the District of South Carolina, hearings are at the court's discretion (Local Civil Rule 7.08), and at least one judge will not consider arguments raised at a hearing that were not in the briefs, so the oral argument tracks the memorandum and adds nothing new. Check the assigned judge's preferences through sc-court-filing-standards.

## Output

Deliver as Word documents, Times New Roman, built with the docx skill:

1. [Matter]_Case_Briefs.docx: for each case, the programmed brief, the decision analysis, the IRAC brief, and the juxtaposition table, in the order the cases appear in the memorandum.
2. [Matter]_Analysis_Appendix.docx: the inventory, the statutory provisions with history, the argument families, the contradiction ledgers, and the inference chains.
3. [Matter]_Oral_Argument.docx: the outline from Phase 10.
4. The citation verification log.

In chat, give three or four sentences: how many authorities were briefed, how many could not be located, the strongest and weakest case for our side, and whether the gate is cleared.

## Client confidentiality

Follow the firm's current AI-use decisions: until a client has consented in writing, use labels (CLIENT, OPPOSING PARTY, WITNESS 1) in place of names, and leave out Social Security numbers, dates of birth, and account numbers.