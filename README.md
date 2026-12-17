# One bot, one big machine, and a team of Grok Bots

*How a Telegram bot that texted Notion grew into a sprawling n8n machine, and then split into a team of specialized AI agents.*

The code behind all of this is private, so consider this the behind-the-scenes tour: what each piece does, what wakes it up, how it works, which models it uses, and what comes out the other end.

## Chapter 1: It started with one Telegram bot

In the beginning there was one bot. I'd send it a message in Telegram, typed, spoken as a voice note, or snapped as a photo, and an n8n workflow would figure out what I meant and file it in Notion or look something up.

That bot became **Notion Agent**, then **Notion Agent Streamlined**. Around it grew a crew of helpers: the **MCP Hub**, one toolbox for Notion, calendars, email and Drive; **Drive Reader** and **Drive Writer**; the **Email Writer**; **Voice Message**; and **Attachment Reader**. Somewhere along the way, "one bot" had become a machine with dozens of workflows.

## Chapter 2: Then it became a team

The Telegram and n8n agent has now largely been replaced by **Grok Bot**: a set of specialized AI agents, each with its own job (meet the team in Chapter 4). The n8n workflows didn't retire, though. Many are still live, working behind the scenes as the back end for those agents, as scheduled jobs, and as tools the agents call.

Grok is part of a lot of the stack, alongside Claude. It listens (speech-to-text for voice notes), it talks (text-to-speech for spoken replies and article audio), it does the main processing in the meeting pipeline, it words my When Free replies, and it sorts my outgoing texts. There's more on which model does what under Models and tools.

## The whole thing on one page

```mermaid
flowchart TB
  subgraph Inputs
    TG[Telegram chats]
    REC[Meeting recordings: Fireflies and Plaud]
    EM[Email]
    SCH[Schedules]
    MCP[MCP calls from AI agents]
  end
  subgraph Engine
    N8N[n8n workflows]
    CF[Cloudflare Workers: When Free, reader, caching relay]
    GB[Grok Bot agents]
  end
  subgraph Models
    GROK[Grok: speech-to-text, text-to-speech, reasoning, classification]
    CLAUDE[Claude: agents, writing, picking]
  end
  subgraph Outputs
    NOT[Notion pages and databases]
    MSG[Telegram replies, cards and voice messages]
    DR[Drafts for review]
    AUD[Audio]
  end
  TG --> N8N
  REC --> N8N
  EM --> N8N
  SCH --> N8N
  MCP --> N8N
  TG --> CF
  N8N <--> GROK
  N8N <--> CLAUDE
  CF <--> GROK
  GB --> N8N
  GB --> CF
  N8N --> NOT
  N8N --> MSG
  N8N --> DR
  CF --> AUD
```

| By the numbers (December 2026) | |
|---|---|
| n8n workflows | 30 active, 35 not archived, 46 including archived |
| n8n nodes | 769 in active workflows, 892 in non-archived workflows |
| Private repositories | 5 of my own, plus the Camel site repository I collaborate on |
| Lines of code | about 77,000 (cloc, excluding JSON, Markdown, lockfiles and personal data files) |

## Chapter 3: The projects and workflows

### The original bot, all grown up

[Notion and Telegram agent and MCP Hub write-up](projects/notion-telegram-agent-and-mcp-hub.md)

**Notion Agent Streamlined** (active, 196 nodes). *My personal assistant in Telegram, and the switchboard other Telegram features plug into.*

A message lands as text, a voice note or a photo. Voice notes go through **Grok speech-to-text**, and photos are read by Claude vision. If it's an availability question, it's forwarded straight to the When Free Worker. Everything else goes to a router agent, which works out what's being asked and can split one message into several actions.

From there, a writes agent updates Notion, a read-only research agent answers a lookup, a reminder gets scheduled, a follow-up draft gets prepared, or the request is handed to the MCP Hub. Long answers can come back as a voice message. Claude Opus 5 does most of the agent work, with Claude Sonnet on some routes. It can be started from Telegram, or by webhooks from other workflows and email commands.

