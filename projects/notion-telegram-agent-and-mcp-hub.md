# Notion and Telegram agent, and MCP Hub

In the summer of 2025, I started experimenting with Telegram bots and Zapier to make adding to-dos to Notion easier. That idea eventually grew into this n8n-powered assistant, which takes text, voice notes and photos and can update Notion, look things up, set reminders or use the MCP Hub to work across other apps.

The MCP Hub provides shared tools for Notion, calendars, email, Google Drive and more. Calendar changes involving other people require approval. Much of my day-to-day work has since moved to Grok Bot, but these workflows still power parts of the broader stack.

## From message to action

```mermaid
flowchart LR
  TG[Telegram: text, voice note or photo] --> IN[Input handling]
  IN -->|voice| STT[Grok speech-to-text]
  IN -->|photo| OCR[Claude vision reads the image]
  IN -->|text| RT
  STT --> RT[Router agent]
  OCR --> RT
  RT --> WR[Notion writes agent]
  RT --> RS[Research and lookup agent]
  RT --> RM[Reminders]
  RT --> FU[Follow-up drafts]
  RT --> HUB[MCP Hub]
  HUB --> TOOLS[Notion, Google Calendar, Gmail, Outlook, Drive, drafts, web search]
  HUB -->|calendar change with guests| AP[Approval card in Telegram]
  WR --> CF[Telegram confirmation]
  RS --> CF
  HUB --> VM[Voice Message: Grok text-to-speech]
```

A Telegram message arrives. Voice notes are transcribed with **Grok speech-to-text**; photos are read with Claude vision. A router agent decides what the message is asking for and can split one message into several actions.

Depending on the route, a writes agent updates Notion, a read-only research agent answers a lookup, a reminder is scheduled, or a follow-up draft is prepared. Requests that need other apps go to the MCP Hub, which exposes dozens of tools: Notion search and edits, calendar reads, reading email across Gmail and Outlook, Drive search, reading and writing, email drafts, and web search.

Calendar changes that involve other people wait for my approval on a Telegram card before they run. Long answers can also be delivered as a voice message with **Grok text-to-speech**.

## Tools and models

- n8n, Telegram, Notion, Google Calendar, Gmail, Outlook, Google Drive.
- **Grok speech-to-text** for voice notes and **Grok text-to-speech** for voice replies.
- Claude Opus 5 as the main agent model, with Claude Sonnet for some steps.
- A small Cloudflare Worker relay adds prompt caching to n8n's Claude calls, which n8n's own nodes can't request.

## Scale and stats

- Notion Agent Streamlined: 196 nodes, the largest workflow in the stack.
- MCP Hub: 74 nodes.
- Supporting workflows: Drive Reader, Drive Writer, Attachment Reader, Voice Message and Calendar Sub-workflow.
- The earlier Notion Agent (90 nodes) is kept but inactive.

## What was hard

- Routing free-form messages, including several actions in one message, to the right place.
- Keeping reads and writes separate so lookups can never change anything.
- Asking before any action that affects other people, such as calendar invites.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
