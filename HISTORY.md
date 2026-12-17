# How it got here

*The history of my workflows, era by era: what each iteration was, how big it got, why it changed, and what carried forward.*

For what's running right now, see the [main page](README.md).

## The eras at a glance

| Era | When | What it was | Scope |
|---|---|---|---|
| 1. One Telegram bot | From May 2026 | A single Telegram bot backed by n8n that filed things in Notion | The first workflows appear in May 2026: 14 created that month. The original Notion Agent was 90 nodes. |
| 2. The n8n machine | May to October 2026 | Dozens of workflows around that bot: helpers, pipelines, scheduled jobs | Grew to 46 workflows in total, 11 of them now archived |
| 3. New hands on the code | From August 2026, Cursor from October 2026 | Built first with a mix of Claude Code and Grok, then with a Developer Grok Bot connected to GitHub, plus Cursor | 734 commits on the main automation repository, August to November 2026 |
| 4. A team of Grok Bots | Now | Specialized Grok Bots running my day, with n8n and Cloudflare behind them | 30 active n8n workflows, 769 nodes |

Dates come from when each n8n workflow was created and from the git history of my main automation repository. The eras overlap: the n8n machine kept growing while new tools joined, and plenty of it still runs today.

## Era 1: One Telegram bot (from May 2026)

**What it was.** It started with one bot. I'd send it a message in Telegram, typed, spoken as a voice note, or snapped as a photo, and an n8n workflow would figure out what I meant and file it in Notion or look something up.

**Scope.** The earliest workflows in my n8n account were created in May 2026, 14 of them that month. The heart of it was the **Notion Agent**, created on May 20, 2026, at 90 nodes. Alongside it came small helpers that are still in use, like the **Error Workflow**, which pings me on Telegram when something breaks, and the **Calendar Sub-workflow**. The **Link Agent**, which files quick notes from Telegram into Notion, followed on May 31.

**Why it changed.** It didn't stay one bot for long. Meetings, emails, calendar checks and file reading each got their own workflows, and helpers grew up around the bot.

**What carried forward.** Telegram as the front door, Notion as the place things get filed, and n8n as the engine. The Link Agent is still active today. The original Notion Agent is switched off but kept.

## Era 2: The n8n machine (May to October 2026)

**What it was.** The bot became **Notion Agent**, then **Notion Agent Streamlined**, created on August 1, 2026, and now 196 nodes, the biggest workflow I have. Around it grew a crew of helpers: the **MCP Hub** (August 12, 74 nodes), one toolbox for Notion, calendars, email and Drive; **Drive Reader** and **Drive Writer**; the **Email Writer**; **Voice Message**; and **Attachment Reader**.

**Scope, month by month.** New workflows kept arriving:

| Month | Workflows created | Running total |
|---|---|---|
| May 2026 | 14 | 14 |
| June 2026 | 3 | 17 |
| July 2026 | 2 | 19 |
| August 2026 | 14 | 33 |
| September 2026 | 3 | 36 |
| October 2026 | 10 | 46 |

By the end, the account held 46 workflows. August was the other big month, when the Streamlined agent, the MCP Hub and much of the supporting cast arrived. October brought the reading and listening back end and the When Free formatter.

Some projects went through several versions along the way:

- **Meetings.** Early meeting pipelines came first, including a Plaud-to-Notion dispatcher from May 2026 and a Fireflies parse-and-route workflow from July 1. **Meeting Pipeline v3** followed on July 7, 2026, and is the live one today, at 86 nodes.
- **Availability.** Before the Cloudflare Worker, the "when am I free?" logic lived in Google Apps Script behind n8n, and handled time zones when I or the other person were abroad. That project is about 2,600 lines.
- **The dining digest.** Its schedule used to live on GitHub Actions, but those runs were starting two to five hours late, so the clock moved to n8n.

**Why it changed.** Somewhere along the way, "one bot" had become a machine with dozens of workflows, and one giant workflow trying to be a single assistant got harder to reason about. Not every experiment stuck, either.

**The graveyard.** Every good machine has one. Mine holds 11 archived workflows, 204 nodes in all: earlier meeting pipelines, Telegram drafting bots, calendar mirrors, a receipt sorter, and an imported Telegram agent template, archived but not forgotten. Each one taught the next version something, usually the hard way.

**What carried forward.** Most of the machine. Many of those n8n workflows are still live, working behind the scenes as the back end for the Grok Bots, as scheduled jobs, and as tools the agents call.

## Era 3: New hands on the code (from August 2026)

**What it was.** I didn't write all of this by hand, and I didn't write it with just one tool either. Early on, I built the scripts and workflows with a mix of Claude Code and Grok.

When Grok Bot came out, I made a Grok Bot called **Developer** and connected it to my GitHub, and it wrote a lot of these scripts too. I also got a Cursor premium plan, and used Cursor and Grok Bot to build the rest.

**Scope.** My main automation repository starts on August 8, 2026, and has 734 commits on its main branch through November 28, 2026: 274 in August, 185 in September, 252 in October and 23 in November. Most of those commits were made with Claude Code. The first Cursor commits land on October 11, 2026, starting with the When Free bot, and Cursor commits continue into early November. Across my private repositories, that's about 77,000 lines of code.

**Why it changed.** The toolkit grew: Claude Code and Grok first, then a Developer Grok Bot wired into my GitHub, then Cursor alongside it.

**What carried forward.** The code, the tests (58 test files in the main automation repository), and the Developer bot, which still builds and maintains the stack. I've also downloaded Grok Build, but I haven't explored it as much as I'd like to. It's next on my list.

## Era 4: A team of Grok Bots (now)

**What it was.** I started moving a lot of the workflows I had in n8n and Telegram onto Grok Bot, because it just made more sense. Instead of one giant workflow trying to be a single assistant, I could have specialized bots, each with its own job.

**Scope.** Today a team of specialized Grok Bots runs most of my day: a Chief of Staff, When Free, Travel, Stylist, a Texting Assistant, Reading Library, Coursework Bot, Expenses, an hourly inbox watch, the Rolodex bots that help me know which friends are around when I travel, and Developer. Behind them, 30 n8n workflows are active, with 769 nodes, plus the Cloudflare Workers for When Free and the article reader.

**Why it changed.** Specialized bots, each with its own job, beat one giant workflow.

**What carried forward.** The n8n workflows didn't retire. They became the back end: scheduled jobs, pipelines like the meeting pipeline, and tools the bots call. Telegram is still where a lot of the conversation happens.

---

Back to the [main page](README.md) · [my GitHub profile](https://github.com/colinkleT)
