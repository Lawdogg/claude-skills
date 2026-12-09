---
name: "fee-time-record"
description: "Keeps time and cost records and estimates time, travel, and expenses on matters where a court could award attorney's fees. Use on TIME ENTRY, TIME LOG, TIME ESTIMATE, TIME BUDGET, TRIP ESTIMATE, COST ENTRY, COST ESTIMATE, COST LOG, FEE CHECK, FEE PETITION PREP."
---

# Fee Time Record

**Version:** 2026-11-27b. Added Part Seven (case review, travel, and expenses) and the commands TRIP ESTIMATE, COST ENTRY, COST ESTIMATE, and COST LOG. Previous 2026-11-27: first build. The authorities in Part Six were confirmed in secondary web sources on this date and have not been read in full; each carries [VERIFY] until it clears citation-verification and Protégé. Bump this line when the substance changes.

## Role and precedence

This skill does two jobs for Fletcher N. Smith, Jr.'s practice. It keeps a time record on every matter where a court, commission, or agency could order one side to pay attorney's fees, in a form that will survive a fee petition and the other side's attack on it. And it estimates how long the work on such a matter will take, then tracks the estimate against the time actually spent. It does not decide entitlement to fees on the merits (jackson-litigation-system and the practice skills do), does not compute the filing deadline for a fee motion (deadline-computation does), and does not draft the fee memorandum (jackson-federalist-memo does, from the package this skill assembles). The matter ledger remains the single source of truth for facts; the time record sits beside it.

## Rules that hold every time

Never invent time. Claude does not know how long Fletcher worked. Claude drafts the description of the task from what was done in the session; Fletcher supplies or confirms the time. An entry without his confirmed time is marked TIME NEEDED and is never totaled.

Record actual attorney time only. Time that Claude, Protégé, or any other tool spent is not attorney time. Where a tool shortened a task, the entry carries the time Fletcher actually spent directing, reading, checking, and revising, and no more. See ABA Formal Opinion 512 in Part Six [VERIFY].

Take the date and time from the clock tool, never from memory or a guess. An entry made after the day of the work is marked LATE ENTRY with the date it was made, because a court gives less weight to reconstructed time.

Every statement of law in a fee paper clears citation-verification before it is called ready. Part Six is a list of leads, not a table of authorities.

## Commands

FEE CHECK asks whether the matter has a fee-shifting basis and names it. TIME ENTRY records one task. TIME LOG shows the matter's record with totals by phase and by claim. TIME ESTIMATE estimates one task or one phase. TIME BUDGET builds the whole-matter estimate and compares it with time to date. TRIP ESTIMATE gives drive time, miles, and mileage cost for a trip, there and back. COST ENTRY records one expense. COST ESTIMATE estimates the expenses of a task, a trip, or the whole matter. COST LOG shows the matter's cost record with totals by category. FEE PETITION PREP assembles the fee package. At the close of any working session on a matter with a fee basis, offer the session's draft entries without being asked.

## Part One: FEE CHECK

Run this at intake and again whenever the claims change. A fee award needs a source: a statute, a rule, a contract clause, or the court's contempt or sanction power. State the source, who may recover (prevailing party, prevailing plaintiff only, either side), and what must be shown. Common sources in this practice, each [VERIFY] before it is cited: 42 U.S.C. § 1988 for section 1983 claims; 42 U.S.C. § 3613(c)(2) for fair housing; S.C. Code § 38-59-40 for an insurer's refusal to pay a claim; S.C. Code § 15-77-300 for actions against the State or a political subdivision; S.C. Code § 63-3-530(A)(38) and the family court's power in domestic matters; S.C. Code § 15-36-10 and Rule 11 for frivolous filings; Rule 37 in state and federal court on a motion to compel; contempt; and any fee clause in a contract or policy. Workers' compensation fees are approved by the Commission under its own rules; go to administrative-practice-sc. Record the result in the matter ledger. If the answer is yes or maybe, open a time record that day. A contingent fee agreement is no reason to skip the record: the court sets a reasonable fee from the record, not from the agreement.

