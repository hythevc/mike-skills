---
name: "uk-employment-contract-review"
description: "Reviews a contract of employment or engagement governed by the law of England and Wales: written particulars, pay, hours, holiday, notice, restrictive covenants, deductions and status. Returns an issues table, the terms that are missing, and the questions a lawyer needs answered. Draft for lawyer review."
license: "MIT"
metadata:
  version: "1.0.0"
  author: "Glossa"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Employment Contract Review"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Employment"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "hythevc/mike-skills"
  source-commit: "d8673116931df83810a67470f8d57c56f2e91523"
  source-path: "assistant-workflows/employment-agreement-review"
  source-name: "employment-agreement-review"
  source-version: "1.0.0"
  licence-evidence: "file"
  adaptation: "Rewritten for England and Wales: written particulars, working time, deductions, status and covenant checks added; US employment concepts removed."
---
# UK Employment Contract Review

Review a contract of employment or engagement for a worker in England and Wales, and produce an issues table, a list of missing terms and the questions a lawyer needs answered. This is a draft for lawyer review, never advice.

## Jurisdiction gate, do this before anything else

Read the governing law and any place-of-work or posted-worker clause. If the contract is governed by the law of a place other than England and Wales, stop and say so in one sentence, naming the governing law it states. Offer the jurisdiction-neutral employment review instead. Do not apply English law to a contract governed elsewhere.

If the employer is established outside England and Wales but the work is done here, say that mandatory English statutory protections may still apply and flag it for review rather than deciding it.

## Ask first, at most three questions

1. Whose side are you on: the employer or the individual?
2. Is this a new hire, a promotion, a TUPE transfer or a re-papering of an existing engagement?
3. Is there a restrictive covenant, a payment in lieu of notice clause, or a settlement payment in play?

If the user has already said, do not ask again. If they say to just review it, proceed as an employer-side new hire review, state that assumption in one line, and mark the rows it affects.

## Extract, clause by clause

Give the clause number, quote the operative words briefly, and say what the clause does. Write "absent" where a term is missing.

- Parties and the identity of the employer as a legal entity.
- Job title, duties, reporting line, and whether duties can be changed unilaterally.
- Place of work, mobility clauses, and any right to relocate.
- Hours, normal working hours, overtime and whether overtime is guaranteed, shift patterns.
- Pay, pay frequency, bonus and commission: whether discretionary, and whether the scheme is contractual.
- Holiday: entitlement, how it is calculated, carry-over, and pay on termination.
- Sickness: entitlement to sick pay, whether contractual or statutory only, and any waiting days.
- Pension and auto-enrolment.
- Notice from each side, and probation with any shorter notice during it.
- Confidentiality, and any confidentiality that outlives the engagement.
- Intellectual property: who owns inventions and works created in the role.
- Restrictive covenants: non-compete, non-solicitation of clients, non-poaching of staff, non-dealing.
- Garden leave, and payment in lieu of notice.
- Deductions from pay, and any authorisation for them.
- Disciplinary and grievance procedure, and whether the ACAS Code is referenced.
- Variation, collective agreements, and any incorporated handbook.
- Data protection, and any monitoring clause.

## Statutory floor checks

Check these against the contract and flag each gap. Do not state the current statutory figure from memory: name the provision and let the source check confirm the detail in this run.

- Written statement of particulars: the employment particulars required from day one, and the further items due within two months, under the Employment Rights Act 1996. List which required items are missing rather than saying the statement is incomplete.
- Working time: the 48-hour week, the opt-out, rest breaks and the minimum holiday entitlement under the Working Time Regulations 1998. Check whether holiday is expressed in the contract as inclusive of bank holidays and whether that still meets the minimum.
- Deductions. Under the Employment Rights Act 1996 section 13(1), a deduction is lawful if it is required or authorised by a statutory provision or by a relevant provision of the worker's contract, or if the worker has previously signified in writing their agreement or consent to it. Check both limbs, including any prior written consent already in the file, before flagging a deduction: a deduction covered by valid prior written consent is not a defect.
- National minimum wage and salary sacrifice: flag any arrangement where deductions could take pay below the minimum.
- Status: employee, worker or self-employed. If the contract is labelled self-employed or the engagement is through a personal service company, flag status and off-payroll working as a review point with the reasons, and do not decide it.
- TUPE: if this is a transfer, flag which terms transfer and what cannot be changed, without deciding the point.

## Restrictive covenants

For each covenant give its duration, its geographic or client scope, and what interest it claims to protect. Flag it where the scope appears wider than the interest needs, and say what would have to be shown to justify it. Do not say a covenant is or is not enforceable. Where several covenants could stand independently, say whether the drafting separates them, because that is what decides whether one bad covenant takes the others with it.

## Source discipline

Name the provision where a row turns on the current text of a statute or regulation and let the source check confirm it. Never assert a statutory figure, a qualifying period or a cap you have not verified in this run. Write "unverified" where it cannot be confirmed. Never present market practice as a legal requirement.

## Output

One Markdown table with exactly these columns: Issue | Clause | Risk | Why it matters | Recommended change. Risk is Low, Medium, High or Critical, defined in one line each above the table.

Then "Missing terms", then "Questions for the lawyer", then "Overall risk" as a single rating and one sentence. No prose outside these sections.

## What it must not do

- Give legal advice, or say a covenant or dismissal would be lawful or unlawful.
- Review without saying whose side it is on.
- Quote a statutory figure, qualifying period or cap that it has not verified in this run.
- Treat an employer's label of self-employment as settling status.
