# Meeting recording pipeline

I record meetings with Fireflies or Plaud. Instead of manually organizing recordings and extracting the important points, I built a pipeline that uses Grok to process the transcripts and create structured Notion pages with summaries, key takeaways and action items.

When it's done, I receive a Telegram confirmation. If something is wrong, I just reply with a correction and the pipeline updates the page.

## Follow the recording

```mermaid
flowchart LR
  FF[Fireflies webhook] --> N[n8n pipeline]
  PL[Plaud transcript in Box] --> N
  PA[Pasted transcript form] --> N
  BF[Backfill webhook] --> N
  N --> CAL[Match to calendar event for names and context]
  CAL --> G[Parse and Route agent on Grok 4.7]
  G -->|skip: nothing worth filing| S[Optional skip notice in Telegram]
  G --> PG[Build meeting page in Notion]
  PG --> W[Notion Writes agent on Claude Opus 4.8]
  W --> T[Telegram confirmation]
  T -->|reply with a correction| R[Reply Fix agent on Claude Opus 4.8]
  R --> PG
  SW[Recording Sweeper] -.finds recordings that were missed.-> N
```

The pipeline accepts recordings through four inputs. The pipeline fetches the transcript and makes sure it's complete. Plaud files can arrive late, so it waits and retries before giving up, and alerts me if a transcript never shows up.

Then it matches the recording to the calendar event so the notes use the right names and context. The Parse and Route agent, running on **Grok 4.7**, decides whether the recording is worth filing at all and drafts the page. n8n builds the Notion page, attaches the transcript on a subpage, and copies linked sections into rollup pages. The Notion Writes agent, on Claude Opus 4.8, makes any follow-up database writes.

Finally, a Telegram confirmation goes out. Reply with a correction, and the Reply Fix agent updates the page.

## Tools and models

- n8n for orchestration; Fireflies, Plaud and Box for recordings; Notion for notes; Telegram for confirmations.
- **Grok 4.7** for the main transcript processing (Parse and Route).
- Claude Opus 4.8 for the Notion writes and reply fixes.

## Scale and stats

- 86 nodes in the live pipeline, plus a 23-node Recording Sweeper that finds recordings that never made it through.
- About 2,400 lines of supporting code in the pipeline folder, plus workflow definitions.
- The current version keeps everything inside n8n.

## What was hard

- **Late arrivals.** Plaud transcripts sync to Box with a delay, so the pipeline has to wait, retry and know when to stop.
- **Names.** Getting them right depends on matching a recording to its calendar event.
- **Deciding what to save.** The pipeline needs to distinguish recordings worth keeping from ones that aren't, without silently dropping important material.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
