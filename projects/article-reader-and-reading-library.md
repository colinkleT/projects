# Article reader and Reading Library

*Read with your eyes, listen with your ears, same word at the same time.*

This reader helps me get through articles faster by reading and listening at once. The current word is shown large in the middle of the screen while the article plays as audio in a Grok voice, and the full article sits alongside so I can click any word to jump there. A third pane answers questions about the piece. An iPhone app wraps the same site with lock-screen and AirPods controls and hands-free questions.

The Reading Library is the morning side: a Grok bot posts a daily reading list of headlines, articles and essays, each with a Read link and a Listen link.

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

Each morning the Reading Library bot posts the day's list. Pieces carry over until I finish them. I can mark them done or score them, and low scores hide a piece from the list.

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
