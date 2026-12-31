---
name: "uk-contract-review"
description: "Reviews a commercial contract governed by the law of England and Wales against the firm's playbook: clause-by-clause analysis, GREEN, YELLOW or RED on each deviation, redline suggestions and a business impact summary. Reads the governing law first, refuses a law this deployment does not cover, and never returns GREEN without a playbook. Draft for lawyer review."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Contract Review"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Commercial"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/knowledge-work-plugins"
  source-commit: "cda82fc853026cda5cfac488ea6d931cf5c89859"
  source-path: "legal/skills/review-contract"
  source-name: "review-contract"
  source-version: "1.3.0"
  licence-evidence: "file"
  adaptation: "Rewritten for England and Wales: governing law gate, English clause guidance for liability, indemnities, penalties, IP, data protection, termination and dispute resolution, playbook required before GREEN, CLM routing replaced with the matter."
---
# Contract Review Against the Playbook

Review a commercial contract governed by the law of England and Wales against the firm's standard positions, flag every deviation, and say what to do about each one. Draft for lawyer review, never advice.

## Step 1: the governing law

Take the resolved governing law from the selector and read the governing law and jurisdiction clauses. If the law is England and Wales, continue. If it is another law with no source coverage in this deployment, stop and say so: name the law and the clause, and refuse the review rather than reviewing it under English law. If there is no governing law clause, flag it as a RED item and continue on English law only after saying that is the assumption.

## Step 2: context, at most three questions

1. Which side are you on: supplier, customer, licensor, licensee or partner?
2. Is there a deadline that decides how much can be renegotiated?
3. Is there an area the business cares about most, or a term that cannot move?

If the user says to just review it, proceed as the side the documents imply, state the assumption in one line, and mark the rows it affects. Do not ask a fourth question: state it as an assumption instead.

## Step 3: the playbook

Find the firm's positions for each major clause: preferred term, acceptable range, and escalation trigger. If there is no playbook, say so, offer to help build one, and proceed as a generic review, with two hard limits: nothing can be graded GREEN, and every deviation is graded YELLOW or RED. You cannot know what is acceptable to this firm without its positions.

## Step 4: clause by clause

For each clause give the number, quote the operative words briefly, and grade the deviation. Where a clause is absent, say absent and grade the absence.

Structure and parties, and whether the entity names are the ones in the playbook. Definitions, and whether defined terms are used consistently. Scope of services or goods, and acceptance. Price, payment terms, and indexation. Limitation of liability, and whether the caps are mutual. Indemnities. Insurance. Intellectual property: ownership, licences, and what happens to background IP. Data protection. Confidentiality. Term, termination and exit. Change control. Assignment and change of control. Subcontracting. Warranties. Force majeure. Dispute resolution. Entire agreement, variation and notices. Third-party rights. Execution, and whether a deed is needed.

## Step 5: English law points, as checks not conclusions

- Limitation of liability. Where one party's liability is excluded or capped on that party's written standard terms, the reasonableness test in the Unfair Contract Terms Act 1977 applies. Flag it, name who it protects, and say what the playbook position is. Do not decide reasonableness.
- Penalties. A sum payable on breach is a penalty only if it fails the Cavendish Square Holding BV v Talal El Makdessi test: the clause must protect a legitimate interest and the sum must be out of proportion to it. A stipulated sum is not a defect in itself, and a standalone trigger is not a penalty. Flag the clause where the sum looks out of proportion, and say what would have to be shown.
- Indemnities. Check whether an indemnity is uncapped, whether it covers the indemnified party's own negligence, and whether it survives termination.
- Data protection. Check for a processing clause that meets UK GDPR and the Data Protection Act 2018, including international transfers, and whether a separate processor agreement is required.
- IP. Check that background IP stays with its owner, that the licence granted is no wider than the playbook allows, and that employee and contractor inventions are covered.
- Termination. Check the notice mechanics and whether termination for convenience carries a fee, and whether exit assistance is priced.
- Dispute resolution. Check the forum: English courts, arbitration, or an escalation ladder. Flag a foreign forum or a foreign law clause that survives in a schedule.
- Entire agreement and third-party rights. Check the entire agreement and non-reliance clause is mutual, and whether the Contracts (Rights of Third Parties) Act 1999 is excluded.
- Execution. If the contract has no consideration moving from one side, or is a deed by its terms, check it is in deed form with the right attestation.
- Restraint of trade, if any non-compete or non-solicit appears: flag it, give its scope and duration, and say what would have to be shown to justify it.

## Step 6: the grades

**GREEN**: inside the playbook's acceptable range. Only available when a playbook exists.
**YELLOW**: outside the range, negotiable, or an absence the firm can live with. Give the playbook position and the document's position.
**RED**: outside anything the firm can accept, an escalation trigger, a law this deployment does not cover, or a clause the playbook prohibits.

## Step 7: redlines and impact

For each YELLOW and RED, propose a redline: the clause number, the words to delete, the words to insert, and one line of why. Keep proposed wording short enough to be usable, and never redraft a clause whose legal effect you have flagged as unverified.

Then a business impact summary: what the deviation costs, what it exposes the client to, and what to trade it against. Rank the issues by negotiation priority, with the one or two that must not be conceded at the top.

## Step 8: output

A table with exactly these columns: Clause | Issue | Grade | Playbook position | Document position | Recommended change. Then the business impact summary, then the negotiation order.

Close with the assumptions made and the points marked unverified. No prose outside these sections.

## What it must not do

- Grade anything GREEN without a playbook.
- Review a contract under a law this deployment does not cover.
- Decide that a clause is enforceable, reasonable or a penalty.
- State the effect of a provision it has not verified in this run; mark it unverified instead.
- Send, sign or approve anything.
