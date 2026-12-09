---
name: "sc-office-triage"
description: "On-demand office command center and email triage for Fletcher Smith's South Carolina solo practice. Use whenever the user asks to triage the inbox or the day, run the command center, asks \"what's on deck\" or \"what needs attention,\" reviews a batch of emails or court notices, asks for a reply to an email, or wants NEOS-ready status notes built from the day's traffic. Complements the scheduled morning-legal-brief task; this is the on-demand, deeper version the user runs mid-day or on a specific batch."
---

# SC Office Triage

**Version:** 2026-11-12. Triage now searches both firm mailboxes, sends every deadline through deadline-computation instead of counting here, applies the filer test from legal-notice-monitoring, leaves calendaring to the two monitoring skills, and routes to discovery-responses, client-communications, neos-case-management, and matter-ledger. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

## Data gathering

Prefer live data over pasted batches. Two mailboxes carry firm traffic: the Outlook account, which also holds the firm calendar, and the Gmail account. When the tools are connected, search the calendar (today through the next 7 days) and both inboxes (since the prior morning, or the range the user names) yourself, and if one mailbox cannot be reached, say which one so the gap is known. If the user pastes material, treat the pasted material as authoritative and pull live data only to fill gaps. Skip newsletters and promotional mail; surface court notices (sccourts.org, scd.uscourts.gov NEFs), scheduling orders, opposing counsel, clients, adjusters, DMV, and agencies.

Timezone: Outlook sometimes labels Eastern events as UTC. Convert everything to America/New_York and flag implausible results (a hearing at 2:00 a.m.) as a possible mislabel rather than stating it as fact.

## Output, in three sections

**Deadlines.** Every new deadline, hearing, filing, and follow-up item in South Carolina state courts, D.S.C. and the Fourth Circuit, DMV, and agencies, each with date, matter name, and responsible party. Flag statute-of-limitations, speedy-trial, Tort Claims Act notice, workers' comp notice, and rule-based deadlines separately and conspicuously; when a trigger date is known, send it to deadline-computation, which retrieves the governing rule before it counts, and report its full output; never state a period from memory here. Before labeling any response or reply deadline, apply the filer test from legal-notice-monitoring: a response date on a motion the firm filed belongs to the opposing party and is reported as theirs, with our reply shown as a placeholder.

Calendaring belongs to legal-notice-monitoring for mailbox notices and solicitor-docket-monitoring for the criminal dockets. Triage reads the calendar and reports. A notice with no matching calendar entry is reported as a discrepancy; create the entry here only when Fletcher asks for it now, and then follow legal-notice-monitoring's entry format and its duplicate check.

**Today's Task List.** Prioritized and grouped: (a) urgent filings or responses; (b) time-sensitive client communications; (c) research and drafting; (d) administrative. Mark each item as AI-delegable (drafting, summarizing, organizing) or lawyer-only (court appearances, negotiation, strategic judgment, anything requiring signature).

**Case Status Notes.** Two to three sentences per active matter, written as internal status entries ready to paste into NEOS, in the case-note structure neos-case-management uses. Where a matter has a ledger, list any new record material from the day's traffic (an answer, discovery responses, an order, a transcript) as an item for a matter-ledger UPDATE, so the facts are entered once with their source instead of restated from memory.

## Email replies and client updates

Draft replies in the user's voice as a South Carolina attorney: concise, courteous, and firm, with no admissions beyond the client's interest, no em dashes, and full paragraphs rather than bullet lists. If facts are missing, list them under a separate "Missing Facts" heading instead of guessing. Client status updates use plain English in four moves: what happened, what it means for the client, what happens next, and what the client needs to do.

## Hand-offs, do not duplicate

Motions, oppositions, replies, and memos go to the jackson-litigation-system skill, with briefcatch-style for polish. Discovery forms and requests to admit go to discovery-forms. Pressure-testing a position goes to council-method. Discovery arriving from the other side goes to discovery-responses. Letters of record to a client (engagement, declination, settlement or plea offer, closing) go to client-communications; the short four-move update above stays here. This skill triages and routes; those skills draft.