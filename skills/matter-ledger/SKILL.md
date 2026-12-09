---
name: "matter-ledger"
description: "The single source of truth for each lawsuit: record window, source-tagged fact register, limitations and Rule 40(j) restoration block, exhibit index, chronology, proof matrix, discovery tracker, document register. Also REASSESS and SOL CHECK. Use when opening, updating, auditing, or reassessing a case."
---

# Matter Ledger

**Version:** 2026-12-09 (rev 2). The Rule 40(j) year runs from the date the judge signed the order striking the claim, per Fletcher. Rev 1 the same day added Part One-A, the limitations and restoration block (statute of limitations on every civil claim, the Rule 3(a) service window, and Rule 40(j) restoration), at Fletcher's direction. Previous: 2026-11-04. First build. Created to close the gap identified in the skills review: no skill kept the record of a case, so facts were re-extracted in every chat, record cites drifted between documents, and no draft was tied to what was actually known on the day it was written. Bump this line when the substance changes.

## What this skill is for

Every pleading, memorandum, and discovery paper Fletcher N. Smith, Jr. produces must rest on facts that existed, in a stated form, on the day the paper was written, and must connect those facts to the elements and the controlling precedent. This skill keeps that record for each matter. It does not draft documents, decide strategy, or compute deadlines. It records, and every drafting skill reads from it.

## Precedence

jackson-litigation-system governs drafting and controls any conflict under its precedence clause. litigation-document-profiles decides which facts and sources each document type may use. jackson-federalist-memo runs the five-stage memorandum sequence and reads this ledger at Stage 1. deadline-computation computes every date entered here; this skill never computes a deadline itself. citation-verification governs authority status. neos-case-management produces the NEOS notes; this ledger is the deeper record behind them. project-knowledge-router opens the ledger first in any case project. discovery-responses and discovery-forms feed the discovery tracker.

## Where the ledger lives

In a case project, the ledger is a set of project documents written with the Projects tool, so every chat in the project reads the same record:

- `ledger/frame-and-window.md` (Parts One to Three)
- `ledger/facts.md` (Part Four)
- `ledger/exhibits-and-chronology.md` (Parts Five and Six)
- `ledger/proof-matrix.md` (Part Seven)
- `ledger/discovery-and-documents.md` (Parts Eight to Ten)
- `ledger/open-items.md` (Part Eleven)

Split this way so a drafting task opens only the parts it needs. Outside a project, keep the same files in the working folder and deliver them. Never let the ledger exist only in a chat.

## Modes

Four modes, never mixed in one pass. BUILD creates the ledger from the documents in hand. UPDATE adds new record material and opens a new record window. AUDIT checks a draft against the ledger and the document's profile and flags problems without rewriting. REASSESS retrofits a matter already under way (Part Twelve). Every mode ends by stating which parts changed and the current window.

## PART ONE: THE MATTER FRAME

Caption; court and county or division; judge; case number; jurisdiction (state or federal, which rules govern); every party with counsel and contact; our client and the client's role (plaintiff, defendant, counterclaim defendant, third-party defendant, movant, respondent); the claims and defenses in play; the case stage (pre-suit, pleading, discovery, dispositive motions, trial, post-judgment, appeal); related matters and any position taken in them that binds us.

## PART ONE-A: LIMITATIONS AND RESTORATION

Standing rule, set by Fletcher on 2026-12-09: every project that holds a civil claim carries the statute of limitations for filing that claim, and any Rule 40(j) restoration clock, at the top of its ledger. This block sits first in `ledger/frame-and-window.md`, above the caption, so no chat in the project can miss it. Build it in BUILD and REASSESS, and check it in every UPDATE and AUDIT. A civil ledger without this block is incomplete, and the mode's closing statement must say so.

It applies to pre-suit matters most of all, since those are the ones with a live clock and nothing on a court's calendar. It also applies to a criminal matter when the same events may support a civil claim for the client (an excessive force, false arrest, or malicious prosecution claim, for example): the civil clock does not wait for the criminal case, so open the block and record it.

One row for each claim against each defendant, because different claims and different defendants in one case often carry different periods:

