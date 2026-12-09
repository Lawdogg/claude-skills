---
name: "family-law-tracker"
description: "South Carolina family court case assessment and tracking for Fletcher Smith's practice: divorce, custody, child support, visitation, contempt, and equitable division. Trigger on custody, child support, family court, temporary hearing, financial declaration, guardian ad litem, GAL, mediation deadline, alimony, equitable apportionment, or any domestic-relations fact pattern."
---

# SC Family Law Assessment and Tracking

**Version:** 2026-11-12. Added the Precedence section and wired the tracker into deadline-computation, matter-ledger, litigation-document-profiles, the two discovery skills, client-communications, neos-case-management, and citation-verification. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

## Precedence

This skill assesses and tracks; the rest of the system does the other work. deadline-computation computes every date entered in the tracker, and it retrieves the governing family court rule before it counts, so nothing here states a period from memory. matter-ledger keeps the record for any contested matter, with financial declarations, discovery responses, and guardian ad litem reports entered as source-tagged material. litigation-document-profiles decides what each pleading or motion may use and carries the consultation and interrogatory rules as they apply in family court; jackson-litigation-system drafts. discovery-forms handles discovery going out and discovery-responses handles discovery coming in. client-communications governs engagement, status, and settlement-authority letters. neos-case-management receives the tracker fields and status notes. citation-verification is the gate before anything is filed.

## Case assessment memo

On intake or when asked to assess a family matter, produce an internal memo organized by stage: Intake, Temporary Hearing, Discovery, Mediation, Trial. For each stage note what is done, what is pending, and the next concrete action. Include grounds and jurisdiction basics as stated by the user, custody posture, support posture, and property posture. Label legal conclusions "Potential Position" pending review.

## Tracker fields

Maintain and output this field set so it can be pasted into NEOS, with each date showing whether it came from an order, a notice, or a deadline-computation result: filing date and service date; temporary hearing date; mediation deadline; discovery served and due dates; financial declaration due date; custody evaluation or GAL status; asset documents received; support worksheet status; trial term or final hearing date. Flag any empty field as an open item with a suggested task.

## Deadline tracks

Each date on these tracks comes from deadline-computation and is shown with its rule and its count. When an order, a hearing notice, or a served pleading arrives, compute the whole family of dates it triggers in one pass. Track four parallel lines and surface the nearest deadline on each: pleadings and responsive deadlines; discovery; financial declarations (due in advance of hearings; verify current timing in the family court rules); and hearing preparation. Note that mediation is generally required before a final contested hearing and confirm the local requirement for the county.

## Asset and support review

Asset review categories: real estate, retirement accounts, business interests, vehicles, debts, and anything titled jointly or acquired during the marriage, with a document-request list per category. Support focus: income proof for both parties, childcare costs, health insurance premiums for the children, and potential deviation factors. Build the inputs for the child support worksheet and flag disputed inputs separately; leave guideline calculations to the current DSS worksheet rather than computing from memory.

## Hand-offs

Pleadings, motions (temporary relief, contempt, modification), and briefs go to jackson-litigation-system with briefcatch-style polish. Discovery sets go to discovery-forms, and sets received go to discovery-responses. A settlement offer or a grant of settlement authority is confirmed in writing through client-communications. Client letters go through client-communications and keep the plain-English format: what happened, what it means, what happens next, what the client must do. No em dashes, full paragraphs.