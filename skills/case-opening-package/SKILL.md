---
name: "case-opening-package"
description: "Drafts the opening package for a new civil or criminal matter in one pass: letters of representation to insurers, clerks, and solicitors, HIPAA authorizations and medical records requests, first interrogatories and requests for production, and transmittal letters serving discovery. Use on OPEN CIVIL, OPEN CRIMINAL, LETTER OF REP, HIPAA, FIRST DISCOVERY, SERVE DISCOVERY."
---

# Case Opening Package

**Version:** 2026-12-09. First version, at Fletcher's direction. Bump this line with the date and a one-line note whenever the substance changes.

## What this skill is for

When a new matter comes in, the same first papers go out every time. This skill drafts all of them in one pass, from the intake facts in the project, so Fletcher reviews a finished package instead of asking for each piece. It drafts. It does not send, serve, file, or sign anything.

## Precedence

jackson-litigation-system governs drafting and controls any conflict. firm-letterhead governs every letter. litigation-document-profiles Profile 6 governs discovery requests and their strategy. discovery-forms supplies requests to admit and the authenticity forms; this skill does not redraft those. criminal-practice-sc Profile C4 governs the Rule 5 and Brady request. client-communications governs the engagement letter to the client, which is not part of this package. matter-ledger records what goes out, and deadline-computation computes every date. federal-practice-dsc and sc-court-filing-standards apply to federal matters and to anything filed. citation-verification governs every authority.

## Rules for every document

1. Draft from the record. Use the intake facts, documents, and ledger in the project. Where a fact is missing (a claim number, an adjuster's name, a provider's address, a date of service, a warrant number), put it in square brackets and list it at the end. Never invent a name, number, address, or date.
2. Word files. Every document is delivered as its own Word (.docx) file, named "[Client last name] - [what it is] - [recipient] - DRAFT - [date]". Letters go on the firm letterhead through firm-letterhead.
3. Nothing leaves the office from here. No document is sent, e-filed, served, or signed. Dates of service and signature lines are left blank for Loretta or Fletcher unless he gives them.
4. No contact with a represented person. Before any letter to a party, check the record for counsel. If the party has a lawyer, the letter goes to the lawyer. A letter to an insurance adjuster is proper; a letter to a represented defendant is not.
5. Statutes and rules are cited only when read. Do not cite a statute, regulation, or rule from memory in any letter or request. Read it in a research tool in the session, or bracket it as [CONFIRM CITE] and list it for Protege. Do not state a response period, a fee cap, or a limitations period from memory; send every date to deadline-computation.
6. The client signs authorizations. Never sign, initial, date, or fill a signature line for a client, a witness, or a notary.
7. Say what was not drafted and why. If a piece of the package does not apply, say so in one line instead of producing a hollow document.
8. Limitations first. Before drafting, check the matter ledger's limitations and restoration block. If it is missing, say so at the top of the reply and open it, because the opening package is when that clock should be written down.

## OPEN CIVIL

Produce the whole civil package in one pass, without stopping for approval between documents. Ask at most one question first, and only if the answer changes which documents are made (for example, whether suit has been filed). Otherwise draft and bracket.

### 1. Letters of representation

A separate letter to each recipient that applies:

- The at-fault party's liability insurer or adjuster. States that the firm represents the client, identifies the insured, the date and place of loss, and the claim number; directs all contact to the firm; asks for the claim file contact, written confirmation of coverage, and disclosure of the policy limits and any excess or umbrella coverage; asks for any recorded statement of the client and any photographs or estimates; and includes the preservation demand below. Makes no admission and no description of injuries beyond a general statement that the client was hurt and is treating.
- The client's own insurer. Notice of the claim and of representation; asks for a certified copy of the policy and declarations page; puts the carrier on notice of any underinsured, uninsured, medical payments, or personal injury protection claim the facts suggest; reserves all rights. Flag for Fletcher any notice or consent requirement the policy may carry before settling with the at-fault carrier.
- A governmental defendant or its insurer, when the defendant is a government body or employee. Draft the letter of representation only. Flag at the top of the reply, in plain words, that a claim against a government body may carry its own notice step and a shorter time limit, and send the question to deadline-computation and sc-civil-torts. Do not treat this letter as satisfying any statutory notice.
- A health plan, Medicare, Medicaid, or other payer with a possible lien, only when the record shows one. Notice of representation and a request for the lien or conditional payment amount. Flag Medicare and Medicaid for Fletcher's attention.
- The opposing party's counsel, when one has appeared. Notice of representation and a request that all contact go through counsel.

Preservation demand, used in the liability letter and as a stand-alone letter where the facts call for it: identify the specific things to be kept for this kind of case (for a vehicle collision: the vehicles, event data, dash camera, phone records, driver logs; for a premises case: video for the day of loss and a stated period before, incident reports, inspection and sweep logs, the object or surface itself; for a law enforcement case: body-worn and dash camera video, radio traffic, 911 audio, use-of-force and incident reports, jail video, canine records). State the date the duty to preserve arose if the record shows it.