The earlier **Notion Agent** (90 nodes) is still around but switched off. It used Grok speech-to-text too, plus a mix of Claude and GPT models.

**MCP Hub** (active, 74 nodes). *One toolbox to rule the apps.*

Other workflows and AI agents call the hub, and it gives them tools for Notion (search, read, create and update pages and databases), reading Google Calendar, reading Gmail and Outlook, searching, reading and writing Google Drive, creating email drafts, checking availability, web search, asking a model a question, and speaking an answer out loud. A Claude agent plans and runs the requested action. If a calendar change involves other people, the hub sends me an approval card in Telegram and waits for my tap. Claude Opus 5 is the main model, with Claude Sonnet and Opus 4.8 on some tools.

**The supporting cast:**

- **Drive Reader** (active, 10 nodes): finds a Google Drive file, converts it if needed (a PDF or Office file, say), and hands back its text.
- **Drive Writer** (active, 12 nodes): creates Google Docs, Sheets and folders, or appends to existing ones, and puts files in the right folder.
- **Attachment Reader** (active, 9 nodes): pulls an email attachment, converts it, and returns its text.
- **Voice Message** (active, 14 nodes): turns a long answer into a spoken Telegram voice message. Claude writes a script meant to be heard, and **Grok text-to-speech** records it.
- **Calendar Sub-workflow** (active, 3 nodes): passes a request to the availability logic and brings back the reply.
- **Email Command Adapter** (active, 20 nodes): watches a dedicated inbox for commands I send by email, checks the sender is allowed, passes the command to the Notion Agent or MCP Hub, and replies by email and in Telegram.
- **Email Answer** (active, 3 nodes): sends an email reply for the hub.
- **Error Workflow** (active, 3 nodes): the smoke alarm. When any workflow fails, it pings me on Telegram.

### Meetings in, organized notes out

[Meeting recording pipeline write-up](projects/meeting-recording-pipeline.md)

**Meeting Pipeline v3, Simplified (Fireflies + Plaud)** (active, 86 nodes). *Turns my meeting recordings into organized notes in Notion.*

Recordings arrive through four doors: a Fireflies webhook, a new Plaud transcript in a Box folder, a paste form, or a backfill request. The pipeline fetches the transcript and checks it's complete. Plaud files can show up late, so it waits and retries, and tells me if a transcript never arrives.

Next it matches the recording to its calendar event, so the notes use the right names and context. Then the Parse and Route agent, running on **Grok 4.7**, decides whether the recording is worth filing and drafts the page: summary, takeaways and action items. n8n builds the Notion page, puts the transcript on a subpage, and copies linked sections into rollup pages. The Notion Writes agent, on Claude Opus 4.8, handles any follow-up writes.

Finally I get a Telegram confirmation. If something's off, I reply with a correction and the Reply Fix agent, also on Claude Opus 4.8, updates the page.

**Recording Sweeper** (active, 23 nodes). *The one that checks nobody got left behind.* Triggered by a webhook, it lists recent Fireflies recordings and Plaud files in Box, compares them with the pipeline runs that already happened, and sends any missing ones back through the pipeline. Failures get reported in Telegram.

### "When am I free?" answered properly

[When Free write-up](projects/when-free-availability-bot.md)

**When Free** (Cloudflare Worker, plus the n8n workflow When Free: Format & Send, active, 10 nodes). *Free times I can forward without editing.*

I ask in the same Telegram chat as always, and the Notion Agent spots the availability request and forwards it to the Worker. The Worker reads my Google Calendars (read-only) and keeps a cached copy of events in Cloudflare D1, refreshed whenever Google reports a change. It applies my scheduling rules, including working hours, buffers, travel and time zones.

The n8n workflow then formats the free windows two ways: a bulleted list and a short prose message. If I reply with a change, **Grok** (grok-4.20 non-reasoning) rewords the answer. An earlier version of this logic lived in Google Apps Script behind n8n and handled time zones when I or the other person were abroad.

