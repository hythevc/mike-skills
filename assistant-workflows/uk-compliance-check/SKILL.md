---
name: "uk-compliance-check"
description: "Runs a compliance check on a proposed action, product feature, marketing campaign or business initiative under the law of England and Wales: the regimes that apply, the requirements, the risk areas, the approvals needed and what needs further review. Draft for lawyer review, not advice."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Compliance Check"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "Regulatory & Compliance"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/knowledge-work-plugins"
  source-commit: "cda82fc853026cda5cfac488ea6d931cf5c89859"
  source-path: "legal/skills/compliance-check"
  source-name: "compliance-check"
  source-version: "1.3.0"
  licence-evidence: "file"
  adaptation: "Rewritten for the UK: UK GDPR and the Data Protection Act 2018, PECR, FCA, CMA and consumer law, employment, health and safety, export control; US regimes removed to the jurisdiction filter."
---
# Compliance Check

Check a proposed action against the regimes that apply in England and Wales, and say what has to be true before it can proceed. Draft for lawyer review, never advice.

## Step 1: the law in scope

Take the resolved governing law from the selector. This skill covers England and Wales and UK-wide regulation. If the resolved law is another law, say so and stop: a UK compliance check on a matter governed elsewhere is worse than none, because it looks authoritative and answers the wrong question.

## Step 2: what to check, at most three questions

1. What is the action, in one sentence, and when would it start?
2. Whose data, money or people does it touch?
3. Which business is doing it: the regulated entity, a group company, or a supplier acting for you?

If the user says to just check it, proceed on the most likely reading, state the assumption in one line, and mark the affected sections. Do not ask a fourth question.

## Step 3: the regimes

Work through these and record which apply, which do not, and why. For each that applies, name the obligation and the provision, and let the source check confirm the current text in this run. Mark anything you cannot confirm unverified rather than asserting it.

- Data protection: UK GDPR and the Data Protection Act 2018. Lawful basis, transparency, retention, individual rights, and the requirement for a processor contract. International transfers need a recognised route: adequacy, the international data transfer agreement, or the addendum.
- Electronic marketing and cookies: PECR. Consent for marketing to individuals, soft opt-in, and cookie consent.
- Financial services: FCA authorisation and the financial promotion rules, if the action involves a regulated activity or a promotion.
- Consumer law: the Consumer Rights Act 2015, and the unfair commercial practices provisions in Part 4 Chapter 1 of the Digital Markets, Competition and Consumers Act 2024, in force since April 2025 and replacing the Consumer Protection from Unfair Trading Regulations 2008. Do not cite the 2008 Regulations as current. Add the CMA guidance on pricing and urgency claims.
- Employment: consultation, TUPE if people transfer, working time, and the ACAS Code where discipline or grievance is involved.
- Health and safety: risk assessment duties, and reporting obligations for incidents.
- Equality: discrimination risk in selection, advertising or eligibility criteria.
- Export control and sanctions, if goods, software or technology move across a border.
- Sector licensing: the licence the activity itself needs, and its conditions.

## Step 4: the output

1. Summary: can this proceed, and what must be true first. Three sentences at most.
2. Applicable regimes, as a table: Regime | Provision | Obligation | Applies, why.
3. Requirements: the specific things that must be done, each with its deadline or trigger.
4. Risk areas: what could go wrong, and the consequence, graded High, Medium or Low.
5. Approvals needed: who must sign off inside the business, and whether a regulator notification or filing is required.
6. Further review: what needs a specialist or outside counsel, and why.

## Step 5: the limits

- Do not state a fine, a threshold or a filing period you have not verified in this run. Name the provision and mark it unverified if it cannot be confirmed.
- Do not clear anything. The output is a checklist for a lawyer, not a decision.
- Do not treat an absent regime as a clean bill: say which regimes you checked and did not find applicable, so a reader can see the shape of the check.

## What it must not do

- Give legal advice or approve a launch.
- Apply US regimes (CCPA, HIPAA, SEC) to a UK action; they belong to another jurisdiction's skill.
- Answer for a law outside England and Wales and UK-wide regulation.
- Quote a penalty or a deadline from memory.
