---
name: "litigation-document-profiles"
description: "One profile per litigation document type (complaint, answer, counterclaim, 12(b), Rule 56, 59(e), 60, compel, support, opposition, reply, discovery requests and their strategy memos): facts allowed, standard, structure, traps. Use when choosing or drafting any of them."
---

# Litigation Document Profiles

**Version:** 2026-11-11. Conflict audit: federal-practice-dsc does not exist yet, so interim federal routing is stated; nondispositive motions under jackson-litigation-system Module 21 use a short form (C4, for the attorney's confirmation). Previous: 2026-11-10b. Standard memorandum structure rebuilt as an appellate brief for every memorandum, motions included (statutory provisions up front, questions presented with short answers, statement of the case, standard of review), and linked to memo-briefing-pipeline and sc-court-filing-standards. Previous: 2026-11-10. Profile 3: added the paragraph response table, confirmed with the client before any answer is drafted, and the trap of admitting a fact because the complaint states it. Previous: 2026-11-08b. SCRCP points checked against the official text on sccourts.org and confirm flags removed; corrected the Rule 11(a) consultation exceptions, the Rule 33(b)(9) scope, and the post-trial amendment details (Rule 50(e), effective date, no transition clause). Previous: 2026-11-08. Synced with messing-advocacy: movant and opposition checklists added to Profiles 4, 8, and 11, reply structure to Profile 12, the distinguishing, diminishing, and research checklists to Profile 13. Previous: 2026-11-04c. Linked federal-practice-dsc for every federal case, and criminal-practice-sc and administrative-practice-sc for criminal and agency matters. Previous: 2026-11-04, first build. Created to close the gaps identified in the skills review: no pleading skill, almost no outgoing discovery, and no rule tying each document to the facts that exist when it is written. Rule points were checked on the build date: federal rules and District of South Carolina local rules against official sources, case law in CourtListener, and the SCRCP through secondary sites reproducing the rules, because sccourts.org could not be reached. The SCRCP points were checked against the official text on sccourts.org on November 8, 2026; recheck when the Supreme Court issues an amending order. Route every deadline through deadline-computation. Bump this line when the substance changes.

## What this skill is for

Each kind of document Fletcher N. Smith, Jr. drafts has its own legal standard, its own permitted facts, and its own traps. This skill states them, one profile per document. The five-stage sequence in jackson-federalist-memo selects a profile at Stage 1 and obeys it through Stage 5. Pleadings and discovery papers use the same profiles with the drafting modules of jackson-litigation-system.

## Precedence

jackson-litigation-system governs method, voice, and formatting, and Layer One controls any conflict. matter-ledger supplies the record window, the source-tagged facts, and the proof matrix. discovery-forms supplies fixed form language, which is not rewritten for style. discovery-responses governs responses coming in. deadline-computation computes every date. citation-verification is the gate. messing-advocacy supplies technique rules M-A1 to M-K5, the L-1 to L-17 never-do list, and the court overlays for the Fourth Circuit and the South Carolina appellate courts; cite its rules by number. Practice-area skills (sc-civil-torts, dui-duac-practice, family-law-tracker) supply the elements and defenses for the matrix. In any case in federal court, federal-practice-dsc runs alongside this skill: it overlays the federal and District of South Carolina rules on Profiles 2 to 10 and supplies the federal-only Profiles F1 to F8 (removal and remand, the Rule 26(f) report, qualified immunity, magistrate judge objections, TRO and preliminary injunction, fees and costs, post-judgment and appeal, federal prerequisites); where the two differ for a federal case, federal-practice-dsc controls. These profiles are written for civil actions. Criminal matters in General Sessions, magistrate, and municipal courts use criminal-practice-sc and its Profiles C1 to C10; agency hearings and appeals use administrative-practice-sc and its Profiles A1 to A6.

## Rules for every profile

1. Declare the side (plaintiff or defendant, movant or respondent) and the record window. Use only facts whose source tags the profile permits and that existed in that window.
2. Trace every allegation, request, and argument to a proof-matrix row. Anything that traces to none is cut or reveals a missing row.
3. Let the facts carry the precedent: for each controlling case, state its decisive facts and set ours beside them ("As in [case], where [decisive fact], here [our fact] (cite)"). Distinguish adverse cases on their facts, not only their law.
4. Every memorandum carries a table of contents and a table of authorities (see Tables). Discovery requests, pleadings, and proposed orders do not; the strategy memo for each discovery device does.
5. Confirm the governing rules (state, federal, or Commission) and the court's local rules and page limits before drafting.
6. A gap is not hidden. Early in a case it is pleaded upon information and belief, targeted in discovery, or, at summary judgment, supports the affidavit for more discovery.

## Standard memorandum structure

Every memorandum, including one supporting or opposing a dispositive, post-judgment, or appellate motion, and any memorandum over ten pages, is built like an appellate brief, in the order below. A nondispositive motion under jackson-litigation-system Module 21 (discovery, scheduling, exclusion, sanctions, protective order) uses the short form instead: caption, the page-one paragraph stating who did what to whom, why it matters, and the independent grounds; the argument under full-sentence headings with the governing standard stated in its first paragraph; the consultation statement; the relief with any alternative; signature and certificate of service; no tables, Questions Presented, or separate Statement of the Case. Appellate-brief order:

1. Caption and title.
2. Table of contents and table of authorities.
3. Statutory Provisions Involved: the verbatim text, pulled through Midpage analyzeLaw, of each statute, rule, or regulation the argument turns on. It goes here when the words themselves persuade; otherwise it goes in an appendix. In any case against a governmental entity or an employee acting within the scope of official duty, it includes the South Carolina Tort Claims Act sections in play (memo-briefing-pipeline Phase 6 carries the verified list).
4. Introduction: the question and the answer, one or two paragraphs.
5. Questions Presented, each answerable yes or no, each followed by a Short Answer of one or two sentences.
6. Statement of the Case: the procedural statement, giving the nature of the action, the pleadings, the motions and rulings, and the present posture, each with docket or record cites.
7. Statement of Facts, cited to the record and limited to the window, stated as fairly as an appellate statement of facts.
8. Standard of Review: for a motion, the governing standard (for example, Rule 12(b)(6) or Rule 56); on appeal, the appellate standard for each issue.
9. Summary of Argument, where the memorandum is long.
10. Argument under full-sentence point headings.
11. Conclusion showing the consequence and stating the relief.
12. Signature block with SC Bar No. 5165 and certificate of service.

Internal memoranda replace the caption and signature with a To, From, Date, Re header, and state the record window ("This memorandum reflects the record as of [date]: [inventory]") in the opening paragraph. In the District of South Carolina, the Statement of the Case and Statement of Facts satisfy Local Civil Rule 7.05(A); format, page limits, PDF creation, and the assigned judge's preferences come from sc-court-filing-standards. After the first complete draft of any memorandum or letter citing authority, run memo-briefing-pipeline before the critique stage.

## Tables

Built at Stage 5, after the citation gate, so the table of authorities lists only VERIFIED authorities.

The table of contents lists every heading and point heading with its page, generated as a Word table-of-contents field from built-in heading styles (docx skill), so it updates with the document.

The table of authorities is divided into Cases, Constitutional Provisions, Statutes, Rules, and Other Authorities, each alphabetical, with every page on which the authority appears. Case names are italicized; South Carolina cases carry S.C. and S.E.2d parallel cites. Page references come from the final paginated document: render the finished file to PDF, locate each citation, and record its pages. Never estimate a page number; rebuild the table after any edit that moves text. Passim is used only for an authority on more than five pages.

The tables are the firm's standard, not a court requirement: District of South Carolina Local Civil Rule 7.05 does not require them, and no statewide circuit court rule requiring them was found. Check page limits, and whether the tables count against them, before drafting: Local Civil Rule 7.05(B) allows 35 double-spaced pages for an initial brief and 15 for a reply unless the court allows more; for South Carolina circuit court, check the judge's and county's practice.

## PROFILE 1: Legal foundation and theory memorandum

Purpose: the first document in every matter, written before the complaint or answer. It builds the proof matrix and tells the complaint what to allege and discovery what to prove.

Facts permitted: everything in the current window, any tag, with unknowns flagged and their owner named.

Content: the claims and defenses available, element by element; the controlling authority for each element with its decisive facts from the Deep-Read Step; our matching facts with tags; the gaps and how to close them; limitations, notice, and other conditions precedent; immunity and caps; forum and removal considerations; the theory of the case and the single image (Module 19); claims to leave out and why (Rule 7); and the discovery plan. Use the Module 1 structure through the five stages, plus both tables.

Trap: theorizing past the facts. Every theory names its proof.

## PROFILE 2: Summons and complaint

Purpose: plead the claims so they survive a motion to dismiss and so every element has an allegation discovery can prove.

Facts permitted: client knowledge, client documents, pre-suit investigation, public records. Facts in the defendant's control are pleaded upon information and belief, with the basis for the belief where possible.

Standard: in South Carolina state court, SCRCP 8(a) requires a short and plain statement of the grounds for jurisdiction and of the facts showing the pleader is entitled to relief. A Rule 12(b)(6) motion fails if the facts alleged and the reasonable inferences from them would entitle the plaintiff to relief on any theory of the case. Chewning v. Ford Motor Co., 354 S.C. 72, 579 S.E.2d 605 (2003) [VERIFY]. No South Carolina Supreme Court decision adopting or rejecting the federal plausibility standard was found on the build date; cite Chewning's any-theory standard, and do not assert that South Carolina has rejected Twombly unless a decision saying so is found and verified. In federal court, the facts must make each claim plausible under Twombly and Iqbal, and legal conclusions are not credited.

Structure: caption; jurisdiction and venue; parties; facts in numbered paragraphs, one fact per paragraph, in chronological order; counts, each incorporating the facts and pleading each element with the facts that satisfy it; conditions precedent (for example, Tort Claims Act notice) pleaded expressly; damages; prayer for relief; jury demand; signature; verification where required. The summons follows the court's form and the service rules; record the service deadline in the deadline register.

Facts telling the story: plead the decisive facts of the controlling precedent in the precedent's own vocabulary, so that the complaint already reads as the case the court decided. Narrative belongs in the order of the paragraphs, not in adjectives; every characterization will be denied and may have to be proved.

Traps: adjectives that become admissions to fight over; an element pleaded only as a conclusion; omitting conditions precedent; pleading a fact the client cannot support; a theory in one count that contradicts another without stating it in the alternative.

## PROFILE 3: Answer, and answer with counterclaim

Purpose: respond to every paragraph, preserve every defense, and assert every compulsory counterclaim.

Facts permitted: the client's knowledge and documents on the answer date.

Content: each paragraph admitted, denied, or answered for lack of knowledge or information sufficient to form a belief (which operates as a denial), with partial admissions specific about what is admitted; the affirmative defenses checklist under Rule 8(c), each pleaded with enough facts to give notice (the SCRCP list includes, beyond the federal list, condonation, recrimination, plene administravit or estate closed, and injury by fellow servant, plus any other matter constituting an avoidance); Rule 12(b) defenses preserved in the answer or by motion, remembering that under Rule 12(h)(1) lack of personal jurisdiction, improper venue, insufficient process, insufficient service, and another action pending are waived if omitted from the first motion or responsive pleading, that failure to state facts, Rule 19 joinder, and a legal defense survive through trial under 12(h)(2), and that subject-matter jurisdiction is never waived; compulsory counterclaims arising from the same transaction or occurrence under Rule 13(a), which are lost if not pleaded, subject to its exceptions for claims already pending elsewhere and attachment jurisdiction; permissive counterclaims and cross-claims as strategy dictates; a jury demand.

Strategy memorandum (the answer memorandum): before drafting, a short memorandum through Stages 1 and 2 deciding which paragraphs to admit, which defenses have a factual basis, whether to move under Rule 12 instead of answering, and which counterclaims to assert. It carries both tables.

Paragraph response table: before a word of the answer is drafted, list every numbered paragraph of the complaint in a table with four columns: paragraph number, a short summary in the complaint's own words, the response (admit, deny, or lack knowledge or information), and the source of that response (the client's statement or a document, with its date). Split compound paragraphs into their separate allegations, one row each. Show the table to the lawyer and wait for it to be confirmed with the client. A paragraph is admitted only where the source column shows the client or a document supports the admission; anything unconfirmed stays [CONFIRM WITH CLIENT] and is never admitted by default. The table is the control that no allegation goes unanswered and none is conceded by accident.