### Read with your eyes, listen with your ears

[Article reader and Reading Library write-up](projects/article-reader-and-reading-library.md)

**Article reader** (Cloudflare Worker and iPhone app). *Same word, same moment, on screen and in your ears.*

The current word is shown large on screen while the article plays as audio in a **Grok voice**, kept in sync. The full article sits alongside, and clicking any word jumps both the display and the audio. A chat pane answers questions about the piece. The iPhone app adds background audio, lock-screen and AirPods controls, hands-free spoken questions, and Siri shortcuts.

There's one rule I care about: the reading pane and the audio always use the author's own words. Any AI-written background note is kept separate and labeled. Chat answers can use Grok or GPT models.

**Link Chat + Telegram to Reader** (active, 26 nodes). *The hourly link collector.* Every hour it gathers links from my chats and sorts them into the reader. Every morning it checks podcast feeds and files notable stories. It runs on Claude Sonnet 5.

**Reading Library Engine** (active, 8 nodes) and **Grok Listen** (active, 14 + 5 nodes). *The back end for my morning reading list.* The engine reads and updates the library stored in a Google Sheet. Grok Listen serves article audio and builds headline listening scripts, with one step on Claude Sonnet 5 preparing headlines. A small MCP workflow lets the Reading Library bot mark pieces done, score them, hide them or add notes.

### Lunch, decided by 11am

[MIT Dining digest write-up](projects/mit-dining-digest.md)

**MIT Dining Digest** (active, 39 nodes) and **MIT Dining Actions** (active, 20 nodes). *What's actually worth walking for today.*

MIT's dining site blocks automated requests, so a headless browser on GitHub Actions reads the day's menus for five halls and posts them to n8n. At 11am, the digest loads the menus. Halls publish meals as lists of station components, often 200+ entries, so code first removes the things I never eat. Then a picker on Claude Opus 5 writes one short line per hall per meal. The card goes to Telegram, with a weekly summary. The companion actions workflow handles replies.

The schedule used to live on GitHub Actions, but those runs were starting two to five hours late, so the clock moved to n8n.

### Brain-dump it, and it files it

[Link Agent write-up](projects/link-agent.md)

**Link Agent** (active, 30 nodes). *Quick work notes from Telegram, filed in Notion.*

I send a note, a voice note or a photo. Voice notes are transcribed with **Grok speech-to-text**, and photos are read by Claude vision. An Organizer agent on Claude Sonnet 5 splits the note into labeled parts and writes it to a Notion intake database, and from there it's filed into the right databases. A confirmation comes back in Telegram.

**Message to Merge Door** (active, 25 nodes). *Complain about a bot, and a fix gets started.* I forward a message that came out wrong and say what went wrong. Photos are read with Claude vision (Claude Sonnet 5), and messages sent in a burst are collected together. Then a Claude session is started to find the run that produced the message, fix the cause and test it. It replies with a link.

### Sounds like me, waits for me

[Email writer write-up](projects/email-writer.md)

**Email Writer** (active, 12 nodes). *Drafts emails in my voice and never sends them.*

Another workflow calls it, for example from Telegram or the follow-up drafter. A classifier on Claude Opus 5 works out the kind of email and its tone, matching examples of my past emails are picked, and a writer on Claude Opus 5 produces the draft for me to review.

### Texts, drafted in my voice

A text-message assistant drafts texts in my voice, and nothing goes out until I approve it. A small sync job keeps my messages in a private database so the assistant can search past conversations, and two MCP workflows (**Texts Door**, 23 nodes each) give agents search and draft tools.

**Text classifier** (active, 15 nodes). *Sorting my outgoing texts so the texting assistant can learn my style.* It runs every hour and now uses **Grok**.

### Calendar sync

**MIT Calendar to Google Calendar Mirror** (inactive, 19 nodes) copied events from an MIT calendar feed into Google Calendar on a schedule.

### Camel

[Camel write-up](projects/camel.md)

