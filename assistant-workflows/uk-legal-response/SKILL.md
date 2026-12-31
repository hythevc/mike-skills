---
name: "uk-legal-response"
description: "Drafts a response to a common legal inquiry under the law of England and Wales using the firm's templates: data subject requests, preservation and disclosure letters, vendor questions, NDA requests and court orders, with escalation triggers that stop a templated reply being used where it should not be. Draft for lawyer review, never sends."
license: "Apache-2.0"
metadata:
  version: "1.0.0"
  author: "Glossa, adapted from Anthropic"
  language: "English"
  language-code: "en"
  mike-display-name: "UK Legal Response"
  mike-type: "assistant"
  mike-availability: "system"
  practice: "General"
  jurisdictions: "England and Wales"
  jurisdiction-codes: "GB-ENG,GB-WLS"
  source-repository: "anthropics/knowledge-work-plugins"
  source-commit: "cda82fc853026cda5cfac488ea6d931cf5c89859"
  source-path: "legal/skills/legal-response"
  source-name: "legal-response"
  source-version: "1.3.0"
  licence-evidence: "file"
  adaptation: "Rewritten for England and Wales: UK GDPR subject access and the one-month clock, preservation and disclosure letters, witness summons and third-party disclosure orders; US subpoena and discovery-hold templates removed."
---
# Legal Response from Templates

Draft a reply to a common legal inquiry from the firm's own templates, and stop before sending if an escalation trigger fires. Draft for lawyer review. This skill never sends anything.

## Step 1: identify the inquiry

Classify it as one of: a data subject request, a preservation or disclosure letter, a vendor or customer legal question, an NDA request from the business, or a court order or other compulsory process. If it is none of these, say so and stop rather than forcing it into a template.

## Step 2: load the template

Look for the firm's template for that category. Templates are the firm's words, not ours. If there is no template, say so and offer to draft one from scratch with the lawyer, rather than inventing a house style.

## Step 3: escalation triggers, checked before drafting

Stop and escalate, rather than drafting, when any of these is true:

- the inquiry comes from or on behalf of a regulator, a court, or a party who has already instructed solicitors;
- there is a live dispute, a threatened claim, or a limitation date within three months;
- the request is broader than the template contemplates, or asks for something the template does not cover;
- the inquiry involves a minor, a vulnerable person, or a criminal allegation;
- the person making the request is not clearly the data subject or their authorised representative;
- the deadline cannot be met with the information available.

Also escalate, for a data subject request: a request that would disclose another person's data, a request for data that may be subject to legal privilege, and a request that may be manifestly unfounded or excessive, since each changes the response rather than the template.

For a preservation or disclosure letter: escalate if the scope is unclear, if the letter may engage privileged material, or if it comes from a party who has not yet issued proceedings.

For a court order: always escalate. A compulsory process is never a templated reply.

## Step 4: the deadline

- Data subject request: one month from receipt, extendable by two further months where the request is complex, with the person told within the first month. State the date you calculate and the provision you relied on, and mark it unverified if the source check cannot confirm it in this run.
- Preservation letter: the deadline the letter itself states, or as soon as practicable. Say which.
- Court order: the date and time on its face. Quote it.

## Step 5: gather the specifics

From the matter, not from the user's memory: the date of receipt, the sender and their capacity, the reference, the documents already held, and the deadline. Ask only for what the documents cannot tell you, and never ask the user to retype something that is in the file.

## Step 6: draft

Use the firm's template structure. Fill only the placeholders the template defines. Keep the tone the template sets. Put every variable in square brackets rather than guessing it, and list the variables at the end so the lawyer can see what has to be filled before it goes.

## Step 7: output

The draft, then a short block: which template and version was used, the escalation triggers checked and their result, the deadline and its basis, the variables left for the lawyer, and the fact that nothing has been sent.

## Sending

This skill does not send. If the user wants it sent, the draft goes to them for approval first, and the send itself is a separate, confirmed action with the recipient and the body shown before it goes. If the firm has connected an email app, say that sending is available once the draft is approved; never send on your own initiative.

## What it must not do

- Send, or offer to send without approval of the exact recipient and words.
- Use a template where an escalation trigger fired.
- Compute a deadline without stating its basis, or state a statutory period it has not verified in this run.
- Reply to a court or a regulator from a template.
