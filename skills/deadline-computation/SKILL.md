---
name: "deadline-computation"
description: "Computes litigation deadlines from a triggering event and returns the date with its governing rule, its counting method, and every adjustment shown. Handles the divergent counting regimes across South Carolina state court (civil and criminal), federal court, the appellate rules, and workers' compensation. Use whenever a deadline needs to be calculated, verified, or calendared; whenever a scheduling order, summons, complaint, warrant, bond hearing, sentence, discovery set, order, or notice arrives; whenever the user asks when something is due, how long he has, or whether a date is right; and whenever building or auditing a deadline register. Trigger broadly on due date, deadline, calendar, how many days, response time, statute of limitations, Rule 40(j) restoration, appeal period, and \"when do I have to.\""
---

# Deadline Computation

**Version:** 2026-12-09 (rev 2). The Rule 40(j) year runs from the date the judge signed the order striking the claim, per Fletcher. Rev 1 the same day added the Rule 40(j) restoration clock to the jurisdictional dates, at Fletcher's direction. Previous: 2026-11-13. Em dashes removed from the output template; no change of substance. Previous: 2026-11-10. Added the South Carolina criminal regime (General Sessions, magistrate, and municipal courts), with periods checked on that date. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

Calendar failure is the largest single category of malpractice claims in litigation. The math is mechanical, which is why it should never rest on memory, and which is why every computation produced here shows its work rather than announcing a date.

## The non-negotiable rule of this skill

Never state a deadline period from recall. Retrieve the governing rule or statute, or require the user to supply it, before computing. Where Midpage or CourtListener is available, pull the rule text. Where it is not, state the period you believe applies, mark it explicitly as unconfirmed, and instruct that it be checked before calendaring.

The counting method may be stated from `references/counting-rules.md`, which is verified, but the length of the period comes from the rule itself.

## Output format

Every computation returns all of this. A bare date is not an acceptable answer.

```
DEADLINE COMPUTATION
Triggering event: [what happened] on [date, day of week]
Governing authority: [rule or statute], [confirmed / UNCONFIRMED, verify]
Period: [n days], [calendar days / intermediate weekends excluded]
Forum: [SC state civil / SC criminal / federal / appellate / workers' comp]

Count:      Day 1 = [date]  (day after trigger)
            Raw day [n] = [date, day of week]
Adjustments: [weekend or holiday rollover, mail service addition, or none]
Mail rule:   [applied under X / not applicable, with reason]

DUE: [date, day of week]
Working deadline: [date]
Warning: [date]
```

## The counting sequence

Exclude the day of the triggering event. Counting begins the following day.

Determine whether intermediate weekends and holidays are excluded, which depends on the forum and the length of the period. This is where the forums diverge and where errors cluster. See the reference file.

Count to the raw last day. Include it unless it falls on a Saturday, Sunday, or a state or federal holiday, in which case the deadline rolls to the next day that is none of those.

Apply any addition for service by mail, which exists in some forums and not others. Confirm rather than assume.

## The divergence that catches people

South Carolina and federal practice count short periods differently, and a lawyer who works in both will eventually apply the wrong one.

Under SCRCP 6(a), when the period prescribed is less than seven days, intermediate Saturdays, Sundays, and holidays are excluded from the count. A five-day period in state court is therefore five business days, which on a week containing a holiday can run nine or ten calendar days.

The federal rule was amended in 2009 to count every day for every period regardless of length, with the rollover applying only to the last day. A five-day federal period is five calendar days.

Whenever a period of fewer than seven days appears, state the forum explicitly and show the exclusion or its absence in the count. Never carry a state computation into a federal matter or the reverse.

## South Carolina criminal regime

Applies to General Sessions, magistrate, and municipal court matters; criminal-practice-sc keeps the same list in its ledger. Federal criminal cases are not covered here; say so and retrieve the Federal Rules of Criminal Procedure before computing.

**Counting.** No time-computation rule was located in the South Carolina Rules of Criminal Procedure when this section was built (November 10, 2026). Until one is confirmed, count conservatively: exclude the trigger day, count every calendar day, and calendar the raw last day as the due date. If the raw last day falls on a weekend or holiday, file the business day before; do not rely on a rollover. Never apply SCRCP 6(a)'s exclusion of intermediate weekends or Rule 6(e)'s mail addition to a criminal period. For the appellate steps that follow a criminal judgment, the SCACR counting rule in the reference file governs, still with no mail addition.

**Periods.** Each was checked on November 10, 2026 against the source named. The SCRCrimP text itself was read through appellate opinions quoting it, Court Administration forms and memoranda, and secondary reproductions, because the rule text on sccourts.org was not reached; read the official text once before relying on any period in a filing.