- **Camel event report:** a React and TypeScript app that shows a one-page report for a Camel event, with attendance, first-time attendees, school and class-year breakdowns, and retention.
- **camel-hub:** a searchable archive of Camel events (from Luma) and Camel emails (from Mailchimp), built with teammates. A daily job inside Postgres syncs both and links each email to the event it promoted.
- **Camel site:** a Next.js site for Camel, in a repository I collaborate on.

### The graveyard

Every good machine has one. Mine holds earlier meeting pipelines, Telegram drafting bots, calendar mirrors, a receipt sorter, and an imported Telegram agent template, archived but not forgotten. Each one taught the next version something, usually the hard way.

## How I built it

Every script in this tour had to be written by someone, and most of the time that someone was me working with an AI coding tool. Which tool changed over time.

**Early on: Claude Code and Grok.** I built the scripts and workflows with a mix of Claude Code and Grok. Some were done in one, some in the other.

**Then: a Developer bot, and Cursor.** When Grok Bot came out, I made a Grok Bot called **Developer** and connected it to my GitHub. It wrote a lot of these scripts as well. I also got a Cursor premium plan, and from there I used Cursor and Grok Bot to build the rest.

**And then: moving in.** I also started moving a lot of the workflows I had in n8n and Telegram onto Grok Bot, because it just made more sense. Instead of one giant workflow trying to be a single assistant, I could have specialized bots, each with its own job. That's the team in the next chapter.

**Next up: Grok Build.** I've downloaded Grok Build, but I haven't explored it as much as I'd like to. I'm excited to dig into it next.

## Chapter 4: Meet the Grok Bots

**Chief of Staff.** *The morning briefing, minus the motorcade.* It scans my Slack, email and calendar and gives me a readout of what actually needs me.

**When Free.** *The calendar whisperer.* It turns my calendar rules into shareable free times, so answering "when are you free?" takes seconds.

**Travel.** *My travel agent that never puts me on hold.* It searches, compares and books flights, trains and hotels.

**Stylist.** *A personal stylist on call.* It helps me with what to wear.

**Texting Assistant.** *My voice, my thumbs optional.* It drafts texts in my voice and sends them only after I approve.

**Reading Library.** *The morning paper, curated.* It builds a morning headlines list with full articles and listening.

**Coursework Bot.** *Study buddy.* It helps me with my classes.

**Expenses.** *Receipts, handled.* It files my work receipts to Expensify.

**Task Executer / Inbox Watch.** *The hourly lookout.* Every hour it checks my texts and school email.

**Rolodex Search and Update Rolodex.** *Old friends, wherever I land.* They help me keep up with friends. When I travel from place to place, they help me know which friends are around and where people are, so I can meet up and catch up with old friends.

**Developer · Software Engineer.** *The one who keeps the lights on.* Connected to my GitHub, it builds and maintains the stack, including n8n and the code, and it wrote a lot of the scripts in this tour.

## Models and tools

Claude and Grok split the work inside these projects. Claude runs most of the agents, the writing and the picking. Grok handles voice on both ends, plus a few reasoning and sorting jobs:

| Area | Model |
|---|---|
| Voice notes in the Notion Agent and Link Agent | Grok speech-to-text |
| Voice Message replies | Grok text-to-speech |
| Article reader audio | Grok text-to-speech |
| Reading Library listening | Grok Listen |
| Meeting pipeline transcript processing | Grok 4.7 |
| When Free reply wording | Grok |
| Text classifier | Grok |
| Notion Agent routing, writes and research; MCP Hub | Claude Opus 5 (Claude Sonnet on some routes and tools) |
| Meeting pipeline Notion writes and reply fixes | Claude Opus 4.8 |
| Email Writer | Claude Opus 5 |
| MIT Dining digest picker | Claude Opus 5 |
| Link Agent organizer; Link Chat + Telegram to Reader | Claude Sonnet 5 |

To build the code, I used Claude Code, Grok, Cursor and my Developer Grok Bot.

---

Back to [my GitHub profile](https://github.com/colinkleT).
