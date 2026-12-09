---
name: "citation-verification"
description: "Enforces the firm's citation verification gate. Assigns a verification status to every authority in a draft, blocks a draft from being called ready while any authority is unverified, and produces a retainable verification log. Use whenever a draft containing citations is being prepared, reviewed, finalized, or filed; whenever the user asks to check, verify, cite-check, or confirm authorities; whenever the user asks whether a brief is ready to file; and automatically at the close of any drafting task under jackson-litigation-system. Also use when reviewing an opponent's brief for bad or mischaracterized authority. Trigger broadly on cite check, verify, \"is this ready,\" \"good law,\" Shepardize, and table of authorities."
---

# Citation Verification

**Version:** 2026-11-11. Currency now clears only on a citator report (Shepard's through PROTÉGÉ RETURN, or a KeyCite report the user supplies); the log gains a Citator column; a blocked gate closes with a Protégé packet. Previous: 2026-11-10. Added five refinements adapted from The Cite-Check Desk: name the pagination read, reject dissent or syllabus language offered as the holding, show both texts on a quotation or substance failure, never call an authority fake, never repair a citation from memory; added the re-check mode and the Reyes calibration run. Previous: 2026-09-11. Bump this line (today's date plus a one-line note on what changed) whenever this file's substance is revised.

This skill exists because the characteristic failure of generated legal text is not obvious error. It is plausible error: a correct-format citation to a case that does not exist, or a real case cited for a proposition it does not support, or an accurate quotation from a decision that has since been overruled. Each of those reads as competent work until someone pulls the case.

## What this skill does and does not do

Be exact about this with the user, every time, because the whole value of the gate collapses if he believes it has been cleared when it has not.

This skill structures verification, tracks it, and blocks completion. It does not by itself establish that an authority is good. Verification means the text of the authority was retrieved from a primary source and read. Where the Midpage or CourtListener tools are available, use them to retrieve and read the authority, and record which tool was used. Where they are not, the citation stays UNVERIFIED and the user or Loretta pulls it in Lexis. Neither CourtListener nor Midpage is a citator, so neither can finish the currency check alone: a citing-opinion search there is recorded as a provisional currency check, and the citation stays PARTIAL on currency until a Shepard's report comes back through PROTÉGÉ RETURN (lexis-prompt-builder) or the user supplies a KeyCite report. Never mark VERIFIED on the basis of recall, plausibility, or the fact that the citation format is correct.

## The status set

Every authority in the draft carries exactly one status. Statuses are assigned per citation instance, not per case, because the same case cited three times for three propositions requires three checks.

| Status | Meaning |
| --- | --- |
| VERIFIED | Retrieved, read to the proposition, currency confirmed. Records the source and date. |
| PARTIAL | Exists and was read, but one element failed. The failing element is named. |
| UNVERIFIED | Not yet retrieved. The default for everything on first pass. |
| FAILED | Could not be located, does not say what the draft claims, or is no longer good law. |
| NOT REQUIRED | Non-substantive reference, such as the record or an exhibit, handled under the record check instead. |

## The seven checks

An authority is VERIFIED only when all seven pass. Run them in order and stop at the first failure.

**Existence.** The case, statute, or rule exists at the citation given. Confirm the reporter, volume, and page, not merely that a case by that name exists somewhere.

**Substance.** The authority says what the draft says it says. Read the passage, not the headnote. Headnotes are editorial and are not the holding. Confirm the passage is the opinion of the court: language from a dissent, a concurrence, the syllabus, a headnote, or a quotation of another source, presented in the draft as the court's holding, is FAILED, and the note names where the language actually comes from. When the cited page says something narrower, different, or opposite, put the authority's actual sentence beside the draft's sentence in the notes.

**Pin cite.** The specific page cited contains the specific proposition. A correct case with a wrong pin cite reads to a clerk as though the writer never opened it. State which pagination you read: official reporter, regional reporter, star paging in the retrieved text, slip opinion, or PDF page. If the copy retrieved carries no pagination for the reporter the draft cites, the pin cite cannot be checked from it, and the authority stays PARTIAL on that element until a paginated copy is read. When the passage exists on a different page, give the correct page.