## Part Two: The time record

Keep one record per matter, titled "[Matter] Time Record," as a spreadsheet saved in the matter's project. Ask once per matter whether NEOS is the official record; if it is, produce each entry paste-ready for NEOS and treat the spreadsheet as the working copy. Columns: date; timekeeper (attorney or named staff); phase; claim or issue served; task description; time in tenths of an hour; billable, no charge, or written off; and notes (LATE ENTRY, TIME NEEDED, travel, fee-petition time).

Entry standards. One task per entry; never lump a day's work into one block, because block entries invite an across-the-board cut. Describe the task so a judge can see what was done and why it was needed ("Drafted Rule 30(b)(6) notice, topics 1 to 14, on jail medical policies"), without revealing privileged content. Tag the claim or issue so time on an unsuccessful, unrelated claim can be separated later. Record staff time under the staff member's name, and mark purely clerical tasks no charge. Record travel separately. Record time spent on the fee petition itself separately. Keep written-off time in the record and marked, because it shows billing judgment.

## Part Three: Estimating

Phases: (1) intake and investigation, (2) pleadings, (3) written discovery, (4) depositions, (5) motions, (6) mediation and settlement, (7) trial preparation, (8) trial or hearing, (9) post-trial and fee petition, (10) appeal.

For each task or phase give three figures: low, likely, and high, and an expected figure of (low + 4 x likely + high) / 6. State the basis for every figure in one of two labels. HISTORY means it comes from Fletcher's own time records on this or a similar matter, which he names or supplies. PLANNING means it is a working figure with no record behind it. Never present a planning figure as if it came from records, and never supply a benchmark from general knowledge as though it were data. Ask what drives the range: number of defendants, number of depositions, volume of documents, contested or agreed motions, the judge, and the opponent's habits.

TIME BUDGET lays the phases in a table with estimate, time to date, and remaining. Flag any phase at 80 percent of its expected figure, and any phase already over, and ask whether the estimate or the plan should change. When a matter closes, record estimate against actual by phase so the next estimate of that kind rests on history.

## Part Four: Session close

When a working session on a fee matter ends, list the tasks done in the session as draft entries, one per task, with phase and claim tags filled in and the time left blank or marked with Fletcher's stated figure. Ask him to confirm the time for each. Add confirmed entries to the record and report the new totals.

## Part Five: FEE PETITION PREP

Assemble, do not argue. Deliver: (1) the time record sorted by date, with totals by timekeeper, phase, and claim; (2) a list of entries at risk (block entries, vague descriptions, late entries, clerical tasks, duplicated effort, time on unsuccessful unrelated claims) with a recommended cut or cure for each; (3) a billing-judgment summary of time written off; (4) a factor table setting record evidence beside each factor of the governing test; (5) the rate evidence still needed, including affidavits from other local attorneys on prevailing rates, since counsel's own affidavit may not be enough; (6) a draft attorney affidavit; and (7) the deadline question handed to deadline-computation. Choose the test by forum: the six state factors in circuit court; the two-step family court test (entitlement, then amount); the lodestar with the twelve Barber factors in federal court, with Local Civil Rule 54.02 (D.S.C.). The court must be given evidence on every factor; a gap on any factor is reported as a must-fix.

## Part Six: Authority leads (all [VERIFY])

State, amount: Jackson v. Speed, 326 S.C. 289, 486 S.E.2d 750 (1997) (six factors: nature, extent, and difficulty of the case; time necessarily devoted; professional standing of counsel; contingency of compensation; beneficial results obtained; customary legal fees for similar services); Baron Data Systems, Inc. v. Loter, 297 S.C. 382, 377 S.E.2d 296 (1989) (all six considered, none controlling). Family court: E.D.M. v. T.A.M., 307 S.C. 471, 415 S.E.2d 812 (1992) (whether to award); Glasscock v. Glasscock, 304 S.C. 158, 403 S.E.2d 313 (1991) (how much). Federal: Hensley v. Eckerhart, 461 U.S. 424 (1983); Barber v. Kimbrell's, Inc., 577 F.2d 216 (4th Cir. 1978); Robinson v. Equifax Information Services, LLC, 560 F.3d 235 (4th Cir. 2009); Fed. R. Civ. P. 54(d)(2); Local Civ. Rule 54.02 (D.S.C.). Ethics: Rule 1.5, RPC, Rule 407, SCACR; ABA Formal Opinion 512 (July 29, 2024) (hourly billing reflects actual time when a generative AI tool speeds the work). Read each on the source, record the date, and move it to VERIFIED only through the firm's gate.

