# MIT Dining digest

*Lunch, decided by 11am.*

Every day at 11am, a short card lands on my phone with what's worth getting at each MIT dining hall for lunch and dinner. I read it and decide where to eat.

## From menu to card

```mermaid
flowchart LR
  GH[GitHub Actions: headless browser scraper] -->|today's menus for five halls| IN[n8n: Dining ingest]
  IN --> DB[(Menu store)]
  SCH[n8n schedule: 11am daily] --> N[Normalize and filter menus]
  DB --> N
  N --> P[Picker on Claude Opus 5]
  P --> C[Build the card]
  C --> TG[Telegram and meals bot]
  C --> WK[Weekly summary]
```

MIT's dining site blocks automated requests, so a headless browser on GitHub Actions reads the day's menus for five halls and posts them to n8n, which stores them.

At 11am, n8n loads the menus. Halls publish meals as lists of station components, often 200+ entries like "white rice" and "ketchup", so code removes stations and items I never eat before the model sees them. The picker, on Claude Opus 5, writes one line per hall per meal naming two to four things worth going for. Then the card goes to Telegram.

## Tools and models

- n8n (scheduler and workflow), GitHub Actions with headless Chromium, a database for menus, Telegram.
- Claude Opus 5 for the picker. A companion workflow, MIT Dining Actions, handles replies.

## Scale and stats

- 39 nodes in the digest workflow and 20 in the actions workflow.
- About 1,900 lines of code in the dining folder.
- The schedule moved from GitHub Actions to n8n because GitHub's scheduled runs were starting two to five hours late.

## What was hard

- Getting past the dining site's bot protection.
- Turning long lists of station components into a few named dishes.
- Making the daily card arrive on time.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
