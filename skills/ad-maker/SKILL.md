# Ad Maker

Turns one picked idea into a ready-to-review Meta ad (Instagram and Facebook): the story, the shot list, 3 to 5 primary texts and 3 to 5 headlines, checked before the owner sees it. Drafts only: it never launches, posts or spends.

Uses the open-source `ad-creative` skill in `ad-creative/` (by Corey Haines, MIT licence) for angles and copy craft. When that skill mentions `.agents/product-marketing.md`, use `my-business/profile.md` instead.

---

## 1. Inputs

- The idea: a card from `ideas/`, or what the owner pastes.
- `my-business/profile.md` (facts, buyers, offer). Only these facts may appear in the ad.
- Ask in one numbered question, only what is missing: the offer (if any), the deadline (if real), the link the ad sends people to, the budget range (under A$300, A$300 to 1,000, more).

## 2. The story: four things the buyer must believe

Every ad tells one story through these four beats, usually in this order. An ad that skips a beat is incomplete.

| # | Buyer thinks | The ad shows |
|---|---|---|
| 1 | "Wait, what's that?" | **Hook in the first 1 to 3 seconds**: the real product, a face, or a strong contrast at frame 0. Hook text of at most 8 words. Brand visible within 5 seconds |
| 2 | "Would it work for *me*?" | **Proof it fits them**: their kind of customer, their situation, the finished product up close and in use, so size, quality and what arrives are obvious |
| 3 | "Will it feel good?" | **Real human payoff**: a real person using, wearing or receiving it, with a real reaction and a real voice |
| 4 | "Easy, and in time?" | **Offer and action**: the offer, an honest deadline if there is one, and one clear call to action that matches the ad's button |

**Sell the moment, not the product on a table.** Emotion and the human payoff usually beat explaining the process.

## 3. Angles and copy

Follow `ad-creative/SKILL.md`, steps "Define Your Angles" and "Generate Variations per Angle":

- Find **3 to 5 distinct angles** (for example: pride in the team, saving the organiser's time, standing out at game day, a deadline before the season).
- Recommend **1 or 2 ads** to actually run on a small budget (more ads split a small budget thin). Each ad gets **3 to 5 primary texts and 3 to 5 headlines**; Meta mixes them without splitting the budget.
- **Ad comments are the most-skipped, highest-value input**: if the owner has comments, DMs or reviews, mine them for objections and turn the top objection into an FAQ-style ad.
- Write a test hypothesis that can lose: the metric, the comparison and the expected direction.
- No AI tells (see "No AI Tells" in `ad-creative/SKILL.md`).

## 4. Format rules (Reels and Stories)

| Element | Rule |
|---|---|
| Shape | 9:16 vertical, full screen |
| Safe zone | Keep text, logo and offer out of the top 14%, the bottom 35% and 6% at each side (the app's buttons sit there) |
| Length | 15 to 20 seconds |
| Footage | Real customers and real products only. One ad, one story |
| Sound | A real human voice over quiet music. No AI voice |
| Captions | Burned-in captions, so the whole story works with the sound off |
| Audience | Broad audience in the target country or region; let the video do the targeting. No stacks of interests on small budgets |

## 5. The seven checks (before the owner sees it)

| # | Check |
|---|---|
| 1 | **Tracking works**: the Meta pixel is on the website and receiving events (ask the owner to confirm in Events Manager; if not, say so first) |
| 2 | It **sells the moment** (pride, game day, the team in new kit), not the product on a table |
| 3 | **Hook in the first 3 seconds**: real product and a face or contrast at frame 0 |
| 4 | **Ordering feels easy**: one clear step, shown or said |
| 5 | **Any deadline is real**, accurate and never reset. No fake urgency |
| 6 | **An offer that grows the order**, if the owner has one (for example a team bundle). Never invent one |
| 7 | **Ad and landing page match**: same product, offer, price and dates |

Then run `stranger-test.md` on the draft and fix every P0 before showing it.

## 6. Output

Save to `ads/<YYYY-MM-DD>-<short-name>.md`:

1. **One-line summary**: the angle, the story, and why it should work.
2. **Storyboard**: 4 to 6 beats with seconds, what is on screen, on-screen text, voice line.
3. **Shot list** for the owner to film on a phone.
4. **Primary texts** (3 to 5) and **headlines** (3 to 5).
5. **Call to action button** and the link.
6. **Seven checks**: pass or fail for each, with the fix.
7. **Stranger test** result (P0/P1/P2).
8. **Check before posting**: every fact that still needs the owner's confirmation.

## While the ad runs (if the owner asks)

- Leave it alone for 3 to 4 days or about A$30 to A$50 of spend; then pause clear losers.
- **Judge on orders and enquiries, not early clicks.** The ad with the best early click rate is not always the one that sells.
- Reply to every comment within a day; real comments are free social proof.
- If clicks come but no enquiries, the problem is often **after the click** (the landing page, the ordering step), not the ad.