### 2. HIPAA authorizations and medical records requests

For each provider in the record:

- An authorization for the client to sign, naming that provider, describing the records by date range and type, naming the firm as recipient, stating the purpose, and carrying an expiration and the client's right to revoke. Build it from the firm's own authorization form if one is in the project or the forms library. If none is on file, draft one and mark it [CONFIRM REQUIRED ELEMENTS] so Fletcher checks it against the regulation before first use.
- A records request letter to the provider's records custodian enclosing the authorization and asking for: complete medical records, itemized billing with codes, imaging on disc where there was imaging, and a records custodian's certification suited to admitting the records at trial (coordinate with discovery-forms). Ask for the charge for copies in advance. Do not state a statutory fee limit unless it has been read in the session.
- Separate requests for billing and for records when the provider keeps them in different offices.
- One tracking table: provider, what was requested, date sent (blank), date received (blank), cost, and whether the certification came back. This table goes into the matter ledger.

Special records (mental health, substance use treatment, HIV status, records of a minor) are flagged for Fletcher before any request is drafted, because they may need a different authorization.

### 3. First discovery

Only when suit is filed or about to be. Follow litigation-document-profiles Profile 6 for strategy and form.

- First interrogatories to each defendant, built from the claims and defenses in the pleadings: the standard identifying interrogatories the rule allows, then case-specific ones. Count them and state the count against the rule's limit, taken from the rule as read, not from memory.
- First requests for production to each defendant, each request tied to an element of a claim or a pleaded defense, with the insurance agreements, statements, photographs and video, incident reports, policies and training materials, and communications about the incident.
- A separate set for each governmental defendant.
- Requests to admit come from discovery-forms, not from here. Say whether an authenticity set is ready to go with the package.
- A short internal note listing what each request is meant to prove, for the proof matrix.

### 4. Transmittal letter serving discovery

A letter to opposing counsel for each set served: what is enclosed, by title; the method of service, left for Loretta to confirm; a statement that responses are due as the rules provide, with no date stated unless deadline-computation has computed it; an offer to discuss scope or a protective order; and a request for dates for depositions where Fletcher wants them. Include a certificate of service with the date and method blank. One paragraph, courteous, no argument.

### 5. Letter to the clerk of court

When something is being filed on paper or a courtesy letter is wanted: identifies the case, lists the enclosures, asks for a clocked copy back, and encloses a return envelope. For e-filed cases say that no clerk letter is needed.

## OPEN CRIMINAL

Produce the whole criminal package in one pass. Read criminal-practice-sc first. This package is drafted for the client's defense and nothing in it states facts about the offense.

1. Letter of representation and notice of appearance to the clerk of court for the court where the charge is pending (General Sessions, magistrate, or municipal), with the defendant's name as charged, the warrant, ticket, or indictment number, and a request that all notices come to the firm. For a summary court charge, include a request for a jury trial if Fletcher has said he wants one, and flag the question if he has not.
2. Letter of representation to the solicitor's office or the prosecuting officer: notice of representation, a direction that no one question the client outside counsel's presence, and a request for the assigned prosecutor's name.
3. The discovery request under Rule 5 and Brady, drafted under criminal-practice-sc Profile C4. Before drafting, state in one line that making this request can create a duty to give discovery back, and that Fletcher decides whether and when it goes out.
4. A preservation letter to each agency that may hold evidence: body-worn and dash camera video, 911 and radio audio, booking and jail video, breath test room video and machine records in an impaired-driving case, and any store or bystander video the record mentions. Note that some agencies keep video only for a short time, and mark the letter urgent.
5. A letter to the jail or the bond court where the client is in custody and a bond motion is wanted, under Profile C2.
6. For an impaired-driving charge, hand off to dui-duac-practice for the license hearing request and its deadline, and say so at the top of the reply.
7. A check for a civil claim: if the same events could support a civil claim for the client, say so and open the limitations block in the matter ledger.

No letter in a criminal package goes to an alleged victim or a witness.

## Single commands

- LETTER OF REP [recipient]: one letter of representation, civil or criminal, under the rules above.
- HIPAA [provider or "all"]: the authorization, the request letter, and the tracking table.
- FIRST DISCOVERY [defendant]: interrogatories, requests for production, and the proof note.
- SERVE DISCOVERY [set]: the transmittal letter and certificate of service for a set already drafted.

## Output

End every run with one short list: the documents drafted, by file name; every bracketed blank, grouped by document; every [CONFIRM CITE] for Protege; anything flagged for Fletcher's decision; and what should be entered in the matter ledger, the calendar, NEOS, and the time record. State plainly that nothing has been sent, served, or filed.

## Style

Letters are short, courteous, and firm, in full paragraphs with no bullet points and no em dashes. Discovery requests follow the firm's formatting standards. The reply to Fletcher is plain and brief.