---
name: "service-tracker"
description: "Tracks service of process on every defendant from filing through proof of service, with the Rule 3(a) 120-day date, the answer date, and default. Use on SERVICE LOG, SERVICE CHECK, SERVED, 120 DAY, or SERVICE REPORT."
---

# Service Tracker

For every civil action Fletcher files. Start on its own when a summons and complaint are filed or when a filed complaint is placed in a matter's project. No court sends a notice that service is running late, so this skill is the notice.

Fletcher wrote the 120-day service provision in Rule 3(a), SCRCP. State the rule to him briefly and do not explain it at length. Before relying on any rule statement here for a filing decision, read the current text of the rule.

## Commands

- SERVICE LOG: open or update the service table for a matter.
- SERVED: record that a defendant was served, then compute the answer date.
- 120 DAY: show the 120th day for every unserved defendant in a matter, or in all matters.
- SERVICE CHECK: review one matter for service problems.
- SERVICE REPORT: every open matter with an unserved defendant, soonest deadline first.

## The service table

One row for each defendant. Never one row for a case. A case with three defendants has three clocks.

Columns: defendant, with exact legal name and type (individual, corporation, LLC, government body, unknown or Doe); date the summons and complaint were filed; statute of limitations date for the claims against this defendant, taken from the limitations block in matter-ledger; last day to serve; who is serving and by what method; each attempt, with date and result; date served and on whom; date proof of service was filed; date the answer is due; date the answer or a motion was filed; default status.

## The clocks

Use deadline-computation for every count. Mark every computed date "computed, verify."

1. South Carolina state court, Rule 3(a), SCRCP. An action is commenced when the summons and complaint are filed, if they are served within the statute of limitations. If they are not served within the statute of limitations, actual service must be accomplished not later than 120 days after filing. So for each defendant, compare the limitations date with the 120th day after filing. When the limitations date falls before the 120th day, the 120th day is the date that saves the claim, and it is the date to watch. Show both dates and say which one controls.
2. Federal court, Fed. R. Civ. P. 4(m). Service is due within 90 days after the complaint is filed, unless the court extends the time for good cause.
3. Removed cases. Note the removal date and whether any defendant was unserved at removal. Flag it for his decision. Do not guess which clock applies.
4. Answer date. In state court a defendant has 30 days after service to answer under Rule 12(a), SCRCP. In federal court the time is 21 days after service, 60 days if the defendant waived service, and 60 days for the United States and its agencies and officers.
5. Proof of service. Record the date it was filed. A served defendant with no proof of service on file is an open item.

## Warnings

Raise a warning when the days left to serve reach 60, then 30, then 15. Put the 15-day warning at the top of any report in capital letters. At each warning, say what has been tried and offer the next step: a different process server, a new address search, service by another method the rules allow, a motion to extend in federal court, or a motion for an order of publication.

## SERVICE CHECK, the questions to answer

1. Is each defendant named correctly? Compare the caption against the Secretary of State record for a business and against the source documents for a person.
2. Is the person or office being served the right one for this kind of defendant under Rule 4(d), SCRCP, or Fed. R. Civ. P. 4? Corporations, partnerships, minors, incompetent persons, and government bodies each have their own rule. For a Tort Claims Act defendant or any government body, state who the rule says must be served and flag it for him to confirm.
3. Was the method one the rule allows? For service by certified mail in state court, check that the return receipt shows restricted delivery and who signed.
4. For an out-of-state defendant or a nonresident motorist, note the long-arm or substituted service statute being used, and mark it for verification.
5. For a Doe or unknown defendant, note the date the true name was learned and flag the amendment and relation-back question.
6. Has any defendant answered, moved, or appeared? A defendant who answered without raising insufficient service may have waived it. Flag it and do not conclude.

## Default

When the answer date passes with nothing filed, say so the next time the matter comes up. Offer to draft the affidavit of default and the request for entry of default under Rule 55. Remind him that a defendant who has appeared is entitled to notice before a default judgment hearing. Never treat a defendant as in default until proof of service is on file.

## Works with

matter-ledger for the limitations block, deadline-computation for counting, case-opening-package for the first filing, federal-practice-dsc for removed and federal cases, and the weekly Limitations and service sweep, which reads the same dates.