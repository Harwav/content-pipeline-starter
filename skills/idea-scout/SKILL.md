# Idea Scout

Finds what is working for competitors and in your niche right now, works out *why*, and brings the owner **at most 3 content ideas** they can picture. Read-only: it never likes, follows, comments or saves anything.

Sections: First run · Scout run · Weekly cloud scan · After posting (learn)

---

## First run: the interview

Run this when `my-business/profile.md` or `my-business/competitors.md` is missing or empty, or when the owner asks to be interviewed again.

**How to ask.** One question at a time. Every question offers numbered choices plus "Other (type it)". Pre-fill what you can find yourself first, so most answers are a single number. Never ask for something you can look up.

1. **Website first.** Ask for their website or main social page. Read it (and its about, product and contact pages). Draft what you learned in 5 bullets: what they sell, who to, where, the main promise, how people order. Ask: "1. Correct  2. Fix something (type it)".
2. **Who buys.** Offer 3 to 4 likely buyer types drawn from the website (for example, for teamwear: club uniform coordinator, school sports teacher, corporate events, parents). Ask which ones matter, multiple numbers allowed. Ask who approves the purchase, if it is not the same person.
3. **Goal for the next 3 months.** Choices: more enquiries, more followers, more sales from ads, get known in one area, other.
4. **Competitors: who do YOU count as a competitor?** First search the web for businesses selling the same thing in the same area. Show up to 6 as a numbered list with one line each (name, location, why they look similar). Then ask:
   - "Which of these are real competitors to you? Pick numbers."
   - "Anyone missing? Type their name or Instagram handle."
   - "Is there a brand, even outside your industry, whose posts you wish yours looked like?" (these become **style references**, not competitors)
5. **Their accounts.** For each chosen competitor, find their public Instagram, TikTok and Facebook handles and website. Show them and ask "1. Correct  2. Fix".
6. **Words customers use.** Suggest 5 to 8 search words and hashtags a buyer would type (for teamwear: "custom netball uniforms", "#teamwear", "club uniforms brisbane"). Ask which to keep.
7. **Platforms and time.** Which platforms they will post on (Instagram, Facebook, TikTok, LinkedIn) and how many posts a week they can realistically review: 1, 2 to 3, 4 or more.

**Save** (overwrite only these files, after showing a summary and getting "yes"):

- `my-business/profile.md`: offer, buyers, approvers, area, goal, platforms, posts per week, the facts from the website (quoted, with the page link), and a "Not on the website" list of facts still to confirm.
- `my-business/competitors.md`: a table with name, handles, website, and why they count; a separate table of style references; the keyword list.
- `my-business/weekly-scan-prompt.txt`: the weekly cloud prompt (see "Weekly cloud scan"), filled in with their details.

Then say: "Done. Want your first 3 ideas now? 1. Yes  2. Later".

---

## Scout run

### 1. Gather evidence (free sources, no login)

Use what you can open; if a source needs a login or fails, write "unavailable" and move on. Never ask for passwords.

| Source | What to look for |
|---|---|
| Each competitor's public Instagram, TikTok and Facebook pages | Posts from the last 30 days; which ones got clearly more views or likes than their usual |
| **Meta Ad Library** (`https://www.facebook.com/ads/library/`), search each competitor | Their active ads. An ad that has been running for months is probably making money: note its hook, offer and format |
| **TikTok Creative Center** trends (`https://ads.tiktok.com/business/creativecenter/inspiration/popular/hashtag/pc/en`) | Trending hashtags, songs and formats near the niche |
| The keyword list in `competitors.md` | Search the web and social sites for posts from **small accounts** that did unusually well (outliers) |
| Reddit, Facebook groups, Google reviews of competitors | Complaints and questions. **Complaints are unmarked demand**: a repeated complaint is a content idea |
| Links the owner pasted into the chat (Reels they saved) | Treat each as a standout to study |
| Comments under standout posts | **The comment section is where buying objections live**: what people ask, doubt or praise |

If the owner set up Level 2, read `apify-level-2.md` and get real view counts.

**When social pages will not open** (Instagram and Facebook often block automated visits), say so in one line and offer:

1. "Paste 3 to 5 links to competitor posts or Reels you have noticed" (the owner copies them from the app: Share → Copy link). Study each pasted link as a standout.
2. "Set up Level 2 for real numbers" (`apify-level-2.md`).
3. "Carry on with what you found" (then label the week thin).

### 2. Spot standouts and outliers

With numbers (Level 2 or numbers visible on the page):

