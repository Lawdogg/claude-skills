---
name: "administrative-practice-sc"
description: "Agency practice layer for South Carolina: DMV implied-consent hearings before OMVH, Administrative Law Court contested cases and appeals, SCDOT matters, Workers' Compensation Commission, Human Affairs Commission (Profiles A1 to A6). Use on any agency hearing, agency appeal, or claim filing."
---

# Administrative Practice: South Carolina Agencies

**Version:** 2026-11-04. First build. Points were checked on the build date, mostly through sites that reproduce the Code, the Administrative Law Court rules, and agency regulations, because the official sites could not be reached; each such point is marked [confirm on official text] and must be checked once before it is relied on. The workers' compensation appeal statutes were checked against the 2025 official code archive. S.52, a pending DUI bill, may change the implied-consent hearing; see Pending changes. Route every deadline through deadline-computation. Bump this line when the substance changes.

## What this skill is for

Fletcher N. Smith, Jr. appears before South Carolina agencies and the Administrative Law Court: license-suspension hearings after DUI arrests, contested cases and appeals from agency decisions, Department of Transportation matters, workers' compensation claims, and fair housing and employment charges. Agency practice has its own record (the agency record), short and often jurisdictional deadlines, limited discovery, and deferential review on appeal. This skill applies the system to it.

## Precedence

jackson-litigation-system governs drafting and Layer One controls any conflict, with each tribunal's own form and filing requirements applied where they differ. dui-duac-practice governs the criminal side of an impaired-driving case; this skill governs its DMV track procedure. sc-civil-torts governs tort claims against the Department of Transportation and the substance of workers' compensation claims. matter-ledger keeps the record, with the agency record as its core. jackson-federalist-memo runs any agency memorandum or brief through the five stages using the profiles below. deadline-computation computes every date. citation-verification is the gate.

## The agency ledger

Use matter-ledger with these adaptations. Record windows follow the agency process: W1 the agency action or notice; W2 the hearing request or charge; W3 any discovery; W4 the hearing record; W5 the decision; W6 each level of appeal. Add the source tag AGENCY-REC for anything in the official agency record, with its record page. On appeal the review is confined to the agency record, so a fact outside it is unusable unless a rule allows supplementing the record; the profile's record window is the record as certified.

## Deadlines that control agency matters

