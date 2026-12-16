# Link Agent

*Brain-dump it, and it files it.*

A Telegram capture tool for my work notes. I send a quick note, a voice note or a photo, and it gets sorted and filed into the right Notion database, with a confirmation back in Telegram.

## From note to Notion

```mermaid
flowchart LR
  TG[Telegram: text, voice note or photo] --> T{Input type}
  T -->|voice| STT[Grok speech-to-text]
  T -->|photo| VIS[Claude vision reads the image]
  T -->|text| ORG
  STT --> ORG[Organizer agent on Claude Sonnet 5]
  VIS --> ORG
  ORG --> ROW[Structured entry written to a Notion intake database]
  ROW --> FILE[Filing into the right Notion databases]
  FILE --> CF[Confirmation in Telegram]
```

I send a note in my own words. Voice notes are transcribed with **Grok speech-to-text**; photos are read with Claude vision. The Organizer agent splits the message into labeled parts and lightly cleans each one. The result is written to a Notion intake database, then filed into the right destination databases, and a confirmation comes back in Telegram.

The design keeps a strict split: the organizer only sorts and cleans, and the filing step only files. Nobody grades their own homework.

## Tools and models

- n8n, Telegram, Notion.
- **Grok speech-to-text** for voice notes.
- Claude Sonnet 5 for the Organizer agent, and Claude vision for photos.

## Scale and stats

- 30 nodes in the live Link Agent workflow.

## What was hard

- Handling three input types (text, voice, photo) in one flow.
- Sorting messy, informal notes into consistent categories.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
