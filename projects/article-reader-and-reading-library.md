# Article reader and Reading Library

I wanted to keep up with the news and the fields I'm interested in, particularly technology, AI and robotics, without having to spend time every morning finding things to read. I had my Reading Library bot ask me questions to learn my interests. That, along with my ratings of articles, helps it curate a daily mix of news and deeper pieces.

I can trigger the reading workflow through a webhook and open articles in a Grok chat. Often I'm walking to class and would rather listen than look at a screen, so I built an article reader with synchronized text and Grok text-to-speech. The word being spoken is highlighted, and tapping a word jumps the audio to that point. A chat pane lets me ask questions about the article.

I also built an iPhone app around the reader with background audio, lock-screen and AirPods controls, and hands-free questions. The daily Reading Library gives me both Read and Listen options.

## How it fits together

```mermaid
flowchart LR
  LC[Links from chats] --> SORT[Hourly link collector and sorter in n8n]
  POD[Morning podcast feeds] --> SORT
  SORT --> WK[Cloudflare Worker: reader site and API]
  GB[Grok Bot daily reader run] --> WK
  WK --> DB[(Reader database)]
  WK --> TTS[Grok text-to-speech]
  WK --> WEB[Web reader]
  WK --> IOS[iPhone app: lock screen, AirPods, hands-free, Siri]
  SCH[Morning schedule] --> RL[Reading Library bot]
  RL --> ENG[Reading Library Engine in n8n and Google Sheet]
  RL --> LIS[Grok Listen: article audio and headline scripts]
```

Every hour, links are collected from my chats and sorted. Every morning, new podcast episodes are checked and notable stories are filed. The reader Worker stores each article and serves the site and its API.

**Grok text-to-speech** turns the article into audio, timed so the highlighted word matches the spoken word. The iPhone app adds background audio, lock-screen and AirPods controls, a hands-free mode where spoken questions are answered out loud, and Siri shortcuts.

Each morning the Reading Library bot posts a personalized list. Pieces carry over until I finish them, and I can mark them done, rate them or hide them. That feedback helps the bot learn what I want to read next.

## The author's words, always

Everything in the reading pane and the audio is the author's own words. When a piece is shortened, whole passages are cut and the remaining sentences stay verbatim. Any AI-written background note is kept separate and labeled as AI context.

## Tools and models

- Cloudflare Workers, GitHub Actions (including a macOS runner that builds the iOS app for TestFlight), Capacitor and Swift for iOS, n8n, Google Sheets.
- **Grok text-to-speech** for the reading voice.
- **Grok Listen** workflows serve article audio and headline scripts for listening.
- Chat answers in the reader can use Grok or GPT models.

## Scale and stats

- About 17,000 lines of code in the reader project, including the iOS app, with 15 test files.
- About 1,200 lines in the Reading Library project.
- Hourly link collection; a daily morning reading list.

## What was hard

- Keeping the highlighted word in sync with the audio.
- Lock-screen audio and hands-free voice on iOS, including recovering after calls, Siri or AirPods changes.
- Keeping AI text out of the author's text.

---

[Back to the overview](../README.md) · [GitHub profile](https://github.com/colinkleT)
