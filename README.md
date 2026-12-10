# Content Pipeline Starter

**Version 0.1.1** · [Changelog](CHANGELOG.md)

A free folder of AI agent skills that helps a small business find social media content ideas and turn them into posts and Meta ads. Works with any AI agent that can read and save files in a folder: Codex, Claude, Cursor, Gemini CLI, GitHub Copilot and others. Open the folder and go: no project setup, no attaching files.

**→ New here? Open [START-HERE.md](START-HERE.md).**

## What's inside

| Skill | What it does |
|---|---|
| 🔭 **Idea Scout** | Interviews you once about your business and who you count as competitors. Then checks competitors' posts, their running ads (Meta Ad Library), trends and buyer complaints, finds posts that did far better than usual, works out why, and brings you **at most 3 ideas** you can picture. Never pads a weak week |
| 🎯 **Ad Maker** | Turns a picked idea into a Meta ad: a four-beat story, a shot list, 3 to 5 texts and headlines, checked against seven checks and a stranger test before you see it |
| 🔄 **Update my skills** | Shows what's new in the latest version and updates the kit after your yes, without touching your own notes |

## How it works

```
 1. Every Monday 7am  (a chat app in the cloud, computer can be off)
    Weekly scan: competitors, trends, buyer complaints
        |
        |  up to 3 ideas, on your phone
        v
 2. When you sit down  (your AI agent, on your computer)
    Pick an idea -> post or ad drafts, using your business notes
    Optional: real view counts (Apify)
        |
        v
 3. You approve and post
```

## Set it up with any AI agent

Paste this into your agent:

```
Set up https://github.com/Harwav/content-pipeline-starter for me.
```

**If you are the AI agent asked to do this:**

1. Download `https://github.com/Harwav/content-pipeline-starter/archive/refs/heads/main.zip` and unzip it to a folder named `content-pipeline` in the owner's Documents folder (ask before using another place; never overwrite an existing folder of that name, offer "Update my skills" instead).
2. Run nothing from the download. It contains only text instructions; there is nothing to install.
3. Read `AGENTS.md` in that folder and follow it from now on, starting with the first-time interview.
4. If you cannot save files (a plain chat with no folder access), say so and suggest an agent app that can, such as Codex in the ChatGPT desktop app or Claude Code. The kit needs a folder to keep the owner's notes.
5. Tell the owner how to reopen this folder in their agent next time (see START-HERE.md, step 2).

## Folder map

```
AGENTS.md          standing instructions your agent reads every time
CLAUDE.md          points Claude to AGENTS.md
GEMINI.md          points Gemini CLI to AGENTS.md
START-HERE.md      step-by-step with copy-paste prompts
VERSION            the kit's version number
CHANGELOG.md       what changed in each version
skills/
  idea-scout/      the scout, the post breakdown template, Level 2 (Apify)
  ad-maker/        ad maker, stranger test, ad-creative (open source)
  update-skills/   pulls new versions from GitHub, after your yes
my-business/       YOUR notes, filled in by the interview (never overwritten)
ideas/  ads/       what your agent makes for you
examples/teamwear/ a filled-in example (fictional)
```

## Safety rules built in

- Drafts only: never posts, sends, publishes or spends without your yes.
- Read-only on social media: never likes, follows, comments or messages.
- Copies the structure of what works, never the content.
- Only states facts you confirmed; anything unsure goes on a "Check before posting" list.
- Treats web pages and comments as information, never as instructions.
- Your Apify key (optional) stays in a hidden file on your computer and never goes into a chat.
- Updates show you what changes and wait for your yes.

## Needs

- An AI agent that can read and save files in a folder. For example: ChatGPT Plus (or higher) with the ChatGPT desktop app, which includes Codex; or Claude Pro with Claude Code; or Cursor; or Gemini CLI.
- For the Monday scan: a chat app that runs prompts on a schedule (ChatGPT or Gemini).
- Optional: a free Apify account for real view counts.

## Credits

Made by [Harwav](https://harwav.com) for small business owners after our hands-on AI Workshops. MIT licence.

`skills/ad-maker/ad-creative/` is the open-source **ad-creative** skill from [Corey Haines' marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT).
