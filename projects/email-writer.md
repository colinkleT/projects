# Email writer

*Sounds like me, waits for me.*

It drafts emails in my voice from a short request. It never sends anything; drafts are for me to review and send myself.

## From request to draft

```mermaid
flowchart LR
  REQ[Draft request from Telegram or an agent] --> N[Normalize the request]
  N --> C[Classifier on Claude Opus 5]
  C --> EX[Pick matching example emails]
  EX --> W[Writer on Claude Opus 5]
  W --> D[Draft returned for review]
```

A request arrives from Telegram or from another agent, such as the follow-up drafter. A classifier works out the kind of email and its tone, matching examples of my past emails are selected, and the writer produces the draft, which comes back for review.

## Tools and models

- n8n, Google Sheets for stored examples, Telegram.
- Claude Opus 5 for both the classifier and the writer.

## Scale and stats

- 12 nodes in the live Email Writer workflow.

## What was hard

- Matching my tone for different kinds of emails.
- Keeping a human review step before anything is sent.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
