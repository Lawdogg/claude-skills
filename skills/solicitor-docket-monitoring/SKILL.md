---
name: "solicitor-docket-monitoring"
description: "Checks the SC Judicial Department's Public Index (Greenville, York, Spartanburg, and Cherokee Counties, plus any other county with a matter) for new docket events on Fletcher's criminal matters in General Sessions and Magistrate/Summary Court, calendars them, and produces a daily briefing."
---

Base directory for this skill: read this file in full before running the check; it is the whole procedure.

# Solicitor Docket Monitoring: South Carolina Public Index

**Version:** 2026-12-09. Named matters moved out of this file and into the
docket roster record, so the skill carries the procedure only and names no
client. Previous: 2026-11-13 (roster rule changed at Fletcher's direction:
every criminal matter found in Claude Projects, the email notifications, the
Outlook calendar, NEOS, or the public dockets of Greenville, York,
Spartanburg, and Cherokee Counties is treated as active). Bump this line (today's date plus a one-line
note on what changed) whenever this file's substance is revised.

## What this is and why it's separate from the mailbox scan

The `legal-notice-monitoring` skill scans Fletcher's mailboxes for notices
that arrive by email. This skill instead goes to the source: the South
Carolina Judicial Department's public docket system, which is where each
county's Solicitor's Office posts General Sessions and Magistrate/Summary
Court case activity whether or not anyone emails Fletcher about it. The two
are complementary: a case can show a new trial roster entry here days
before (or without) any mailbox notice ever going out.

## The source system

Every South Carolina county publishes to the same underlying "CMSWeb"
Public Index system (footer reads "CMSWeb © South Carolina Judicial
Branch"), searchable by party name, with a case detail view that has
Case Parties/Charges/Sentencing/Associated Cases/Actions/Financials/Bonds
tabs. The Actions tab is the docket: Name, Description (the filing or
event), Type, Begin Date, Completion Date, and a Documents column. This
single search covers BOTH General Sessions and Magistrate/Summary/Municipal
Court for that county, so there is no need to query them separately.

Most counties are hosted at the generic address
`https://publicindex.sccourts.org/<county>/publicindex/` (lowercase county
name, no spaces, for example `.../cherokee/publicindex/`, `.../york/publicindex/`,
`.../pickens/publicindex/`). A few counties run their own branded instance
of the same software instead: Greenville County is at
`https://www2.greenvillecounty.org/scjd/publicindex/` (this does NOT also
cover Pickens. Pickens, despite sharing the 13th Circuit with Greenville,
is a separate County Agency search and lives at the generic
`publicindex.sccourts.org/pickens/publicindex/` address, confirmed
2026-09-14); Charleston County is at
`https://jcmsweb.charlestoncounty.org/PublicIndex/`. When adding a new
county to the roster, confirm its address from the SC Judicial
Department's case-records-search page (sccourts.org, search "Case Records
Search") rather than guessing the generic pattern. It lists every
county's actual link and shows which have their own branded host. Spartanburg
County joined the roster on 2026-11-13; confirm its address this way on
the first run.

Every instance requires a real browser (ASP.NET WebForms with postback
search and a first-visit disclaimer gate); plain WebFetch tools cannot
submit the search form. Run this check using the built-in browser
(`mcp__remote-devices__Claude_Browser__*` tools) when a device is linked,
or Claude in Chrome otherwise. If neither browser is reachable when the
check is due, say so plainly in that day's briefing rather than skipping
silently. A missed cycle is a gap the next one should call out, not paper
over.

Greenville County separately also posts Magistrate trial-roster PDFs in a
plain directory listing at
http://www.greenvillecounty.org/apps/DirectoryListings/MagistratesDockets/default.aspx
(folders: Greenville Docket(s) → four summary courts; Pickens Docket(s) →
flat file list), reachable by plain WebFetch using the `RecLoc` query
parameter (URL-encode backslashes and parentheses). Treat this as a
fallback cross-check for Greenville-area magistrate trial-week PDFs only,
not the primary source. The Public Index case-level Actions tab is more
precise, covers General Sessions too, and generalizes to every county. The
login-gated Defense Attorney Docket systems some counties offer (e.g.
greenvillecounty.org/apps/DefenseAttorneyDocket, behind ATTORNEY LOGIN) may
hold richer case notes but are not used by this automated check. They are
available if Fletcher wants to check one himself.

## The roster: who gets checked

Standing rule, set by Fletcher on 2026-11-13: every criminal matter that
appears in any of the sources below is treated as active and is checked. A
matter stays on the roster until Fletcher says to take it off. A closing
status on the docket is reported to him and does not remove the matter.

Home counties, checked every run: Greenville, York, Spartanburg, and
Cherokee. A matter found in another county is added with its county and
checked there as well.

Sources, read at the start of every run to rebuild the roster:

1. Claude Projects. Every project in Fletcher's project list whose name or
   contents show a criminal matter (State v., a charge, a warrant or
   indictment number, General Sessions, magistrate, or municipal court).
2. Email notifications. Both firm mailboxes, through
   `legal-notice-monitoring`'s scan: any notice from a solicitor's office,
   General Sessions, a magistrate or municipal court, or a clerk that names
   Fletcher as defense counsel.
3. The Outlook calendar. Any criminal court event (roll call, bond hearing,
   preliminary hearing, plea, trial term, roster) from the past 90 days
   forward.
4. The Public Index in the four home counties. Search by each defendant
   name gathered from the other sources; a defendant with a case in one
   home county is searched in the other three.
5. NEOS. This skill cannot open NEOS. Use any NEOS matter list or export
   that Fletcher or Loretta supplies, and when none has been supplied in
   the last 30 days, ask for one in the briefing.

Record each matter with the defendant's name, county, court, case numbers,
the source that put it on the roster, and the date added. Where a source
names a criminal matter without a county or case number, list it in the
briefing as "roster matter, county to confirm" and search the four home
counties for it.

### Where the roster is kept

The roster itself is not kept in this file. Defendant names, case numbers,
counties, and the status found at each check live in the docket roster
record in Claude's memory (`/areas/criminal-docket-monitoring.md`, also
called the docket roster or the solicitor docket roster). This file is the
procedure only. It names no client, so it can be backed up or shared
without carrying client information. Do not write a defendant's name or a
case number into this file.

