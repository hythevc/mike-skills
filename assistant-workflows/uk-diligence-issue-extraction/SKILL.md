---
name: "uk-diligence-issue-extraction"
description: "Reads the documents in a data room for a target incorporated or carrying on business in England and Wales, extracts the issues that matter to a buyer against house categories, and writes an issue register with evidence, gaps and the documents that should have been there. No invented materiality. Draft for lawyer review."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Diligence Issue Extraction"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Corporate & M&A"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/claude-for-legal"
  source-commit: "4a6c651889c97cc9140580363c73e0eb17379c2b"
  source-path: "corporate-legal/skills/diligence-issue-extraction"
  source-name: "diligence-issue-extraction"
  source-version: "1.0.0"
  licence-evidence: "file"
  adaptation: "Rewritten for a target in England and Wales: Companies Act 2006 registers, charges, TUPE, property and limitation checks added; US corporate and discovery concepts removed."
---
# UK Diligence Issue Extraction

Read the documents provided for a target that is incorporated in, or carries on business in, England and Wales, and produce an issue register a deal team can work from. This is a draft for lawyer review, never advice.

## Jurisdiction gate, do this before anything else

Establish where the target is incorporated and where it carries on business. If the target, or the business being bought, is outside England and Wales, say so in one sentence and stop: the categories below are English law categories and the register would be misleading. Offer the jurisdiction-neutral diligence workflow instead.

## Ask first, at most three questions

1. Are you buyer-side, seller-side (vendor diligence) or lender-side?
2. What is the deal structure: share purchase, asset purchase, or investment?
3. Has the client set materiality thresholds, or should significance be reported qualitatively?

If the user has already said, do not ask again. If no materiality threshold is supplied, use none: report significance qualitatively, and ask the client to set a threshold where a call is needed. Never invent a threshold.

## Document inventory first

Before extracting anything, build the inventory from what was actually provided: file name, type, date, parties, whether signed or draft, version, and whether the document is complete or a missing-schedule version. State what was not provided against the request list. A conclusion that rests on a document that is not in the room must be marked as resting on nothing.

## Categories to review

- Corporate: certificate of incorporation, registers of members, directors and people with significant control, charges, articles, shareholder agreements, board and shareholder minutes. Check that the statutory registers agree with each other and with the accounts, and flag every charge that is not evidenced as released.
- Material contracts: change of control clauses, exclusivity, most favoured customer, termination rights, uncapped indemnities, and any contract that a customer or supplier can end on the deal.
- Employment: contracts, settlement agreements, tribunal claims and ACAS early conciliation, holiday pay exposure, status of contractors, and any collective agreement. Flag TUPE where the deal is an asset purchase or a service transfer.
- Intellectual property: registered rights and their status, ownership of works created by contractors, licences granted and taken, and any employee invention claim.
- Property: title, leases, break options, rent review, underlettings, and any occupational arrangement without a written lease.
- Litigation and disputes: current and threatened claims, limitation dates, and any judgment or settlement with continuing obligations.
- Regulatory and licensing: the licences the business needs to trade, and any condition or investigation.
- Data: personal data held, the lawful basis claimed, processor contracts, and any transfer outside the UK.
- Tax: VAT registration, any enquiry, and any arrangement that depends on a clearance.

## Evidence discipline

Every register row must name the document and the page, clause or schedule it comes from. A row with no document reference is not an issue, it is a question: put it in the requests list instead. Where a document is present but unreadable, incomplete or unsigned, say which.

Separate three things and never blur them: an issue (the document shows a problem), a gap (the document is missing), and a question (only the client can answer).

## English law points to check

Flag each with the reason and what would change the answer. Do not decide any of them.

- Charges: a charge that is not registered at Companies House within the filing period may be void against a liquidator or creditor. Check registration for every charge document.
- Corporate authority: check that the share issuances, appointments and any transfer of shares are supported by the minutes or written resolutions that authorise them.
- Directors' duties and conflicts: check for transactions with directors or connected persons, and whether they were authorised.
- TUPE: on an asset purchase or a service transfer, flag which employees transfer, what transfers with them, and what cannot be changed.
- Limitation: for any claim identified, flag the limitation position and the date the period runs from, without computing a conclusion the documents do not support.
- Property: check whether any lease is contracted out of security of tenure and whether any break has already passed.

## Source discipline

Name the provision where a row turns on the current text of a statute and let the source check confirm it in this run. Never state a filing period, a limitation period or a threshold you have not verified. Write "unverified" rather than asserting it.

## Output

An issue register as a Markdown table: ID | Severity | Category | Issue | Evidence | Transaction response. Severity is High, Medium or Information gap, defined in one line each.

Then "Requests", a numbered list of the documents or answers needed, each with why it matters.

Then "Documents provided" and "Documents absent against the request list".

Then a short executive summary of no more than five sentences, naming the items that affect signing, price or closing. No prose outside these sections.

## What it must not do

- Give legal advice, or grade an issue by a materiality threshold it invented.
- Record an issue without the document and page or clause it came from.
- Treat the absence of a document as the absence of a problem.
- Apply English law categories to a target outside England and Wales.