Traps: a general denial where a specific response is required; admitting a characterization along with a fact; admitting a fact because the complaint states it rather than because the client confirmed it; a flat denial the client's own account does not support ("rarely worked over forty hours" supports a qualified denial, not a flat one); boilerplate defenses with no factual basis; missing a compulsory counterclaim.

## PROFILE 4: Rule 12(b)(6) memorandum, support or opposition

Facts permitted: the allegations of the complaint, taken as true, with reasonable inferences in the plaintiff's favor; documents attached to or integral to the complaint; matters subject to judicial notice. Nothing else.

Standard: stated above under Profile 2 for each forum. If matters outside the pleadings are presented and not excluded, the motion is treated as one for summary judgment and the parties must have a reasonable opportunity to present material.

Movant: attack an element, never the plaintiff's credibility; show which element lacks any alleged fact. Opposing plaintiff: walk element by element to the paragraph numbers that plead it; where a fact is missing, ask in the alternative for leave to amend and say what the amendment would allege; object to any outside material or insist on the conversion protections.

Record-window check at Stage 4: no deposition, discovery, or affidavit fact may appear in the argument.

Movant (messing-advocacy M-H13 to M-H16, M-F19): first decide in the answer memorandum whether the motion will end the case or only teach the plaintiff to plead better. Mine the complaint and compare every amended version with the original for deletions and changed allegations; point out what is never alleged; recast a factual characterization as a legal question already decided by precedent; title the facts section "Statement of Alleged Facts." Messing's four-corners exceptions are broader than those stated above: documents attached to the complaint, judicially noticeable records (including the plaintiff's own earlier court filings), documents referred to in the complaint, documents the plaintiff relied on in suing, and documents whose authenticity both sides concede; verify each against controlling Fourth Circuit or South Carolina authority before relying on it. Put any catalog of the complaint's factual errors in an exhibit chart, not the argument, so the motion is not converted. Opposing plaintiff: assume the movant will do all of this, and answer with the paragraph numbers that plead each element.

