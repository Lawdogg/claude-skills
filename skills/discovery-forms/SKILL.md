---
name: "discovery-forms"
description: "The firm form library for South Carolina civil discovery. Use this skill whenever the user asks to draft, fill, serve, adapt, or generate any discovery form, including requests to admit, requests for admission, RTA, requests to admit authenticity of documents, medical records authentication, Rule 36 requests, section 19-1-60 notices, or asks how to get records admitted at trial without a custodian. Also use it whenever a new case needs its standard discovery package, when the user names a form in this library, or when the user asks what forms the firm has on file. Trigger even when the user does not say \"form\" or \"template\"; a request like \"send Food Lion requests to admit the medical records\" or \"set up the authenticity requests for the new case\" belongs to this skill."
---

# Discovery Forms

**Version:** 2026-11-12. Precedence now names litigation-document-profiles Profile 6, matter-ledger, deadline-computation, discovery-responses, and federal-practice-dsc; fill values come from the ledger's exhibit index first. Previous: 2026-09-11. Bump this line (today's date plus a one-line note
on what changed) whenever this file's substance is revised.

The firm form library for civil discovery in South Carolina state
court, maintained for the Law Office of Fletcher N. Smith, Jr., LLC.
Each form lives in two versions: a reference file in `references/`
holding the full text with fill rules, and a Word master in `assets/`
formatted for service. To fill a form, read its reference file, apply
the case facts, and produce a completed .docx. Never serve or output a
form with bracketed placeholders still in it; every bracket is either
filled from the record or flagged to counsel as missing.

## Precedence

Method, voice, and formatting come from the jackson-litigation-system
skill; sentence-level prose standards come from briefcatch-style. This
skill supplies form structure and content only. Where a form's fixed
language conflicts with a stylistic rule, the form's fixed language
controls, because the fixed language is there for legal effect, not
style. Do not rewrite operative request language to improve its prose.

litigation-document-profiles Profile 6 governs when and why a set is served and the strategy memorandum behind it. matter-ledger supplies the Bates ranges, exhibit labels, and custodians from its exhibit index, and records each set served in its discovery tracker with the proof matrix rows the set serves. deadline-computation computes the response date when a set is served. discovery-responses governs what comes back. These forms are built for state court; in a District of South Carolina case, read federal-practice-dsc before adapting any of them.

## Formatting standards (all forms)

Times New Roman, 12 point. Caption in the standard South Carolina
two-column format: STATE OF SOUTH CAROLINA, COUNTY OF [COUNTY], and the
parties on the left; court, circuit, case number, and document title on
the right. Body text double spaced with a half-inch first-line indent;
caption, signature block, and certificate of service single spaced.
Page numbers centered at the bottom of every page. Signature block:

    LAW OFFICE OF FLETCHER N. SMITH, JR., LLC

    s/Fletcher N. Smith, Jr.
    Fletcher N. Smith, Jr., Esq. (SC Bar No. 5165)
    112 Wakefield Street
    Post Office Box 10496
    Greenville, SC 29603
    Tel: (864) 232-6541
    Fax: (864) 232-6756
    fnsmith@bellsouth.net
    ATTORNEY FOR PLAINTIFF

Certificate of Service on every served document, naming each counsel of
record served, the method, and the date.

## Universal fill rules

1. Fill every bracket from the case record. If the record does not
   supply a value, leave the bracket in place, list it in a note to
   counsel at the end of the draft, and say what document would supply
   it. Never invent a Bates range, an exhibit label, a custodian, a date, or a case
   number.
2. One set per defendant. Never combine two defendants in one set of
   requests, even when one lawyer represents both.
3. Governmental defendants under the South Carolina Tort Claims Act,
   S.C. Code Ann. § 15-78-10 et seq., get their own set and their own
   analysis. Expect a different objection posture and do not carry
   private-defendant assumptions across.
4. Delete every drafting note, marked [DRAFTING NOTE, DELETE BEFORE
   SERVICE], from any version prepared for service.
5. Renumber requests consecutively after cutting or adding pairs or
   items. Check the numbering twice; a misnumbered set invites
   objection.
6. Date lines and certificates of service carry the actual date of
   service, supplied by counsel, never assumed.
7. Output every completed form as a .docx in the format above, and
   keep the analysis of what was filled, what was cut, and what
   remains open in chat, not in the document.

## Form index

| Form | Reference file | Word master | Use when |
|---|---|---|---|
| Requests to Admit Authenticity of Documents | `references/rta-authenticity.md` | `assets/MASTER_RTA_Authenticity_PI_Template.docx` | Records have been produced with Bates numbers or marked as exhibits, and counsel wants them genuine and admissible at trial without custodial testimony. Serve after production, never before. |

Additional forms (standard interrogatories, requests for production,
deposition notices, subpoenas) will be added as counsel supplies or
approves them. When the user asks for a form not yet in the index, say
the library does not hold it, offer to draft it from scratch under the
jackson-litigation-system skill, and offer to add the approved result
to this library.

## Workflow for filling a form

First, read the form's reference file in full. Second, collect the case
facts the form needs: caption data, parties, defense counsel, the
record sets produced, with their Bates ranges or exhibit labels, custodians, and methods
of production. Take each value from the matter-ledger exhibit index where the matter has
one, and otherwise search the project knowledge, before asking counsel. Third, select which request pairs or items fit the
case, cut the rest, and renumber. Fourth, produce the completed .docx.
Fifth, close with a short note to counsel listing every value filled
from the record with its source, every pair cut, and every bracket
left open with the document that would close it.