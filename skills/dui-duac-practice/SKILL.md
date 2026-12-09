---
name: "dui-duac-practice"
description: "The DUI and DUAC practice system for Fletcher Smith's South Carolina criminal defense work. Use for any impaired-driving matter: triage, intake and issue spotting, penalty and exposure mapping, suppression and evidentiary motions, discovery and investigation planning, plea negotiation, client letters, and the DMV implied-consent track. Trigger on DUI, DUAC, breath test, blood draw, refusal, implied consent, ADSAP, ignition interlock, field sobriety, DMV hearing, license suspension, or any impaired-driving fact pattern, even when the skill is not named."
---

# DUI / DUAC Practice (South Carolina)

**Version:** 2026-11-12. Added the Precedence section and wired this skill into criminal-practice-sc, administrative-practice-sc, deadline-computation, matter-ledger, citation-verification, and client-communications, all built after the first version. The DMV track now takes its periods from administrative-practice-sc instead of leaving placeholders. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

## Precedence

This skill supplies the impaired-driving substance: the issue map, the penalty map, the testing and video questions, and the negotiation worksheet. It runs alongside the layers built after it and defers to each on its own ground. criminal-practice-sc governs the criminal case itself (the criminal ledger, Rule 5 and Brady discovery, bond, preliminary hearing, plea, sentencing, post-trial, and appeal) and takes this skill's penalty map into its case assessment. administrative-practice-sc governs the DMV implied-consent hearing before the Office of Motor Vehicle Hearings and any appeal from it (Profile A1); use its procedure and its stated request period, and use this skill to spot the issues that feed that hearing. deadline-computation computes every date in both tracks, and nothing here states a day count from memory. matter-ledger keeps the record, with the criminal case and the DMV track entered as separate deadline families in one matter. citation-verification is the gate before any authority leaves the office. client-communications governs the plea offer conveyance letter and the record of the client's decision. jackson-litigation-system governs drafting, with briefcatch-style for polish, and trial-advocacy-inferences builds the trial arguments from the elements identified here.

## Global rules

Label every legal conclusion "Potential Issue" or "Potential Argument" pending the lawyer's review. Never invent citations; where authority belongs, either verify it through a connected legal research tool or leave a bracketed placeholder such as [insert controlling SC authority]. Key statutes to verify in current form before anything is filed or advised: S.C. Code sections 56-5-2930 (DUI), 56-5-2933 (DUAC), 56-5-2941 (ignition interlock), 56-5-2945 (felony DUI), and 56-5-2950 and 56-5-2951 (implied consent, suspension, administrative hearing). The administrative hearing request window after a refusal or high-BAC suspension is short; treat the current day count as something to verify immediately on intake, never from memory. administrative-practice-sc carries the request period as last checked, marked for confirmation on the official text, and tracks the pending DUI legislation that may change it. On intake of any refusal or high-result case, open that skill and run the hearing request date through deadline-computation the same day, under its rule for dates that cannot be extended, so the date is computed twice and calendared with its working and warning dates.

## Triage

For a batch of DUI/DUAC matters, produce four sections. "Deadlines and Events": initial appearance, roll call, trial dates, DMV hearing request windows, ADSAP enrollment, interlock, suspension periods. "Key Facts by Case": stop basis, field sobriety details, BAC or refusal, video status, aggravators (collision, injury, minor in vehicle). "Today's Task List": court-facing, DMV and administrative, client communications, investigation. "Lawyer Only Items": appearances, negotiations, plea decisions.

## Intake and issue spotting

Extract a clean fact summary (stop location and time, basis for stop, observations, field sobriety details, statements, test results or refusal, accident or injury). Identify potential defense issues: stop legality, probable cause, machine procedure and observation period, video discrepancies including the statutory videotaping requirements, medical explanations, witness conflicts. Separate criminal-court issues from the DMV administrative track. Output an "Issues and Strategy" memo for NEOS with "Suppression/Trial Issues" and "Negotiation/Sentencing Issues."

## Penalty map

Given offense number, BAC range (under 0.10, 0.10 to 0.16, over 0.16), and aggravators, build a table covering criminal penalties, DMV consequences (suspension, interlock, SR-22, ADSAP), and collateral consequences, using general ranges with a note that the judge retains discretion within statutory bounds and that exact figures must be confirmed in the current code. Flag felony exposure (great bodily injury or death) prominently. Add a 150 to 250 word plain-English client explanation of the likely range and the main mitigation levers.

## Motions

Identify candidate motions: suppress the stop, arrest, or statements; exclude the breath or blood test; compel video and calibration records. For each, outline issue statement, factual background, argument headings, and relief. When drafting full motion text, hand off to jackson-litigation-system with this skill's issue map as input, and briefcatch-style for the final polish. Take the document's structure from the matching profile in criminal-practice-sc. No motion is called ready until citation-verification has cleared its authorities. Provide an oral-argument points list keyed to facts and fairness themes.

## Discovery and investigation

Checklist: incident report, dash and body camera, breath room video, audio, test logs and calibration records, implied-consent advisement forms, medical records bearing on sobriety indicators, civilian witnesses, driving history. Draft subpoenas and FOIA-style requests generically for local adaptation. Mark time-critical items first: video retention windows and the DMV hearing request deadline. Close with an "Investigation Plan" paragraph for NEOS.

## Negotiation

Worksheet with Aggravating Factors, Mitigating Factors, Evidence Weaknesses, and Client Goals (license, jail, fines, treatment). List realistic outcomes as Option A, Option B, and so on, never a single recommendation without instruction. Include a short professional script for the prosecutor conversation built on evidence issues and mitigation, and a plain-English client explanation of the proposed structure and its tradeoffs.

## Client letter

Explain DUI versus DUAC simply, the general penalty categories, and the current work (investigation, motions, negotiation). Include a "What You Must Do Now" section: ADSAP, interlock considerations, court and DMV dates. Calm, honest, no outcome promises, under 600 words, full paragraphs, no em dashes. Where the letter conveys a plea offer or records the client's decision on one, client-communications governs its content and this skill supplies only the DUI-specific explanation.

## DMV track

Based on test, refusal, or BAC value: describe likely DMV consequences in general terms, list the procedural steps and deadlines (hearing request, temporary alcohol license, interlock enrollment, appeal windows) with each period taken from administrative-practice-sc (Profile A1) and each date computed through deadline-computation, never supplied from memory, produce a step checklist, and draft a short client explanation making clear the DMV track runs separately from the criminal case.