- OMVH implied-consent hearing request: within 30 days of the notice of suspension, or the right is waived (S.C. Code 56-5-2951). [confirm on official text, and check S.52's status]
- ALC contested case request: within 30 days after actual or constructive notice of the agency decision, with a 90-day outside limit where notice was late (ALC Rule 11). [confirm on official text]
- Appeal of a final agency decision to the ALC: within 30 days (S.C. Code 1-23-600(D) and (E), applying 1-23-380). Appeal from an OMVH decision to the ALC under its appellate rules (1-23-660(D); ALC Rule 33 gives 30 days from receipt of the decision, applied to OMVH appeals by inference). [confirm on official text]
- Appeal from the ALC to the Court of Appeals: within 30 days after receipt of the decision (S.C. Code 1-23-610). [confirm on official text]
- Workers' compensation review by the Commission's appellate panel: Form 30 within 14 days of receipt of the order (S.C. Code 42-17-50; Reg. 67-701, which treats the period as jurisdictional); appeal to the Court of Appeals within 30 days from the award or receipt of notice, whichever is longer (42-17-60).
- Human Affairs Commission: employment charge within 180 days (S.C. Code 1-13-90(a)); fair housing complaint with the Commission within 180 days (31-21-120(B)); a private fair housing lawsuit filed without going to the Commission has its own one-year period (31-21-140(A)). [confirm on official text, and check the federal EEOC and HUD periods where a dual filing is possible]
- Tort Claims Act claim against the Department of Transportation: the verified claim under S.C. Code 15-78-80 is optional, must be received within one year if filed, and is deemed denied if not decided within 180 days. [confirm on official text, including its effect on the limitations period]

## PROFILE A1: DMV implied-consent hearing (OMVH)

After a refusal or a result of .15 or more, the license is suspended. Request the contested case hearing before the Office of Motor Vehicle Hearings within 30 days. The driver may obtain a temporary alcohol license or enroll in ignition interlock. The hearing is limited to whether the arrest was lawful, whether the driver was advised of his rights, whether he refused or had a result of .15 or more with a qualified operator, proper procedure, and a working machine. If neither DMV nor the officer appears, the suspension is rescinded. OMVH sits within the Administrative Law Court (S.C. Code 1-23-660(A)). Filing an appeal to the ALC stays the suspension (56-5-2951(G)). [confirm on official text] Coordinate with the criminal case under dui-duac-practice: testimony at the OMVH hearing can be used in the criminal case, and cross-examining the officer under oath early is often the main value of the hearing. Profile: facts permitted are the officer's report, the test records, video, and the hearing testimony; the memorandum or argument walks each limited issue against the record.

## PROFILE A2: ALC contested case

Request within the Rule 11 period, file with the ALC clerk, and pay the fee. Discovery follows SCRCP 26 to 37 but is limited by ALC Rule 21 to standard interrogatories, three depositions, and ten requests to admit per party, completed within 90 days of assignment, so the proof matrix must decide where the limited discovery goes. Motions follow ALC Rule 19. [confirm on official text, and check the prehearing statement requirement, which was not checked at build] The contested case hearing builds the record any appeal will be confined to; make every proffer and objection.

## PROFILE A3: Appeal of an agency decision (ALC appellate and the Court of Appeals)

Within 30 days. The review is on the agency record, and the decision stands unless it is affected by legal error or is clearly erroneous in view of the reliable, probative, and substantial evidence on the whole record, or arbitrary or capricious (S.C. Code 1-23-380(5), applied through 1-23-600(E)). [confirm on official text] Facts permitted: the agency record only. Frame each issue as legal error where the record allows, because the substantial-evidence standard defers on facts. Preserve each issue at the hearing level, or it is lost on appeal.

## PROFILE A4: Department of Transportation matters

Permit and advertising matters: denials of outdoor-advertising permits go to an ALC contested case and then the Court of Appeals (S.C. Code 57-25-140; MCC Outdoor v. SCDOT, 2007-UP-541, unpublished). Encroachment permits and contractor disputes were not confirmed at build; identify the governing statute and review path at intake for each. Road and highway claims: the Tort Claims Act exception in S.C. Code 15-78-60(15) bars liability for highway defects and sign or signal problems unless the governmental entity failed to correct them after actual or constructive notice, so notice is the element the proof matrix must prove first, and preservation of the scene, maintenance records, and prior complaints is urgent. Use sc-civil-torts for the tort analysis and the optional verified claim.

## PROFILE A5: Workers' Compensation Commission

Claim filing and hearing request through the Commission's forms (Form 50 was not confirmed at build; confirm the current form and its timing). Review by the appellate panel by Form 30 within 14 days of receipt of the order, treated as jurisdictional; then the Court of Appeals within 30 days. sc-civil-torts supplies the substance (notice, compensability, exclusivity). The medical records and bills go into the ledger as at intake for any injury case.

## PROFILE A6: Human Affairs Commission charges

Employment discrimination charges within 180 days, and fair housing complaints with the Commission within 180 days; a private fair housing suit without a Commission complaint has a one-year period. Consider dual filing with the EEOC or HUD and the federal periods, and coordinate with any federal case under federal-practice-dsc. The charge is a pleading: draft it from the proof matrix, pleading the facts that satisfy each element of the claim.

## Pending changes

S.52, the DUI overhaul, was still moving between the House and Senate as of its May 6, 2026 version. That version kept the 30-day request, the .15 level, and the hearing issues, but would add an ignition-interlock requirement to the temporary alcohol license and lengthen suspensions. S.192 would also amend 56-5-2951. Check their status before relying on Profile A1, and when one passes, say "update the skills for [act]."

## Style

No em dashes. Full paragraphs in memoranda and briefs. Never invent a fact, a cite, a rule number, or a deadline.