- The claim and the defendant.
- The accrual date and its source tag. If accrual turns on when the client knew or should have known, record both the event date and the knowledge date and flag the choice for Fletcher.
- The governing limitations statute or rule and its period. Never write a period from memory. Take it from deadline-computation or from the statute as read in a research tool, and record where it came from.
- Any shorter period or pre-suit step that applies to that defendant or claim: a governmental defendant under the Tort Claims Act, a verified claim, a notice of intent, an agency charge, a contractual limitations clause, a workers' compensation filing. Record the step, its own deadline, and whether it has been done.
- Any tolling fact: minority, disability, a defendant out of state, a tolling agreement, a prior action. Record the fact and its source. Do not apply tolling on your own; flag it.
- The last day to file.
- If filed: the filing date, the Rule 3(a) service date (the summons and complaint must be served within the statute of limitations, or, if not, within 120 days after filing), and the date service was actually made on each defendant.
- Status: clock running, filed and served, filed and not yet served, stricken under Rule 40(j), dismissed without prejudice, or resolved.

### Rule 40(j) restoration

When a claim is struck from the docket under Rule 40(j), SCRCP, add these lines to its row on the day it is struck:

- The date stricken. Fletcher's rule, set 2026-12-09: this is the date the judge signed the order striking the claim. The year does not run from the date the parties signed the consent, the date the order was filed or clocked in, or the date it was served. Take the date from the judge's signature on the signed order itself. If the copy in the record is unsigned or the signature is undated, write "not in record" and put getting the signed order in Part Eleven. Record the filed date beside it as a second fact, never in its place.
- Whether every party adverse to the claim agreed in writing, and who signed. The tolling runs only as to consenting parties. A defendant who did not sign is a defendant against whom the clock may still be running; flag that defendant by name.
- How many days of the limitations period were left on the date stricken.
- The one-year date: one year after the date the judge signed the order. Tolling depends on the claim being restored upon a motion made within one year of the date stricken.
- The working date: file the motion to restore no later than 60 days before the one-year date, with a warning at 120 days before.
- The date the motion to restore was filed, the date the claim was restored, and the new last day to file or proceed, which is the restoration date plus the days that were left.
- Whether this claim has been struck before. A party may strike a claim under the rule one time.

Rule 40(j) is a state rule. A case in federal court has no equivalent, so never carry a 40(j) assumption into a District of South Carolina matter. If a state case was struck and the claim is later to be filed in federal court, flag it for Fletcher at once.

Read the current text of Rule 40(j) and the cases applying it before relying on any restoration date. The courts have read the rule as a tolling provision and not as a deadline to restore, which means a late motion does not bar restoration by itself but loses the tolling. Treat the one-year date as fatal anyway.

### How the dates are made

This ledger never computes a date. Every date in this block comes from deadline-computation under its rule for jurisdictional dates: computed twice independently, with a working date and a warning date, and marked "computed, verify" until Fletcher confirms it. Record the date he confirmed it. If the accrual date or the strike date is not in the record, write "not in record" in that cell and put the question in Part Eleven. Never estimate one.

Every last day to file, every Rule 3(a) service date, and every Rule 40(j) one-year date also goes into Part Ten and onto the Outlook calendar with its working and warning dates, under the firm's calendar conventions.

### Commands

SOL CHECK, run inside a case project: read this block, say what is missing, send any uncomputed date to deadline-computation, and report every clock in the matter with the days remaining, soonest first.

SOL REGISTER, run across matters: gather this block from every civil ledger that can be read and produce one table for the firm, soonest expiry first, with every pre-suit matter and every claim stricken under Rule 40(j) at the top. Name any project whose ledger has no block.

## PART TWO: THE RECORD WINDOW

A record window is a dated inventory of what exists and in what form. Windows are numbered and kept, never overwritten: W1 at intake, W2 when the answer comes in, W3 when the first discovery responses arrive, and so on. Every document drafted for the matter names the window it was written under. That is how a memo is held to the facts that existed when it was written, and how an old document can be judged fairly later.

Each window records, with dates: pleadings filed by each side; the client's own documents and statements; the results of pre-suit investigation; public records obtained; discovery served and answered by each side, with what remains outstanding; depositions taken and transcripts received; affidavits and declarations signed; expert reports; orders and hearing transcripts; and anything subpoenaed from third parties.

