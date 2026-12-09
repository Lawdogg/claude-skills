---
name: "legal-notice-monitoring"
description: "Use when scanning firm mailboxes for legal notices (hearings, depositions, dockets, agency and code-enforcement matters), building or checking the daily notice briefing, confirming a notice made it onto the firm calendar with its attorney reminder, or escalating an emergency notice outside the normal cycle."
---

# Legal Notice Monitoring

**Version:** 2026-11-13. Em dashes removed; no change of substance. Previous: 2026-11-12. Added "Whose deadline is it": identify the filer on every NEF or docket entry before labeling a deadline, so a response deadline on Fletcher's own motion is logged as the opposing party's deadline with a reply placeholder, not as ours. Human-corrected entries are no longer flagged as discrepancies. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

## Scope, window, and cadence
Scan the firm's mailboxes every 12 hours, checking a rolling 30-day window each time rather than only what arrived since the last cycle. This is deliberate, so a cycle that missed something has another chance to catch it. Confirmed and connected: fnsmith@bellsouth.net (Gmail) and fsmith@piedmontlegal.com (Outlook/Microsoft 365). loretta@piedmontlegal.com is a real firm mailbox, but this account does not yet have delegate access to it, as confirmed by a direct test against the Outlook connector's mailboxOwnerEmail parameter, which returned a permissions error rather than a not-found error. To add her mailbox: the firm's Microsoft 365 admin needs to grant fsmith@piedmontlegal.com delegate (Full Access or Mail.Read.Shared) permission on her mailbox, or set her mailbox up as a shared mailbox with that account as a member. That is done in the Microsoft 365 admin center or Exchange admin center, not from inside a Cowork session. No new connector or authorization from Loretta herself is needed once that permission is granted. Each cycle, retest whether her mailbox is reachable and start including it automatically the moment it is, noting in that cycle's briefing that it just came online.

## What counts as a notice
Deposition notices, hearing notices, court rosters and dockets, and notices from: federal court, administrative agencies (including SCDMV/OMVH implied-consent hearings), circuit court, court of common pleas, general sessions, municipal court, magistrate court, probate court, family court, and appellate courts (SC Court of Appeals and SC Supreme Court), and code enforcement. Treat this list as a floor, not a ceiling: anything that looks like it is setting a date or a deadline gets classified and logged, even when it doesn't fit neatly into one of these categories.

## Dedup before creating a calendar entry
Because the scan re-checks a rolling 30-day window every cycle, the same notice will come up again and again. Before creating any calendar entry, search the calendar for an existing event matching the same matter, court/agency, and date/time. Only create a new entry the first time a notice is found; on later cycles, confirm the existing entry is still there and correct rather than duplicating it. If an entry looks wrong or is missing when it should be there, flag that as a discrepancy in the briefing rather than silently fixing or duplicating it. An entry whose body contains a "CORRECTED [date]" note has been fixed by a person: treat it as the authoritative version, match against it in dedup even if its subject differs from what this skill would have written, and never revert it or report it as a discrepancy.

## Calendar entry required for every genuinely new notice
Create a calendar event on the fsmith@piedmontlegal.com Outlook calendar with: matter/case name, event type, date and time, court or agency, and any preparation notes the notice itself supplies. Record how the notice arrived (email, letter, other) and the date it was logged.

## Whose deadline is it
A docket entry or NEF that says "Response to Motion due by [date]" sets a deadline for whoever did NOT file the motion. Before labeling any response, reply, or briefing deadline, read the filer line of the NEF ("filed by ...") and the document description, and decide whose deadline it is.

If the motion or paper was filed by Fletcher Smith or the firm (look for "filed by Smith, Fletcher," his name as counsel, or a party he represents as the movant), the response date belongs to the opposing party. Log it with a subject of the form "[Caption] - Defendants' (or Opposing Party's) Response to Our [Motion] Due," importance normal, Show As free, and no five-day prep note. In the body, state plainly that nothing is due from us on that date and that the entry exists so the docket gets checked for an opposition. Then create a separate tentative entry titled "PLACEHOLDER: [Caption] - Our Reply re [Motion] (if opposed)," dated by the deadline-computation skill from an assumed service on the opposing party's last day, with a note that the date moves earlier if they file sooner and that the entry should be deleted if nothing is filed.

If the motion was filed by another party, the response deadline is ours: label it "Our Response to [Party]'s [Motion] Due," importance high, with the five-day prep note.

If the filer cannot be determined with confidence (filer line missing, joint filing, or a party Fletcher does not represent appearing on our side), do not guess. Create the entry labeled "Response Deadline - FILER UNCONFIRMED, CHECK DOCKET" and list it under unclassified items in the briefing.

The same test applies to reply deadlines, objections to a magistrate judge's Report and Recommendation, responses to objections, and any other deadline the docket text attaches to a filing: the deadline runs against the party responding to that filing, not the filer.

## Five-day rule and deadline math
For an ordinary hearing notice, the calendar entry carries a reminder for the responsible attorney to begin work on the matter at least five days before the event. Where a notice sets a response or filing deadline rather than just an event date, hand the actual deadline computation to the deadline-computation skill rather than approximating it here, because the counting rules differ by forum, and this skill's job is to catch and classify the notice, not calculate the exact governing date.

## Emergency escalation
A notice is emergency, not ordinary-cycle, when it is marked emergency, expedited, ex parte, or show cause; when it involves a TRO, injunction, bond, or detention; or when the event date already falls inside the five-day lead time, so the standard reminder cannot be honored. Escalate the moment it's found, not on the next cycle or the next briefing: notify the responsible attorney directly and immediately, naming the date and why it was flagged emergency. Do not re-escalate a notice already escalated in a prior cycle; the dedup check covers this too.

## Redundancy: automated entry, human confirmation
Every genuinely new notice gets a calendar entry created directly, and is also listed by name in an emailed briefing to Ms. Loretta (loretta@piedmontlegal.com, attorney cc'd) for her to confirm or enter independently. Two entries converging on the same event is the point, not a defect. If the automated entry and Loretta's independent one disagree, flag the conflict for a human to resolve rather than silently keeping either one.

## What this can't see
This process only reaches what comes through the connected mailboxes. A notice served by letter, fax, hand delivery, or announced in open court still needs the same calendar entry and five-day rule applied, but a person has to log it. Whoever receives a notice by any other channel should say so explicitly so it gets the same treatment.

## Daily briefing content
Each cycle's briefing (emailed to Loretta, attorney cc'd) covers: genuinely new notices found this cycle, the calendar entries created from them, anything due for its five-day reminder in this window, any emergency escalations sent this cycle, whether Loretta's mailbox came online this cycle, any discrepancy between what should be on the calendar and what's actually there, and anything found but not classified with confidence, flagged for a human look rather than guessed at. If nothing new was found, send a short briefing saying so rather than staying silent.

## Relationship to other standing work
The deadline-computation skill does the actual deadline math once a notice is classified here. This runs on its own 12-hour cycle, separate from the firm's existing morning briefing.