# Camel

I built an event reporting app for Camel and helped develop a searchable archive of its events and emails. I also collaborate on the Camel website.

## Event reporting

A React and TypeScript app turns event attendance data into a one-page report, showing first-time attendance, school and class-year breakdowns, and retention across events.

```mermaid
flowchart LR
  DATA[Event attendance data] --> APP[React and TypeScript app]
  APP --> RPT[One-page event report with charts]
```

**Tools:** React, TypeScript, Vite, Tailwind CSS.

## camel-hub

Built with teammates, camel-hub combines Camel's Luma events and Mailchimp email campaigns into one searchable archive. A daily Postgres job synchronizes both sources, matches campaigns to the events they promoted and provides ranked search across them.

```mermaid
flowchart LR
  LUMA[Luma events] --> SYNC[Daily Postgres sync]
  MC[Mailchimp campaigns] --> SYNC
  SYNC --> DB[(Events and email campaigns)]
  DB --> SEARCH[Search and event matching]
```

**Tools:** Supabase Postgres, pg_cron, Postgres HTTP extension, Luma API, Mailchimp API.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
