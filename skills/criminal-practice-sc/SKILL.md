---
name: "criminal-practice-sc"
description: "Criminal defense layer for South Carolina General Sessions, magistrate, and municipal courts: the criminal ledger, Rule 5 and Brady discovery, bond, preliminary hearings, suppression, plea and sentencing, post-trial, appeal, PCR, expungement (Profiles C1 to C10). Use on any criminal matter."
---

# Criminal Practice: General Sessions and Summary Courts

**Version:** 2026-11-10. Deadline points rechecked and the criminal counting regime added to deadline-computation; trial-advocacy-inferences and memo-briefing-pipeline now carry criminal sections. Previous: 2026-11-04. First build. Rule points were checked on the build date. Brady, Barker, Jackson v. Denno, and Gibson were confirmed on CourtListener or official sources, and the bond statutes against the official 2024 code archive. The South Carolina Rules of Criminal Procedure, the Appellate Court Rules, and most Code sections were checked through sites that reproduce them, because sccourts.org and the Code pages could not be reached; each such point is marked [confirm on official text] and must be checked once before it is relied on. Pending bills that may change these rules are listed at the end. Route every deadline through deadline-computation. Bump this line when the substance changes.

## What this skill is for

Fletcher N. Smith, Jr. defends criminal cases in the Courts of General Sessions and in magistrate and municipal courts. The civil profiles do not fit criminal work: the State holds the evidence, discovery depends on the defendant's request, the stages are fixed by arrest, bond, preliminary hearing, indictment, and trial, and the deadlines after sentence are short. This skill applies the same system (ledger, profiles, the five-stage memorandum, the Federalist reasoning, Jackson drafting, the verification gate) to criminal matters.

## Precedence

jackson-litigation-system governs drafting and Layer One controls any conflict. dui-duac-practice governs every impaired-driving matter's substance (penalties, testing, suppression issues specific to DUI) and runs alongside this skill; administrative-practice-sc governs the DMV implied-consent hearing. solicitor-docket-monitoring watches the Public Index and feeds new docket events into the ledger. matter-ledger keeps the record. jackson-federalist-memo runs any criminal memorandum through the five stages using the profiles below in place of the civil ones. hamilton-madison-advocacy is especially suited to suppression and police-power issues. deadline-computation computes every date. client-communications governs plea offer conveyance and the client's decisions. citation-verification is the gate.

## The criminal ledger

Use matter-ledger with these adaptations. Record windows follow the criminal stages: W1 arrest and bond; W2 preliminary hearing; W3 indictment; W4 each discovery production from the State; W5 motions; W6 plea or trial; W7 sentence; W8 post-trial, appeal, or PCR. Add three source tags: STATE-DISC for anything the State produced (with the production date and the Rule 5 or Brady basis), WARRANT for arrest and search warrants and their affidavits, and PRELIM for preliminary hearing testimony (page and line). The proof matrix runs the other way from a civil case: each row is an element the State must prove beyond a reasonable doubt, the State's evidence for it, our challenge to that evidence, and the suppression or impeachment tool. Client statements stay tagged CLIENT and are never offered in a way that waives privilege or commits the client to testify without his decision.

## Deadlines that control a criminal case

These are entered in the ledger the day they are triggered:

- Preliminary hearing request: under SCRCrimP 2, within 10 days after the notice given at the bond hearing, with the hearing held within 10 days of the request; S.C. Code 22-5-320 allows a written demand within 20 days of the bond hearing or up to 10 days before the next term. The two periods differ; file within the earlier one. No preliminary hearing is held if an indictment comes first. [Checked November 10, 2026: the 10-day request period appears on Court Administration's notice form SCCA 512 and in its memorandum renumbering former Circuit Court Rule 104 as Rule 2, and the Supreme Court has quoted Rule 2(b)'s 10-day hearing period. A 1980 Attorney General opinion read the statute to guarantee at least 20 days. Which controls in a conflict is unsettled; request within 10 days of notice.]
- Rule 5 discovery: the State must respond within 30 days of the request unless the court orders otherwise (SCRCrimP 5(a)(3)). On the State's written alibi request, the defendant's notice is due within 10 days or as the court directs (5(e)); notice of insanity or guilty but mentally ill is due within 10 days or as the court directs (5(f)). Both sides have a continuing duty to disclose promptly (5(c)). [Checked November 10, 2026 through a secondary reproduction; read the official text once.]
- Solicitor's warrant disposition: SCRCrimP 3(c) requires the solicitor, within 90 days after receiving the warrant from the clerk, to indict, dismiss, or take other written action, with further 90-day extensions for good cause under 3(d). It gives the defendant no hearing right; its value is as a record of the State's delay. The 90-day rule is not jurisdictional, and the remedy for violation is contempt rather than dismissal (State v. Culbreath, 282 S.C. 38, 316 S.E.2d 681 (1984)) [VERIFY before citing]. [Rule text checked November 10, 2026 through the SC Bar's annotated rules and Court Administration memoranda.]
- Post-trial motions: within 10 days after sentence (SCRCrimP 29(a)); a timely motion stays the time for appeal. Motions on after-discovered evidence: within one year of actual or reasonably diligent discovery, with leave of the appellate court while an appeal is pending (29(b)). The 10-day limit is jurisdictional: after it the court lacks authority to hear the motion (State v. Campbell, 376 S.C. 212, 656 S.E.2d 371 (2008)) [VERIFY before citing]. After an appeal from magistrate or municipal court, post-trial motions run 10 days from receipt of written notice of entry of the order disposing of the appeal. [Checked November 10, 2026 through Court of Appeals opinions quoting the rule.]
- Notice of appeal from General Sessions: within 10 days after sentence (SCACR 203(b)(2)), stayed by a timely Rule 29(a) motion, after which it runs from receipt of written notice of entry of the order deciding that motion. [Checked November 10, 2026 through the rule text and Court of Appeals opinions quoting it.]
- Appeal from magistrate or municipal court to circuit court: file notice with the circuit clerk within 10 days after sentence and serve the magistrate or municipal judge and the prosecuting agency (S.C. Code 18-3-30(A) for magistrate court; the municipal court section, 14-25-95, must be retrieved before use). The 10-day period binds the State as well. [18-3-30 checked November 10, 2026 on scstatehouse.gov.]
- Post-conviction relief: one year from conviction, or from the remittitur after appeal, whichever is later, with separate one-year periods for a new retroactive rule and for after-discovered evidence (S.C. Code 17-27-45(A) to (C)). [Checked November 10, 2026.] Compute every date above through deadline-computation, which now carries the criminal counting regime.

## PROFILE C1: Criminal intake and case-analysis memorandum

The foundation document for every criminal matter, run through the five stages. Facts permitted: everything in the current window, with each item tagged. Content: each charge and its elements; the statutory penalty and exposure, including enhancements and collateral consequences (license, immigration referral to the client's own counsel, employment, firearms, registration); the State's likely evidence per element; suppression issues; defenses; diversion and disposition options (PTI, conditional discharge, Youthful Offender Act, and others); the discovery plan; and every deadline above. For an impaired-driving charge, dui-duac-practice supplies the penalty map and DUI-specific issues.

## PROFILE C2: Bond motion and bond reconsideration

Facts permitted: the warrant, the client's history and ties, the incident report, and anything the court must consider. S.C. Code 17-15-10 presumes release on recognizance unless release will not reasonably assure appearance or would create an unreasonable danger to the community or an individual. S.C. Code 17-15-30(A) lists factors the court may consider, and 17-15-30(B) lists factors it must consider, including the prior record, pending charges, incident reports, and whether the person is already on bond (last amended by 2023 Act 83). Build the motion element by element against those factors, with conditions proposed that answer each concern.

## PROFILE C3: Preliminary hearing request and preparation

Purpose: test probable cause and, just as important, put the State's witness under oath before trial. File the request within the earlier of the two periods above. Prepare a cross outline aimed at the elements and at the facts the suppression motion will need, and treat the transcript as PRELIM evidence in the ledger. Do not let the client testify.

## PROFILE C4: Rule 5 discovery request and Brady motion

SCRCrimP 5(a) entitles the defendant, on request, to his own statements, his prior record, material documents and tangible objects, and reports of examinations and tests. Requesting documents and objects or examination reports triggers reciprocal disclosure by the defense once the State complies (5(b)); weigh that before requesting. Both sides have a continuing duty to disclose. Statements of prosecution witnesses are not discoverable under the rule until after the witness's direct testimony. [confirm on official text]

Brady v. Maryland, 373 U.S. 83 (1963), requires the State to disclose favorable evidence material to guilt or punishment. South Carolina applies the same materiality test whether the defense made a specific request, a general request, or none (Gibson v. State, 334 S.C. 515, 514 S.E.2d 320 (1999)) [VERIFY]. Request specifically anyway, naming the categories (impeachment of each officer and witness, prior inconsistent statements, deals, body-worn and dash camera video, CAD and dispatch records, lab bench notes), so the record shows what the State was asked for and when. The request date opens the 30-day clock.

## PROFILE C5: Motion to suppress memorandum

Facts permitted: the State's discovery, warrants and affidavits, preliminary hearing testimony, video, and, only if he decides to testify at the hearing, the client's account. Issues by type: Fourth Amendment (stop, detention, arrest, search, warrant and its affidavit, scope); statements (voluntariness at a Jackson v. Denno hearing, 378 U.S. 368 (1964), and Miranda); identification. No rule setting a deadline for pretrial suppression motions was found; follow the court's scheduling order or docket practice and file before the motion is waived by trial. Run through the five stages: the Jay worksheet on the stop's timeline from the video and reports, the Hamilton checklist on the scope of the officer's authority, the Madison worksheet on the safeguard (the warrant requirement, Miranda) and why officers' incentives make it necessary. Facts for suppression must be ones the hearing will establish; the profile's record window is the evidence that will be offered at the hearing.

## PROFILE C6: Motion to dismiss, quash, or for speedy trial

Defects in the indictment or the warrant, prosecutorial delay, and speedy trial. The constitutional speedy-trial analysis weighs the length of the delay, the reason for it, the defendant's assertion of the right, and prejudice (Barker v. Wingo, 407 U.S. 514 (1972)). Assert the right in writing early so the third factor is on record, and use the ledger's chronology and any Rule 3(c) noncompliance to show the State's delay. No South Carolina speedy-trial statute was found.

## PROFILE C7: Plea and sentencing memoranda

The plea memorandum is internal: the evidence against each element, the suppression outlook, the offer, the exposure at trial, diversion eligibility, and collateral consequences, so the client decides on full information. Each offer and the client's decision are confirmed in writing through client-communications. The sentencing memorandum is filed: the client's history and circumstances, mitigation with documentary support, eligibility for the Youthful Offender Act or other alternatives, and a specific, reasoned sentence request.

## PROFILE C8: Post-trial motion and notice of appeal

Within 10 days after sentence, the Rule 29 motion (new trial, arrest of judgment, or as the rule allows), which stays the appeal time; after-discovered evidence within one year of discovery. The notice of appeal under SCACR 203(b)(2) within 10 days after sentence, or after the ruling on a timely Rule 29(a) motion. Confirm the standard for after-discovered evidence from current case law before drafting; it was not checked at build.

## PROFILE C9: Post-conviction relief application

Within the S.C. Code 17-27-45 periods. Grounds are typically ineffective assistance of counsel (deficient performance and prejudice), an involuntary plea, and Brady violations. The ledger for a PCR matter is built from the trial or plea record, and each claim is a row in the proof matrix with its record support.

## PROFILE C10: Expungement

S.C. Code 17-22-910 lists the routes, including first-offense magistrate convictions (22-5-910), Youthful Offender Act convictions, first drug offenses (22-5-930), conditional discharge, PTI, and charges dismissed or ending in a not-guilty verdict under 17-1-40; dismissed or not-guilty General Sessions charges under 17-1-40 carry no fee (17-22-940(B)). [confirm on official text, and check eligibility waiting periods for each route] Confirm eligibility from the full record, including other convictions that may bar it.

## Summary courts: magistrate and municipal

Criminal jurisdiction: offenses punishable by a fine of up to $500 or imprisonment of up to 30 days, with consecutive terms capped at 90 days (S.C. Code 22-3-550). On the solicitor's petition, offenses up to $5,500 or one year may be transferred to summary court under 22-3-545; the defendant may object, and the case returns to General Sessions if not resolved within 180 days. A jury trial is available on demand (22-2-150); confirm the court's deadline for the demand on the first appearance, because it was not confirmed at build. Discovery: no published authority settles whether Rule 5 or Brady applies in summary court; an unpublished decision affirmed vacating municipal convictions for discovery violations (City of Columbia v. Rawlinson, 2020-UP-193), but unpublished opinions are not precedent. Make the written discovery and Brady request in every summary court case anyway, so any failure is on the record. Appeal is to the circuit court within 10 days after sentence (18-3-30(A)), on the record made below, so make the record: object, proffer, and request a court reporter or recording where available.

## Pending changes to watch

S.52 (the DUI overhaul) was still moving between the House and Senate as of its May 6, 2026 version and may change S.C. Code 56-5-2951 and DUI penalties. H.3026 (bond, 17-15-30) and S.136 (handgun-conviction expungements) were pending bills. Check their status before relying on the affected sections, and when one passes, say "update the skills for [act]."

## Style

No em dashes. Full paragraphs in memoranda. Plea and client advice go to the client in writing through client-communications. Never invent a fact, a cite, a rule number, or a deadline.