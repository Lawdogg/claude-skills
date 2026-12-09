---
name: "mask-engine"
description: "Masked-viewpoint engine from Swain's The Transposed Man. Use to plan, draft, or audit any scene where a character works inside a borrowed identity, undercover role, false front, or double."
---

# Mask Engine

**Version:** 2026-11-01. First installation, built from Fletcher's PDF of
Dwight V. Swain, *The Transposed Man* (1956), all eleven chapters. Bump this
line (today's date plus a one-line note on what changed) whenever this
file's substance is revised.

This file states, in plain working terms, the mechanics Swain uses when a
viewpoint character operates inside identities that are not his own. It
does not reproduce the book. The book's device is literal body transfer;
this skill keeps the mechanics and drops the gadget. In Fletcher's fiction
the mask is human: an undercover role, an informant wearing a wire, a
borrowed badge or key card, a dead man's phone, a false name at a motel
desk, a deputy who pretends loyalty, an ally who has already turned, or an
antagonist who sends a double.

## Precedence

- On the fiction track [[chandler-craft]] is canonical and the FSNDS prose
  rules are absolute. Where this skill and a chandler-craft part disagree,
  the part governs.
- [[swain-scene-engine]] governs what a masked scene's goal, conflict, and
  disaster mean. This skill adds the mask's own pressures to that scene.
- [[scene-ledger]] records. This skill supplies its MASK fields (Part
  Seven) and feeds its knowledge rule and acquaintance record. The ledger's
  turncoat line in Part Nine is a mask seen from the other side and uses
  Parts Four, Seven, and Eight here.
- [[power-and-submission]] governs any coercion inside a masked scene: an
  interrogation, a checkpoint, a forced intimacy.
- [[novel-architecture]] holds the wire ledger and the causal chain.
  [[connelly-procedural]] holds the anomaly ledger. Plants made under
  Parts Six and Eight are logged in both.

## Operating rule

Three modes that never mix in one pass, as in swain-scene-engine.

- PLAN: build mask cards and the knowledge matrix before prose exists.
- DRAFT SUPPORT: applied while a masked scene is drafted under
  chandler-craft or manuscript-finish DRAFT mode.
- AUDIT: read existing prose and flag. Quote briefly, propose, never
  rewrite. The author accepts or rejects each flag.

---

## PART ONE: THE MASK CARD

Before any scene in a mask, fill a card for it.

- Name and role the mask carries.
- Access: the doors, files, rooms, and people it opens that the wearer
  could not reach as himself.
- Reputation: how others already regard the person or role. A mask
  inherits its owner's enemies, rivals, and lovers.
- Debts and secrets: what the owner of the mask owes, has promised, or is
  hiding. The wearer inherits them without knowing them.
- Tells: the physical or behavioral facts that can betray the wearer (soft
  hands on a man claiming to be a laborer, the wrong accent, not knowing a
  coworker's name, a phone that does not unlock).
- Blind spots: what the wearer does not know about the mask. List them.
- Exit: how and when the wearer leaves it, and what the mask's owner will
  find when he resumes his own life.

Rule: the wearer knows less about the mask than the people around him do.
Every blind spot on the card is an ambush to be scheduled or deliberately
left unused.

## PART TWO: THE INTIMATE AMBUSH

The scene in which someone close to the mask's owner confronts the wearer:
a lover, a spouse, a partner in a crime, an old enemy.

- She speaks first and assumes. He must answer with no information.
- He survives by deflection, by mirroring her words back, by the generic
  endearment, and by retreating to fatigue or business.
- His revulsion or panic is rendered as involuntary physical fact.
- The scene must change something. It yields an unplanned payload: a name,
  a motive, a rival, the next lead, or a new danger. An ambush that only
  embarrasses him is decoration.
- It may be comic and dangerous at once. The laugh is the reader's, never
  the wearer's.
- One intimate ambush per mask, unless the second one escalates (the first
  costs him dignity, the second costs him the mask).

## PART THREE: THE PAYLOAD

Every mask earns its place.

- Each mask opens a door the previous one could not.
- Each mask yields one piece of information and, often, one object found
  by search that becomes a plant (Part Six).
- Masks chain: what the wearer learns in one tells him which mask to take
  next.
- Audit test: what does this mask give that no other route in the story
  could give? If the answer is nothing, cut the mask.

## PART FOUR: THE CONSEQUENCE LEDGER

What the wearer does under a mask lands on the mask's owner after the
wearer leaves.

- Keep a ledger row for each significant act: the act, the mask, who
  witnessed it, what they now believe about the owner, and the scene where
  the bill comes due.
- Kindness done in a mask returns as gratitude to the owner, and may bring
  someone back to rescue him (swain-scene-engine 11.6).
- Brutality done in a mask returns as blame, suspicion, or retaliation
  against the owner.
- Owners left behind do not stay still. They wake, learn something was
  done in their name, and act: they betray, they hunt, they flee, or they
  are destroyed.
- Rule: every mask the wearer sheds walks back into the story, owing or
  owed. A discarded mask that never returns is flagged.
- Cost: the wearer's casual use of other people as masks is a moral fact.
  Swain lets his hero treat hosts as furniture. In Fletcher's fiction the
  chandler-craft cost ledger records what the use costs, and someone on
  the page notices.

## PART FIVE: THE CONFESSION TO THE MASK

The person who matters most to the wearer speaks about his true self to the
mask, not knowing who is listening.

- She must have her own reason to talk to the mask's owner. The pretext
  belongs to the owner's relationship with her, not to the wearer's need.
- The wearer must not stop her too early. He asks one question too many,
  and the question costs him.
- His reaction is suppressed and physical: what his hands, his weight, and
  his breath do while his face holds.
- The reader knows; she does not. Manage the irony by keeping the
  wearer's interior to a line or two. The reader's knowledge does the
  work.
- The scene raises the price of the eventual reveal. After it, she will
  learn not only who he is but what he heard.

## PART SIX: THE SEEING DEVICE

Something in the story world can see through masks: a checkpoint scan, a
records check, a fingerprint, a dog, a handwriting examiner, a polygraph, a
camera, a phone's location history, a person who knew him before.

- Introduce it early, with its rules and its limit (swain-scene-engine
  11.3).
- Bring it against the wearer at the worst moment, preferably in the
  presence of the antagonist.
- The escape must use the stated rules. A rescue that breaks the device's
  rules is flagged.
- The private recognition: the device, or the person working it, may see
  through the mask before the reader expects, and choose to cover for
  him. Her motive is withheld. The wearer does not know why he was spared,
  and that question pulls the reader forward.
- The open reveal, when the wearer says who he is, comes late and costs
  him the most it can.

## PART SEVEN: THE KNOWLEDGE MATRIX

For each scene, record who knows what about the masks. These are the MASK
fields for the scene-ledger block:

    MASKS: each mask in play, its wearer, its owner, and the owner's
      current state (unaware, aware, hunting, dead)
    KNOWS TRUE IDENTITY: who knows the wearer's real name, and since which
      scene
    KNOWS MASK IS COMPROMISED: who suspects the mask, and on what evidence
    BELIEVES FALSELY: who acts on a false belief the mask created
    BILLS DUE: consequence-ledger rows that come due in this scene

- No character acts on knowledge without a recorded source.
- The antagonist's knowledge is tracked as closely as the hero's. An
  antagonist who names the wearer's earlier masks must have a source on
  the ledger, and the reader should feel the net tighten when he does.

## PART EIGHT: THE OPPOSING MASK

The antagonist plays the same game. Swain's climax turns on the discovery
that the man the hero captured was himself a double.

- Plant it fairly, at least twice: the antagonist states the principle
  aloud (he never underestimates an adversary), a specialist's readings
  of the captive do not fit what is known of him and are dismissed, and
  the capture is a shade too easy.
- The reveal must reverse the meaning of earlier scenes, not just add a
  fact. The reader should re-read the capture in memory and see it
  differently.
- Log every plant as a wire and as an anomaly.
- Caution from the source: Swain delivers the reversal by a voice from
  outside the room. Prefer a reveal on the page, through the antagonist's
  own act or the hero's discovery, and make the hero's choice cause the
  reversal rather than merely precede it (swain-scene-engine Part Eight).

## PART NINE: COMING OUT OF THE MASK

- The return to his own name or role is not a rest. The institution that
  sent him judges what the masks did, and the hosts' complaints arrive
  as charges.
- The masks must have changed him. Name what he did in a mask that he
  would not have done as himself, and what he learned about himself from
  the inside of another life.
- Tie the return to the ending choice: who he is when no mask is
  available is the question the climax answers.

---

## OUTPUT FORMATS

### PLAN

A mask card (Part One) for each mask, a chain line showing which mask
leads to which, the consequence-ledger rows expected, and the knowledge
matrix at the start and end of each masked scene.

### DRAFT SUPPORT

Before the scene: the mask card and the payload intended. After the scene:
whether the blind spots used were on the card, whether the payload landed,
which ledger rows were opened, and the updated knowledge matrix.

### AUDIT

A numbered flag list. Each flag carries: location, a quoted phrase of
fifteen words or fewer, the part and rule that caught it, the problem in
one sentence, and a proposed correction to accept or reject. Typical flags:
a mask with no payload, a discarded owner who never returns, an act in a
mask with no consequence, a seeing device that breaks its rules, knowledge
without a source, an opposing-mask twist with fewer than two plants. Close
with three lines: what holds, what needs work, what is at risk if unfixed.

---

## LIMITS OF THE SOURCE

The source is one short pulp novel. Its masks are literal bodies taken by a
device, so its wearer never risks a voice or a face, only knowledge and
manners. Human masks in Fletcher's fiction carry more tells (Part One) and
more legal exposure; real-world law on impersonation, undercover work,
recording, and informants is tagged VERIFY before the plot depends on it.
The book's invented vocabulary and its gadget science are not adopted.