## PROFILE 5: Other Rule 12(b) memoranda

Subject matter jurisdiction, personal jurisdiction, venue, insufficient process, insufficient service of process, and failure to join a party each have their own burden and evidence rules. Jurisdictional and service motions may rest on affidavits and documents. State the burden for the subsection at Stage 1, confirm which defenses are waived if not raised in the first response, and keep the record window to the materials the subsection allows.

## PROFILE 6: Discovery requests and their strategy memoranda

Each device has two products: the requests themselves (no tables, numbered, served in the court's format) and a short strategy memorandum (with both tables) explaining the choices.

Common rules: every request names, in the strategy memo, the proof-matrix row it serves; definitions are short and precise; requests are drafted to survive the objections discovery-responses teaches (particular, proportional, not compound); numerical limits are checked against the current rule before drafting; the sequence is planned (documents first, then interrogatories built on them, then requests to admit to lock what the documents show, then depositions).

Interrogatories: target identities, dates, policies, and contentions the opponent alone knows. Contention interrogatories usually come after document production. Limits: in South Carolina, SCRCP 33(b)(1) through (8) are the standard interrogatories, and under 33(b)(9), in actions where the amount in controversy is at least $25,000, in actions for declaratory or injunctive relief, and in family court, a party may serve general interrogatories beyond the standard set, limited to 50 including subparts unless the court grants leave for good cause; in any other case, additional interrogatories require a court order for good cause. In federal court, FRCP 33(a)(1) allows 25 including discrete subparts unless stipulated or ordered. Count subparts against the limit before serving.

Requests for production: describe each category with reasonable particularity; ask for metadata and native format where it matters; pair each category with the custodian likely to hold it. Neither SCRCP 34 nor FRCP 34 sets a numerical limit.

Requests to admit: aim them at the decisive facts of the controlling precedent and at authenticity, so those facts are fixed for summary judgment. One fact per request; no compound or characterized requests. Limits: SCRCP 36(c) allows 20 requests per party including subparts unless leave is granted for good cause, but requests on the genuineness of documents or tangible things are not counted against the limit, which makes authenticity requests and fact requests separate budgets; spend the 20 on the decisive facts. FRCP 36 sets no limit. Unanswered requests are deemed admitted after 30 days, and under SCRCP 36(a) a defendant has at least 45 days from service of the summons and complaint; calendar every response date through deadline-computation.

Strategy memorandum contents: the matrix rows targeted; the device chosen for each and why; the sequence; the limit count; anticipated objections and the narrowing ready for meet-and-confer; and how the answers will feed the Rule 56 record.

## PROFILE 7: Motion to compel memorandum

Facts permitted: the requests, the responses, the deficiency correspondence, and the record of the good-faith attempt to resolve the dispute.

Structure: a table setting out each request, the response, the deficiency, and the relief sought; the required statement of the consultation; the argument request by request or by category; any request for fees; both tables.

Consultation: in South Carolina, SCRCP 11(a) requires an affirmation that counsel communicated, orally or in writing, with opposing counsel and attempted in good faith to resolve the matter, with every motion except motions to dismiss, for summary judgment, for new trial, or for judgment notwithstanding the verdict; Family Court motions for temporary relief under Family Court Rule 21; motions in real estate foreclosure cases; and motions involving pro se litigants. Counsel may instead certify that consultation would serve no useful purpose or could not be timely held. In the District of South Carolina, Local Civil Rule 7.02 requires an affirmation of conferral on all motions except dispositive and the other listed motions, and FRCP 37(a)(1) separately requires the good-faith conferral certification on a motion to compel. Because the South Carolina rule reaches nearly every motion, check the consultation requirement on every profile, not only this one.

Trap: moving on requests never narrowed in the meet-and-confer. The judge will ask what was offered.

## PROFILE 8: Rule 56 memorandum, support or opposition

Facts permitted: admissible record evidence only, with exact cites: deposition testimony, sworn interrogatory answers, admissions, affidavits on personal knowledge, authenticated documents. Pleading allegations and unsworn client statements do not count.

Standard: no genuine issue of material fact and entitlement to judgment as a matter of law, with the evidence and inferences viewed in the light most favorable to the non-movant. In South Carolina, do not argue the mere-scintilla standard of Hancock v. Mid-South Management Co., 381 S.C. 326, 673 S.E.2d 801 (2009): Kitchen Planners, LLC v. Friedman, 440 S.C. 456, 892 S.E.2d 297 (2023), held that the scintilla standard does not apply under Rule 56(c) and overruled Hancock to the extent inconsistent [VERIFY both, and read Kitchen Planners in full for the standard it states]. Any older draft or brief in the matter that argues the scintilla standard is a REASSESS finding.

The affidavit for more discovery: SCRCP 56(f) permits the court, on the non-movant's affidavit that it cannot present facts essential to its opposition, to refuse judgment, continue the motion for affidavits, depositions, or discovery, or make any just order; FRCP 56(d) requires an affidavit or declaration giving specified reasons, and the court may defer or deny the motion, allow discovery, or issue another order.

Two tracks. Fact track: the statement of facts is built from the matrix, each fact in admissible form, ordered to mirror the decisive facts of the controlling precedent. Law track: where the motion turns on a pure question of law, keep the facts to the undisputed minimum and say why no fact dispute is material.

Opposing early, before discovery is complete: identify the specific facts needed, why they are in the movant's control, what discovery would produce them, and support it with the affidavit the rule requires for a continuance or further discovery.

Frontload (messing-advocacy M-H9 to M-H12): state the three or four decisive undisputed facts in one paragraph in the first pages, each with its record cite and expressly called undisputed (a lead sentence ending in a colon, items separated by semicolons, never bullets); when opposing, state the three or four genuinely disputed facts the same way, each with the evidence creating the dispute. Restate the standard tied to the kind of evidence at issue and show the result is right under any standard. When opposing, use the case's history: the discovery taken, the evidence produced, and earlier rulings that treated the issue as one for the factfinder. Explain statistical evidence in a footnote and make small disparities meaningful.

## PROFILE 9: Rule 59(e) memorandum

Facts permitted: the record at the time of judgment.

Grounds are narrow: the court misapprehended the facts or the law, overlooked controlling authority, or the judgment works a manifest injustice. It is not a second chance to argue the motion, and new arguments that could have been made earlier fail. Identify with pinpoint cites exactly what the order missed. The deadline differs between the courts and changed recently in state court. SCRCP 59(e), as amended by order dated April 30, 2026, requires the motion to be served not later than 20 days after receipt of written notice of entry of the order, replacing the former 10 days; the same amendment moved Rules 50(e) (judgment notwithstanding the verdict), 52(b), 53(d), 54(d), and 59(b) and (d) from 10 to 20 days. The amending order (Appellate Case No. 2025-002127, dated January 30, 2026) took effect immediately on April 30, 2026, after ninety days before the General Assembly without rejection. It contains no transition clause, so where written notice of entry was received shortly before April 30, 2026, calendar the 10-day date and flag the question. FRCP 59(e) allows 28 days after entry of judgment. deadline-computation sets the date on the day the order arrives, and any deadline register built on the 10-day period is a REASSESS finding. Use Jackson Module 7.

## PROFILE 10: Rule 60 memorandum

Facts permitted: the record, plus newly discovered evidence where that is the ground, with the diligence showing.

Match the motion to the precise Rule 60(b) ground. SCRCP 60(b) has five grounds (mistake, inadvertence, surprise, or excusable neglect; newly discovered evidence; fraud, misrepresentation, or misconduct; a void judgment; and satisfaction, release, or changed circumstances); FRCP 60(b) adds a sixth, any other reason that justifies relief, which a South Carolina motion cannot rely on. Show timeliness: a reasonable time, and no more than one year for grounds (1) through (3) in both systems. A void judgment has its own track. Use Jackson Module 7.

## PROFILE 11: Supporting and opposing memoranda generally

For any motion not profiled above. Facts permitted: the record in the current window, in the form the motion's standard requires. Supporting: lead with the strongest ground (Pass 1). Opposing: run Profile 13 on the movant's memorandum first, then open the argument with the affirmative reason the motion fails as a whole, stated as a positive heading, and take the movant's grounds in declining order of threat (messing-advocacy M-F2; Jackson Module 3 as amended). Nondispositive motions (discovery, scheduling, exclusion, sanctions, protective orders) use Jackson Module 21.

## PROFILE 12: Reply memorandum

Facts permitted: the same record as the opposition. Scope: only what the opposition raised. Open with a short introduction that works as a closing argument: why the client still wins, why the opposition's position is fundamentally flawed, and what it conceded by silence. Then rebuild the strongest attacked point and dismantle the opposition's answer, and so on in declining order. Write it so the judge could read it first. Do not repeat the opening memorandum, and raise no new argument or new evidence unless the rules and the court allow it; sharpening a preserved argument is permitted, dressing a new ground as an old one is not (messing-advocacy M-I3, M-I7, L-10). Argue the standard of review issue by issue where it is disputed (M-I10). Use Jackson Module 4 as amended.

## PROFILE 13: Analyzing the opponent's memorandum

Run before any opposition or reply. Map every factual assertion to its cite and test it against our ledger, flagging assertions with no cite, cites that do not say what is claimed, and facts outside the record the opponent's motion permits. Map every authority: verify it, read it in full, and record its decisive facts and how ours differ. Identify the opponent's record window and its gaps, the premises it concedes, and the contradictions (Hamilton checklist). State its strongest point honestly. Add messing-advocacy's checklists: the procedural record (failure to plead, self-contradiction, waiver, failure to object, stipulation, late concession; M-D3); the nine grounds for distinguishing (posture, governing law, standard, facts, type of party, amount of evidence, text, history, policy; M-C4); reading every quoted source in full and checking every ellipsis (M-C10); every ground for diminishing a persuasive authority (vacated, criticized, conflicting with this court's law, contrary to statute, absurd in result; M-C9); and the absence of any authority for the opponent's position, stated as narrowly as needed to be true (M-C7). The output feeds Stage 1 of the five-stage sequence.

## Style

No em dashes. Full paragraphs in memoranda. Numbered paragraphs only where the document form requires them (pleadings, discovery requests, responses). Never invent a fact, a cite, a rule number, or a deadline.