Each window also carries the unknowns register: the fact needed, which element it serves, who controls it (client, opponent, third party, public), and how it will be obtained. Early in a case the unknowns are expected. They are pleaded upon information and belief, targeted in discovery, and, at summary judgment, may support an affidavit under the rule permitting more discovery.

## PART THREE: SOURCE TAGS

Every fact carries exactly one source tag, and the tag never upgrades without new record material. A client's statement does not become sworn testimony because it has been repeated.

| Tag | Meaning | Form |
| --- | --- | --- |
| ALLEGED-US | Alleged in our pleading | Allegation only; not evidence |
| ALLEGED-THEM | Alleged in the opponent's pleading | Allegation; binding on them as a judicial admission where it concedes a fact |
| ADMITTED | Admitted in an answer, a reply, or a request to admit (including deemed admissions) | Conclusive for the case unless withdrawn by order |
| CLIENT | Client's oral or written statement, unsworn | Not admissible as presented; needs affidavit or testimony |
| CLIENT-DOC | Document in the client's possession | Needs authentication and foundation |
| PUBLIC | Public record | Usually self-authenticating or certifiable; confirm |
| PRODUCED | Document produced in discovery | Bates number required; authenticity may be locked by request to admit |
| ROG | Sworn interrogatory answer | Identify whose answer and the number |
| DEPO | Deposition testimony | Page and line required |
| AFFIDAVIT | Affidavit or declaration | Personal knowledge and admissible content required |
| EXPERT | Expert report or testimony | Qualification and basis open to challenge |
| ORDER | Court's order or finding | Scope limited to what it actually decided |
| TRANSCRIPT | Hearing or trial transcript | Page and line required |

## PART FOUR: THE FACT REGISTER

One row per fact, in the narrowest true statement (the Jay discipline from federalist-worksheets: no adjectives, no characterization, no inference). Columns: fact ID (F-001); the fact; source tag; exact cite (exhibit, Bates, page and line, paragraph); the supporting words quoted briefly; window entered; status (undisputed, contested, or conflicting); admissible form now (yes, or what cures it); elements it supports (matrix row IDs).

Rules. No fact enters without a tag and an exact cite. Where two sources conflict, enter both and mark the conflict; never resolve it silently. Inferences live in the proof matrix, not here. Mark the three most contested facts, since Jackson's Rule One corollary requires them to rest on accumulated citations.

## PART FIVE: EXHIBIT AND BATES INDEX

Every document in the record with its exhibit or Bates designation, source, date received, custodian, authentication status (unauthenticated, authenticated by request to admit, by stipulation, by testimony, self-authenticating), and the fact IDs it supports.

## PART SIX: CHRONOLOGY

Generated from the fact register in date order: date, event, actor, fact ID, cite. The chronology is never edited directly; correct the fact register and regenerate.

## PART SEVEN: THE PROOF MATRIX

The bridge between the facts and the precedent, and the center of every document the matter produces. One row per element of each claim and defense, ours and theirs.

| Column | Contents |
| --- | --- |
| Row ID | M-01 |
| Claim or defense, and element | As stated in the controlling authority |
| Controlling authority | The single best case or statute, with its verification status |
| Decisive facts in that authority | From the Deep-Read adverse-use memo: the facts the court actually relied on |
| Our matching facts | Fact IDs, with source tags |
| Strength now | Proved in admissible form; supported but not yet admissible; alleged only; gap |
| Gap and the tool to close it | Request to admit, interrogatory, request for production, deposition, subpoena, affidavit, expert |
| Adverse authority | The case the opponent will use, and the facts that distinguish ours |

Rules. An authority enters the matrix only with an adverse-use memo and a verification status. The decisive-facts column comes from reading the opinion in full, never from a headnote. Every pleading paragraph, discovery request, and memorandum argument should trace to a matrix row; one that traces to none is either unnecessary or reveals a missing row.

## PART EIGHT: DISCOVERY TRACKER

Each set served or received: device, serving party, date served, response due (from deadline-computation), date answered, objections, deficiencies, meet-and-confer history, motion status, and supplementation duty. Each outgoing request lists the matrix rows it serves.

