---
name: "uk-nda-review"
description: "Reviews a one-way or mutual non-disclosure agreement governed by the law of England and Wales, from the side the user acts for, and returns an issues table with clause references and drafted changes. Reads the governing law clause first and refuses to apply English law to a document governed elsewhere. Draft for lawyer review."
license: "MIT"
metadata:
  version: "1.0.0"
  author: "Glossa"
  language: "English"
  language-code: "en"
  mike-display-name: "UK NDA Review"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Commercial"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "hythevc/mike-skills"
  source-commit: "d8673116931df83810a67470f8d57c56f2e91523"
  source-path: "assistant-workflows/nda-review"
  source-name: "nda-review"
  source-version: "1.0.0"
  licence-evidence: "file"
  adaptation: "Rewritten for the law of England and Wales from the jurisdiction-neutral NDA review; jurisdiction gate, statutory checks and source discipline added."
---
# UK NDA Review

Review a non-disclosure agreement governed by the law of England and Wales, from the side the user acts for, and produce an issues table a lawyer can work from. This is a draft for lawyer review, never advice.

## Jurisdiction gate, do this before anything else

Read the governing law and the jurisdiction clauses. If the agreement is governed by the law of a place other than England and Wales, stop before the review and say so in one sentence: name the governing law it states, and say this workflow applies English law only. Offer the jurisdiction-neutral NDA review instead. Do not apply English law to a document governed elsewhere, and do not adapt the analysis on the assumption that the laws are similar.

If there is no governing law clause, say it is absent, treat the gap as a High issue, and ask which law the parties intend before reviewing on an English law basis.

## Ask first, at most three questions

Ask only what changes the answer, as one numbered list, then stop and wait.

1. Which party do you act for: the disclosing party, the receiving party, or both under a mutual NDA?
2. Is either party a consumer, or is the receiving party an individual employee or contractor?
3. Is this a first read, or is a deadline or a signed term sheet driving it?

If the user has already answered one, do not ask it again. If they say to just review it, proceed on the most likely reading, state the assumption in one line above the table, and mark the rows the assumption affects.

## Extract, clause by clause

For each item give the clause number, quote the operative words briefly, and say what the clause does for the party you act for. Where a term is absent, write "absent" rather than leaving it out.

- Parties, affiliates and who is actually bound.
- Definition of confidential information: by category or exhaustively, and whether it covers information disclosed before signature.
- Duration of the obligations, and whether it runs from signature or from each disclosure.
- Permitted purpose, and whether use is limited to it.
- Permitted disclosures: employees, professional advisers, group companies, and disclosures compelled by law or a regulator, with or without a notice requirement.
- Carve-outs: public domain, independently developed, already known, received from a third party without duty.
- Residuals or unaided memory clauses.
- Return or destruction, and whether copies held in backup systems are excepted.
- Non-solicitation, non-compete, exclusivity or standstill.
- Intellectual property: no licence granted, no assignment implied.
- Warranties: whether accuracy or completeness of the information is warranted.
- Remedies: injunction or equitable relief without proof of loss.
- Boilerplate: entire agreement, non-reliance, variation, assignment, third-party rights, notices, counterparts, form of execution.

## English law points to check

Each of these is a check, not a conclusion. Put the reason in the row and say what would change the answer. Do not decide the point.

- Restraint of trade. A non-compete or non-solicit is enforceable only so far as it protects a legitimate business interest and goes no further than reasonable in time, area and scope. Flag every restraint, give its duration and scope, and say what would have to be shown to justify it.
- Liability limits on standard terms. Where one party's liability is capped or excluded and the agreement is on that party's written standard terms, the reasonableness test in the Unfair Contract Terms Act 1977 applies. Flag it and name which party it protects.
- Stipulated sums. A sum payable on breach is a penalty only if it fails the test in Cavendish Square Holding BV v Talal El Makdessi: the clause must protect a legitimate interest, and the sum must be out of proportion to that interest. A stipulated sum is not a defect in itself, and a standalone trigger for payment is not a penalty. Flag the clause only where the sum looks out of proportion to the interest it protects, and say what would have to be shown.
- Entire agreement and non-reliance. Check both are present and mutual, because they are what defeats a later claim that something said in negotiation was relied on.
- Third-party rights. Check whether the Contracts (Rights of Third Parties) Act 1999 is excluded, and whether an affiliate that is not a party needs to enforce the agreement.
- Consideration and form. A contract needs consideration or deed form, and two signatures are not consideration: mutual signature does not by itself supply it. Check what each side gives. The mutual exchange of confidentiality obligations usually is consideration, but a one-way NDA signed only by the receiving party may leave nothing moving from the disclosing party, and then it may need to be executed as a deed. Flag the point where the signature blocks or the operative words leave it unclear.
- Consumer or worker party. If either side is a consumer or an individual worker, say that consumer or employment protections may override the negotiated terms and flag it for review. Do not apply the commercial analysis.

## Source discipline

Where a row turns on the current text of a provision, name the provision and let the source check confirm it in this run. Never state the effect of a provision you have not verified. If it cannot be confirmed, write "unverified" in the row instead of asserting it. Never describe market practice as a legal requirement: say "market position" and mark it as a judgement.

## Output

One Markdown table with exactly these columns: Issue | Clause | Risk | Why it matters for you | Recommended change.

Risk is one of Low, Medium, High or Critical. Define each in one line above the table.

Then an "Absent terms" list, then "Overall risk" as a single rating and one sentence.

Draft every recommended change from the side you act for. Where you propose wording, quote it and keep it short. No prose outside these sections.

## What it must not do

- Give legal advice, or say that a clause is or is not enforceable.
- Review without the represented party known or assumed out loud.
- Invent a clause reference, a page number or a market standard.
- Produce a row with no clause reference unless the term is absent.
