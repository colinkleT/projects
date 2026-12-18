# From a Telegram shortcut to a team of Grok Bots

In the summer of 2025, I started experimenting with Telegram bots and Zapier because I wanted an easier way to add things to my Notion to-do database. I kept finding other tasks that could be automated, and that simple shortcut grew into a network of workflows hosted on n8n.

In September 2026, I started using Grok Bot. Over the following months, I moved more of my day-to-day work to a team of specialized bots. Instead of building a separate workflow for every little task, I could explain my preferences and rules to a bot and ask it to help me accomplish the task. Many of my existing automations are still running behind those bots.

As a junior at MIT, I want to use AI to get time back, not just to get through a problem set faster. I've used it for everything from organizing campus events to choosing what to eat for lunch. This is a tour of the projects and bots I've built and the problems they solve. My source code and implementation details are private, but I've included a description of the major projects and what they do.

[The history of my workflows](HISTORY.md) · [My GitHub profile](https://github.com/colinkleT)

## By the numbers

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

Chief of Staff is the bot I use for practically everything. I can send a quick message or dictate a request, and it helps me work out what needs to happen next. It handles my to-do list, tracks outstanding tasks, schedules things around my commitments and helps me get larger projects done.

I've used it to:

- **Book MIT classrooms:** compare room options with photos and capacities and handle the booking process.
- **Organize a campus fireside chat:** coordinate the venue, event artwork, registration, guest list, outreach and follow-ups. It helped prepare personalized reminders for 76 people, which I reviewed before sending.
- **Plan a trip around friends:** I asked 29 friends about their plans and used Grok Bot to find overlapping travel dates and put together an itinerary.
- **Produce a fraternity newsletter:** assemble a document in the previous year's format using dictated captions, organize photos and prepare it for review.

I use Chief of Staff as my main point of contact. Being able to handle a series of small tasks in one conversation makes the experience much less fragmented.

### Specialist bots

These are some of the bots I use alongside Chief of Staff:

| Bot | What it does for me |
|---|---|
| **When Free** | Works out availability using my scheduling preferences; prepares times I can send directly. |
| **Reading Library** | Curates daily news and articles based on my interests and ratings; gives me a choice of reading or listening. |
| **Stylist** | Learns my wardrobe and preferences, sends two outfit flat-lays every morning. |
| **Coursework Bot** | Helps me keep track of academic deadlines, coursework and lecture materials. |
| **Travel** | Helps plan trips around my preferences and commitments. |
| **Expenses** | Helps organize receipts and prepare expense reports. |
| **Inbox Watch** | Helps me keep track of outstanding follow-ups. |
| **Texting Assistant** | Helps prepare and manage text replies, with approval before sending. |
| **Developer** | Helps build, test and maintain software. |

## The projects behind the bots

### When Free

[Project write-up →](projects/when-free-availability-bot.md)

I don't like the idea of people sending Calendly links. I prefer sending a clean list of all the times I'm free. But simply taking the gaps between calendar events isn't enough: I need to account for travel time, the requested meeting duration, time zones, buffers and whether we're meeting in person or on Zoom.

The project uses a scheduling rules engine to calculate genuinely usable free windows. It returns both a bulleted list and a prose reply I can forward, and Grok helps me adjust the wording or refine the proposed times.

### Reading Library and article reader

[Project write-up →](projects/article-reader-and-reading-library.md)

I wanted a daily reading list tailored to what I actually care about, not just whatever happens to be trending. I had the bot ask me questions about my interests to learn what I like, and it now curates a mix of relevant news, technology, AI and robotics articles. I can rate what I've read and the list adapts.

I can open the material in a Grok chat. When I'm walking to class, I often have time to listen but not to read, so I built a reader that synchronizes Grok text-to-speech with highlighted text. It works on the web and through an iPhone app with background listening, AirPods controls and hands-free questions.

The reading pane and audio preserve the author's words; any AI-generated context is separate. I can keep track of what I've read and adjust future recommendations.

### MIT Dining Digest

[Project write-up →](projects/mit-dining-digest.md)

At MIT, I don't want to inspect five separate menus to figure out which dining hall is worth walking to. I built a digest that knows my food preferences, filters the station-by-station menu listings, and sends a concise recommendation with what to eat and where.

I also use automations to arrange food orders and request a to-go box from my fraternity when I'm going to miss house dinner.

### Meeting recording pipeline

[Project write-up →](projects/meeting-recording-pipeline.md)

Instead of manually sorting meeting recordings, I built a workflow that uses **Grok** to produce organized notes, including a summary, key takeaways and action items. I can review the result and ask for corrections.

### Personal automation assistant

[Project write-up →](projects/personal-automation-assistant.md)

The original Telegram shortcut eventually became a more general-purpose assistant. It understands text, voice notes and photos and helps me with everyday administration. Grok speech-to-text makes voice notes a useful alternative to typing. I learned a lot about designing reliable automations and handling different kinds of requests.

### Camel

[Camel projects →](projects/camel.md)

I built a React and TypeScript app for reporting event attendance and retention. I also helped build camel-hub, a searchable archive linking Camel's events to promotional emails, and collaborate on the Camel website.

## Models and development tools

I initially used a lot of Claude API calls in my n8n stack. Over the last few months, as Grok's performance has improved and its token costs have become more attractive for my workloads, I've shifted more of the stack to Grok. The result is a mix of models chosen for the task rather than an effort to use only one provider.

Grok powers projects involving speech-to-text, text-to-speech and meeting transcript processing, among other tasks.

For development, I've used Claude Code, Grok, Cursor (I've since switched to Grok Build), and my Developer Grok Bot. Much of the code was developed collaboratively with these tools.

---

[How it started and evolved](HISTORY.md) · [My GitHub profile](https://github.com/colinkleT)