## PART NINE: DOCUMENT REGISTER

Every document drafted, filed, or served in the matter: type and profile (from litigation-document-profiles); date; the record window it was written under; status (draft, filed, served, superseded); verification status of its authorities; whether it carries a table of contents and a table of authorities where required; the skill-system version it was built under; and the date it was last reassessed.

## PART TEN: DEADLINE REGISTER

Every deadline with its trigger, governing rule, counting method, and computed date, entered from deadline-computation output. Never computed here.

## PART ELEVEN: OPEN ITEMS

Missing facts, unauthenticated exhibits, unverified authorities, unresolved conflicts, client questions, and decisions waiting on Fletcher.

## Unified verification vocabulary

The firm uses one status vocabulary for authorities, the citation-verification set: VERIFIED, PARTIAL, UNVERIFIED, FAILED, NOT REQUIRED. Midpage's four classes are tool results that map onto it: CONFIRMED becomes VERIFIED; CONFIRMED WITH CAUTION becomes PARTIAL with the caution named; CORRECTED becomes VERIFIED once the correction is made and logged; REMOVED becomes FAILED and the citation leaves the draft. Protege remains the final gate. In draft text, one flag marks an unchecked authority: [VERIFY]. Older flags ([VERIFY ON LEXIS], "Must verify in Midpage") mean the same thing and are converted when encountered.

A VERIFIED entry must carry its evidence: the source identifier, the pinpoint, the sentence from the opinion that supports the proposition (quoted briefly), and the date checked. A status without evidence is UNVERIFIED.

## PART TWELVE: REASSESS (matters already under way)

Use REASSESS to bring a matter built before this system into it, or to re-run a matter after the skills change. It never alters a filed or served document; it decides what can be fixed, what must be cured by a new filing, and what is carried forward.

1. Inventory. Using project-knowledge-router and the project search, list every document in the matter: pleadings, memoranda, discovery sent and received, orders, transcripts, correspondence, prior handoff briefs, and drafts. Ask Fletcher for anything referenced but missing.
2. Rebuild the ledger. Build Parts One to Eleven from the record. Reconstruct the record windows backward: for each existing document, state what the record held on its date.
3. Classify each document as filed or served (fixed), draft (revisable), or planned.
4. Audit each document against its profile in litigation-document-profiles and against the window it was written under. Check: facts used that the profile does not permit at that stage; facts stated beyond their source or without a cite; elements in the proof matrix with no supporting fact or no discovery aimed at them; authorities lacking a verified status with evidence; memoranda missing the table of contents or table of authorities; Layer One formatting; internal tensions with other filings; and changes in the law or rules since the document was written (for example, the April 30, 2026 amendment moving SCRCP 59(e) from 10 to 20 days, or Kitchen Planners v. Friedman (2023) overruling Hancock's mere-scintilla summary judgment standard), with every deadline in the register recomputed through deadline-computation under the rules now in force.
5. Assign each finding one disposition:
   - FIX IN DRAFT: the document is not yet filed; re-enter the five-stage sequence at the stage named.
   - CURE BY FILING: the defect is in a filed or served paper and can be cured, for example by an amended pleading or a motion for leave to amend, a supplemental discovery response under the continuing duty, new discovery aimed at a gap, a notice of supplemental authority, or a corrected filing.
   - CARRY FORWARD: the lesson applies to the next document rather than this one.
   - NO ACTION.
6. Candor first. If a filed document cites an authority now marked FAILED, or states a fact the record contradicts, report it to Fletcher at once as the first item of the report, with the document, page, and the problem. The decision on correction is his.
7. Deliver the reassessment report: the matter's stage and current window; the five most serious risks; the document-by-document findings with dispositions; a remediation plan in priority order, with each new deadline routed through deadline-computation; and, for each draft, the stage of the five-stage sequence to re-enter.
8. Stamp the document register with the reassessment date and the skill-system version.

For several matters, reassess one at a time, starting with the matter closest to a deadline. Keep each matter's report in its own project.

## Style

No em dashes. Prose in reports; tables only for the registers and the matrix, which are records. Never invent a fact, a cite, or a Bates number; a missing value is shown as missing.