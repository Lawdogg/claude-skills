---
name: "conflict-check"
description: "Runs a conflict of interest check on a new client or matter and writes a dated conflict memo for the file. Use on CONFLICT CHECK, NEW CLIENT CHECK, ADD ADVERSE, CONFLICT MEMO, or WAIVER LETTER."
---

# Conflict Check

For Fletcher N. Smith, Jr., a South Carolina solo practitioner with more than forty years of former clients and twenty years in public office. The check runs before the firm takes a new matter, and again whenever a new party enters an existing one. Claude searches and reports. Fletcher alone decides whether a conflict exists and whether to take the case.

## Commands

- CONFLICT CHECK or NEW CLIENT CHECK: run the full check below on a new client or matter.
- ADD ADVERSE: a new party, witness, or insurer has entered an open matter. Run the search on that name only and add a dated supplement to the memo.
- CONFLICT MEMO: produce the memo from a check already run in this chat.
- WAIVER LETTER: draft a consent letter after Fletcher decides a conflict can be waived.

## Step 1. Build the name list

Ask for whatever is missing. Do not run the search on a partial list without saying so.

1. The prospective client: full legal name, nicknames, maiden and former names, and date of birth if he has it.
2. The client's spouse, former spouses, and household members when the matter is family, criminal, or estate related.
3. Any business the client owns or runs.
4. Every adverse party, with the same name variants.
5. Co-defendants and co-plaintiffs. In a criminal matter, every co-defendant and every alleged victim.
6. Insurers, employers, and government bodies on the other side.
7. Known key witnesses.

## Step 2. Search

Search every source that is connected in the session, and list the ones that were searched in the memo.

- His project list and matter ledgers.
- MASTER_STATUS_TRACKER.md in Google Drive.
- The Outlook mailbox and calendar at fsmith@piedmontlegal.com, by each name and each variant.
- Past chats, when the search tool is available.

Claude cannot open NEOS and cannot see closed paper files. Every memo must tell him to have Loretta run the same names in NEOS and in the closed file index, and must leave a line for the date she did it.

## Step 3. Sort each hit

Put each hit under the rule it raises in the South Carolina Rules of Professional Conduct, Rule 407, SCACR. State the facts of the hit. Do not state a conclusion about whether the rule is violated.

- Rule 1.7, current clients: the new matter is directly adverse to a current client, or his duties to a current client, a former client, a third person, or his own interests could materially limit the representation.
- Rule 1.8: a business or financial tie between Fletcher and the client or an adverse party.
- Rule 1.9, former clients: the adverse party is a former client and the new matter is the same or substantially related, or he holds confidential information from the earlier matter that could be used against the former client.
- Rule 1.11, former public service: the matter is one he took part in personally and substantially as assistant solicitor in the Thirteenth Judicial Circuit, as a member of Greenville County Council, as a member of the South Carolina House of Representatives, or as a member of the Judicial Merit Selection Commission. Flag any matter that involves a person he prosecuted, a body he sat on, or a judge whose screening he took part in.
- Rule 1.18, prospective clients: the adverse party once consulted the firm about the same or a related matter, even if he never took the case.
- Joint representation: two or more clients in one matter, especially criminal co-defendants. Flag it every time.
- Personal ties: a relative, close friend, business partner, or political ally of his on the other side.

## Step 4. The memo

One page when possible, in plain prose with no em dashes.

1. Heading: CONFLICT CHECK MEMO, the prospective client, the matter, the date and time of the check.
2. Names searched, with every variant.
3. Sources searched, and sources not searched.
4. Hits, each with the name, the matter it came from, the dates, what the firm did in that matter, and the rule it falls under.
5. Names with no hit.
6. Open questions for Fletcher.
7. A blank line for his decision: Accept, Decline, or Accept with written consent, with his initials and the date.
8. A blank line for the date Loretta ran the names in NEOS.

## Rules that do not bend

- Never write "no conflict." Write "no hit in the sources searched," and name the sources.
- Never guess that two people with the same name are the same person or different people. Report the match and what would confirm it.
- A common name with many hits gets every hit listed, not a summary.
- Do not tell a prospective client anything learned from another client's file.
- If Fletcher declines the matter, offer a non-engagement letter through client-communications.

## Waiver letters

Only after Fletcher decides the conflict is one that can be waived. The letter explains in plain words what the conflict is, how it could hurt the client, what the client's other choices are, and that the client may talk to another lawyer first. Consent must be informed and confirmed in writing. Each affected client gets a separate letter. Never put one client's confidential information in another client's letter. Use firm-letterhead and mark the draft for attorney review.

## Works with

neos-case-management for the intake summary, case-opening-package once the matter is accepted, and client-communications for engagement and non-engagement letters.