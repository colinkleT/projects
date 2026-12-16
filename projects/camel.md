# Camel

My Camel work in GitHub includes an event report app and a searchable archive of Camel events and emails.

## Camel event report

*How did the event actually go? One page, answered.*

A React app that displays a one-page report for a Camel event: attendance, first-time attendees, school and class-year breakdowns, and retention from earlier events.

```mermaid
flowchart LR
  DATA[Event attendance data] --> APP[React and TypeScript app]
  APP --> RPT[One-page event report with charts]
```

- **Tools:** React, TypeScript, Vite, Tailwind CSS.
- **Scale:** about 650 lines of code.

## camel-hub: events and email archive

*Built with teammates.*

*Which emails went out about that event? Ask once.*

Camel events go up on Luma, and the emails that promote them go out through Mailchimp. Those two tools don't know about each other. camel-hub puts every Camel event and every Camel mass email in one searchable database, and links each email to the event it promoted.

```mermaid
flowchart LR
  CRON[Daily scheduled job in Postgres] --> SYNC[Sync functions]
  LUMA[Luma events] --> SYNC
  MC[Mailchimp campaigns] --> SYNC
  SYNC --> DB[(Postgres: events and email campaigns)]
  SYNC --> MATCH[Match each campaign to its event]
  MATCH --> DB
  DB --> SEARCH[Ranked search across events and emails]
```

Once a day, a scheduled job inside Postgres pulls events from Luma and campaigns from Mailchimp. Postgres makes the API calls itself, so there's no separate server. Matching rules link each email campaign to the event it advertised, and a search function returns ranked results across both, with a highlighted snippet.

- **Tools:** Supabase Postgres, pg_cron, the Postgres HTTP extension, Luma API, Mailchimp API.

### What was hard

- Joining two tools that know nothing about each other.
- Keeping the sync reliable with no server of its own.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
