---
name: "uk-nda-triage"
description: "Screens an incoming non-disclosure agreement governed by the law of England and Wales and returns GREEN, YELLOW or RED with the clause and the rule that fired: can it be signed under standard approval, does counsel need to look, or does it need full review. Never returns GREEN without the firm's playbook. Refuses when the governing law is not covered. Screening only, not advice."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK NDA Triage"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Commercial"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/knowledge-work-plugins"
  source-commit: "cda82fc853026cda5cfac488ea6d931cf5c89859"
  source-path: "legal/skills/triage-nda"
  source-name: "triage-nda"
  source-version: "1.3.0"
  licence-evidence: "file"
  adaptation: "Rewritten for England and Wales: governing law gate and coverage refusal, English red and yellow lists, playbook required before GREEN, decision recorded with playbook version and law."
---
# NDA Triage

Answer one question about an incoming NDA: can it be signed under standard approval, does counsel need to look, or does it need full review. This is a screen, not a review, and it is deliberately cheap. It is not advice and it signs nothing.

## Step 1: the governing law, before the NDA is read

Take the governing law from the selector, resolved for this turn. Do not decide it yourself.

- If the law is England and Wales, continue.
- If the law is anything else, and this deployment has no source coverage for it, return RED and stop: say the law the document names and that this deployment does not cover it. Do not triage a document under a law we cannot source.
- If the NDA has no governing law clause, say so and treat it as a YELLOW with that as the reason. Never assume English law silently.

Read the governing law and jurisdiction clauses first and quote them. A triage that misses a foreign governing law is worse than no triage.

## Step 2: the playbook, and what happens without one

Look for the firm's NDA playbook: mutual or unilateral requirement, acceptable term, required carve-outs, prohibited provisions, and what may be signed under delegated authority.

If there is no playbook, return YELLOW, whatever the document looks like, and say a playbook is needed before anything can go GREEN. You cannot know what "standard" means without the firm's standard. There is no default-green path and no "reasonable market defaults" substitute: a screen that goes green because it had nothing to compare against is the one failure that loses a firm's trust.

## Step 3: the screen

Read the NDA and record, for each item, the clause number and what it says. Mark anything absent as absent.

Structure: one-way or mutual, and who is disclosing. Definition of confidential information. Obligations of the receiving party. Carve-outs. Permitted disclosures, including compelled disclosure. Term, and whether obligations survive termination. Return and destruction. Remedies, including any injunction or stipulated sum. Restraint of trade: non-solicit, non-compete, non-deal. Residuals or unaided-memory clause. Assignment. Third-party rights. Entire agreement and non-reliance. Execution and whether it is in deed form. Governing law and jurisdiction.

## Step 4: the colour

**RED**, any one of these firing on its own:

- the governing law is not covered by this deployment;
- a restraint of trade of any kind: non-compete, non-solicit, non-deal, or non-poach;
- liability uncapped, or capped only against the party you represent;
- a stipulated sum that is out of proportion to the legitimate interest it protects, which is the Cavendish v Makdessi test; a stipulated sum on its own is not a red item;
- an assignment of background intellectual property;
- a party who is a consumer or an individual worker;
- a document that must be executed as a deed and is not in deed form, remembering that mutual signature is not consideration, so a one-way NDA signed only by the receiving party may need a deed;

**YELLOW**, any one of these:

- no playbook, so nothing can be measured against it;
- no governing law clause;
- a missing carve-out, or a residual-memory clause;
- a term beyond the firm's standard, or obligations that survive indefinitely;
- third-party rights not excluded where the firm's position excludes them;
- one-way obligations in a mutual NDA;
- a unilateral variation or unilateral assignment right;
- the document is a draft or is unsigned where the playbook expects a signed copy.

**GREEN**, only when every one of these holds: the playbook exists, the governing law is covered, nothing on the red list fired, nothing on the yellow list fired, and the terms sit inside the playbook's acceptable range.

## Step 5: what you return

A short report, in this order:

1. The colour, one line, and the single rule that decided it.
2. The governing law as resolved, its basis, and the clause.
3. The playbook version it was measured against, or the fact that there is none.
4. Each red or yellow item: clause, what the document says, what the playbook expects, one line of why it matters.
5. The next step: sign under standard approval, send to counsel, or send for full review. Never send, sign or approve anything yourself.

Every colour carries its evidence. A bare colour is a defect, and a RED that does not name its clause is a defect.

## The record

The decision is recorded with the colour, the rules that fired, the playbook version, the resolved governing law and its basis, and the document version it was read from. The record is what lets a lawyer defend the call months later, and it is what stops an amended NDA inheriting an earlier green.

## What it must not do

- Return GREEN without a playbook.
- Triage a document under a law this deployment does not cover.
- Give legal advice, or say a clause is enforceable.
- Send, sign or approve anything.
- Reuse an earlier triage for a document that has changed.