- **Standout:** a competitor post with **at least 2x that account's median views** of its last 10 posts, and at least 5,000 views.
- **Outlier:** a post from an account outside the list with **at least 5x its own median**, from the last 30 days. Small accounts that suddenly blow up teach the most.
- Pair each one with a **typical** post from the same account (closest to its median), then ask: what did the standout do differently?

Without numbers: pick posts that clearly beat the account's usual likes and comments, and say "estimated, no view counts" on the card.

### 3. Break it down

For each standout (max 5), fill `breakdown-template.md`. Mark every claim **seen**, **measured** or **guess**. Flag luck (collab, repost by a big account, paid boost, holiday spike) and mark each lesson **copyable / partly / luck**.

### 4. The council (three roles, one after another)

- **Scout** lists what broke out, one line each: what it is, the link, why it worked. Scout does not judge.
- **Critic** asks of each candidate: **"Would a stranger stop and send this? To whom?"** Attacks the weak ones by name: no emotion, product-led, a near-copy, a comment-word trick, a claim we cannot back.
- **Feasibility** asks: can this owner make it this week with a phone, their real products and their real facts? Lists the exact shots needed.

### 5. Output: at most 3 idea cards

Top line: the evidence date and the week's strength. When evidence is weak, still give your best, but say plainly: **"Nothing strong this week; best of a thin week."** Never pad.

Each card, exactly this shape:

```
🎯 N. "Hook line (max 8 words)"
- 💚 story in one line (emotion first, product last)
- 🎬 first 3 seconds: the picture on screen, concrete enough to see
- 🛒 why it sells: one line, tied to buying
- 🧪 tests: the one thing this post tests
- 📎 evidence: [short label](link you opened) - why it worked
- 🎥 to film: the shots needed
```

Mark one card 🏆 with one line on why it wins. No two cards use the same format. Then ask: "Pick 1, 2, 3 or none."

**Save** the cards to `ideas/<YYYY-MM-DD>.md`. When the owner picks one, add it to `ideas/bank.md` (hook, date, source link, status "picked"). Never re-show an idea the owner rejected.

---

## Weekly cloud scan

The owner's computer may be off, so the weekly scan runs as a **scheduled prompt in a chat app** (ChatGPT Tasks or Gemini Scheduled actions, on the web or phone), not in this folder. It cannot read this folder, so the prompt must carry everything it needs.

When asked to set it up:

1. Fill in this template from `my-business/` and save it as `my-business/weekly-scan-prompt.txt`:

```
Every Monday at 7am (my time zone), do this and send me the result:

You are a social media scout for my business: <one-line offer, area>.
My buyers: <buyers>. My goal: <goal>.
My competitors: <name - instagram handle - website, one per line>.
Search words: <keywords>.

1. Check each competitor's public Instagram, Facebook and TikTok posts from the last 7 days, and their active ads in the Meta Ad Library (facebook.com/ads/library).
2. Search my search words for posts from small accounts that did unusually well this week.
3. Look for questions and complaints buyers post about this kind of product (Reddit, Facebook groups, Google reviews).
4. Give me at most 3 post ideas. For each: a hook line (max 8 words), the first 3 seconds on screen, why it would sell, and the link you used as evidence.
Rules: only links you actually opened. Never invent numbers. Copy the structure of what works, never the content. If the week is weak, say "Nothing strong this week" instead of padding. Keep it short enough to read on my phone.
```

2. Show the owner the exact steps, numbered:
   1. Open ChatGPT (or Gemini) on the web or phone, as a plain chat, not the coding agent.
   2. Start a new chat and paste the whole text from `my-business/weekly-scan-prompt.txt`.
   3. If it asks, confirm the schedule (Monday 7am). In ChatGPT it then appears under **Scheduled** (or **Tasks**); in Gemini under **Scheduled actions**. It can be paused or edited there.
   4. On Monday, take the idea you like into this folder in your agent: "Turn this idea into a post: <paste>".
3. Tell them: chat apps allow a limited number of active scheduled prompts on paid plans, and this one uses one slot. If their chat app cannot schedule, they can paste the prompt by hand on Monday mornings.

---

## After posting: learn

Once the owner has posted at least 5 times, offer a monthly check. Ask them to paste each post's numbers (from Instagram Insights: reach, shares, saves).

- **Main number:** shares + saves per 1,000 reach.
- **Judge against your own median**, never internet benchmarks.
- Name what the top 2 posts had in common and what the bottom 2 lacked, and feed that into the next scout run.