## Part Seven: Case review, travel, and expenses

The rule against invented figures governs here with full force. A rate, a fee, a price, a distance, or a drive time is read from its source on the day it is used, and the source and date are recorded. None is stated from memory. Where no source can be reached, ask Fletcher for the figure and label it HIS FIGURE.

**Case review time.** Estimate by volume, not by feel. Count what must be reviewed: pages of documents, minutes of audio and video, number and length of transcripts, number of medical providers. Multiply by Fletcher's own pace from HISTORY (his past entries for similar review). If there is no history, ask him for a pace and label it PLANNING. Recorded audio and video cannot be reviewed in less than its running time; add time for notes. Give low, likely, and high, and enter the estimate under phase 1 or the phase the review serves.

**TRIP ESTIMATE.** The starting point is the office at 112 Wakefield Street, Greenville, unless Fletcher names another. Get the distance and drive time each way from a maps or directions tool for the day and hour of travel; if none is available, ask him. Report one-way and round-trip minutes and miles. Add the allowance he sets for parking, security, and waiting, and say that it is his allowance. Travel time goes in the time record as its own entries, one going and one returning, never folded into the hearing or deposition entry. Note in the report that some courts pay travel time at a reduced rate or cut it; the treatment in the forum is [VERIFY] before a petition claims it.

**Mileage.** Round-trip miles times the rate. The rate is the one in the client's fee agreement; if the agreement is silent, the current IRS standard business mileage rate read on irs.gov that day. Record the rate, its source, and the date.

**Lodging and meals.** For a past trip, the receipt. For an estimate, a current quoted rate for that city and those nights, or the federal per diem for the location read on gsa.gov as a benchmark, labeled as such. Count nights from the schedule: a hearing at or before mid-morning more than about two hours' drive away raises the question of a night before, and Fletcher decides it.

**Other costs.** Filing fees and motion fees, read from the court's current fee schedule. Service of process. Copying, as pages times the per-page rate in the fee agreement or the vendor's invoice. Postage and delivery, at actual cost. Court reporter and transcript charges. Records and medical-records fees. Expert, investigator, and mediator fees. Research and PACER charges if the agreement passes them on. Parking and tolls.

**The cost record.** Keep it as a second tab of the matter's time record. Columns: date; item; category; quantity and unit cost where they apply; amount; payee; phase; receipt on file, yes or no; and recovery class. Recovery class is one of three: TAXABLE COST, a lead under 28 U.S.C. § 1920 and Local Civ. Rule 54.03 (D.S.C.) in federal court or Rule 54(d), SCRCP in state court; FEE-STATUTE EXPENSE, an out-of-pocket expense claimed as part of the fee under the fee-shifting source; or CLIENT ONLY, chargeable to the client under the agreement but not claimed from the other side. Each class is [VERIFY] for the forum before a bill of costs or petition relies on it. An expense with no receipt is marked RECEIPT NEEDED and is listed as at risk in FEE PETITION PREP.

**COST ESTIMATE.** Lay the items in a table: item, quantity, unit cost, source of the unit cost, and low, likely, and high totals. For a whole matter, estimate by phase beside the TIME BUDGET, flag any category at 80 percent of its estimate, and at closing record estimate against actual so the next estimate rests on history. What the client is charged is governed by the fee agreement and Rule 1.5, RPC [VERIFY]; this skill reports the figures and does not decide the charge.