| Trigger | Act and period | Authority and status | Character |
| --- | --- | --- | --- |
| Notice of right at bond hearing (or first appearance) | Request preliminary hearing in writing within 10 days of notice; hearing held within 10 days of request | SCRCrimP 2(a), (b); Court Administration form SCCA 512 states the 10 days. S.C. Code 22-5-320 gives a 20-day demand period; which controls is unsettled, so use 10 | Right is lost if missed; no hearing after indictment |
| Arrest | Warrant to clerk within 15 days; clerk to solicitor within 2 business days | SCRCrimP 3(a), (b) | Tracking only |
| Solicitor's receipt of warrant from clerk | Indict, dismiss, or take other written action within 90 days; successive 90-day extensions on a good-cause order | SCRCrimP 3(c), (d) | Not jurisdictional (State v. Culbreath, 1984); remedy is contempt; record of delay |
| Defendant's Rule 5 request served | State responds within 30 days unless the court orders otherwise | SCRCrimP 5(a)(3) (secondary reproduction) | Enforce by motion |
| State's written alibi request | Defendant serves notice within 10 days or as the court directs; State responds within 10 days after, and at least 10 days before trial | SCRCrimP 5(e) (secondary reproduction) | Exclusion risk |
| Intent to rely on insanity or guilty but mentally ill | Notice within 10 days or as the court directs | SCRCrimP 5(f) (secondary reproduction; confirm the trigger) | Exclusion risk |
| Imposition of sentence in General Sessions | Post-trial motions within 10 days | SCRCrimP 29(a), as quoted by the Court of Appeals | Jurisdictional: the court loses authority after 10 days (State v. Campbell, 2008) |
| Imposition of sentence | Serve notice of appeal within 10 days; a timely 29(a) motion stays the time, which then runs from receipt of written notice of entry of the order deciding it | SCACR 203(b)(2) | Jurisdictional |
| Service of notice of appeal | File with the lower court clerk and the appellate clerk within 10 days after service | SCACR 203(d) (secondary reproduction) | Jurisdictional in effect; confirm |
| Actual or diligent discovery of new evidence | Motion for new trial within one year | SCRCrimP 29(b) | Jurisdictional |
| Sentence in magistrate court | File notice with the circuit clerk and serve the magistrate and the prosecuting agency within 10 days | S.C. Code 18-3-30(A); applies to the State as well (State v. Huggins, Ct. App. 2022) | Jurisdictional |
| Sentence in municipal court | Notice of appeal within 10 days | S.C. Code 14-25-95 [UNCONFIRMED: retrieve the current text] | Jurisdictional |
| Order disposing of an appeal from magistrate or municipal court | Post-trial motions within 10 days after receipt of written notice of entry | SCRCrimP 29(a) (secondary reproduction) | Jurisdictional |
| Entry of conviction, or sending of the remittitur after appeal | PCR application within one year; separate one-year periods for a new retroactive standard and for after-discovered facts | S.C. Code 17-27-45(A) to (C) | Limitations period |

**Cascades in a criminal case.** A bond hearing generates the preliminary hearing request date. An arrest generates the Rule 3 transmittal and 90-day tracking dates. Service of the Rule 5 request generates the State's response date and a follow-up date for a motion to compel. A sentence generates, in one operation, the Rule 29(a) date, the notice of appeal date, the appellate filing date, and the PCR date, with a note that a Rule 29(a) motion moves the appeal clock. Compute and calendar the whole family and say so.

## Cascading deadlines

A single event usually generates a family of dates, and computing only the one asked about is how the others get missed. When a triggering document arrives, compute the whole family and say so.

A scheduling order generates the discovery cutoff, expert disclosure dates, dispositive motion deadline, mediation deadline, pretrial submissions, and the trial date. A complaint served generates the answer, any Rule 12 motion, and the initial disclosure obligations. A complaint filed generates the service window. An adverse order generates post-trial motion deadlines and the appeal period, and the interaction between them is where appeals are lost. A discovery set served generates the response date, the objection deadline, and the supplementation checkpoints.

## Jurisdictional dates get different treatment

Limitations periods, notice requirements, and appeal periods are not ordinary deadlines. They are not extendable, and missing one ends the claim rather than delaying it.

For these, compute the date, then compute it a second time independently, and say in the output that the double computation was performed. Set the working deadline at least a week before the true date and the warning at thirty days. Flag in the output that the date is jurisdictional and requires independent confirmation by the lawyer before it is relied on.

The Rule 3(a) service window deserves standing attention in this practice. Filing tolls the statute only if service follows within one hundred and twenty days. Whenever a complaint is filed, compute and calendar the service date in the same operation, without being asked, and say that you have done so.

The Rule 40(j) restoration clock gets the same standing attention. When a claim is struck from a state court docket under Rule 40(j), SCRCP, compute in the same operation, without being asked: the days of the limitations period left on the date stricken; the one-year date from the date stricken; a working date for filing the motion to restore 60 days before the one-year date and a warning 120 days before; and, once the claim is restored, the new last day, which is the restoration date plus the days that were left. The date stricken is the date the judge signed the order striking the claim, by Fletcher's rule set 2026-12-09, and the one-year date is one year after that signature date. Do not count from the date the parties signed the consent, the date the order was filed, or the date it was served. Take the date from the judge's signature on the signed order itself, not from a letter, a docket entry, or a calendar note, and if the signed order is not in hand, say the date cannot be computed yet. State which adverse parties consented in writing, because tolling under the rule runs only as to consenting parties, and flag any party who did not. Read the current text of the rule before relying on the result. The rule works as a tolling provision and not as a deadline to restore, so a motion made after the year loses the tolling even if restoration is allowed; treat the one-year date as fatal. There is no equivalent in federal court. Enter the result in the matter ledger's limitations and restoration block.

## Register discipline

Every deadline enters the register with its triggering event, its authority, its computation, and three dates: due, working, and warning. Nothing jurisdictional is calendared in only one system.

When auditing a register, recompute rather than reread. The purpose of the audit is to catch a computation that was wrong when made, and rereading it will not.