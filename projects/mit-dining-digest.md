# MIT Dining digest

I don't want to look through every MIT dining hall's menu just to decide where to eat. I built a digest that knows my food preferences, reads the menus and sends a short, personalized recommendation to Telegram each day at 11 AM: what to eat and which dining hall to go to.

I also use food-related automations to place pickup orders and arrange a to-go box when I know I'll miss dinner at my fraternity.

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

The menu collector was built to read the daily menus for five halls with a headless browser on GitHub Actions and pass them to n8n for storage.

At 11 AM, n8n loads the menus. Dining halls publish long lists of station components, often more than 200 entries. The workflow filters out stations and items I don't eat before passing the data to the model. The picker writes a concise recommendation for each hall and meal, then sends the finished card to Telegram.

## Tools and models

- n8n (scheduler and workflow), GitHub Actions with headless Chromium, a database for menus, Telegram.
- Claude Opus 5 for the picker. A companion workflow, MIT Dining Actions, handles replies.

## Scale and stats

- 39 nodes in the digest workflow and 20 in the actions workflow.
- About 1,900 lines of code in the dining folder.
- The schedule moved from GitHub Actions to n8n because GitHub's scheduled runs were starting two to five hours late.

## What was hard

- Keeping menu collection reliable as the site and browser dependencies change.
- Turning long lists of station components into a few named dishes.
- Making the daily card arrive on time.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
