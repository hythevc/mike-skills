---
name: "uk-legal-risk-assessment"
description: "Assesses and classifies a legal risk on a severity by likelihood matrix, with escalation criteria for England and Wales, a written assessment memo and a recommended action. Use for contract risk, deal exposure, issue classification, or deciding whether a matter needs senior or outside counsel. Draft for lawyer review, not advice."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Legal Risk Assessment"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "General"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/knowledge-work-plugins"
  source-commit: "cda82fc853026cda5cfac488ea6d931cf5c89859"
  source-path: "legal/skills/legal-risk-assessment"
  source-name: "legal-risk-assessment"
  source-version: "1.3.0"
  licence-evidence: "file"
  adaptation: "Adapted for England and Wales: escalation criteria, limitation and disclosure considerations, and the coverage rule; US risk taxonomy examples removed."
---
# Legal Risk Assessment

Grade a legal risk so a business can decide, and so a lawyer can defend the grade later. Draft for lawyer review, never advice.

## The matrix

Score severity from 1 to 5 and likelihood from 1 to 5, multiply, and grade:

- 1 to 4, GREEN: low. Manage in the ordinary course.
- 5 to 9, YELLOW: medium. Named owner, action and date.
- 10 to 15, ORANGE: high. Senior counsel decides, and the business is told the exposure.
- 16 to 25, RED: critical. Stop and escalate; outside counsel and possibly notification.

Score severity by what happens if it lands, not by how likely it is: 1 is a nuisance with no cost, 3 is a claim or a regulatory finding that can be settled within authority, 5 is an existential or criminal exposure or a regulator with powers to stop the business.

Score likelihood by evidence, not instinct: 1 is remote, 3 is more likely than not on the documents in front of you, 5 is already happening or a deadline has passed. Say what evidence set the score, and if there is none, say that.

## Escalation criteria for England and Wales

Escalate regardless of score when any of these is present:

- a limitation period that expires within six months, with the date and the provision it runs from;
- a regulator has made contact, or an investigation or enquiry has started;
- a claim is threatened or proceedings have been issued;
- a director, partner or senior employee may be personally exposed;
- privilege may be lost or has to be protected;
- the exposure is unquantifiable on the documents available;
- the law in question is outside England and Wales and this deployment does not cover it: then say so and refuse to grade it, rather than scoring it on an English scale.

## The memo

For each risk: the description, the background, the severity score with its reason, the likelihood score with its evidence, the score and grade, the exposure (money, time, regulatory consequence, reputational), the mitigation, the owner, and the date to review. Where a fact is missing, write that it is missing rather than scoring around it: an assumed fact that drives the grade must be visible as an assumption.

If several risks are assessed, order them by score and show the total exposure rather than the average, because averages hide the one that matters.

## The limits

- Do not score a risk under a law this deployment does not cover.
- Do not compute a limitation date from memory; name the provision and mark it unverified if the source check cannot confirm it in this run.
- Do not present the grade as a decision. The grade is an input to a person's decision, and the memo says so.

## What it must not do

- Give legal advice, or tell the business it may proceed.
- Assign a likelihood score with no evidence and no statement that there is none.
- Bury a RED inside an average.
