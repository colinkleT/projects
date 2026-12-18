# How it got here

My personal automation stack started with one small problem and evolved as I found more opportunities to get tedious work out of my day.

## Summer 2025: Telegram and Zapier

I started experimenting with Telegram bots and Zapier in the summer of 2025. I wanted to be able to send a message and immediately add something to my Notion to-do database, without opening Notion and navigating to the right page every time.

Once I had that working, I began looking for other repetitive tasks that could be handled the same way. The project gradually expanded beyond capturing to-dos, and I moved toward hosting more of the automation in n8n.

## May–October 2026: Building out n8n

The oldest workflows in my current n8n account date to May 2026. By then the Telegram bot was already becoming a general-purpose assistant: it could handle text, voice notes and photos, look things up and file things in Notion. The original Notion Agent was created on May 20 and had 90 nodes.

Over the following months, I built separate workflows for tasks like meeting recordings, availability, reading and Notion updates, along with shared tools for accessing calendars, email and Drive.

| Month | Workflows created | Running total |
|---|---:|---:|
| May 2026 | 14 | 14 |
| June 2026 | 3 | 17 |
| July 2026 | 2 | 19 |
| August 2026 | 14 | 33 |
| September 2026 | 3 | 36 |
| October 2026 | 10 | 46 |

Some of the most useful projects went through several iterations:

- **Meetings:** early Plaud and Fireflies pipelines evolved into Meeting Pipeline v3, which was created in July and now has 86 nodes.
- **Availability:** the original logic ran in Google Apps Script before moving to a Cloudflare Worker with calendar caching and more detailed scheduling rules.
- **Reading:** collecting links evolved into a curated Reading Library and an article reader that synchronizes spoken audio with text.
- **Notion:** the Streamlined Notion Agent, created in August, grew to 196 nodes. I built a 74-node MCP Hub to give different agents a shared set of tools.

Building dedicated workflows taught me a lot about how to connect independent services, handle failures and make automations reliable. But maintaining a growing number of workflows also took time.

## September 2026 onward: Moving to Grok Bot

I started using Grok Bot on September 13, 2026. It changed how I approached personal automation: rather than building a new workflow for every problem, I could often create a specialist bot, explain its role, connect the apps it needed and use natural language to establish routines.

Chief of Staff became my main point of contact. Other bots handle things like coursework, expenses, travel, reading, scheduling, texting, outfits and software development. They share a workspace, and questions that need my input can be routed back to Chief of Staff.

As of December 2026, I've accumulated 12,047 messages across my bots, including 7,927 in Chief of Staff. I have 13 active routines and 7 custom skills. Not every older automation needed to be replaced: 30 n8n workflows, totaling 769 nodes, are still active as pipelines, scheduled jobs and tools for the bots.

## How my development process evolved

I built the early scripts and workflows with Claude Code and Grok, then used Cursor and a Developer Grok Bot connected to GitHub. The main automation repository has 734 commits from August through November 2026, and the private projects total approximately 77,000 lines of code.

I initially relied heavily on Claude's API. More recently, I've moved more of my model workloads to Grok because its performance has improved substantially for my use cases and its token costs are more attractive. Grok now handles voice transcription, audio, meeting transcript processing and several other tasks across my stack.

The main thing I've learned is that the tools have changed, but my goal has stayed the same: I want to spend less time on the work I don't enjoy and more time on the things that actually matter to me.

---

[Projects and Grok Bots](README.md) · [My GitHub profile](https://github.com/colinkleT)