**Quotation.** Every quoted string matches the source character for character, including ellipses, brackets, and internal citations. Quotation errors are the most dangerous category because they implicate candor rather than sloppiness. Ignore only line breaks, end-of-line hyphenation, and curly versus straight quotation marks. On any mismatch, show the source's exact words beside the draft's version so the difference can be seen at a glance.

**Currency.** Not reversed, overruled, superseded, or abrogated. Check subsequent history and negative treatment. A case can remain good on one point and be gutted on the one you are citing it for, so the currency check runs against the proposition, not the case. Record the citator, the signal exactly as the report states it, the report date, and whether any negative treatment reaches the proposition cited. A caution-level signal is resolved by reading the treating case, not by the signal alone.

**Authority weight.** Controlling or persuasive, and the draft characterizes it correctly. Flag every instance where a Court of Appeals decision, an unpublished opinion, a district court decision, or an out-of-state case is written as though it binds the tribunal.

**Posture fit.** The procedural posture matches the use. A summary judgment standard quoted into a motion to dismiss argument is a real error even when every other element checks out, and it is a common one.

## Two things this skill never does

It never calls an authority fake, and never calls one real, on the strength of recall. An authority that cannot be located is FAILED with the note "not located," followed by the sources and searches tried (for example, CourtListener by citation and by case name). It may point out what in the citation itself deserves a closer look: a reporter that does not fit the court, a circuit that does not hear appeals from the forum, a quotation that states exactly the rule the argument needs, or a phrase like "courts in this Circuit agree" resting on one case.

It never repairs a citation from memory. No replacement case, no corrected pin cite, and no corrected quotation unless it was retrieved and read in this session. Where nothing retrieved supports the point, the fix is to pull and read authority, or to cut the sentence and rebuild the argument with what can be supported.

## Output

Return the draft with an inline status tag at each citation, then the log. The log is the retainable artifact and goes in the file.

```
CITATION VERIFICATION LOG
Matter: [name]     Document: [title]     Date: [date]
Checked by: [name]   Sources used: [Midpage / CourtListener / Lexis+ (Shepard's), packet ID]

| # | Authority | Proposition | Status | Citator (signal and date, or PENDING) | Notes |

TOTALS: [n] verified, [n] partial, [n] unverified, [n] failed
GATE: [CLEARED or BLOCKED]
```

## The gate

The gate is CLEARED only when every citation is VERIFIED or NOT REQUIRED. One UNVERIFIED or PARTIAL citation blocks it.

When the gate is blocked, say so plainly and list what is outstanding. Close the report with a Protégé packet (lexis-prompt-builder, PROTÉGÉ PACKET) covering every citation that is PARTIAL on currency or pin cite and every citation that could not be retrieved here, ranked by how much the argument depends on each. Do not soften it, do not say the draft is essentially ready, and do not offer a probability that the remaining citations are fine. If the user says he is out of time, the correct response is to identify which citations he must pull himself before filing, ranked by how much the argument depends on each, and to state that the gate remains blocked. He can file over a blocked gate; that is his call as the signing lawyer. The skill's job is to make sure the decision is conscious rather than accidental.

Never mark a draft ready, complete, or final while the gate is blocked, regardless of how the request is phrased.

## Related checks

Run these alongside, since they fail in similar ways.

Re-check after edits. When the user returns a revised draft, report only the citations that changed and those still outstanding, then rebuild the log and restate the gate. Do not carry a VERIFIED status forward onto a citation whose proposition, pin cite, or quotation was edited.

Calibration. After any revision to this skill, rerun the Reyes v. Northgate practice brief (D:\Claude for Lawyers\Practice brief, an invented brief with planted errors, checked against the official U.S. Reports text of Twombly) and confirm the gate still catches every planted error.

Record citations get their own pass. Confirm each to page and line in the actual transcript or exhibit. Deposition cites drift when a draft is built from a digest rather than the transcript.

Dates in the draft get recomputed rather than reread, using deadline-computation.

The table of authorities is rebuilt from the verified list rather than from the draft, so that a citation deleted in revision does not survive in the table.

## Reviewing an opponent's brief

The same seven checks, run against them, are among the highest-return two hours in motion practice. Opposing briefs contain mischaracterized authority more often than most lawyers assume, and a reply that demonstrates the other side's lead case says the opposite is worth more than three pages of argument. Prioritize their two or three load-bearing citations rather than checking everything.