At the start of every run, read the docket roster record first, then read
the sources above to find anything new. At the end of every run, write the
results back to that record: each matter checked, its status, any new
matter added, and anything still unresolved. If the roster record cannot be
read, say so at the top of the briefing and rebuild the roster from the
sources above for that run.

A matter the docket shows as disposed or closed stays on the roster under
the 2026-11-13 rule and is checked again. If the docket still shows a
matter disposed and nothing new has been filed, say so in the briefing and
ask Fletcher once whether to take it off the roster. Do not ask again in
later briefings unless something on the docket changes.

When the roster changes, report the additions in the briefing and record
them in the docket roster record. The skill file does not change when the
roster does.

## Running the check

For each roster matter: open that county's Public Index, search by the
defendant's last name (and first name if the last name is common) with
Party Type set to Defendant, Court Type "All Courts." Open the specific
case number(s) on the roster (or any new case number under the same
defendant name in that county's General Sessions or Summary Court that
looks related). On the case detail view, check:

- **Status** (top of the case header). If it has changed since the last
  check (e.g., Active/Pending → Disposed/Dismissed, or a new companion
  case appeared), this is the single most important thing to surface.
  Report it even before getting to individual docket entries.
- **Actions tab**. Each row has Name, Description ("Roster Publication
  Sent," "Preliminary Hearing Scheduled w/ Notices," "CP Jury Trial,"
  "Bond Hearing," etc.), Type (Filing/Action/Motion), Begin Date,
  Completion Date, and Documents. Compare against what's already on
  Fletcher's calendar (see dedup below) rather than against a remembered
  "last checked" timestamp. The Actions list is small enough to re-read in
  full every cycle.
- Treat as a genuine docket **event** (something with a date Fletcher
  needs to be somewhere or do something) any entry whose Description
  contains a roster, hearing, trial, docket, or appearance term: "Roster
  Publication," "Trial," "Hearing," "Preliminary," "Bond Court," "Show
  Cause," "Jury Strike," "Status Conference," "Sentencing." Ordinary case
  filings (a motion filed, a notice of appearance, a bond fee) are logged
  in the briefing as case activity but do not by themselves get a calendar
  entry unless they carry their own date.

## Dedup before creating a calendar entry

Before creating any calendar entry, search the fsmith@piedmontlegal.com
Outlook calendar for an existing event matching the same matter, court, and
date/time, the same discipline `legal-notice-monitoring` uses for mailbox
notices. Only create a new entry the first time a docket event is found; on
later cycles, confirm the existing entry is still correct rather than
duplicating it. If a roster/trial date on the docket has changed from what's
on the calendar, update the calendar entry and note the change in the
briefing as a discrepancy, rather than adding a second entry.

## Calendar entry required for every genuinely new docket event

Create the event on the fsmith@piedmontlegal.com Outlook calendar with:
matter name (State v. [Defendant]), event type (trial, roster publication,
hearing, etc.), date and time if given (roster publications often name a
week, not a specific time; calendar it as an all-day event for that week
or the term's start date, noted as approximate), court/agency and county
(e.g. "York County General Sessions" or "West Greenville Summary Court"),
case number, and a reminder for Fletcher to begin preparation at least five
days before the event (the same five-day rule `legal-notice-monitoring`
applies to mailbox notices). Hand any actual deadline computation (a
response or filing deadline rather than just an appearance date) to the
`deadline-computation` skill.

## Escalation

Escalate immediately, not on the next cycle, when: a roster matter's Status
flips to Disposed/Dismissed/some other closing status without Fletcher
having said the matter was resolved; a new trial or hearing date falls
inside the five-day lead time; or a docket entry looks like it sets an
imminent deadline (e.g., a short-fuse motion response window) rather than
just an appearance date.

## What this can't see

This only reaches what each county's public Index and (for Greenville) the
Solicitor's public directory listing publish. It does not reach: NEOS
(a person has to supply the matter list);
login-gated Defense Attorney Docket systems (richer case notes, may exist
before they hit the public Index); anything served on Fletcher by mail,
hand delivery, or announced in open court (that's still
`legal-notice-monitoring`'s job once it reaches a mailbox, or needs a human
to log it directly); and matters where Fletcher isn't counsel of record
(this only helps with his own active representations).

## Daily briefing content

Each run's briefing covers: any Status change on a roster matter (reported
first, prominently); genuinely new docket events found and the calendar
entries created from them; anything due for its five-day reminder in this
window; any escalations sent this cycle; any discrepancy between the
docket and what's on the calendar or in project memory; every matter added to the
roster this run and the source that put it there; whether a NEOS matter
list is needed; and, if the browser tools
weren't reachable, a plain statement that this cycle could not run and why.
If nothing changed, say so briefly rather than staying silent.

## Relationship to other standing work

Complements `legal-notice-monitoring` (mailbox notices, all forums,
12-hour cycle) and is separate from the firm's morning briefing. The
`deadline-computation` skill does the actual deadline math once a docket
entry sets one. Runs once daily on a schedule; can also be run on demand by
asking for the solicitor docket check.