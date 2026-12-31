---
name: "uk-commercial-lease-review"
description: "Reviews a commercial lease of premises in England and Wales from the tenant's or the landlord's side: term, break clauses and their conditions, rent review, repair and dilapidations, alienation, use, security of tenure and guarantees. Returns an issues table and a dated break clause calendar. Draft for lawyer review."
license: "MIT"
metadata:
  version: "1.0.0"
  author: "Glossa"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Commercial Lease Review"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Real Estate"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "hythevc/mike-skills"
  source-commit: "d8673116931df83810a67470f8d57c56f2e91523"
  source-path: "assistant-workflows/commercial-lease-review"
  source-name: "commercial-lease-review"
  source-version: "1.0.0"
  licence-evidence: "file"
  adaptation: "Rewritten for England and Wales: security of tenure, break conditions, dilapidations, AGA 1995 and rent review checks added; US lease concepts removed."
---
# UK Commercial Lease Review

Review a lease of commercial premises in England and Wales and produce an issues table plus a dated break clause calendar. This is a draft for lawyer review, never advice.

## Jurisdiction gate, do this before anything else

Read the governing law clause and check the premises are in England or Wales. If the lease is governed by another law, or the premises are in Scotland, Northern Ireland or elsewhere, stop and say so in one sentence. Scottish leases, in particular, are a different legal system and nothing here applies to them.

## Ask first, at most three questions

1. Whose side are you on: the tenant or the landlord?
2. Is this a new lease, an assignment, an underletting or a renewal?
3. Is there a completion date or a break date that has to be met?

If the user has already said, do not ask again. If they say to just review it, proceed as a tenant-side review of a new lease, state the assumption in one line, and mark the rows it affects.

## Extract, clause by clause

Give the clause number, quote the operative words briefly, and say what the clause does for the side you act for. Write "absent" where a term is missing.

- Parties, the landlord's title, and any superior lease the lease is subject to.
- The premises: defined by plan, and whether the plan and the description agree.
- Term, commencement date, and whether the term is contracted out of security of tenure.
- Rent, rent commencement, rent deposit, and whether VAT is payable.
- Rent review: timing, basis (open market, upwards only or not), assumptions and disregards, and the dispute mechanism.
- Break clauses: who may break, on what date, on what notice, and on what conditions.
- Repair: who repairs what, whether the obligation is full repairing and insuring, and any schedule of condition limiting it.
- Service charge: the tenant's proportion, a cap, exclusions, and whether a recognised code is referenced.
- Insurance: who insures, whether the cost is recovered, and any obligation to insure against loss of rent.
- Alienation: assignment, underletting and sharing, and whether landlord consent is qualified.
- Permitted use, and any restriction on hours or on the trades allowed.
- Alterations and signage.
- Forfeiture, re-entry and any proviso for re-entry.
- Guarantees, rent deposits, and any authorised guarantee agreement.
- Stamp duty land tax for premises in England, or land transaction tax for premises in Wales, which replaced it on 1 April 2018, and any registration requirement.

## English law points to check

Each of these is a check to flag, with the reason, not a conclusion to reach.

- Security of tenure. A business tenancy is normally protected, so the tenant has a right to a new lease on termination unless the lease is validly contracted out. Check whether the lease says it is contracted out and whether the prescribed procedure was followed: the landlord's notice in the Schedule 1 form under the Regulatory Reform (Business Tenancies) (England and Wales) Order 2003, and then the Schedule 2 requirements. Those requirements offer two routes and a statutory declaration is only one of them: a statutory declaration where the tenant signs before the lease is granted, or a simple declaration where the tenant has already been in occupation for at least 14 days before signing. Work out which route the facts call for before treating the contracting out as defective. Flag a contracted-out lease as a High issue for a tenant, and say what has to be verified before exchange.
- Break conditions. A break right is lost if any condition is not met to the letter. List every condition (no arrears, vacant possession, notice form and timing, payment of a break premium) and flag each as a compliance point with its deadline. This is where tenants most often lose a break.
- Rent review. Check whether the review is upwards only and whether the assumptions and disregards could defeat a tenant's argument about the state of the premises.
- Repair and dilapidations. Where the obligation is full repairing and insuring with no schedule of condition, say that the tenant is taking on the cost of the building's existing condition and flag it.
- Alienation. Check whether assignment of the whole is permitted with consent not to be unreasonably withheld, and whether the landlord can charge a fee or require a guarantor. Check the position on the tenant's release from its covenants after an assignment.
- Guarantees. Check whether a guarantee is capped, whether it is a full guarantee or an authorised guarantee agreement, and what it covers after an assignment.
- Insurance and uninsured risks. Where the tenant pays the insurance rent, check whether the landlord can recover the cost of insuring uninsured risks.
- Land transaction tax in Wales and stamp duty land tax in England are different taxes with different rates and different filing rules. Name the one that applies to these premises, flag the filing obligation and its deadline, and state no rate.

## Source discipline

Name the provision where a row turns on the current text of a statute and let the source check confirm it in this run. Never state a statutory deadline, a rate or a threshold you have not verified. Write "unverified" where it cannot be confirmed. Never present market practice as a legal requirement.

## Output

One Markdown table with exactly these columns: Issue | Clause | Risk | Why it matters | Recommended change. Risk is Low, Medium, High or Critical, defined in one line each above the table.

Then the break clause calendar as a table: Break date | Who may break | Notice deadline | Conditions to satisfy | Consequence if missed.

Then "Missing terms", then "Overall risk" as a single rating and one sentence. No prose outside these sections.

## What it must not do

- Give legal advice, or say a break is valid or that a lease will be renewed.
- Compute a date without stating the clause it comes from and the assumption used.
- State a tax rate or a statutory deadline it has not verified in this run.
- Apply English law to a Scottish, Northern Irish or non-UK lease.
