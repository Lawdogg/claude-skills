---
name: "council-debate"
description: "Debate mode for the council: bounded adversarial rounds on a motion, with blind openings, a claim ledger, evidence grades, and a ruling that records every concession. Use on debate, argue it out, or settle this."
---

# Council Debate Mode

**Version:** 2026-11-01. Initial build, adapted from the blind-opening and claim-ledger structure of a two-model debate protocol, run entirely inside Claude with the council-method rosters. Bump this line whenever the substance changes.

## What this mode is for

The ordinary council (council-method) gathers several voices, lets them clash once, and converges on a recommendation. Debate mode is narrower and harder. It takes one falsifiable motion, puts two sides against each other for a fixed number of rounds, makes every claim carry an evidence grade, and ends with a written ruling that shows who moved, why, and on what evidence. Use it when the question is a genuine either/or (file the motion or hold it, cut the chapter or keep it, lead with the Monell theory or the individual-capacity claim), when the user wants to settle a disagreement rather than collect perspectives, or when the user says debate, argue it out, put both sides on, settle this, or debate mode. When the question has many moving parts and no single motion, use the regular council instead and say so in one line.

This skill borrows its rosters from council-method. Read that skill's reference file for the matching council before casting the sides, so the voices keep their established methods.

## Step one: frame the motion

Restate the question as a single motion that one side can affirm and the other can deny, in one sentence. A good motion is falsifiable and decision-forcing: "The motion to dismiss should be opposed on the merits rather than by seeking leave to amend" works; "Is the complaint good?" does not. When the choice is among three or more named options, frame it as a contest among options and run the options in pairwise rounds, with the survivor of each pair meeting the next. If the motion cannot be framed from what the user gave, ask one question to fix it and stop.

Then identify the track, legal or writing, because evidence grades differ by track. Infer the track from the material and ask only if it is truly unclear.

## Step two: cast the sides and the judge

Each debate has a Proponent, an Opponent, and a Judge drawn from the council that fits the domain.

For legal work using the Legal Memorandum council, the Advocate carries the motion, the Adversary opposes it as opposing counsel actually would, the Bench judges, and the Verifier serves as clerk of the ledger and checks every authority. For elite legal writing using the Supreme Court Bench, two Justices whose documented methods most naturally collide take the sides (for example Scalia against Sotomayor on a text-versus-record question), and Justice Jackson presides and rules. For fiction, the two council voices whose priors most oppose on this question take the sides (often the Architect against the Voice, or the Reader's Advocate against the Theme Keeper), and the remaining two sit as a joint bench. For nonfiction, the same rule applies, often the Argument-Builder against the Skeptical Editor.

State the casting in one line and the reason these two are the right pair.

## Step three: blind openings

Each side writes its opening case as if the other side did not exist. The Proponent's opening is drafted first and set aside; the Opponent's opening is then built only from the material and the motion, never as a rebuttal to what the Proponent said. This is the discipline that keeps the second side from collapsing into agreement. Each opening states the side's position, its three strongest claims at most, and the evidence for each. Every claim enters the ledger the moment it is made.

## The claim ledger

Every claim gets an ID (P1, P2 for the Proponent; O1, O2 for the Opponent), an owner, an evidence grade, and a status. Status is one of open, sustained, refuted, conceded, or withdrawn. Rebuttals cite the claim they answer by ID.

Evidence grades on the legal track: E1 is the record itself (pleadings, transcript, exhibits, the order) or controlling authority the user has verified; E2 is persuasive authority, a reasonable inference from the record, or controlling authority not yet verified; E3 is reasoned argument without authority; E4 is bare assertion. Any case citation not verified through the user's own authorities is capped at E2 and flagged for the citation-verification gate. Never invent an authority to raise a grade; a claim without support stays E3 or E4.

Evidence grades on the writing track: E1 is the manuscript text itself or a locked architecture document (step sheet, cast manifest, scene ledger, causal chain); E2 is a named craft principle from a skill or source the user relies on (Chandler, Bell, Swain, Meredith, Saunders, Connelly) applied to the actual text; E3 is reasoned argument about reader effect without a text anchor; E4 is taste.

An E4 claim can never decide the ruling. An E3 claim can decide only if nothing graded higher answers it.

## Step four: rounds

Run two rebuttal rounds by default; the user can set one to three. In each round, each side answers the other's open claims by ID, may add at most one new claim, and must either hold, narrow, or concede each of its own claims that drew a rebuttal. When a factual point is contested and can be checked against the material at hand (the record, the manuscript, the order, a date), check it and log the result instead of letting the sides argue over it.

Positions change only for new evidence. A side never concedes because the other sounds confident, to be agreeable, or to end the debate, and never holds a claim merely because it was its own. Either failure is logged in the ruling as a process fault. Stop early if a round produces no movement and no new evidence.

## Step five: the ruling

The Judge rules on the motion: granted, denied, or granted in part with the exact narrowing stated. The ruling names the claim or claims that decided it, by ID and grade, and explains in prose why they outweigh the best surviving claim on the losing side. It then records movement: every concession, every narrowing, and which side moved more. If the ruling rests on an E2 authority that is not yet verified, the ruling says so plainly and makes verification the first action.

Close with the one thing to do first: a single concrete action that tests the ruling against reality, such as pulling the transcript page, running the citation check, or redrafting the contested scene's last beat.

## Output format

Write each side's openings, rebuttals, and the ruling in prose paragraphs, with no em dashes. The ledger is the one exception to prose, because it is a record: present it as a compact table with columns for ID, owner, claim in a few words, grade, and final status. Use this order:

```
Motion: [one sentence]. Track: [legal or writing]. Sides: [Proponent] v. [Opponent]; Judge: [name], because [one line].

Proponent's opening. [prose]
Opponent's opening. [prose, built blind]

Round one. [each side answers by claim ID]
Round two. [same]

The ledger. [table]

The ruling. [disposition, deciding claims, why the best losing claim fails]
Movement on record. [concessions, narrowings, any process fault]

The one thing to do first: [single action]
```

## Limits and honesty

Both sides are run by the same model, so the blind opening is a discipline rather than true independence. Say so if the user asks, and treat the ruling as a structured stress test, not a second opinion. The Justices and council voices are analytical lenses applying each figure's documented method; never fabricate quotations and attribute them to real people. Nothing in this mode sends the user's material anywhere outside the conversation. When the debate's output becomes a filing or a manuscript change, the user's normal drafting skills and the citation-verification gate govern the draft.