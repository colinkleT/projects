# From a Telegram shortcut to a team of Grok Bots

In the summer of 2025, I started experimenting with Telegram bots and Zapier because I wanted an easier way to add things to my Notion to-do database. I kept finding other tasks that could be automated, and that simple shortcut grew into a network of workflows hosted on n8n.

In September 2026, I started using Grok Bot. Over the following months, I moved more of my day-to-day work to a team of specialized bots. Instead of building a separate workflow for every little task, I could explain my preferences and rules to a bot and let it use the tools it needed. Many of my existing automations are still running behind those bots.

As a junior at MIT, I want to use AI to get time back, not just to get through a problem set faster. I've used it for everything from organizing campus events to choosing what to eat for lunch. This is a tour of the projects and bots I've built and the problems they solve. My source code is private, but I've included architecture diagrams and technical write-ups for the major projects.

[The history of my workflows](HISTORY.md) · [My GitHub profile](https://github.com/colinkleT)

## How the pieces fit together

```mermaid
flowchart TB
  U[My requests and daily routines] --> COS[Chief of Staff]
  U --> GB[Specialist Grok Bots]
  COS <--> GB
  GB --> N8N[n8n workflows and MCP tools]
  GB --> CF[Cloudflare Workers]
  TG[Telegram] --> N8N
  REC[Meeting recordings] --> N8N
  SCH[Scheduled jobs] --> N8N
  N8N <--> GROK[Grok API]
  N8N <--> CLAUDE[Claude API]
  CF <--> GROK
  N8N --> APPS[Notion, calendars, email and Drive]
  N8N --> OUT[Telegram replies and confirmations]
  CF --> AUD[Article reader and audio]
```

| As of December 2026 | |
|---|---|
| Grok Bot usage | 12,047 messages since September 13; 7,927 in Chief of Staff |
| Grok Bot setup | 12 active specialist bots, 13 active routines, 7 custom skills |
| n8n workflows | 30 active, 35 non-archived, 46 including archived |
| n8n nodes | 769 in active workflows, 892 across non-archived workflows |
| Code | About 77,000 lines across my private repositories (excluding JSON, Markdown, lockfiles and personal data) |
| Tests | 58 test files in my main automation repository |

## What my Grok Bots do

### Chief of Staff

Chief of Staff is the bot I use for practically everything. I can send a quick message or dictate a request, and it figures out which calendar, inbox, Notion database, browser or other bot it needs to use. It handles my to-do list, tracks outstanding requests, schedules things around my commitments and helps me get larger projects done.

I've used it to:

- **Book MIT classrooms:** research room options with photos and capacities, submit a booking request, and set a routine to watch for the approval email.
- **Organize a campus fireside chat:** coordinate the venue, event artwork, registration, guest list, outreach and follow-ups. The Texting Assistant helped prepare personalized reminders for 76 people, with my approval before sending.
- **Plan a trip around friends:** after I asked 29 friends about their January plans, the bots sorted the replies, mapped overlapping travel dates and suggested a route through Europe.
- **Produce a fraternity newsletter:** assemble a document in the previous year's format using dictated captions, organize photos and prepare it for review.

What's especially useful is that the bots operate in a shared workspace. Open questions can be queued for Chief of Staff, and I can answer them on one voice call rather than jump between chats.

### Specialist bots

These are some of the bots I use alongside Chief of Staff:

| Bot | What it does for me |
|---|---|
| **When Free** | Works out availability using my calendars and scheduling preferences; prepares times I can send directly. |
| **Reading Library** | Curates daily news and articles based on my interests and ratings; gives me a choice of reading or listening. |
| **Stylist** | Learns my wardrobe and preferences, sends two outfit flat-lays every morning at 7 AM and tracks clothing deliveries. |
| **Coursework Bot** | Checks Canvas, syllabi, grades and lecture materials, and sends a daily homework report at 3 PM. |
| **Travel** | Compares and books flights, trains and hotels around my plans and preferences. |
| **Expenses** | Finds receipts, checks for duplicates, prepares reimbursements and helps with expense reports. |
| **Inbox Watch** | Checks incoming messages and school email hourly, identifies outstanding items and queues questions I haven't already answered. |
| **Texting Assistant** | Helps prepare and manage text replies, with approval before sending. |
| **Developer** | Connected to GitHub, it helps build, test and maintain my projects and automations. |

## The projects behind the bots

### When Free

[Technical write-up and architecture →](projects/when-free-availability-bot.md)

I don't want to send someone a Calendly link whenever they ask to meet. I prefer sending a clean list of all the times I'm free. But simply taking the gaps between calendar events isn't enough: I need to account for travel time, the requested meeting duration, time zones, buffers and whether we're meeting in person or on Zoom.

A Cloudflare Worker reads my Google Calendars and uses a rules engine to calculate those windows. The events are cached in Cloudflare D1 and refreshed when the calendars change. I can ask in Telegram or use my specialized Grok Bot; the Telegram workflow returns both a bulleted list and a prose reply I can forward. Grok handles adjustments when I want to change the wording or the proposed times.

### Reading Library and article reader

[Technical write-up and architecture →](projects/article-reader-and-reading-library.md)

I wanted a daily reading list tailored to what I actually care about, not just whatever happens to be trending. I had the bot ask me questions about my interests to learn what I like, and it now curates a mix of relevant news, technology, AI and robotics articles. I can rate what I've read and the list adapts.

A webhook lets me trigger the reading workflow and open the material in a Grok chat. When I'm walking to class, I often have time to listen but not to read, so I built a reader that synchronizes Grok text-to-speech with highlighted text. It works on the web and through an iPhone app with background listening, AirPods controls and hands-free questions.

The reading pane and audio preserve the author's words; any AI-generated context is separate. Behind the scenes, n8n collects links and feeds, a Google Sheet tracks the reading library, and a Cloudflare Worker serves the reader.

### MIT Dining Digest

[Technical write-up and architecture →](projects/mit-dining-digest.md)

At MIT, I don't want to inspect five separate menus to figure out which dining hall is worth walking to. I built a digest that knows my food preferences, filters the station-by-station menu listings, and sends a concise Telegram card with what to eat and where.

The menu pipeline uses a browser-based collector, scheduled n8n workflows and a model-based picker. A companion actions workflow handles replies. I also use automations to arrange food orders and request a to-go box from my fraternity when I'm going to miss house dinner.

### Meeting recording pipeline

[Technical write-up and architecture →](projects/meeting-recording-pipeline.md)

I record meetings using Fireflies and Plaud. Rather than sorting transcripts manually, the pipeline fetches them, matches each recording to its calendar event, and uses **Grok 4.7** to decide what should be saved and generate a structured page with a summary, key takeaways and action items.

n8n creates the Notion page with the transcript attached. I get a Telegram confirmation and can reply with a correction. A separate recording sweeper finds missed transcripts and sends them back through the pipeline.

- Meeting Pipeline v3: 86 nodes
- Recording Sweeper: 23 nodes

### Telegram assistant and MCP Hub

[Technical write-up and architecture →](projects/notion-telegram-agent-and-mcp-hub.md)

The original Telegram shortcut eventually became a general-purpose assistant. I can send it a text, voice note or photo, ask a question, add something to Notion or request several actions in one message. Grok speech-to-text transcribes voice notes; the router decides which tools to use.

The MCP Hub gives workflows and agents one shared interface for Notion, calendars, email, Google Drive and other services. Separating read-only tools from writes and requiring approval for calendar changes involving other people helps me stay in control.

- Notion Agent Streamlined: 196 nodes
- MCP Hub: 74 nodes

### Camel

[Camel projects →](projects/camel.md)

I built a React and TypeScript app for reporting event attendance and retention. I also helped build camel-hub, a searchable archive that links Camel's Luma events with the Mailchimp emails that promoted them, and collaborate on the Camel website.

## Models and development tools

I initially used a lot of Claude API calls in my n8n stack. Over the last few months, as Grok's performance has improved and its token costs have become more attractive for my workloads, I've shifted more of the stack to Grok. The result is a mix of models chosen for the task rather than an effort to use only one provider.

| Workload | Model or service |
|---|---|
| Voice-note transcription | Grok speech-to-text |
| Audio articles and spoken Telegram replies | Grok text-to-speech |
| Meeting transcript processing | Grok 4.7 |
| Availability reply adjustments | Grok |
| Text classification | Grok |
| Legacy Notion agent routing and MCP tools | Claude Opus and Sonnet |
| Meeting-page writes and corrections | Claude Opus 4.8 |
| Dining menu picker | Claude Opus 5 |
| Reading link collection | Claude Sonnet 5 |

For development, I've used Claude Code, Grok, Cursor and my Developer Grok Bot, which is connected to GitHub. Much of the code was developed collaboratively with these tools.

---

[How it started and evolved](HISTORY.md) · [My GitHub profile](https://github.com/colinkleT)
