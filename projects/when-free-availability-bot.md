# When Free availability bot

I don't like sending Calendly links. When someone asks when I'm free, I want to send them a clean list of times that work for me without making them go through another scheduling tool or doing the mental math myself.

When Free reads my Google Calendars and applies my own scheduling rules. It takes into account meeting duration, travel time, buffers, time zones and whether the meeting is in person or on Zoom. It returns a bulleted list and a short prose message that's ready to forward. The original Telegram workflow is read-only and doesn't send anything to the other person. I also use a specialized Grok Bot for availability questions and tasks such as filling out scheduling polls.

## From question to answer

```mermaid
flowchart LR
  TG[Telegram message] --> NA[Notion Agent Telegram entry]
  NA -->|availability request| W[Cloudflare Worker: When Free]
  NA -->|anything else| NA2[Notion Agent routes]
  GC[Google Calendar API, read-only] --> W
  GP[Google calendar change notifications] --> W
  D1[(Cloudflare D1: cached events)] <--> W
  W --> E[Availability rules engine]
  E --> F[When Free: Format and Send in n8n]
  F -->|I replied with a change| X[Grok rewords the answer]
  F --> OUT[Telegram: bulleted list and prose reply]
```

I send the request in the Telegram chat I already use, and the Notion Agent workflow recognizes availability requests and forwards them to the Worker. The Worker keeps a local copy of my calendar events in Cloudflare D1 and refreshes it whenever Google reports a change.

The rules engine calculates free windows that are long enough for the requested meeting, considering working hours, buffers around events, travel time, meeting format and time zones. An n8n workflow formats the result into two messages, a bulleted list and a prose version starting with "I'm free". If I reply with a change, such as blocking a day, **Grok** rewords the answer.

## Tools and models

- Cloudflare Workers and D1, Google Calendar API (read-only), Telegram, n8n.
- **Grok** for rewording replies when I adjust an answer.
- Deployed from GitHub Actions: tests, then deploy, then a health check.

## Scale and stats

- About 8,000 lines of code in the Worker project, with 8 test files.
- Earlier versions of the availability logic ran in Google Apps Script behind n8n; that project is about 2,600 lines.

## What was hard

- **Time zones.** When I travel, or when the person asking is in a different zone, the working-hours window has to be checked on both clocks.
- **Shared Telegram entry point.** The Worker shares the Telegram bot with the Notion Agent, without registering a second webhook.
- **Fresh data.** Keeping cached calendar data fresh without polling constantly.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
